
---

## Inlined file: `scripts/lib/youtube_yt.py`

```python
"""YouTube search and transcript extraction via yt-dlp for the v3.0.0 pipeline.

Uses yt-dlp (https://github.com/yt-dlp/yt-dlp) for both YouTube search and
transcript extraction. No API keys needed — just have yt-dlp installed.

Inspired by Peter Steinberger's toolchain approach (yt-dlp + summarize CLI).
"""

import contextlib
import contextvars
import copy
import glob
import json
import math
import os
import re
import shlex
import shutil
import sys
import tempfile
import threading
import time
import urllib.error
import urllib.parse
import urllib.request
import datetime as _dt
from concurrent.futures import ThreadPoolExecutor, as_completed
from concurrent.futures import TimeoutError as FuturesTimeout
from dataclasses import dataclass
from pathlib import Path
from typing import Any, Callable, Dict, Iterator, List, Optional, Set, Tuple

# Depth configurations: how many videos to search / transcribe
DEPTH_CONFIG = {
    "quick": 6,
    "default": 8,
    "deep": 40,
}

TRANSCRIPT_LIMITS = {
    "quick": 0,
    "default": 2,
    "deep": 8,
}

# Cumulative yt-dlp transcript-fetch stats for the current process. The final
# report only sees post-pruning items, so it can't distinguish "fetches failed
# (stale binary)" from "fetches succeeded but the videos were pruned later".
# quality_nudge reads these via last30days.py to suppress the stale-yt-dlp
# nudge when every attempted fetch actually succeeded. yt-dlp path only: the
# nudge diagnoses the local binary, not the ScrapeCreators API.
#
# ``target`` sums each search's transcript target, so health is measured
# against what the run tried to get rather than every surviving video.
# ``blocked`` counts searches whose yt-dlp hit a YouTube bot check or rate
# limit, and ``sc_rescued`` counts transcripts the ScrapeCreators fallback
# fetched instead: those failures are the network, not a stale binary.
_TRANSCRIPT_FETCH_STATS = {
    "attempts": 0, "failures": 0, "target": 0, "blocked": 0, "sc_rescued": 0,
}
_TRANSCRIPT_FETCH_STATS_LOCK = threading.Lock()


def get_transcript_fetch_stats() -> Dict[str, int]:
    """Return cumulative transcript-fetch stats for this process."""
    with _TRANSCRIPT_FETCH_STATS_LOCK:
        return dict(_TRANSCRIPT_FETCH_STATS)


def reset_transcript_fetch_stats() -> None:
    """Reset cumulative transcript-fetch stats (used by tests)."""
    with _TRANSCRIPT_FETCH_STATS_LOCK:
        for key in _TRANSCRIPT_FETCH_STATS:
            _TRANSCRIPT_FETCH_STATS[key] = 0


def _add_transcript_fetch_stats(**counts: int) -> None:
    with _TRANSCRIPT_FETCH_STATS_LOCK:
        for key, value in counts.items():
            _TRANSCRIPT_FETCH_STATS[key] += value

# Max words to keep from each transcript
TRANSCRIPT_MAX_WORDS = 5000

from . import bounded_get, dates, health, http, log, public_host, subproc
from .query import infer_query_intent

from .relevance import token_overlap_relevance as _compute_relevance

# yt-dlp transcript-fetch resilience. A non-zero yt-dlp exit means a real fetch
# error (rate-limit / bot-check / network), NOT "no captions" — yt-dlp exits 0
# with no file for a video that genuinely lacks the requested captions. So we
# capture the returncode, log a classified reason instead of failing silently,
# and retry transient errors a couple of times with a small per-video staggered
# backoff.
_TRANSCRIPT_MAX_RETRIES = 2
_TRANSCRIPT_BACKOFF_BASE = 2.0  # seconds; multiplied by (attempt + 1)
_TRANSCRIPT_TIMEOUT = 30  # seconds per yt-dlp attempt (keyless: no fallback to fail over to)
_TRANSCRIPT_FAST_TIMEOUT = 12  # seconds per attempt when a ScrapeCreators fallback exists
_SEARCH_TIMEOUT = 120  # seconds per ytsearch metadata extraction
# Comparison-mode fan-out (and nested transcript/comment pools) can stampede the
# same throttled YouTube IP. Cap concurrent yt-dlp processes process-wide.
_YTDLP_MAX_CONCURRENT = 2
_ytdlp_slots = threading.Semaphore(_YTDLP_MAX_CONCURRENT)
# In-run search cache: comparison mode re-issues identical ytsearch queries from
# every entity sub-run; cache hits avoid the redundant expensive --dump-json work.
# Inflight coalescing prevents N concurrent identical searches from all missing
# the cache and stampeding YouTube together.
_search_cache: Dict[Tuple[str, int, str, str, Optional[str], Optional[str]], Dict[str, Any]] = {}
_search_inflight: Dict[Tuple[str, int, str, str, Optional[str], Optional[str]], tuple[threading.Event, list]] = {}
_search_cache_lock = threading.Lock()
# Comments are enrichment, not core evidence: keep the budget tight so a slow
# comment API can never dominate a run's wall clock (bounded to 3 videos).
_COMMENT_TIMEOUT = 20
_SC_LOW_CREDIT_THRESHOLD = 50  # warn once ScrapeCreators credits drop below this
_SC_TRANSCRIPT_MAX_LANGUAGES = 3
_SC_TRANSCRIPT_TIMEOUT = 30
# Transient = worth retrying (and definitely not "no captions").
_TRANSIENT_RE = re.compile(
    r"429|too many requests|sign in to confirm|not a bot|rate.?limit"
    r"|temporarily|try again|timed out|timeout|connection|unable to (extract|download)"
    r"|failed to (extract|download)|got error|read error",
    re.IGNORECASE,
)
# A genuine no-captions signal — treat as no captions, never retry/surface.
_NO_CAPTION_RE = re.compile(
    r"no subtitles|requested (format|language)|there'?s no .*subtitles",
    re.IGNORECASE,
)


def extract_transcript_highlights(
    transcript: str, topic: str, limit: int = 5, *, max_words: int = 50,
) -> list[str]:
    """Extract quotable highlights from a YouTube transcript.

    ``max_words`` bounds a sentence; short-form spoken captions run long
    sentences together, so their callers pass a higher bound.

    Filters filler (subscribe, welcome back, etc.), scores sentences by
    specificity (numbers, proper nouns, topic relevance), and returns
    the top highlights.
    """
    if not transcript:
        return []

    sentences = re.split(r'(?<=[.!?])\s+', transcript)

    # Fallback for punctuation-free transcripts (common with auto-captions):
    # chunk into ~20-word segments so they pass the 8-to-max_words filter.
    if len(sentences) <= 1 and len(transcript.split()) > max_words:
        words = transcript.split()
        sentences = [' '.join(words[i:i+20]) for i in range(0, len(words), 20)]

    filler = [
        r"^(hey |hi |what's up|welcome back|in today's video|don't forget to)",
        r"(subscribe|like and comment|hit the bell|check out the link|down below)",
        r"^(so |and |but |okay |alright |um |uh )",
        r"(thanks for watching|see you (next|in the)|bye)",
    ]

    topic_words = [w.lower() for w in topic.lower().split() if len(w) > 2]

    candidates = []
    for sent in sentences:
        sent = sent.strip()
        words = sent.split()
        if len(words) < 8 or len(words) > max_words:
            continue
        if any(re.search(p, sent, re.IGNORECASE) for p in filler):
            continue

        score = 0
        if re.search(r'\d', sent):
            score += 2
        if re.search(r'[A-Z][a-z]+', sent):
            score += 1
        if '?' in sent:
            score += 1
        sent_lower = sent.lower()
        if any(w in sent_lower for w in topic_words):
            score += 2

        candidates.append((score, sent))

    candidates.sort(key=lambda x: -x[0])
    return [sent for _, sent in candidates[:limit]]


def _log(msg: str):
    log.source_log("YouTube", msg, tty_only=False)


# The research run's stop state, set by the pipeline for the YouTube lane:
# ``stopped()`` is True once the run is over (deadline passed or cancelled),
# and ``cancel``/``deadline`` bound each paid request and its retries to the
# same moment. An abandoned lane keeps running after the report is saved, and
# every ScrapeCreators call it made then was a paid result nobody would read
# (#1315). Pool workers inherit it through http.submit_with_context.
@dataclass(frozen=True)
class _SCSpendLimit:
    stopped: Callable[[], bool]
    cancel: Optional[threading.Event] = None
    deadline: Optional[float] = None
    return_deadline: Optional[float] = None


_sc_spend_limit: contextvars.ContextVar[Optional[_SCSpendLimit]] = (
    contextvars.ContextVar("youtube_sc_spend_limit", default=None)
)


@contextlib.contextmanager
def sc_spend_until(
    stopped: Callable[[], bool],
    *,
    cancel: Optional[threading.Event] = None,
    deadline: Optional[float] = None,
    return_deadline: Optional[float] = None,
) -> Iterator[None]:
    """Refuse ScrapeCreators YouTube calls in this context once ``stopped()``.

    ``cancel`` and ``deadline`` (monotonic) also cut off a request, or its
    retries, that is still running when the run ends. A lane can supply an
    earlier ``return_deadline`` to preserve time for handing back its results.
    """
    token = _sc_spend_limit.set(_SCSpendLimit(stopped, cancel, deadline, return_deadline))
    try:
        yield
    finally:
        _sc_spend_limit.reset(token)


# The pipeline discards a lane that is still running at its deadline, so the
# lane must hand back what it found this long before that moment.
_LANE_RETURN_MARGIN_SECONDS = 10.0


def _lane_deadline() -> Optional[float]:
    limit = _sc_spend_limit.get()
    if limit is None:
        return None
    deadline = limit.return_deadline
    if deadline is None:
        if limit.deadline is None:
            return None
        deadline = limit.deadline - _LANE_RETURN_MARGIN_SECONDS
    return deadline


def _lane_seconds_left() -> Optional[float]:
    """Seconds until this lane must return its results, or None if unbounded."""
    deadline = _lane_deadline()
    return None if deadline is None else deadline - time.monotonic()


def _lane_out_of_time() -> bool:
    limit = _sc_spend_limit.get()
    if limit is not None and limit.cancel is not None and limit.cancel.is_set():
        return True
    seconds_left = _lane_seconds_left()
    return seconds_left is not None and seconds_left <= 0


# Another expanded search has to leave this long for transcripts. A default
# run targets 2 (60s); a deep run targets 8 (75s). In between, scale linearly.
_TRANSCRIPT_RESERVE_FLOOR_SECONDS = 60.0
_TRANSCRIPT_RESERVE_CEILING_SECONDS = 75.0
_TRANSCRIPT_RESERVE_FLOOR_TARGET = 2
_TRANSCRIPT_RESERVE_CEILING_TARGET = 8


def _transcript_search_reserve(transcript_limit: int) -> float:
    """Seconds to keep for transcripts before starting another expanded search."""
    if transcript_limit <= 0:
        return 0.0
    span = (transcript_limit - _TRANSCRIPT_RESERVE_FLOOR_TARGET) / (
        _TRANSCRIPT_RESERVE_CEILING_TARGET - _TRANSCRIPT_RESERVE_FLOOR_TARGET
    )
    span = min(1.0, max(0.0, span))
    return _TRANSCRIPT_RESERVE_FLOOR_SECONDS + (
        _TRANSCRIPT_RESERVE_CEILING_SECONDS - _TRANSCRIPT_RESERVE_FLOOR_SECONDS
    ) * span


def _lane_under_transcript_reserve(reserve: float) -> bool:
    """True when another search would spend the time kept for transcripts."""
    seconds_left = _lane_seconds_left()
    return reserve > 0 and seconds_left is not None and seconds_left < reserve


# yt-dlp text for "stop calling YouTube for transcripts this search".
# Timeouts are not included: one slow video is not a block.
_YOUTUBE_BLOCK_RE = re.compile(
    r"429|too many requests|sign in to confirm(?! your age)|not a bot|bot-gate",
    re.IGNORECASE,
)


def _is_youtube_bot_or_rate_limit(detail: str) -> bool:
    return bool(detail) and _YOUTUBE_BLOCK_RE.search(detail) is not None


class _YouTubeBlock:
    """Shared 'yt-dlp is blocked' flag for one search and its transcript workers."""

    def __init__(self) -> None:
        self.tripped = False
        self._lock = threading.Lock()

    def note(self, detail: str) -> None:
        if not _is_youtube_bot_or_rate_limit(detail):
            return
        with self._lock:
            self.tripped = True


_youtube_block: contextvars.ContextVar[Optional["_YouTubeBlock"]] = (
    contextvars.ContextVar("youtube_ytdlp_block", default=None)
)


@contextlib.contextmanager
def _youtube_block_scope() -> Iterator["_YouTubeBlock"]:
    """Reuse a parent flag, or own one for this call and the workers it submits."""
    current = _youtube_block.get()
    if current is not None:
        yield current
        return
    block = _YouTubeBlock()
    token = _youtube_block.set(block)
    try:
        yield block
    finally:
        _youtube_block.reset(token)


def _note_youtube_block(detail: str) -> None:
    block = _youtube_block.get()
    if block is not None:
        block.note(detail)


def _youtube_transcripts_blocked() -> bool:
    block = _youtube_block.get()
    return block is not None and block.tripped


def _sc_spend_blocked(what: str) -> bool:
    """True when research stopped or the lane must return before buying ``what``."""
    limit = _sc_spend_limit.get()
    if limit is None:
        return False
    lane_expired = limit.return_deadline is not None and time.monotonic() >= limit.return_deadline
    if not limit.stopped() and not lane_expired:
        return False
    _log(f"Skipping ScrapeCreators {what}: the research stopped or the lane deadline passed")
    return True


def _sc_request_bounds(deadline: Optional[float] = None) -> Dict[str, Any]:
    """``http.get`` kwargs that stop a paid request when the research run ends.

    ``deadline`` is the caller's own monotonic deadline, if any; the earlier
    of it, the run's deadline, and the lane's return deadline wins.
    """
    limit = _sc_spend_limit.get()
    bounds: Dict[str, Any] = {}
    deadlines = [d for d in (
        deadline,
        limit.deadline if limit else None,
        limit.return_deadline if limit else None,
    ) if d is not None]
    if deadlines:
        bounds["deadline_monotonic"] = min(deadlines)
    if limit is not None and limit.cancel is not None:
        bounds["cancel"] = limit.cancel
    return bounds


def reset_search_cache() -> None:
    """Clear the in-run ytsearch cache.

    Call at the start of each top-level research run so a long-lived process
    (agent host, REPL, test suite) does not reuse results across runs. Within
    one comparison fan-out the cache stays hot so identical queries coalesce.
    """
    with _search_cache_lock:
        _search_cache.clear()
        _search_inflight.clear()


def _env_positive_float(name: str, default: float) -> float:
    """Read a positive finite float from the environment, else ``default``."""
    raw = os.environ.get(name, "").strip()
    try:
        value = float(raw) if raw else float(default)
    except ValueError:
        return float(default)
    if not math.isfinite(value) or value <= 0:
        return float(default)
    return value


def _search_timeout() -> float:
    """Return the ytsearch timeout, preserving the 120s default."""
    return _env_positive_float("LAST30DAYS_YT_SEARCH_TIMEOUT", float(_SEARCH_TIMEOUT))


class _YtdlpBlocked(Exception):
    """A keyed transcript got a free slot only after YouTube was already blocked."""


def _remember_youtube_block(result: subproc.SubprocResult) -> subproc.SubprocResult:
    """Record a bot-check or 429 before this worker gives up its yt-dlp slot.

    The next worker rechecks the flag after acquire. The slot has to still be
    held here, or that worker starts yt-dlp before this one records the block.
    """
    if result.returncode != 0:
        _note_youtube_block(result.stderr or "")
    return result


def _run_ytdlp(
    cmd: List[str],
    *,
    timeout: float,
    abort_if_blocked: bool = False,
) -> subproc.SubprocResult:
    """Run a yt-dlp (or SSH-wrapped) command under the process-wide concurrency gate.

    The wait for a slot and the run itself both end when the lane must return.
    A keyed transcript checks the bot-check flag again after the wait. It may
    have been clear when the worker queued and set while the worker was waiting.
    """
    def _abort_if_blocked() -> None:
        if abort_if_blocked and _youtube_transcripts_blocked():
            raise _YtdlpBlocked()

    limit = _sc_spend_limit.get()
    cancel = limit.cancel if limit else None
    deadline = _lane_deadline()
    if deadline is None and cancel is None:
        with _ytdlp_slots:
            _abort_if_blocked()
            return _remember_youtube_block(subproc.run_with_timeout(cmd, timeout=timeout))
    if deadline is None:
        deadline = time.monotonic() + timeout
    while True:
        if cancel is not None and cancel.is_set():
            raise subproc.SubprocTimeout("YouTube lane cancelled", started=False)
        seconds_left = deadline - time.monotonic()
        if seconds_left <= 0:
            raise subproc.SubprocTimeout("no yt-dlp slot before the lane deadline", started=False)
        if _ytdlp_slots.acquire(timeout=min(0.05, seconds_left) if cancel is not None else seconds_left):
            break
    try:
        _abort_if_blocked()
        seconds_left = deadline - time.monotonic()
        if seconds_left <= 0:
            raise subproc.SubprocTimeout("lane deadline passed", started=False)
        bounded = min(timeout, seconds_left)
        try:
            result = subproc.run_with_timeout(
                cmd, timeout=bounded, deadline_monotonic=deadline, cancel=cancel,
            )
        except subproc.SubprocTimeout as exc:
            # The attempt cap was not what stopped the process. The lane
            # deadline was shorter, so don't report the full cap.
            if bounded < timeout:
                raise subproc.SubprocTimeout(
                    "lane deadline reached", started=exc.started,
                ) from exc
            raise
        return _remember_youtube_block(result)
    finally:
        _ytdlp_slots.release()


def _claim_search_slot(
    cache_key: Tuple[str, int, str, str, Optional[str], Optional[str]],
) -> tuple[Optional[Dict[str, Any]], Optional[threading.Event], Optional[list], bool]:
    """Return ``(cached, event, slot, is_leader)`` for search coalesce.

    - Cache hit: ``(payload, None, None, False)`` — caller returns ``payload``.
    - Waiter: ``(None, event, slot, False)`` — caller awaits ``slot`` via ``event``.
    - Leader: ``(None, event, slot, True)`` — caller runs yt-dlp and finishes the slot.
    """
    with _search_cache_lock:
        cached = _search_cache.get(cache_key)
        if cached is not None:
            return copy.deepcopy(cached), None, None, False
        existing = _search_inflight.get(cache_key)
        if existing is not None:
            return None, existing[0], existing[1], False
        event = threading.Event()
        slot: list = [None]
        _search_inflight[cache_key] = (event, slot)
        return None, event, slot, True


def _finish_search_slot(
    cache_key: Tuple[str, int, str, str, Optional[str], Optional[str]],
    payload: Dict[str, Any],
    *,
    event: threading.Event,
    slot: list,
) -> Dict[str, Any]:
    """Publish a search result to waiters; cache only clean (non-error) payloads.

    Ownership is by slot identity: after ``reset_search_cache()`` clears the
    registry, a stale leader must still wake its own waiters but must not pop
    or overwrite a newer run's registration for the same key.
    """
    shared = copy.deepcopy(payload)
    with _search_cache_lock:
        if slot[0] is not None:
            # Idempotent re-finish of this slot (e.g. finally after return).
            event.set()
            return payload
        slot[0] = shared
        current = _search_inflight.get(cache_key)
        if current is not None and current[1] is slot:
            if not payload.get("error"):
                _search_cache[cache_key] = shared
            _search_inflight.pop(cache_key, None)
        # else: stale leader after a reset — wake local waiters only.
        event.set()
    return payload


def _await_search_slot(
    event: threading.Event,
    slot: list,
) -> Dict[str, Any]:
    """Wait for a leader search to publish.

    Waiters block until the leader finishes (success or failure). The leader
    path always publishes via ``_finish_search_slot``, including on unexpected
    exceptions, so a timed wait would only invent a false timeout while the
    leader was still queued behind other yt-dlp work.
    """
    event.wait()
    shared = slot[0]
    if isinstance(shared, dict):
        return copy.deepcopy(shared)
    return {"items": [], "error": "YouTube search failed"}


def classify_run_failure(detail: str) -> str:
    """Map yt-dlp's text-only throttling and bot-gate errors."""
    text = detail.lower()
    if any(marker in text for marker in ("yt-dlp not installed", "yt-dlp not found")):
        return health.SKIPPED_UNCONFIGURED
    if any(marker in text for marker in ("timed out", "timeout")):
        return health.TIMEOUT
    if any(
        marker in text
        for marker in ("http error 429", "confirm you're not a bot", "confirm you’re not a bot", "bot-gate")
    ):
        return health.RATE_LIMITED
    if any(marker in text for marker in ("sign in", "login required", "cookies are no longer valid")):
        return health.AUTH_FAILED
    return http.classify_failure(message=detail)


_ssh_host_override: contextvars.ContextVar[Optional[str]] = (
    contextvars.ContextVar("youtube_ssh_host_override", default=None)
)


@contextlib.contextmanager
def ssh_host_scope(host: Optional[str]) -> Iterator[None]:
    """Scope a config-supplied LAST30DAYS_YOUTUBE_SSH_HOST to this call tree."""
    token = _ssh_host_override.set(host)
    try:
        yield
    finally:
        _ssh_host_override.reset(token)


def is_ytdlp_installed() -> bool:
    """Check if yt-dlp is available locally, or if SSH routing is configured.

    When LAST30DAYS_YOUTUBE_SSH_HOST is set, returns True without a local check —
    yt-dlp lives on the remote host. Failures surface naturally on first use.
    """
    if _ytdlp_ssh_host():
        return True
    return shutil.which("yt-dlp") is not None


# Host aliases must be plain hostnames / SSH config aliases — no flags, no
# shell metacharacters. Rejects any value that could be reinterpreted by ssh
# (or the surrounding shell) as something other than a destination.
_SSH_HOST_ALIAS_RE = re.compile(r"^(?!-)[a-zA-Z0-9._-]+$")


def _ytdlp_ssh_host() -> Optional[str]:
    """Return SSH host alias if yt-dlp should be routed via SSH, else None.

    Set LAST30DAYS_YOUTUBE_SSH_HOST=<ssh-alias> (e.g. 'macmini') in the environment
    to route yt-dlp through SSH for residential IP egress. This bypasses
    YouTube's bot-wall on datacenter IPs (Hetzner, DigitalOcean, AWS, etc.)
    where ytsearch returns 0 results regardless of cookies.

    The remote host must have yt-dlp installed and reachable via the named
    SSH alias (configured in ~/.ssh/config). On macOS hosts with Homebrew,
    add brew shellenv to ~/.zshenv (not just ~/.zprofile) so non-login SSH
    shells find yt-dlp on PATH.

    Validation: host value must match ``[A-Za-z0-9._-]+``. Anything starting
    with ``-`` or containing shell/SSH metacharacters is rejected with a
    stderr warning and treated as unset, so a misconfigured or attacker-
    controlled value can't slip through as an SSH option flag or proxy command.
    The ``--`` option terminator in ``_wrap_ytdlp_cmd`` is a second line of
    defense; this regex closes the door on the env var ever reaching ssh
    in the first place.

    To use a value from ~/.config/last30days/.env, export it into the
    environment before invoking the engine, e.g. in a wrapper:
        set -a; source ~/.config/last30days/.env; set +a
        python3 last30days.py "..."
    """
    if "LAST30DAYS_YOUTUBE_SSH_HOST" in os.environ:
        host = os.environ.get("LAST30DAYS_YOUTUBE_SSH_HOST", "").strip()
    else:
        host = str(_ssh_host_override.get() or "").strip()
    if not host:
        return None
    if not _SSH_HOST_ALIAS_RE.match(host):
        sys.stderr.write(
            f"[youtube_yt] WARNING: LAST30DAYS_YOUTUBE_SSH_HOST={host!r} "
            "does not look like a plain hostname/alias; ignoring. "
            "Expected pattern: letters, digits, dot, underscore, hyphen.\n"
        )
        return None
    return host


_PLAYER_CLIENT_RE = re.compile(r"^[A-Za-z0-9_-]+$")


def _ytdlp_player_client() -> Optional[str]:
    """Return the yt-dlp YouTube player_client, or None to leave the default.

    Default is ``android``, which bypasses the web bot-gate without cookies.
    Set ``LAST30DAYS_YT_PLAYER_CLIENT`` empty to disable; any other value is
    passed through when it is a safe extractor token.
    """
    if "LAST30DAYS_YT_PLAYER_CLIENT" in os.environ:
        raw = os.environ.get("LAST30DAYS_YT_PLAYER_CLIENT", "").strip()
        if not raw:
            return None
    else:
        raw = "android"
    if not _PLAYER_CLIENT_RE.match(raw):
        sys.stderr.write(
            f"[youtube_yt] WARNING: LAST30DAYS_YT_PLAYER_CLIENT={raw!r} "
            "is not a plain player-client token; ignoring.\n"
        )
        return None
    return raw


def _ytdlp_cmd_needs_player_client(cmd: List[str]) -> bool:
    blob = " ".join(cmd)
    return any(
        marker in blob
        for marker in (
            "ytsearch",
            "youtube.com",
            "--write-comments",
            "--write-auto-subs",
        )
    )


def _append_ytdlp_option(cmd: List[str], option_args: List[str]) -> List[str]:
    """Insert ``option_args`` before ``--`` if present, else append to ``cmd``."""
    out = list(cmd)
    if "--" in out:
        idx = out.index("--")
        return out[:idx] + list(option_args) + out[idx:]
    out.extend(option_args)
    return out


def _inject_youtube_player_client(cmd: List[str]) -> List[str]:
    """Merge player_client into a single youtube --extractor-args (#1052).

    yt-dlp does not merge two ``--extractor-args`` for the same extractor;
    the last one wins. Always fold into an existing ``youtube:`` spec.
    """
    client = _ytdlp_player_client()
    if not client or not _ytdlp_cmd_needs_player_client(cmd):
        return list(cmd)
    out = list(cmd)
    needle = f"player_client={client}"
    for i, arg in enumerate(out):
        if arg == "--":
            break
        if arg == "--extractor-args" and i + 1 < len(out):
            spec = out[i + 1]
            if spec.startswith("youtube:"):
                if "player_client=" in spec:
                    return out
                out[i + 1] = f"{spec};{needle}"
                return out
    return _append_ytdlp_option(out, ["--extractor-args", f"youtube:{needle}"])


def _ytdlp_proxy() -> Optional[str]:
    """Return the proxy URL for yt-dlp, or None when unset.

    Set ``YOUTUBE_PROXY`` (or ``YT_PROXY``) to any proxy URL that yt-dlp
    accepts: ``socks5://127.0.0.1:1080``, ``http://proxy:3128``, etc.
    ``YOUTUBE_PROXY`` takes precedence over ``YT_PROXY``.  Only routes
    yt-dlp traffic through the proxy — other HTTP requests the skill makes
    are unaffected (use ``HTTP_PROXY`` / ``HTTPS_PROXY`` for those).
    """
    proxy = os.environ.get("YOUTUBE_PROXY", "").strip() or os.environ.get("YT_PROXY", "").strip()
    return proxy or None


def wrap_ytdlp_cmd(cmd: List[str]) -> List[str]:
    """Wrap a yt-dlp command list with `ssh <host>` when SSH routing is set.

    Args are shell-quoted to survive the remote shell. Uses BatchMode=yes so
    a misconfigured key fails fast instead of hanging on a password prompt.
    The `--` option terminator prevents an SSH option-injection if
    LAST30DAYS_YOUTUBE_SSH_HOST were ever set to a value starting with `-`.
    """
    cmd = _inject_youtube_player_client(cmd)
    proxy = _ytdlp_proxy()
    if proxy:
        cmd = _append_ytdlp_option(cmd, ["--proxy", proxy])
    host = _ytdlp_ssh_host()
    if not host:
        return cmd
    remote_cmd = " ".join(shlex.quote(a) for a in cmd)
    return ["ssh", "-o", "BatchMode=yes", "--", host, remote_cmd]


def _extract_core_subject(topic: str) -> str:
    """Extract core subject from verbose query for YouTube search.

    NOTE: 'tips', 'tricks', 'tutorial', 'guide', 'review', 'reviews'
    are intentionally KEPT — they're YouTube content types that improve search.
    """
    from .query import VIRAL_NOISE, extract_core_subject
    # YouTube extends VIRAL_NOISE with temporal/meta words the planner emits
    # that don't appear in YouTube titles (months, recent year tokens, etc.).
    _YT_EXTRA = frozenset({
        'last', 'days', 'recent', 'recently', 'month', 'week',
        'january', 'february', 'march', 'april', 'may', 'june',
        'july', 'august', 'september', 'october', 'november', 'december',
        '2025', '2026', '2027',
        'music', 'public', 'appearances', 'developments', 'discussions', 'coverage',
    })
    return extract_core_subject(topic, noise=VIRAL_NOISE | _YT_EXTRA)


def comparison_share(total: int, entity_count: int) -> int:
    """One comparison entity's share of a single-topic yt-dlp budget (#1335).

    Every entity's yt-dlp work queues on the same ``_YTDLP_MAX_CONCURRENT``
    slots, so N full budgets overran the stream wait; each keeps at least one.
    """
    if total <= 0 or entity_count <= 1:
        return total
    return max(1, -(-total // entity_count))


def expand_youtube_queries(topic: str, depth: str, entity_count: int = 1) -> List[str]:
    """Generate multiple YouTube search queries from a topic.

    Mirrors reddit.py's expand_reddit_queries() pattern:
    1. Extract core subject (strip noise words)
    2. Include original topic if different from core
    3. Add intent-specific OR-joined content-type variants
    4. Cap by depth: 1 for quick, 2 for default, 3 for deep

    Returns 1-3 query strings depending on depth.
    """
    core = _extract_core_subject(topic)
    queries = [core]

    # Include cleaned original topic as variant if different from core
    original_clean = topic.strip().rstrip('?!.')
    if core.lower() != original_clean.lower() and len(original_clean.split()) <= 8:
        queries.append(original_clean)

    qtype = infer_query_intent(topic)

    # Intent-specific YouTube content-type variants
    if qtype == "opinion":
        queries.append(f"{core} review OR reaction OR breakdown")
    elif qtype == "product":
        queries.append(f"{core} review OR comparison OR unboxing")
    elif qtype == "comparison":
        queries.append(f"{core} vs OR compared OR head to head")
    elif qtype == "how_to":
        queries.append(f"{core} tutorial OR guide OR explained")
    else:
        # breaking_news / general — YouTube content types
        queries.append(f"{core} review OR reaction OR breakdown")

    # Deep depth: add full-length content variant
    if depth == "deep":
        queries.append(f"{core} full OR complete OR official")

    # Cap by depth budget
    caps = {"quick": 1, "default": 2, "deep": 3}
    cap = comparison_share(caps.get(depth, 2), entity_count)
    return queries[:cap]


# Freshness modes where an out-of-window video is noise, not a fallback: a
# recent topic with no in-range videos returns an honest empty result rather
# than years-old, often off-topic matches.
_RECENT_FRESHNESS_MODES = frozenset({"strict_recent", "balanced_recent"})


def _apply_date_window(
    items: List[Dict[str, Any]],
    from_date: str,
    to_date: str,
    freshness_mode: Optional[str],
) -> List[Dict[str, Any]]:
    """Prefer in-window videos; scope the keep-all fallback by freshness mode.

    Videos published after ``to_date`` (an --as-of window) are never kept.
    3+ in-window videos: keep only those (every mode). Fewer: recent modes
    keep only the in-window ones; evergreen_ok and unknown/None keep all so
    evergreen topics can still fall back to older videos.
    """
    items = [i for i in items if not (i["date"] and i["date"] > to_date)]
    recent = [i for i in items if i["date"] and i["date"] >= from_date]
    if len(recent) >= 3:
        _log(f"Found {len(recent)} videos within date range")
        return recent
    if freshness_mode in _RECENT_FRESHNESS_MODES:
        _log(
            f"Found {len(items)} videos ({len(recent)} within date range, "
            f"keeping only in-range for {freshness_mode})"
        )
        return recent
    _log(f"Found {len(items)} videos ({len(recent)} within date range, keeping all)")
    return items


# YouTube's own upload-date search filters (the ``sp`` results-page parameter),
# smallest first: this week, this month, this year.
_UPLOAD_DATE_FILTERS = ((7, "EgIIAw=="), (31, "EgIIBA=="), (366, "EgIIBQ=="))
# The filters count back from now, so they only fit a window ending about today.
_UPLOAD_FILTER_MAX_END_LAG_DAYS = 2


def _upload_date_filter(from_date: str, to_date: str) -> Optional[str]:
    """Return the smallest YouTube upload filter covering the window, or None."""
    try:
        start = _dt.date.fromisoformat(from_date)
        end = _dt.date.fromisoformat(to_date)
    except ValueError:
        return None
    today = _dt.datetime.now(_dt.timezone.utc).date()
    if (today - end).days > _UPLOAD_FILTER_MAX_END_LAG_DAYS:
        return None
    span = (today - start).days
    for max_days, sp in _UPLOAD_DATE_FILTERS:
        if span <= max_days:
            return sp
    return None


def _first_stderr_line(stderr: Optional[str]) -> str:
    lines = (stderr or "").strip().splitlines()
    return lines[0] if lines else "(no stderr)"


def _count_in_window(items: List[Dict[str, Any]], from_date: str, to_date: str) -> int:
    return sum(1 for i in items if i["date"] and from_date <= i["date"] <= to_date)


def _parse_search_stdout(stdout: str, core_topic: str) -> List[Dict[str, Any]]:
    """Parse yt-dlp ``--dump-json`` lines into video items."""
    items = []
    for line in stdout.strip().split("\n"):
        line = line.strip()
        if not line:
            continue
        try:
            video = json.loads(line)
        except json.JSONDecodeError:
            continue

        video_id = video.get("id", "")
        if not isinstance(video_id, str):
            video_id = ""
        if video_id and not _is_valid_video_id(video_id):
            _log(f"Skipping YouTube search item with invalid video_id: {video_id!r}")
            continue
        view_count = video.get("view_count") if video.get("view_count") is not None else 0
        like_count = video.get("like_count") if video.get("like_count") is not None else 0
        comment_count = video.get("comment_count") if video.get("comment_count") is not None else 0
        upload_date = video.get("upload_date", "")  # YYYYMMDD

        # Convert YYYYMMDD to YYYY-MM-DD
        date_str = None
        if upload_date and len(upload_date) == 8:
            date_str = f"{upload_date[:4]}-{upload_date[4:6]}-{upload_date[6:8]}"

        description = str(video.get("description", ""))[:500]
        items.append({
            "video_id": video_id,
            "title": video.get("title", ""),
            "url": _youtube_watch_url(video_id) if video_id else "",
            "channel_name": video.get("channel", video.get("uploader", "")),
            "date": date_str,
            "engagement": {
                "views": view_count,
                "likes": like_count,
                "comments": comment_count,
            },
            "duration": video.get("duration"),
            "relevance": _compute_relevance(core_topic, f"{video.get('title', '')} {description}"),
            "why_relevant": f"YouTube: {video.get('title', core_topic)[:60]}",
            "description": description,
        })
    return items


def _search_recent_uploads(
    core_topic: str, count: int, sp: str, timeout: float,
) -> Tuple[List[Dict[str, Any]], Optional[str]]:
    """Search YouTube's results page with an upload-date filter.

    Relevance-ranked ``ytsearch`` fills its top results with years-old videos
    for topics that have a big back catalog (a music artist's official videos),
    so a recent window can come back empty while new uploads exist. The
    filtered results page returns only uploads from the period.

    Returns the parsed videos and an error string when the search failed
    without producing any, so the caller can keep the failure visible.
    """
    query = urllib.parse.urlencode({"search_query": core_topic, "sp": sp})
    cmd = [
        "yt-dlp",
        "--ignore-config",
        "--no-cookies-from-browser",
        f"https://www.youtube.com/results?{query}",
        "--playlist-end",
        str(count),
        "--dump-json",
        "--no-warnings",
        "--no-download",
    ]
    try:
        result = _run_ytdlp(_wrap_ytdlp_cmd(cmd), timeout=timeout)
    except subproc.SubprocTimeout:
        _log(f"YouTube upload-date search timed out ({timeout:g}s)")
        return [], f"Upload-date search timed out after {timeout:g}s"
    except FileNotFoundError:
        return [], "yt-dlp not found"
    if result.returncode != 0:
        _note_youtube_block(result.stderr or "")
    items = _parse_search_stdout(result.stdout or "", core_topic)
    _log(f"YouTube upload-date search found {len(items)} videos")
    if result.returncode != 0 and not items:
        return [], f"yt-dlp upload-date search failed: {_first_stderr_line(result.stderr)}"
    return items, None


def search_youtube(
    topic: str,
    from_date: str,
    to_date: str,
    depth: str = "default",
    freshness_mode: Optional[str] = None,
) -> Dict[str, Any]:
    """Search YouTube via yt-dlp. No API key needed.

    Args:
        topic: Search topic
        from_date: Start date (YYYY-MM-DD)
        to_date: End date (YYYY-MM-DD)
        depth: 'quick', 'default', or 'deep'
        freshness_mode: Plan freshness mode; scopes the out-of-window
            fallback (see _apply_date_window). None keeps the soft fallback.

    Returns:
        Dict with 'items' list of video metadata dicts.
    """
    if not is_ytdlp_installed():
        return {"items": [], "error": "yt-dlp not installed"}

    count = DEPTH_CONFIG.get(depth, DEPTH_CONFIG["default"])
    core_topic = _extract_core_subject(topic)
    ssh_host = _ytdlp_ssh_host()
    cache_key = (core_topic, count, from_date, to_date, freshness_mode, ssh_host)
    timeout = _search_timeout()

    cached, event, slot, is_leader = _claim_search_slot(cache_key)
    if cached is not None:
        _log(f"YouTube search cache hit for '{core_topic}' (count={count})")
        return cached
    assert event is not None and slot is not None
    if not is_leader:
        _log(f"YouTube search awaiting in-flight query for '{core_topic}'")
        return _await_search_slot(event, slot)

    def _publish(payload: Dict[str, Any]) -> Dict[str, Any]:
        return _finish_search_slot(cache_key, payload, event=event, slot=slot)

    _log(f"Searching YouTube for '{core_topic}' (since {from_date}, count={count})")

    # yt-dlp search with full metadata (no --flat-playlist so dates are real).
    # NOTE: --dateafter intentionally omitted — YouTube search returns
    # relevance-sorted results and strict date filtering returns 0 for
    # evergreen topics. Python soft filter (below) handles date filtering.
    cmd = [
        "yt-dlp",
        "--ignore-config",
        "--no-cookies-from-browser",
        f"ytsearch{count}:{core_topic}",
        "--dump-json",
        "--no-warnings",
        "--no-download",
    ]
    cmd = _wrap_ytdlp_cmd(cmd)

    published: Dict[str, Any] | None = None
    try:
        try:
            result = _run_ytdlp(cmd, timeout=timeout)
        except subproc.SubprocTimeout:
            _log(f"YouTube search timed out ({timeout:g}s)")
            published = _publish(
                {"items": [], "error": f"Search timed out after {timeout:g}s"}
            )
            return published
        except FileNotFoundError:
            published = _publish({"items": [], "error": "yt-dlp not found"})
            return published

        stdout = result.stdout
        # A bot-check can land after yt-dlp has already printed some videos.
        # Keep those videos. Still record the block so later transcripts in
        # this search do not start another yt-dlp call. An empty stdout keeps
        # going through the error path below.
        if result.returncode != 0:
            _note_youtube_block(result.stderr or "")
        stderr = result.stderr or ""
        blocked = result.returncode != 0 and _is_youtube_bot_or_rate_limit(stderr)
        search_error: Optional[str] = None
        if result.returncode != 0 and not stdout.strip():
            first_line = _first_stderr_line(stderr)
            if ssh_host:
                _log(
                    f"YouTube search via SSH host {ssh_host!r} failed "
                    f"(rc={result.returncode}): {first_line}"
                )
                search_error = f"SSH routing to {ssh_host!r} failed: {first_line}"
            else:
                _log(f"YouTube search failed (rc={result.returncode}): {first_line}")
                search_error = f"yt-dlp search failed: {first_line}"

        items = _parse_search_stdout(stdout, core_topic) if stdout.strip() else []

        # Old catalog videos can crowd every relevance slot, and an age-gated
        # result can leave stdout empty. For a recent window, retry once with
        # YouTube's upload-date filter and merge. A bot block skips it.
        retry_error: Optional[str] = None
        sp = None
        if (
            freshness_mode in _RECENT_FRESHNESS_MODES
            and _count_in_window(items, from_date, to_date) < 3
            and not blocked
            and not _lane_out_of_time()
        ):
            sp = _upload_date_filter(from_date, to_date)
        if sp:
            _log(f"Retrying YouTube for '{core_topic}' with an upload-date filter")
            recent_items, retry_error = _search_recent_uploads(core_topic, count, sp, timeout)
            seen = {i["video_id"] for i in items}
            for item in recent_items:
                if item["video_id"] not in seen:
                    seen.add(item["video_id"])
                    items.append(item)
        if not items and not search_error and not retry_error:
            _log("YouTube search returned 0 results")

        # Date filter: prefer recent items; the keep-all fallback is scoped
        # by freshness mode (evergreen only), see _apply_date_window.
        items = _apply_date_window(items, from_date, to_date, freshness_mode)

        # Sort by views descending
        items.sort(key=lambda x: x["engagement"]["views"], reverse=True)
        payload: Dict[str, Any] = {"items": items}
        # Nothing usable survived: keep whichever search failed visible so the
        # run reports a failed source instead of a quiet zero.
        if not items and (search_error or retry_error):
            payload["error"] = search_error or retry_error
        published = _publish(payload)
        return published
    except Exception as exc:
        # Post-subprocess failures (parse/relevance/sort) must still unblock
        # coalesced waiters — otherwise the inflight key orphans forever.
        published = _publish({"items": [], "error": str(exc)})
        return published
    finally:
        if published is None:
            _publish({"items": [], "error": "YouTube search failed"})


def _clean_vtt(vtt_text: str) -> str:
    """Convert VTT subtitle format to clean plaintext."""
    # Strip VTT header
    text = re.sub(r'^WEBVTT.*?\n\n', '', vtt_text, flags=re.DOTALL)
    # Strip timestamps
    text = re.sub(r'\d{2}:\d{2}:\d{2}\.\d{3}\s*-->\s*\d{2}:\d{2}:\d{2}\.\d{3}.*\n', '', text)
    # Strip position/alignment tags
    text = re.sub(r'<[^>]+>', '', text)
    # Strip cue numbers
    text = re.sub(r'^\d+\s*$', '', text, flags=re.MULTILINE)
    # Deduplicate overlapping lines
    lines = text.strip().split('\n')
    seen = set()
    unique = []
    for line in lines:
        stripped = line.strip()
        if stripped and stripped not in seen:
            seen.add(stripped)
            unique.append(stripped)
    return re.sub(r'\s+', ' ', ' '.join(unique)).strip()


_YT_USER_AGENT = "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36"

# Safe YouTube video ID alphabet (base64url; real IDs are 11 chars, 1-64 permits
# synthetic/fallback IDs while blocking path separators, traversal dots, glob
# metacharacters, whitespace, control characters, and URL delimiters).
_VIDEO_ID_RE = re.compile(r"^[A-Za-z0-9_-]{1,64}$")

_MAX_TRANSCRIPT_RESPONSE_BYTES = 5 * 1024 * 1024  # 5 MiB cap for watch HTML & VTT
_YT_TRANSCRIPT_EXACT_HOSTS = frozenset({"youtube.com", "video.google.com"})
_YT_TRANSCRIPT_SUFFIX_HOSTS = (".youtube.com", ".googlevideo.com", ".ytimg.com")
_YT_TRANSCRIPT_REDIRECT_POLICY = {
    "https_only": True,
    "require_public_syntax": True,
    "exact_hosts": sorted(_YT_TRANSCRIPT_EXACT_HOSTS),
    "suffix_hosts": list(_YT_TRANSCRIPT_SUFFIX_HOSTS),
    "allowed_ports": [443],
}
_STRICT_HOSTNAME_RE = re.compile(
    r"^[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?(?:\.[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?)+$"
)


def _is_valid_video_id(video_id: Any) -> bool:
    """Return True when ``video_id`` is a safe YouTube video identifier."""
    return isinstance(video_id, str) and bool(_VIDEO_ID_RE.fullmatch(video_id))


def _youtube_watch_url(video_id: str) -> str:
    """Build a canonical YouTube watch URL after strictly validating ``video_id``."""
    if not _is_valid_video_id(video_id):
        raise ValueError(f"invalid YouTube video_id: {video_id!r}")
    return f"https://www.youtube.com/watch?v={urllib.parse.quote(video_id, safe='')}"


def _is_allowed_youtube_transcript_url(url: str) -> bool:
    """Validate a YouTube watch or caption URL (and any redirect target)."""
    if not isinstance(url, str) or not url or url != url.strip():
        return False
    if any(ch.isspace() or ord(ch) < 0x20 or ord(ch) == 0x7F for ch in url):
        return False
    if not public_host.is_public_address_syntax(url):
        return False
    try:
        parts = urllib.parse.urlsplit(url)
        port = parts.port
    except ValueError:
        return False
    if parts.scheme.lower() != "https":
        return False
    if parts.username is not None or parts.password is not None:
        return False
    if "\\" in parts.netloc or port not in (None, 443):
        return False
    raw_host = parts.hostname or ""
    if not raw_host or not raw_host.isascii():
        return False
    host = raw_host[:-1].lower() if raw_host.endswith(".") else raw_host.lower()
    if len(host) > 253 or not _STRICT_HOSTNAME_RE.fullmatch(host):
        return False
    if public_host._parse_ip_literal(host) is not None:
        return False
    return host in _YT_TRANSCRIPT_EXACT_HOSTS or host.endswith(_YT_TRANSCRIPT_SUFFIX_HOSTS)


def _read_bounded_response(
    response: Any,
    max_bytes: int = _MAX_TRANSCRIPT_RESPONSE_BYTES,
) -> bytes:
    """Read at most ``max_bytes`` from an HTTP response object."""
    try:
        data = response.read(max_bytes + 1)
    except TypeError:
        # Minimal unit-test stubs implement read() without a size parameter.
        data = response.read()
    if not isinstance(data, (bytes, bytearray)):
        raise OSError("unexpected non-bytes HTTP response body")
    if len(data) > max_bytes:
        raise OSError(f"YouTube transcript response exceeded {max_bytes} bytes")
    return bytes(data)


def _read_transcript_url(req: urllib.request.Request, timeout: float) -> str:
    if not _is_allowed_youtube_transcript_url(req.full_url):
        raise urllib.error.URLError(
            f"refused disallowed YouTube transcript URL: {req.full_url!r}"
        )
    setattr(req, http._REDIRECT_GUARD_ATTR, _is_allowed_youtube_transcript_url)
    setattr(req, http._PUBLIC_ONLY_ATTR, True)
    setattr(req, bounded_get._REDIRECT_POLICY_ATTR, _YT_TRANSCRIPT_REDIRECT_POLICY)
    deadline = _lane_deadline()
    if deadline is None:
        with http.open_request(req, timeout) as response:
            raw = _read_bounded_response(response, _MAX_TRANSCRIPT_RESPONSE_BYTES)
            return raw.decode("utf-8", errors="replace")
    if deadline <= time.monotonic():
        raise TimeoutError("YouTube lane deadline passed")
    limit = _sc_spend_limit.get()
    _, body, error = bounded_get.get(
        req, timeout=timeout, deadline_monotonic=deadline,
        cancel=limit.cancel if limit else None, read_error_body=False,
        max_bytes=_MAX_TRANSCRIPT_RESPONSE_BYTES,
    )
    if error is not None:
        raise error
    if body is not None and len(body) > _MAX_TRANSCRIPT_RESPONSE_BYTES:
        raise OSError(
            f"YouTube transcript response exceeded {_MAX_TRANSCRIPT_RESPONSE_BYTES} bytes"
        )
    return (body or b"").decode("utf-8", errors="replace")


def _fetch_transcript_direct(
    video_id: str,
    timeout: int = 30,
    status: Optional[Dict[str, Any]] = None,
) -> Optional[str]:
    """Fetch YouTube transcript via direct HTTP without yt-dlp.

    Scrapes the watch page HTML for the captions track URL in
    ytInitialPlayerResponse, then fetches the VTT subtitle file.

    Args:
        video_id: YouTube video ID
        timeout: HTTP request timeout in seconds
        status: Optional dict mutated to record per-video signals. Sets
            ``status["no_caption_tracks"] = True`` when the player response
            confirms the uploader has no caption tracks (vs. fetch failure).

    Returns:
        Raw VTT text, or None if captions are unavailable.
    """
    if not _is_valid_video_id(video_id):
        _log(f"Direct transcript: refused invalid video_id {video_id!r}")
        return None
    watch_url = _youtube_watch_url(video_id)
    headers = {
        "User-Agent": _YT_USER_AGENT,
        "Accept-Language": "en-US,en;q=0.9",
    }

    # Step 1: Fetch the watch page HTML
    req = urllib.request.Request(watch_url, headers=headers)
    try:
        html = _read_transcript_url(req, timeout)
    except (urllib.error.URLError, urllib.error.HTTPError, OSError, TimeoutError) as exc:
        _log(f"Direct transcript: failed to fetch watch page for {video_id}: {exc}")
        return None

    # Step 2: Extract captions URL from ytInitialPlayerResponse
    # YouTube embeds this as a JS variable in the page HTML
    match = re.search(
        r'ytInitialPlayerResponse\s*=\s*(\{.+?\})\s*;(?:\s*var\s|\s*<\/script>)',
        html,
    )
    if not match:
        # Fallback: try the JSON embedded in the script tag
        match = re.search(
            r'var\s+ytInitialPlayerResponse\s*=\s*(\{.+?\})\s*;',
            html,
        )
    if not match:
        _log(f"Direct transcript: no ytInitialPlayerResponse found for {video_id}")
        return None

    try:
        player_response = json.loads(match.group(1))
    except json.JSONDecodeError:
        _log(f"Direct transcript: failed to parse ytInitialPlayerResponse for {video_id}")
        return None
    if not isinstance(player_response, dict):
        return None

    # Navigate to caption tracks
    captions = player_response.get("captions") or {}
    renderer = captions.get("playerCaptionsTracklistRenderer") or {} if isinstance(captions, dict) else {}
    caption_tracks = renderer.get("captionTracks") or [] if isinstance(renderer, dict) else []
    if not isinstance(caption_tracks, list):
        caption_tracks = []
    caption_tracks = [track for track in caption_tracks if isinstance(track, dict)]

    if not caption_tracks:
        _log(f"Direct transcript: no caption tracks for {video_id}")
        if status is not None:
            status["no_caption_tracks"] = True
        return None

    # Find English track (prefer exact 'en', then any en variant, then first track)
    base_url = None
    for track in caption_tracks:
        lang = track.get("languageCode", "")
        if lang == "en":
            base_url = track.get("baseUrl")
            break
    if not base_url:
        for track in caption_tracks:
            lang = track.get("languageCode", "")
            if isinstance(lang, str) and lang.startswith("en"):
                base_url = track.get("baseUrl")
                break
    if not base_url:
        # Fall back to first available track
        base_url = caption_tracks[0].get("baseUrl")
    if not isinstance(base_url, str) or not base_url:
        _log(f"Direct transcript: no baseUrl in caption tracks for {video_id}")
        return None
    if not _is_allowed_youtube_transcript_url(base_url):
        _log(f"Direct transcript: refused disallowed caption baseUrl for {video_id}: {base_url!r}")
        return None

    # Step 3: Fetch the VTT subtitle file
    parsed_base = urllib.parse.urlsplit(base_url)
    clean_base = urllib.parse.urlunsplit(parsed_base._replace(fragment=""))
    sep = "&" if "?" in clean_base else "?"
    vtt_url = f"{clean_base}{sep}fmt=vtt"
    if not _is_allowed_youtube_transcript_url(vtt_url):
        _log(f"Direct transcript: refused disallowed VTT URL for {video_id}")
        return None
    vtt_req = urllib.request.Request(vtt_url, headers=headers)
    try:
        vtt_text = _read_transcript_url(vtt_req, timeout)
    except (urllib.error.URLError, urllib.error.HTTPError, OSError, TimeoutError) as exc:
        _log(f"Direct transcript: failed to fetch VTT for {video_id}: {exc}")
        return None

    if not vtt_text or not vtt_text.strip():
        return None

    return vtt_text


def _fetch_transcript_ytdlp_via_ssh(
    video_id: str,
    ssh_host: str,
    *,
    abort_if_blocked: bool = False,
) -> Optional[str]:
    """Fetch transcript via yt-dlp on a remote SSH host (mktemp + cat pipeline)."""
    if not _SSH_HOST_ALIAS_RE.match(ssh_host) or not _is_valid_video_id(video_id):
        return None
    url = _youtube_watch_url(video_id)
    quoted_url = shlex.quote(url)
    sub_langs = shlex.quote(_ytdlp_request_langs())
    client = _ytdlp_player_client()
    extractor = (
        f"--extractor-args {shlex.quote(f'youtube:player_client={client}')} "
        if client
        else ""
    )
    proxy = _ytdlp_proxy()
    proxy_flag = f"--proxy {shlex.quote(proxy)} " if proxy else ""
    remote_script = (
        "set -e; "
        "TMPD=$(mktemp -d); "
        "YTDLP_RC=0; "
        "yt-dlp --ignore-config --no-cookies-from-browser "
        f"{extractor}"
        f"{proxy_flag}"
        f"--write-subs --write-auto-subs --sub-lang {sub_langs} --sub-format vtt "
        "--skip-download --no-warnings "
        f'-o "$TMPD/%(id)s" -- {quoted_url} >/dev/null || YTDLP_RC=$?; '
        'VTT=$(find "$TMPD" -maxdepth 1 -name "*.vtt" 2>/dev/null | head -1); '
        '[ -n "$VTT" ] && cat "$VTT"; '
        'rm -rf "$TMPD"; exit "$YTDLP_RC"'
    )
    cmd = ["ssh", "-o", "BatchMode=yes", "--", ssh_host, remote_script]
    try:
        result = _run_ytdlp(cmd, timeout=45, abort_if_blocked=abort_if_blocked)
    except subproc.SubprocTimeout:
        _log(f"SSH yt-dlp transcript timed out for {video_id} via {ssh_host!r}")
        return None
    except FileNotFoundError:
        _log("ssh executable not found; cannot route transcript fetch")
        return None
    out = result.stdout or ""
    if not out.strip().startswith("WEBVTT"):
        if result.returncode != 0 and result.stderr:
            first_line = result.stderr.strip().splitlines()[0]
            _log(
                f"SSH yt-dlp transcript via {ssh_host!r} failed for "
                f"{video_id} (rc={result.returncode}): {first_line}"
            )
        return None
    return out


def _ytdlp_sub_langs() -> str:
    """Caption languages to try, from LAST30DAYS_YT_SUB_LANGS (default en,es,pt)."""
    raw = os.environ.get("LAST30DAYS_YT_SUB_LANGS", "").strip()
    if not raw:
        return "en,es,pt"
    return ",".join(code.strip().lower() for code in raw.split(",") if code.strip()) or "en,es,pt"


def _ytdlp_request_langs() -> str:
    """The ``--sub-lang`` value: every configured ``<lang>-orig``, then the plain codes.

    Auto-dubbed videos expose the original-speech auto track as
    ``<lang>-orig``, and their plain ``<lang>`` tracks are translations that
    can 429 every time while ``-orig`` downloads (#1314). yt-dlp downloads
    languages in order and stops at the first error, so every ``-orig`` track
    comes before any plain code: a Spanish video dubbed into English must
    reach ``es-orig`` before the translated ``en`` can fail. The partial-VTT
    salvage keeps the ``-orig`` file when a plain track then fails. yt-dlp
    skips languages a video does not have, so non-dubbed videos are
    unaffected. A code configured as ``-orig`` stays original-only.
    """
    codes = _ytdlp_sub_langs().split(",")
    originals = [code if code.endswith("-orig") else f"{code}-orig" for code in codes]
    plain = [code for code in codes if not code.endswith("-orig")]
    return ",".join(dict.fromkeys(originals + plain))


def _transcript_fast_timeout() -> float:
    """Return the keyed-run yt-dlp timeout, preserving the 12s default."""
    return _env_positive_float(
        "LAST30DAYS_YT_TRANSCRIPT_FAST_TIMEOUT",
        float(_TRANSCRIPT_FAST_TIMEOUT),
    )


def _transcript_fast_attempts() -> int:
    """Return keyed-run yt-dlp attempts before the SC rescue (default 1, #1316)."""
    raw = os.environ.get("LAST30DAYS_YT_TRANSCRIPT_FAST_ATTEMPTS", "").strip()
    try:
        value = int(raw)
    except ValueError:
        return 1
    return value if value > 0 else 1

def _pick_ytdlp_vtt(video_id: str, temp_dir: str, priority: List[str]) -> Optional[Path]:
    """Return the best on-disk VTT match for video_id, preferring priority order."""
    if not _is_valid_video_id(video_id):
        return None
    base_dir = Path(temp_dir).resolve()
    escaped = glob.escape(video_id)
    # Require a dot separator after video_id so prefix IDs like YT1 cannot match YT10.en.vtt.
    raw_matches = list(base_dir.glob(f"{escaped}.*.vtt"))
    exact_vtt = base_dir / f"{video_id}.vtt"
    if exact_vtt.exists():
        raw_matches.append(exact_vtt)
    matches: List[Path] = []
    seen_paths: Set[Path] = set()
    for candidate in raw_matches:
        if candidate.is_symlink():
            continue
        try:
            resolved = candidate.resolve(strict=True)
        except OSError:
            continue
        if resolved.parent != base_dir or not resolved.is_file():
            continue
        if resolved not in seen_paths:
            seen_paths.add(resolved)
            matches.append(resolved)
    if not matches:
        return None
    # A configured "en-orig" ranks as "en": files are matched by base code.
    priority_index: Dict[str, int] = {}
    for code in priority:
        priority_index.setdefault(code.removesuffix("-orig"), len(priority_index))

    def rank(p: Path) -> Tuple[int, int]:
        stem = p.stem
        suffix = stem[len(video_id) + 1:] if stem.startswith(video_id + ".") else ""
        code = suffix.split("-")[0].split(".")[0]
        # Within one language, a plain track that downloaded wins: it is the
        # uploaded subtitle when one exists, and otherwise the same speech
        # recognition as -orig. The -orig file is the fallback for when the
        # plain track 429s (#1314).
        return (priority_index.get(code, len(priority_index)), 1 if suffix.endswith("-orig") else 0)

    return sorted(matches, key=rank)[0]


def _transcript_backoff(video_id: str, attempt: int) -> float:
    """Backoff seconds before a transcript retry.

    Staggered per-video (a sub-second offset derived from the id) so parallel
    workers don't retry in lockstep and re-trip YouTube's limiter.
    """
    offset = (sum(ord(c) for c in video_id) % 1000) / 1000.0  # 0.0–1.0s
    return _TRANSCRIPT_BACKOFF_BASE * (attempt + 1) + offset


def _wait_for_transcript_retry(video_id: str, attempt: int) -> bool:
    delay = _transcript_backoff(video_id, attempt)
    remaining = _lane_seconds_left()
    if remaining is not None and delay >= remaining:
        return False
    limit = _sc_spend_limit.get()
    if limit is not None and limit.cancel is not None:
        return not limit.cancel.wait(delay)
    time.sleep(delay)
    return True


def _read_vtt(video_id: str, temp_dir: str) -> Optional[str]:
    """Return the VTT text yt-dlp wrote for ``video_id``, or None if absent."""
    vtt_path = _pick_ytdlp_vtt(video_id, temp_dir, _ytdlp_sub_langs().split(","))
    if vtt_path is None:
        return None

    try:
        return vtt_path.read_text(encoding="utf-8", errors="replace")
    except OSError:
        return None


def _fetch_transcript_ytdlp(
    video_id: str,
    temp_dir: str,
    status: Optional[Dict[str, Any]] = None,
    fast_fail: bool = False,
) -> Optional[str]:
    """Fetch transcript using yt-dlp (original implementation).

    Args:
        video_id: YouTube video ID
        temp_dir: Temporary directory for subtitle files
        status: Optional dict mutated to record a yt-dlp failure reason
            (``status["ytdlp_error"]``) so the caller can tell a real fetch
            error (rate-limit / bot-check / network / timeout) apart from a
            video that genuinely has no captions, and skip the misleading
            "no captions found" log + the YouTube-blocked HTTP fallback.
        fast_fail: When True, a ScrapeCreators fallback is available, so a
            transient failure (429 / bot-gate) should fail over fast rather
            than retry into the same rate limit. Collapses to a single attempt
            (``LAST30DAYS_YT_TRANSCRIPT_FAST_ATTEMPTS`` raises it) with a
            shorter per-attempt timeout. The slow thing in a run is
            yt-dlp retrying, not the fast SC fetch, so this is what keeps
            "yt-dlp first" from reintroducing the multi-minute hang.

    Returns:
        Raw VTT text, or None if no captions are available or the fetch failed.
        On a hard (non-no-caption) failure, sets ``status["ytdlp_error"]``.
    """
    if not _is_valid_video_id(video_id):
        _log(f"yt-dlp transcript: refused invalid video_id {video_id!r}")
        return None
    watch_url = _youtube_watch_url(video_id)
    cmd = [
        "yt-dlp",
        "--ignore-config",
        "--no-cookies-from-browser",
        # --write-subs: a video with uploaded subtitles and no auto track
        # otherwise exits 0 with no file and falls through to paid SC (#1313).
        # yt-dlp prefers the uploaded track when both exist for a language.
        "--write-subs",
        "--write-auto-subs",
        "--sub-lang", _ytdlp_request_langs(),
        "--sub-format", "vtt",
        "--skip-download",
        "--no-warnings",
        "-o", f"{temp_dir}/%(id)s",
        "--",
        watch_url,
    ]
    cmd = _inject_youtube_player_client(cmd)
    proxy = _ytdlp_proxy()
    if proxy:
        cmd = _append_ytdlp_option(cmd, ["--proxy", proxy])

    timeout = _transcript_fast_timeout() if fast_fail else _TRANSCRIPT_TIMEOUT
    attempts = _transcript_fast_attempts() if fast_fail else _TRANSCRIPT_MAX_RETRIES + 1
    last_reason: Optional[str] = None
    for attempt in range(attempts):
        try:
            result = _run_ytdlp(
                cmd, timeout=timeout, abort_if_blocked=fast_fail,
            )
        except subproc.SubprocTimeout as exc:
            if "lane deadline" in str(exc).lower():
                last_reason = "lane deadline reached"
                _log(
                    f"yt-dlp transcript for {video_id} hit the lane deadline "
                    f"(attempt {attempt + 1}/{attempts})"
                )
            else:
                last_reason = f"timed out after {timeout}s"
                _log(f"yt-dlp transcript timed out after {timeout}s for {video_id} "
                     f"(attempt {attempt + 1}/{attempts})")
            # yt-dlp downloads requested languages sequentially. A timeout can
            # therefore leave a complete first-choice VTT on disk; keep it
            # instead of spending a ScrapeCreators fallback credit.
            partial_vtt = _read_vtt(video_id, temp_dir)
            if partial_vtt is not None:
                return partial_vtt
            if attempt < attempts - 1 and _wait_for_transcript_retry(video_id, attempt):
                continue
            break
        except FileNotFoundError:
            # yt-dlp binary missing — not transient, not retryable.
            if status is not None:
                status["ytdlp_error"] = "yt-dlp not found"
            return None

        if result.returncode == 0:
            vtt = _read_vtt(video_id, temp_dir)
            if vtt is not None:
                return vtt
            # Exit 0 with no file == the uploader has no matching captions.
            # Genuine no-captions: return quietly (caller may still try direct).
            return None

        # Non-zero exit, but yt-dlp may have written a usable VTT before the
        # failing language errored. With the default `--sub-lang en,es,pt`, an
        # English video fetches `en` fine, then `es`/`pt` hit a 429 and yt-dlp
        # exits non-zero — yet the `en` track is already on disk. A partial
        # success is still a real transcript, so salvage any VTT before
        # classifying this as an error (and, worse, retrying straight back into
        # the same rate limit). This is the root cause of the 0/N transcript
        # runs reported when every video had captions.
        partial_vtt = _read_vtt(video_id, temp_dir)
        if partial_vtt is not None:
            return partial_vtt

        # Non-zero exit == a real error worth classifying & surfacing.
        stderr = (result.stderr or "").strip()
        snippet = (stderr.splitlines()[-1][:200] if stderr
                   else f"exit {result.returncode}")
        if _NO_CAPTION_RE.search(stderr):
            # yt-dlp can exit non-zero when the requested language is absent.
            # Treat as genuine no-captions, not an error worth retrying.
            return None
        last_reason = snippet
        if (
            _TRANSIENT_RE.search(stderr) and attempt < attempts - 1
            and _wait_for_transcript_retry(video_id, attempt)
        ):
            _log(f"yt-dlp transcript transient failure for {video_id} "
                 f"(attempt {attempt + 1}/{attempts}): {snippet}")
            continue
        # Non-transient, or retries exhausted — surface the real reason.
        _log(f"yt-dlp transcript failed for {video_id} "
             f"(exit {result.returncode}): {snippet}")
        break

    if status is not None and last_reason is not None:
        status["ytdlp_error"] = last_reason
    return None


def _should_try_sc_transcript(status: Optional[Dict[str, Any]]) -> bool:
    """Whether to spend a ScrapeCreators credit after the keyless cascade failed.

    Skip when the keyless path *proved* the uploader has no caption track
    (``no_caption_tracks``): SC would also return nothing, so a credit would be
    wasted. A transient hard failure (``ytdlp_error``: 429 / bot-gate / timeout)
    is a false negative, so SC is worth trying.
    """
    st = status or {}
    return not st.get("no_caption_tracks")


class _RescueBudget:
    """Thread-safe cap on successful SC transcript rescues in one batch.

    A call reserves a slot before it is made and settles it afterwards: a
    transcript fills the slot, an empty result frees it. While every open slot
    is held by a call still in flight, other workers wait for one to settle
    instead of skipping their video, so a miss never leaves the target short.
    """

    def __init__(self, limit: int):
        self._limit = limit
        self._filled = 0
        self._pending = 0
        self._cond = threading.Condition()

    def reserve(self) -> bool:
        with self._cond:
            while self._filled < self._limit and self._filled + self._pending >= self._limit:
                self._cond.wait()
            if self._filled >= self._limit:
                return False
            self._pending += 1
            return True

    def settle(self, filled: bool) -> None:
        with self._cond:
            self._pending -= 1
            if filled:
                self._filled += 1
            self._cond.notify_all()


def fetch_transcript(
    video_id: str,
    temp_dir: str,
    status: Optional[Dict[str, Any]] = None,
    token: Optional[str] = None,
    rescue_budget: Optional[_RescueBudget] = None,
) -> Optional[str]:
    """Fetch auto-generated transcript for a YouTube video.

    Uses yt-dlp when available (preferred, more robust). Falls back to
    direct HTTP transcript fetching when yt-dlp is not installed, and finally
    to the ScrapeCreators transcript endpoint when a key is present and the
    keyless cascade comes back empty.

    Args:
        video_id: YouTube video ID
        temp_dir: Temporary directory for subtitle files
        status: Optional dict mutated by the direct-HTTP path to record
            per-video signals like ``no_caption_tracks``. Used to surface a
            captions-disabled count so the quality nudge avoids false-positive
            "stale yt-dlp" flags.
        token: Optional ScrapeCreators API key. When present, yt-dlp fails over
            fast (see ``_fetch_transcript_ytdlp`` ``fast_fail``) and a true hard
            failure falls back to the SC transcript endpoint. A credit is only
            spent on a genuine yt-dlp failure, never on success and never on a
            video proven to have no captions. None preserves keyless behavior.
        rescue_budget: Optional cap shared across a batch. A rescue reserves a
            slot before the paid call and keeps it only when it returns a
            transcript; once the cap is filled the video stays without one.

    Returns:
        Plaintext transcript string, or None if no captions available.
    """
    if not _is_valid_video_id(video_id):
        _log(f"Refused invalid YouTube video_id: {video_id!r}")
        return None
    raw_vtt = None
    skip_ytdlp = False
    ssh_host = _ytdlp_ssh_host()
    # A bot-check or 429 already happened in this search. More yt-dlp calls
    # hit the same wall, so a keyed run goes straight to ScrapeCreators.
    # With no key, every video still tries yt-dlp. Workers that queued for a
    # slot before the flag flipped raise _YtdlpBlocked once the slot is free.
    if token and _youtube_transcripts_blocked():
        skip_ytdlp = True
    elif ssh_host and is_ytdlp_installed():
        try:
            if token:
                raw_vtt = _fetch_transcript_ytdlp_via_ssh(
                    video_id, ssh_host, abort_if_blocked=True,
                )
            else:
                raw_vtt = _fetch_transcript_ytdlp_via_ssh(video_id, ssh_host)
        except _YtdlpBlocked:
            skip_ytdlp = True
        else:
            if not raw_vtt:
                if token and _youtube_transcripts_blocked():
                    skip_ytdlp = True
                else:
                    _log(f"SSH yt-dlp transcript failed for {video_id}, trying direct HTTP fallback")
                    raw_vtt = _fetch_transcript_direct(video_id, status=status)
    elif is_ytdlp_installed():
        try:
            raw_vtt = _fetch_transcript_ytdlp(
                video_id, temp_dir, status=status, fast_fail=bool(token),
            )
        except _YtdlpBlocked:
            skip_ytdlp = True
        else:
            if not raw_vtt:
                ytdlp_error = (status or {}).get("ytdlp_error")
                if ytdlp_error:
                    # Hard failure (429 / bot-gate / timeout). The direct-HTTP
                    # fallback is also YouTube-blocked, so skip it and let the
                    # ScrapeCreators fallback below handle it when a key is present.
                    # A 429 or bot-check also stops later videos in this search
                    # from starting another yt-dlp call.
                    _note_youtube_block(ytdlp_error)
                    _log(f"Transcript fetch failed for {video_id}: {ytdlp_error}")
                else:
                    _log(f"yt-dlp found no captions for {video_id}, trying direct HTTP fallback")
                    raw_vtt = _fetch_transcript_direct(video_id, status=status)
    else:
        _log("yt-dlp not installed, using direct HTTP transcript fetch")
        raw_vtt = _fetch_transcript_direct(video_id, status=status)

    if skip_ytdlp:
        _log(
            f"Skipping yt-dlp transcript for {video_id} after a YouTube "
            f"bot-check or rate limit"
        )

    if raw_vtt:
        transcript = _clean_vtt(raw_vtt)
        # Truncate to max words
        words = transcript.split()
        if len(words) > TRANSCRIPT_MAX_WORDS:
            transcript = ' '.join(words[:TRANSCRIPT_MAX_WORDS]) + '...'
        return transcript if transcript else None

    # Keyless cascade produced nothing. When a ScrapeCreators key is present and
    # the video was not proven caption-less, fall back to the SC transcript
    # endpoint (fetched server-side: no 429, cookies, or PO tokens). Returns
    # already-cleaned, word-capped plaintext.
    if (
        token
        and _should_try_sc_transcript(status)
        and not _lane_out_of_time()
        and (rescue_budget is None or rescue_budget.reserve())
    ):
        sc_transcript = None
        try:
            sc_transcript = _sc_fetch_transcript(video_id, token)
        finally:
            if rescue_budget is not None:
                rescue_budget.settle(bool(sc_transcript))
        if sc_transcript:
            # The keyless cascade (yt-dlp / direct HTTP) already logged its
            # failure above. Without this line that failure is the last thing
            # printed for this video, and the batch summary in
            # fetch_transcripts_parallel() counts it as a plain success —
            # making a rate-limited/bot-gated run look like nothing went
            # wrong. Log the rescue and flag it in `status` so the summary
            # can report it explicitly instead of masking it (#831).
            _log(f"ScrapeCreators transcript fallback rescued {video_id} "
                 f"after the keyless fetch cascade failed")
            if status is not None:
                status["sc_rescued"] = True
            return sc_transcript

    _log(f"No transcript available for {video_id}")
    return None


def fetch_transcripts_parallel(
    video_ids: List[str],
    max_workers: int = 5,
    out_captions_disabled: Optional[Set[str]] = None,
    token: Optional[str] = None,
    max_sc_rescues: Optional[int] = None,
) -> Dict[str, Optional[str]]:
    """Fetch transcripts for multiple videos in parallel.

    Args:
        video_ids: List of YouTube video IDs
        max_workers: Max parallel fetches
        out_captions_disabled: Optional set mutated to record video_ids whose
            uploader confirmed no caption tracks (vs. transient fetch failures).
            Backward-compatible: callers that don't care can omit.
        token: Optional ScrapeCreators API key, threaded to each
            ``fetch_transcript`` so the per-video SC fallback activates on
            yt-dlp failure. None preserves keyless behavior.
        max_sc_rescues: Cap on successful SC rescues across the batch,
            normally the transcript target. Callers try up to 3x the target so
            free fetches have headroom; without a cap every yt-dlp failure in
            that headroom was a paid call. None = no cap.

    Returns:
        Dict mapping video_id to transcript text (or None). A video still
        fetching when the lane ran out of time has no entry.
    """
    with _youtube_block_scope():
        return _fetch_transcripts_parallel(
            video_ids,
            max_workers=max_workers,
            out_captions_disabled=out_captions_disabled,
            token=token,
            max_sc_rescues=max_sc_rescues,
        )


def _fetch_transcripts_parallel(
    video_ids: List[str],
    max_workers: int = 5,
    out_captions_disabled: Optional[Set[str]] = None,
    token: Optional[str] = None,
    max_sc_rescues: Optional[int] = None,
) -> Dict[str, Optional[str]]:
    if not video_ids:
        return {}
    rescue_budget = _RescueBudget(max_sc_rescues) if max_sc_rescues is not None else None

    _log(f"Fetching transcripts for {len(video_ids)} videos")

    results = {}
    statuses: Dict[str, Dict[str, Any]] = {vid: {} for vid in video_ids}
    unfinished: List[str] = []
    seconds_left = _lane_seconds_left()
    # A yt-dlp child killed at the lane deadline can still be writing here.
    with tempfile.TemporaryDirectory(ignore_cleanup_errors=True) as temp_dir:
        executor = ThreadPoolExecutor(max_workers=max_workers)
        try:
            futures = {}
            for idx, vid in enumerate(video_ids):
                vid_dir = os.path.join(temp_dir, f"v{idx}")
                os.makedirs(vid_dir, exist_ok=True)
                fut = http.submit_with_context(
                    executor, fetch_transcript, vid, vid_dir, statuses[vid], token,
                    rescue_budget=rescue_budget,
                )
                futures[fut] = vid
            try:
                for future in as_completed(
                    futures, timeout=None if seconds_left is None else max(0.0, seconds_left),
                ):
                    vid = futures[future]
                    try:
                        results[vid] = future.result()
                    except OSError as exc:
                        _log(f"Transcript fetch error for {vid}: {exc}")
                        results[vid] = None
                    except Exception as exc:
                        _log(f"Unexpected transcript error for {vid}: {type(exc).__name__}: {exc}")
                        results[vid] = None
            except FuturesTimeout:
                unfinished = [vid for future, vid in futures.items() if vid not in results]
                _log(f"Stopped waiting for {len(unfinished)} transcripts: the lane is out of time")
        finally:
            executor.shutdown(wait=not unfinished, cancel_futures=bool(unfinished))

    if out_captions_disabled is not None:
        for vid, st in statuses.items():
            if st.get("no_caption_tracks"):
                out_captions_disabled.add(vid)

    got = sum(1 for v in results.values() if v)
    errors = sum(1 for v in results.values() if v is None)
    # `got` includes videos that only succeeded because the ScrapeCreators
    # fallback rescued a failed keyless fetch — yt-dlp when available, or the
    # direct HTTP path alone (see fetch_transcript()). Folding
    # those into a bare "M failed" count previously made a fully rate-limited
    # yt-dlp run — every fetch failing, silently saved by the fallback — read
    # as "0 failed", with no trace of the fallback ever having fired (#831).
    # Surface the split so the summary can't misrepresent a masked failure
    # as a clean success.
    sc_rescued = sum(1 for st in statuses.values() if st.get("sc_rescued"))
    _add_transcript_fetch_stats(sc_rescued=sc_rescued)
    if sc_rescued:
        _log(f"Got transcripts for {got}/{len(video_ids)} videos "
             f"({errors} failed, {sc_rescued} rescued via ScrapeCreators fallback)")
    else:
        _log(f"Got transcripts for {got}/{len(video_ids)} videos ({errors} failed)")
    return results


def backfill_transcripts(
    items: List[Any], topic: str = "", depth: str = "default",
    token: Optional[str] = None, entity_count: int = 1,
) -> None:
    """Second-pass transcript fetch for finalized items that lack one (#542).

    ``token`` is the optional ScrapeCreators key, threaded to
    ``fetch_transcripts_parallel`` so the SC fallback covers backfill survivors
    that yt-dlp can't fetch. None preserves keyless behavior.
    """
    limit = comparison_share(
        TRANSCRIPT_LIMITS.get(depth, TRANSCRIPT_LIMITS["default"]), entity_count,
    )
    if limit <= 0 or not items or not is_ytdlp_installed():
        return
    have = sum(
        1 for it in items
        if it.metadata.get("transcript_highlights") or it.metadata.get("transcript_snippet")
    )
    need = limit - have
    if need <= 0:
        return
    missing = [
        it for it in items
        if it.item_id
        and not it.metadata.get("transcript_highlights")
        and not it.metadata.get("transcript_snippet")
        and not it.metadata.get("captions_disabled")
    ]
    attempts = missing[: need * 3]
    if not attempts:
        return
    _log(f"Backfilling transcripts for {len(attempts)} finalized videos (target: {need})")
    captions_disabled: Set[str] = set()
    with _youtube_block_scope() as block:
        transcripts = fetch_transcripts_parallel(
            [it.item_id for it in attempts],
            out_captions_disabled=captions_disabled,
            token=token,
            max_sc_rescues=need,
        )
    # A bot check here is a network loss like one in the search pass, so the
    # footer gives the bot-check advice rather than "upgrade yt-dlp".
    if block.tripped:
        _add_transcript_fetch_stats(blocked=1)
    for it in attempts:
        if it.item_id in captions_disabled:
            it.metadata["captions_disabled"] = True
            continue
        transcript = transcripts.get(it.item_id)
        if not transcript:
            continue
        it.metadata["transcript_snippet"] = transcript
        highlights = extract_transcript_highlights(transcript, topic)
        if highlights:
            it.metadata["transcript_highlights"] = highlights
        if not it.snippet:
            it.snippet = " ".join(transcript.split()[:80])


def _transcript_candidate_sort_key(item: dict) -> tuple:
    """Sort key for transcript candidate selection.

    Combines views with recency so that recent videos (which survive
    strict_recent freshness pruning) are prioritised over old high-view
    videos whose transcripts would be discarded downstream.
    """
    views = item.get("engagement", {}).get("views", 0) or 0
    recency = dates.recency_score(item.get("date", ""))
    return (views, recency)


def _prefer_search_error(current: Optional[str], new: str) -> str:
    """Keep the most actionable search failure across multi-query merges."""
    if current is None:
        return new
    priority = ("timed out", "timeout", "429", "bot")

    def _rank(text: str) -> int:
        lower = text.lower()
        for index, marker in enumerate(priority):
            if marker in lower:
                return index
        return len(priority)

    return new if _rank(new) < _rank(current) else current


def search_and_transcribe(
    topic: str,
    from_date: str,
    to_date: str,
    depth: str = "default",
    token: Optional[str] = None,
    freshness_mode: Optional[str] = None,
    entity_count: int = 1,
) -> Dict[str, Any]:
    """Full YouTube search: find videos, then fetch transcripts for top results.

    Uses expand_youtube_queries() to generate multiple search queries,
    runs yt-dlp for each, and merges/deduplicates results by video ID.

    Args:
        topic: Search topic
        from_date: Start date (YYYY-MM-DD)
        to_date: End date (YYYY-MM-DD)
        depth: 'quick', 'default', or 'deep'
        token: Optional ScrapeCreators key for the per-video transcript
            fallback (threaded to fetch_transcripts_parallel).
        freshness_mode: Plan freshness mode, threaded to search_youtube().
        entity_count: Comparison entities sharing the yt-dlp slots; each
            gets ``comparison_share`` of the queries and transcripts.

    Returns:
        Dict with 'items' list. Each item has a 'transcript_snippet' field.
    """
    with _youtube_block_scope():
        return _search_and_transcribe(
            topic, from_date, to_date, depth, token, freshness_mode, entity_count,
        )


def _search_and_transcribe(
    topic: str,
    from_date: str,
    to_date: str,
    depth: str = "default",
    token: Optional[str] = None,
    freshness_mode: Optional[str] = None,
    entity_count: int = 1,
) -> Dict[str, Any]:
    # Step 1: Multi-query search — run yt-dlp for each expanded query.
    # Leave a reserve for transcripts: another full search is not worth
    # starting once the lane has less than that left.
    transcript_limit = comparison_share(
        TRANSCRIPT_LIMITS.get(depth, TRANSCRIPT_LIMITS["default"]), entity_count,
    )
    reserve = _transcript_search_reserve(transcript_limit)
    queries = expand_youtube_queries(topic, depth, entity_count)
    seen_ids: Set[str] = set()
    items: List[Dict[str, Any]] = []
    search_error: Optional[str] = None
    skipped_queries = 0
    for done_queries, q in enumerate(queries):
        if items and _lane_out_of_time():
            skipped_queries = len(queries) - done_queries
            _log(f"Skipping {skipped_queries} YouTube searches: the lane is out of time")
            break
        if items and _lane_under_transcript_reserve(reserve):
            held = len(queries) - done_queries
            seconds_left = _lane_seconds_left() or 0.0
            _log(
                f"Skipping {held} YouTube searches: {seconds_left:.0f}s left, "
                f"under the {reserve:.0f}s transcript reserve"
            )
            break
        search_result = search_youtube(
            q, from_date, to_date, depth, freshness_mode=freshness_mode,
        )
        err = search_result.get("error")
        if err:
            search_error = _prefer_search_error(search_error, str(err))
            _note_youtube_block(str(err))
        for item in search_result.get("items", []):
            vid = item.get("video_id", "")
            if vid and vid not in seen_ids:
                seen_ids.add(vid)
                items.append(item)

    # Sort merged results by views descending
    items.sort(key=lambda x: x.get("engagement", {}).get("views") or 0, reverse=True)

    if not items:
        result = {"items": [], **({"error": search_error} if search_error else {})}
        if _lane_out_of_time():
            result["out_of_time"] = "no search finished before the stream deadline"
        return result

    # Step 2: Fetch transcripts for top videos.
    # Sort candidates by a combination of views and recency so that recent
    # videos (which survive strict_recent pruning) are not starved of
    # transcript budget by older high-view-count outliers.
    # Try more candidates than the limit because some videos (music videos,
    # short clips) lack captions. Attempt up to 3x the limit so we have a
    # good chance of reaching the target number of successful transcripts.
    transcripts: Dict[str, Optional[str]] = {}
    captions_disabled_ids: Set[str] = set()
    unfinished_ids: Set[str] = set()
    if transcript_limit > 0:
        attempt_count = min(len(items), transcript_limit * 3)
        transcript_candidates = sorted(
            items, key=_transcript_candidate_sort_key, reverse=True,
        )
        candidate_ids = [item["video_id"] for item in transcript_candidates[:attempt_count]]
        _log(f"Fetching transcripts for up to {attempt_count} videos (target: {transcript_limit}): {candidate_ids}")
        transcripts = fetch_transcripts_parallel(
            candidate_ids, out_captions_disabled=captions_disabled_ids,
            token=token, max_sc_rescues=transcript_limit,
        )
        unfinished_ids = {vid for vid in candidate_ids if vid not in transcripts}
        # Record fetch outcomes (captions-disabled videos can never succeed,
        # and unfinished ones never ran to an answer, so neither counts as a
        # failure) for the stale-yt-dlp nudge.
        finished_ids = [vid for vid in candidate_ids if vid not in unfinished_ids]
        _add_transcript_fetch_stats(
            attempts=len(finished_ids),
            failures=sum(
                1 for vid in finished_ids
                if not transcripts.get(vid) and vid not in captions_disabled_ids
            ),
            target=transcript_limit,
            blocked=int(_youtube_transcripts_blocked()),
        )
    else:
        _log(f"Transcript limit is 0 for depth={depth}, skipping transcript fetch")

    # Step 3: Attach transcripts and extract highlights. Mark captions_disabled
    # so quality_nudge can subtract those videos from the degraded-ratio
    # denominator (uploader-disabled captions can never produce a transcript;
    # counting them was producing false-positive stale-yt-dlp nudges).
    core_topic = _extract_core_subject(topic)
    for item in items:
        vid = item["video_id"]
        transcript = transcripts.get(vid)
        item["transcript_snippet"] = transcript or ""
        item["transcript_highlights"] = extract_transcript_highlights(
            transcript or "", core_topic,
        )
        item["captions_disabled"] = vid in captions_disabled_ids

    result: Dict[str, Any] = {"items": items}
    if search_error:
        # Partial coverage: some queries succeeded; keep the failure visible so
        # source_status becomes partial/timeout rather than a quiet OK.
        result["error"] = search_error
    cut = []
    if skipped_queries:
        cut.append(f"skipped {skipped_queries} of {len(queries)} searches")
    if unfinished_ids:
        cut.append(f"left {len(unfinished_ids)} of {len(candidate_ids)} transcript fetches unfinished")
    if cut:
        result["out_of_time"] = f"{' and '.join(cut)} to return before the stream deadline"
    elif _lane_out_of_time():
        # Transcript fetches that hit the deadline answer None instead of
        # going missing, so the deadline itself is the signal.
        result["out_of_time"] = "reached the stream deadline while fetching transcripts"
    return result


def parse_youtube_response(response: Dict[str, Any]) -> List[Dict[str, Any]]:
    """Parse YouTube search response to normalized format.

    Returns:
        List of item dicts ready for normalization.
    """
    return response.get("items", [])


# ---------------------------------------------------------------------------
# ScrapeCreators YouTube API support
# ---------------------------------------------------------------------------

SCRAPECREATORS_YT_BASE = "https://api.scrapecreators.com/v1/youtube"


def _sc_yt_base() -> str:
    if SCRAPECREATORS_YT_BASE != "https://api.scrapecreators.com/v1/youtube":
        return SCRAPECREATORS_YT_BASE
    from . import env
    return f"{env.get_scrapecreators_base_url()}/v1/youtube"


def _total_engagement(item: Dict[str, Any]) -> int:
    """Combined engagement score for ranking which videos to enrich."""
    eng = item.get("engagement", {})
    views = eng.get("views", 0) or 0
    likes = eng.get("likes", 0) or 0
    comments = eng.get("comments", 0) or 0
    return views + likes + comments


def enrich_with_comments(
    items: List[Dict[str, Any]],
    token: str,
    max_videos: int = 3,
    max_comments: int = 5,
    entity_count: int = 1,
) -> List[Dict[str, Any]]:
    """Enrich top YouTube videos with comment data from ScrapeCreators.

    For the top N videos by engagement, fetches comments via the SC API
    and attaches them as a ``top_comments`` field on each item.

    Args:
        items: YouTube items from search_and_transcribe() or search_youtube_sc()
        token: ScrapeCreators API key
        max_videos: How many videos to enrich with comments
        max_comments: Max comments to keep per video
        entity_count: Comparison entities sharing the yt-dlp slots; each
            enriches ``comparison_share`` of ``max_videos``.

    Returns:
        Items list (mutated in place) with top_comments added to enriched items.
    """
    max_videos = comparison_share(max_videos, entity_count)
    if not items or max_videos <= 0:
        return items
    # yt-dlp needs no key, so an empty token is only fatal when it is absent too.
    if not token and not is_ytdlp_installed():
        return items

    ranked = sorted(items, key=_total_engagement, reverse=True)
    top_items = ranked[:max_videos]
    _log(f"Enriching comments for {len(top_items)} YouTube videos")

    from concurrent.futures import ThreadPoolExecutor, as_completed

    def _enrich_one(item: dict) -> bool:
        video_id = item.get("video_id", "")
        if not video_id:
            return False
        try:
            comments = _fetch_video_comments(video_id, token, max_comments)
            if comments:
                item["top_comments"] = comments
                return True
        except Exception as exc:
            _log(f"Comment enrichment failed for {video_id}: {exc}")
        return False

    enriched_count = 0
    with ThreadPoolExecutor(max_workers=min(4, len(top_items))) as executor:
        futures = {http.submit_with_context(executor, _enrich_one, item): item for item in top_items}
        for future in as_completed(futures):
            if future.result():
                enriched_count += 1

    _log(f"Enriched {enriched_count}/{len(top_items)} videos with comments")
    return items


def _ytdlp_comments_result(
    video_id: str,
    max_comments: int = 5,
) -> tuple[List[Dict[str, Any]], bool]:
    """Fetch top comments via yt-dlp, returning ``(comments, ran_cleanly)``.

    The bool distinguishes "yt-dlp succeeded, this video simply has no
    comments" (True, []) from "yt-dlp was absent or errored" (False, []), so
    the caller only spends a ScrapeCreators credit on a genuine failure — not
    on a video that legitimately has zero comments. Mirrors the transcript
    path, which is likewise careful not to bill SC for a caption-less video.

    Comments are sorted by top so a low ``max_comments`` still returns the
    highest-voted ones rather than an arbitrary slice.
    """
    if not _is_valid_video_id(video_id) or not is_ytdlp_installed():
        return [], False
    if max_comments <= 0:
        return [], True

    # Request top-level parents only (0 replies, 0 replies per thread) with a
    # small buffer so empty-text entries do not starve the requested cap.
    fetch_cap = max_comments + 2
    cmd = _wrap_ytdlp_cmd([
        "yt-dlp",
        "--write-comments",
        "--skip-download",
        "--dump-single-json",
        "--no-warnings",
        "--ignore-config",
        "--no-cookies-from-browser",
        "--extractor-args",
        f"youtube:comment_sort=top;max_comments={fetch_cap},{fetch_cap},0,0",
        "--",
        _youtube_watch_url(video_id),
    ])

    try:
        result = _run_ytdlp(cmd, timeout=_COMMENT_TIMEOUT)
    except Exception as exc:
        _log(f"yt-dlp comment fetch failed for {video_id}: {exc}")
        return [], False

    if result.returncode != 0 or not result.stdout:
        _log(f"yt-dlp comment fetch failed for {video_id} (exit {result.returncode})")
        return [], False

    try:
        payload = json.loads(result.stdout)
    except (ValueError, TypeError) as exc:
        _log(f"yt-dlp comment JSON parse failed for {video_id}: {exc}")
        return [], False

    if not isinstance(payload, dict):
        _log(f"yt-dlp comment JSON payload was not an object for {video_id}")
        return [], False

    raw_comments = payload.get("comments")
    if not isinstance(raw_comments, list):
        raw_comments = []

    channel_id = str(payload.get("channel_id") or "")
    comments = []
    for c in raw_comments:
        if len(comments) >= max_comments:
            break
        if not isinstance(c, dict):
            continue
        parent = c.get("parent")
        if parent not in (None, "", "root"):
            continue
        raw_text = c.get("text")
        if not isinstance(raw_text, str):
            continue
        text = raw_text.strip()
        if not text:
            continue
        comment = {
            "author": c.get("author") or "",
            "text": text[:400],
            "likes": c.get("like_count") or 0,
            "date": c.get("_time_text") or "",
        }
        # Whether the channel itself wrote this. A channel's display name and
        # the handle on its comments can differ, so the name cannot say: yt-dlp
        # does (author_is_uploader), and failing that the channel ids do. The
        # key is left out when neither is known.
        if isinstance(c.get("author_is_uploader"), bool):
            comment["is_uploader"] = c["author_is_uploader"]
        elif channel_id and c.get("author_id"):
            comment["is_uploader"] = str(c["author_id"]) == channel_id
        comments.append(comment)
    return comments, True


def _fetch_video_comments_ytdlp(
    video_id: str,
    max_comments: int = 5,
) -> List[Dict[str, Any]]:
    """Comments for a video via yt-dlp (free, keyless), or [] on any failure.

    Thin list-returning wrapper over ``_ytdlp_comments_result`` for callers
    that don't need to tell a clean empty result from a failure.
    """
    return _ytdlp_comments_result(video_id, max_comments)[0]


def _fetch_video_comments(
    video_id: str,
    token: str,
    max_comments: int = 5,
) -> List[Dict[str, Any]]:
    """Fetch comments for one video, preferring the free yt-dlp path.

    yt-dlp is tried first because it is keyless and costs nothing.
    ScrapeCreators stays as the backstop for when yt-dlp is absent or gets
    throttled, and is only called when a token is actually configured.

    Args:
        video_id: YouTube video ID
        token: ScrapeCreators API key (may be empty — yt-dlp needs none)
        max_comments: Maximum comments to return

    Returns:
        List of comment dicts with author, text, likes, date.
    """
    if not _is_valid_video_id(video_id):
        _log(f"Comment fetch: refused invalid video_id {video_id!r}")
        return []
    ytdlp_comments, ran_cleanly = _ytdlp_comments_result(video_id, max_comments)
    if ytdlp_comments:
        return ytdlp_comments
    # Clean run with no comments -> the video simply has none. Don't spend an
    # SC credit chasing comments that aren't there; only fall back on failure.
    if ran_cleanly:
        return []

    if not token or _sc_spend_blocked(f"comments for {video_id}"):
        return []

    video_url = _youtube_watch_url(video_id)
    try:
        data = http.get(
            f"{_sc_yt_base()}/video/comments",
            params={"url": video_url},
            headers=http.scrapecreators_headers(token),
            timeout=30,
            retries=2,
            **_sc_request_bounds(),
        )
    except Exception as exc:
        _log(f"Comment fetch error for {video_id}: {exc}")
        return []

    raw_comments = data.get("comments", data.get("data", []))
    comments = []
    for c in raw_comments[:max_comments]:
        text = c.get("text") or c.get("body") or c.get("content", "")
        if not text:
            continue

        # SC returns author as {"name": "@handle", ...}; legacy mocks may pass a string.
        author = c.get("author") or c.get("author_name", "")
        is_uploader = _sc_comment_is_uploader(c)
        if isinstance(author, dict):
            author = author.get("name") or author.get("handle") or ""

        # SC nests likes under engagement.likes; legacy shapes used top-level keys.
        engagement = c.get("engagement") or {}
        likes = c.get("likes")
        if likes is None:
            likes = engagement.get("likes", 0) if isinstance(engagement, dict) else 0
        if not likes:
            likes = c.get("vote_count", 0)

        date = (
            c.get("date")
            or c.get("published_at")
            or c.get("publishedTime")
            or c.get("publishedTimeText", "")
        )

        comment = {
            "author": author,
            "text": text[:400],
            "likes": likes,
            "date": date,
        }
        if is_uploader is not None:
            comment["is_uploader"] = is_uploader
        comments.append(comment)

    return comments


# Keys under which a comment payload may say its author is the video's
# channel. Read from the comment and from its author object; a payload with
# none of them leaves the comment's authorship unknown.
_SC_UPLOADER_FLAG_KEYS = (
    "author_is_uploader", "authorIsChannelOwner", "isChannelOwner", "isCreator",
    "is_creator",
)


def _sc_comment_is_uploader(comment: Dict[str, Any]) -> Optional[bool]:
    """The channel-owner flag a ScrapeCreators comment carries, or None."""
    author = comment.get("author")
    for holder in (comment, author if isinstance(author, dict) else {}):
        for key in _SC_UPLOADER_FLAG_KEYS:
            if isinstance(holder.get(key), bool):
                return holder[key]
    return None


def search_youtube_sc(
    topic: str,
    from_date: str,
    to_date: str,
    depth: str = "default",
    token: str = None,
    skip_transcript_ids: Optional[Set[str]] = None,
    freshness_mode: Optional[str] = None,
    entity_count: int = 1,
) -> Dict[str, Any]:
    """Search YouTube via ScrapeCreators when yt-dlp is absent, empty, or thin.

    Uses SC keyword search to find videos and SC transcript endpoint to
    fetch transcripts. The pipeline uses the configured thin-result floor.

    Args:
        topic: Search topic
        from_date: Start date (YYYY-MM-DD)
        to_date: End date (YYYY-MM-DD)
        depth: 'quick', 'default', or 'deep'
        token: ScrapeCreators API key
        skip_transcript_ids: Video IDs already transcribed by the free search
        freshness_mode: Plan freshness mode; scopes the out-of-window
            fallback (see _apply_date_window). None keeps the soft fallback.
        entity_count: Comparison entities; each pays for
            ``comparison_share`` of the transcript target.

    Returns:
        Dict with 'items' list of video metadata dicts.
    """
    if not token:
        return {"items": [], "error": "No SCRAPECREATORS_API_KEY configured"}

    count = DEPTH_CONFIG.get(depth, DEPTH_CONFIG["default"])
    core_topic = _extract_core_subject(topic)
    _log(f"Searching YouTube via ScrapeCreators for '{core_topic}' (depth={depth})")

    # Step 1: Search
    raw_items = _sc_youtube_search(core_topic, token)
    if not raw_items:
        _log("SC YouTube search returned 0 results")
        return {"items": []}

    # Parse into normalized items
    items = []
    for i, raw in enumerate(raw_items[:count]):
        video_id = (
            raw.get("id") or raw.get("video_id") or raw.get("videoId") or ""
        )
        if not isinstance(video_id, str):
            video_id = ""
        if video_id and not _is_valid_video_id(video_id):
            _log(f"Skipping SC YouTube item with invalid video_id: {video_id!r}")
            continue
        title = raw.get("title", "")
        # SC's /v1/youtube/search returns camelCase fields (viewCountInt,
        # publishedTime, lengthSeconds) and `channel` as an object; the
        # snake_case names stay as fallbacks.
        channel = raw.get("channel") or raw.get("channel_name") or raw.get("uploader", "")
        if isinstance(channel, dict):
            channel = channel.get("title") or channel.get("handle") or ""
        description = str(raw.get("description", ""))[:500]
        view_count = raw.get("view_count") or raw.get("viewCountInt") or raw.get("views", 0)
        like_count = raw.get("like_count") or raw.get("likes", 0)
        comment_count = raw.get("comment_count") or raw.get("comments", 0)

        # Date: try multiple field names
        date_str = (
            raw.get("upload_date") or raw.get("date") or raw.get("published_at")
            or raw.get("publishedTime") or ""
        )
        if date_str and len(date_str) == 8 and date_str.isdigit():
            date_str = f"{date_str[:4]}-{date_str[4:6]}-{date_str[6:8]}"
        elif date_str and "T" in date_str:
            date_str = date_str[:10]

        url = raw.get("url", "")
        if not url and video_id:
            url = _youtube_watch_url(video_id)

        items.append({
            "video_id": video_id,
            "title": title,
            "url": url,
            "channel_name": channel,
            "date": date_str if date_str else None,
            "engagement": {
                "views": view_count or 0,
                "likes": like_count or 0,
                "comments": comment_count or 0,
            },
            "duration": raw.get("duration") or raw.get("lengthSeconds"),
            "relevance": _compute_relevance(core_topic, f"{title} {description}"),
            "why_relevant": f"YouTube: {title[:60]}" if title else f"YouTube: {core_topic}",
            "description": description,
        })

    # Date filter (keep-all fallback scoped by freshness mode)
    items = _apply_date_window(items, from_date, to_date, freshness_mode)

    # Sort by views
    items.sort(key=lambda x: x["engagement"]["views"], reverse=True)

    # Step 2: Fetch transcripts for top videos
    transcript_limit = comparison_share(
        TRANSCRIPT_LIMITS.get(depth, TRANSCRIPT_LIMITS["default"]), entity_count,
    )
    if transcript_limit > 0 and items:
        # Same in-window-first ordering as search_and_transcribe(): don't let
        # an out-of-window back-catalog (kept by the soft date filter above)
        # consume the transcript budget of videos the freshness scorer keeps.
        in_window = [i for i in items if i.get("date") and i["date"] >= from_date]
        out_of_window = [i for i in items if not (i.get("date") and i["date"] >= from_date)]
        excluded_ids = skip_transcript_ids or set()
        transcript_candidates = [
            item for item in in_window + out_of_window
            if item["video_id"] not in excluded_ids
        ]
        attempt_count = min(len(transcript_candidates), transcript_limit * 3)
        _log(f"Fetching SC transcripts for up to {attempt_count} videos (target: {transcript_limit})")
        # Transcripts the free search already has count toward the target, so
        # a thin backfill tops up to it instead of paying for a full target
        # on top of them.
        got = len(excluded_ids)
        for item in transcript_candidates[:attempt_count]:
            # Each attempt is paid: stop once the target is met. The 3x
            # headroom is only for videos that come back without captions.
            if got >= transcript_limit:
                break
            vid = item["video_id"]
            if not vid:
                continue
            transcript = _sc_fetch_transcript(vid, token)
            if transcript:
                got += 1
            item["transcript_snippet"] = transcript or ""
            item["transcript_highlights"] = extract_transcript_highlights(
                transcript or "", core_topic,
            )
    else:
        for item in items:
            item["transcript_snippet"] = ""
            item["transcript_highlights"] = []

    _log(f"SC YouTube: {len(items)} videos returned")
    return {"items": items}


def _sc_youtube_search(keyword: str, token: str) -> List[Dict[str, Any]]:
    """Call ScrapeCreators YouTube search endpoint.

    Args:
        keyword: Search keyword
        token: ScrapeCreators API key

    Returns:
        List of raw video dicts from the API.
    """
    if _sc_spend_blocked(f"search for {keyword!r}"):
        return []
    try:
        # SC's /v1/youtube/search rejects ?keyword= with HTTP 400; the canonical
        # parameter for that endpoint is `query`. Other SC endpoints use their
        # own per-endpoint param names so this was the lone outlier.
        data = http.get(
            f"{_sc_yt_base()}/search",
            params={"query": keyword},
            headers=http.scrapecreators_headers(token),
            timeout=30,
            retries=2,
            **_sc_request_bounds(),
        )
        return data.get("videos", data.get("data", data.get("items", [])))
    except Exception as exc:
        _log(f"SC YouTube search error: {exc}")
        return []


def _sc_segment_text(seg: Any) -> str:
    """Extract caption text from a ScrapeCreators transcript segment.

    The transcript endpoint returns a list of segment dicts
    (``{text, startMs, endMs}``); older/simpler shapes return plain strings.
    Pull the ``text`` field for dicts so segment metadata is not stringified
    into the output (``{'text': ...}`` garbage).
    """
    if isinstance(seg, dict):
        # `or ""` (not a get default): a present-but-null `text` returns None,
        # which would stringify to the literal "None" for silent/music segments.
        return str(seg.get("text") or "")
    return str(seg)


def _warn_low_sc_credits(data: Dict[str, Any]) -> None:
    """Surface a low-credit warning from a ScrapeCreators response, if present."""
    credits = data.get("credits_remaining")
    if isinstance(credits, (int, float)) and not isinstance(credits, bool):
        if credits < _SC_LOW_CREDIT_THRESHOLD:
            _log(f"ScrapeCreators credits low: {int(credits)} remaining "
                 f"(below {_SC_LOW_CREDIT_THRESHOLD})")


def _sc_fetch_transcript(video_id: str, token: str) -> Optional[str]:
    """Fetch transcript for a YouTube video via ScrapeCreators.

    Args:
        video_id: YouTube video ID
        token: ScrapeCreators API key

    Returns:
        Plaintext transcript string, or None if unavailable.
    """
    if not _is_valid_video_id(video_id):
        _log(f"SC transcript: refused invalid video_id {video_id!r}")
        return None
    if _sc_spend_blocked(f"transcript for {video_id}"):
        return None
    video_url = _youtube_watch_url(video_id)
    transcript = None
    deadline = time.monotonic() + _SC_TRANSCRIPT_TIMEOUT
    # Without a language the endpoint may return an auto-dubbed track (#1169).
    # SC takes plain codes; a configured `en-orig` means `en` here (#1314).
    languages = list(dict.fromkeys(
        code.removesuffix("-orig") for code in _ytdlp_sub_langs().split(",")
    ))[:_SC_TRANSCRIPT_MAX_LANGUAGES]
    for language in languages:
        if time.monotonic() >= deadline:
            break
        # The run can end while an earlier language is in flight; don't
        # buy the next one.
        if language != languages[0] and _sc_spend_blocked(f"transcript for {video_id}"):
            return None
        try:
            # Isolate SC transcript fetch errors from the pipeline-level
            # capture_failures() context.
            with http.capture_failures() as _tf:
                data = http.get(
                    f"{_sc_yt_base()}/video/transcript",
                    params={"url": video_url, "language": language},
                    headers=http.scrapecreators_headers(token),
                    timeout=_SC_TRANSCRIPT_TIMEOUT,
                    retries=1,
                    max_429_retries=0,
                    owned_get=True,
                    **_sc_request_bounds(deadline),
                )
        except Exception as exc:
            _log(f"SC transcript error for {video_id} ({language}): {exc}")
            if getattr(exc, "status_code", None) == 404:
                continue
            return None

        _warn_low_sc_credits(data)

        transcript = data.get("transcript")
        if isinstance(transcript, list):
            transcript = " ".join(_sc_segment_text(seg) for seg in transcript).strip()
        if not isinstance(transcript, str):
            transcript = None
            continue
        transcript = _clean_vtt(transcript)
        if transcript:
            break
    if not transcript:
        return None

    # Truncate to max words
    words = transcript.split()
    if len(words) > TRANSCRIPT_MAX_WORDS:
        transcript = " ".join(words[:TRANSCRIPT_MAX_WORDS]) + "..."

    return transcript if transcript else None


# Backward-compat alias: internal call sites predate the public name.
_wrap_ytdlp_cmd = wrap_ytdlp_cmd
```


---

## Inlined file: `scripts/reddit_canary.py`

```python
#!/usr/bin/env python3
"""Live canary for the keyless Reddit floor and the Arctic Shift hydrator.

Dev and CI tool, not part of the skill runtime. The scheduled workflow
``.github/workflows/reddit-canary.yml`` runs it daily; it never gates a pull
request. It runs with no logged-in session, no ScrapeCreators key and no
config file, so it measures exactly the path every free user gets.

Each run:

1. Asks every keyless web rung (Brave, DuckDuckGo, Startpage) the floor's own
   month-filtered ``site:reddit.com <topic>`` query for each of
   :data:`TOPICS`, one rung at a time (no fall-through), and parses the page
   with the engine's own parser.
2. Hydrates each topic's discovered threads through the engine's hydration
   chain (Arctic Shift, no session, no ScrapeCreators).
3. Looks up :data:`KNOWN_THREAD_IDS` on Arctic Shift ``/posts/ids``, so the
   hydrator is checked even on a day every web rung is challenged.

Every check is classified as one of:

- ``ok``: it returned parseable results.
- ``challenged``: a 202 or 429 answer, an archive "slow down" (422), or a
  known challenge/captcha page. GitHub runners are datacenter IPs and get
  challenged more often than users do.
- ``parser-broke``: a 200 answer the engine's parser finds no results in,
  and that is not the rung's own "no results" page.
- ``down``: no answer, a 403, a 5xx, another error status, or a page the
  parser read that holds no Reddit thread (the rung serves the floor nothing).

The run fails (exit 1) when any check is ``parser-broke``, Arctic hydration is
``down``, every discovery rung check is ``down``, or every rung was kept from
serving (challenged, or challenged and down) two days running: a streak of
runs with no rung ``ok``, each within :data:`CONSECUTIVE_WINDOW_HOURS` of the
last, that began at least :data:`STREAK_FAIL_HOURS` ago. The streak start is
read from and written to ``--state-file``; the workflow carries that file
between runs through the Actions cache.

Run locally (direct CLI; there is no slash-command form for this dev tool)::

    python3 skills/last30days/scripts/reddit_canary.py --state-file tmp/reddit-canary/state.json
"""

from __future__ import annotations

import argparse
import json
import os
import sys
import time
import urllib.error
import urllib.request
from dataclasses import asdict, dataclass, field
from datetime import datetime, timedelta, timezone
from pathlib import Path
from typing import Any, Callable, Iterable, Optional

sys.path.insert(0, str(Path(__file__).resolve().parent))

from lib import env, http, reddit_arctic, reddit_discover, reddit_health, reddit_hydrate, web_search_keyless  # noqa: E402
from lib.reddit_refs import ARCTIC, ARCTIC_PENDING, ThreadRef, canonical_thread  # noqa: E402

# The canary measures the free floor only: no config file (so no saved key,
# Reddit consent or browser setting), no Keychain key, no session, no SC key.
CLEAN_ENV = {
    "LAST30DAYS_CONFIG_DIR": "",
    "LAST30DAYS_SKIP_KEYCHAIN": "1",
    "REDDIT_BROWSER_CONSENT": "false",
    "FROM_BROWSER": "off",
}
DROPPED_ENV = ("SCRAPECREATORS_API_KEY", env.REDDIT_SESSION_COOKIE_VAR)


def clean_environment() -> None:
    """Point this process at the free floor only (see :data:`CLEAN_ENV`)."""
    os.environ.update(CLEAN_ENV)
    for key in DROPPED_ENV:
        os.environ.pop(key, None)
    # env resolved its config dir at import; no config file from here on, so
    # the path-health cache is not read or written either.
    env.CONFIG_DIR = None
    env.CONFIG_FILE = None

TOPICS = ("Claude Code", "Steam Deck")
# Settled threads the archive has held for a long time. A lookup that finds
# none of them means the archive or its answer shape changed.
KNOWN_THREAD_IDS = (reddit_health.PROBE_THREAD_ID, "1j1y38t", "1j1w6ar", "1j1oqnu")
RUNGS = web_search_keyless.RUNGS
RESULTS_PER_PAGE = reddit_discover.RESULTS_PER_QUERY
FRESHNESS = "month"
# A run more than this long after the previous one starts a fresh streak.
CONSECUTIVE_WINDOW_HOURS = 48
# A no-rung-served streak this old spans two daily runs: the canary fails.
# Same-day reruns (workflow_dispatch) never reach it.
STREAK_FAIL_HOURS = 20
REQUEST_TIMEOUT = 20
PAUSE_SECONDS = 2.0

OK = "ok"
CHALLENGED = "challenged"
PARSER_BROKE = "parser-broke"
DOWN = "down"

# Generic captcha wording a results page has only when it is a challenge. The
# engine's per-rung challenge markers are checked first.
_GENERIC_CHALLENGE_MARKERS = ("captcha",)
# A rung's own "nothing found" page: parsed fine, just no results. DuckDuckGo
# serves it for many month-filtered site: queries.
_NO_RESULTS_MARKERS = {"ddg": ("no-results__message",)}

Fetch = Callable[[str, str], tuple[Optional[int], str]]
HydrateFn = Callable[..., Any]


@dataclass
class Check:
    name: str
    kind: str  # "rung", "hydrate" or "arctic"
    state: str
    status: Optional[int] = None
    results: int = 0
    note: str = ""
    refs: list[ThreadRef] = field(default_factory=list, repr=False)

    def to_dict(self) -> dict[str, Any]:
        out = asdict(self)
        out.pop("refs", None)
        return out


def http_fetch(url: str, accept: str = "text/html") -> tuple[Optional[int], str]:
    """One GET with the engine's browser headers: ``(status, body)``.

    ``status`` is None when no HTTP answer came back. Never raises.
    """
    request = urllib.request.Request(url, headers={
        "User-Agent": http.BROWSER_USER_AGENT,
        "Accept": accept,
        "Accept-Language": "en-US,en;q=0.9",
    })
    try:
        with urllib.request.urlopen(request, timeout=REQUEST_TIMEOUT) as response:
            return response.status, response.read().decode("utf-8", errors="replace")
    except urllib.error.HTTPError as exc:
        try:
            body = exc.read().decode("utf-8", errors="replace")
        except Exception:
            body = ""
        return exc.code, body
    except Exception:
        return None, ""


def _is_challenge(rung: str, text: str) -> bool:
    if web_search_keyless.is_challenge_page(rung, text):
        return True
    lowered = (text or "").lower()
    return any(marker in lowered for marker in _GENERIC_CHALLENGE_MARKERS)


def _recognized_empty(rung: str, text: str) -> bool:
    return any(marker in (text or "") for marker in _NO_RESULTS_MARKERS.get(rung, ()))


def classify_page(
    rung: str, status: Optional[int], text: str, threads: int, parsed: int = 0,
) -> str:
    """The canary state of one results page (see the module docstring).

    ``threads`` is the Reddit threads found on the page, ``parsed`` every
    result the parser read. A page the parser read (other results, or the
    engine's own "no results" page) but with no Reddit thread is ``down``
    for the floor, not a parser break.
    """
    if status is None:
        return DOWN
    if 200 <= status < 300 and threads > 0:
        return OK
    if status in (202, 429):
        return CHALLENGED
    if 200 <= status < 300 and _is_challenge(rung, text):
        return CHALLENGED
    if status == 200 and (parsed > 0 or _recognized_empty(rung, text)):
        return DOWN
    if status == 200:
        return PARSER_BROKE
    return DOWN


def check_rung(rung: str, topic: str, fetch: Fetch) -> Check:
    query = reddit_discover._queries(topic, None)[0]
    status, text = fetch(web_search_keyless.rung_url(rung, query, FRESHNESS), "text/html")
    items: list[dict] = []
    if status is not None and 200 <= status < 300:
        try:
            items = web_search_keyless.parse_rung(rung, text, RESULTS_PER_PAGE)
        except Exception as exc:  # a parser crash is a parser break
            return Check(f"{rung}: {topic}", "rung", PARSER_BROKE, status, 0, f"parser raised {type(exc).__name__}")
    refs: dict[str, ThreadRef] = {}
    for item in items:
        ref = canonical_thread(str(item.get("url") or ""))
        if ref is None or ref.post_id in refs:
            continue
        ref.provenance.add("web")
        ref.title = reddit_discover._clean_title(str(item.get("title") or ""))
        ref.date = item.get("date") or None
        refs[ref.post_id] = ref
    state = classify_page(rung, status, text, len(refs), len(items))
    note = f"{len(items)} results, {len(refs)} reddit threads"
    if status is None:
        note = "no answer"
    elif state == DOWN and status == 200:
        note += " (results page parsed)"
    return Check(f"{rung}: {topic}", "rung", state, status, len(refs), note, list(refs.values()))


def check_hydration(topic: str, refs: list[ThreadRef], hydrate: HydrateFn) -> Optional[Check]:
    """The engine's hydration chain on the topic's discovered threads, or None
    when discovery found none to hydrate."""
    if not refs:
        return None
    result = hydrate(refs, topic=topic, depth="quick", comments=True)
    filled = sum(
        1 for item in result.items if item.get("engagement_source") in (ARCTIC, ARCTIC_PENDING)
    )
    comments = sum(len(item.get("top_comments") or []) for item in result.items)
    state = {"ok": OK, "unused": OK, "throttled": CHALLENGED}.get(result.arctic_state, DOWN)
    failures = getattr(result, "comment_failures", 0)
    throttles = getattr(result, "comment_throttles", 0)
    if state == OK and failures and not getattr(result, "comment_fills", 0):
        # Post lookups worked but every comment-tree request failed. All of
        # them slow-downs is a challenge; any other failure means the comments
        # endpoint is out. An empty tree is not a failure.
        state = CHALLENGED if throttles >= failures else DOWN
    if state == OK and filled == 0:
        # Discovery found recent threads but Arctic Shift hydrated none of
        # them (e.g. an ingestion stall returning empty data while old
        # KNOWN_THREAD_IDS still resolve). Treat total recent miss as down.
        state = DOWN
    note = f"{filled} of {len(refs)} threads from arctic, {comments} comments"
    if failures:
        note += f", {failures} comment requests failed ({throttles} throttled)"
    note += f"; {result.detail}"
    return Check(f"hydrate: {topic}", "hydrate", state, None, filled, note)


def check_known_ids(fetch: Fetch, ids: Iterable[str] = KNOWN_THREAD_IDS) -> Check:
    ids = list(ids)
    status, text = fetch(f"{reddit_arctic.API}?ids={','.join(ids)}", "application/json")
    name = "arctic: known ids"
    if status is None:
        return Check(name, "arctic", DOWN, None, 0, "no answer")
    if status in (422, 429):
        return Check(name, "arctic", CHALLENGED, status, 0, "archive asked to slow down")
    if status != 200:
        return Check(name, "arctic", DOWN, status, 0, f"HTTP {status}")
    try:
        data = json.loads(text or "")
    except ValueError:
        return Check(name, "arctic", PARSER_BROKE, status, 0, "not JSON")
    rows = data.get("data") if isinstance(data, dict) else None
    if not isinstance(rows, list):
        if isinstance(data, dict) and "slow down" in str(data.get("error") or "").lower():
            return Check(name, "arctic", CHALLENGED, status, 0, "archive asked to slow down")
        return Check(name, "arctic", PARSER_BROKE, status, 0, "no data list in the answer")
    found = {
        str(row.get("id")) for row in rows
        if isinstance(row, dict) and row.get("id") in ids and row.get("title")
    }
    if not found:
        return Check(name, "arctic", PARSER_BROKE, status, 0, f"0 of {len(ids)} known threads in the answer")
    return Check(name, "arctic", OK, status, len(found), f"{len(found)} of {len(ids)} known threads")


def read_state(path: Optional[Path]) -> Optional[dict[str, Any]]:
    if path is None or not path.exists():
        return None
    try:
        data = json.loads(path.read_text(encoding="utf-8"))
    except (OSError, ValueError):
        return None
    return data if isinstance(data, dict) else None


def write_state(path: Optional[Path], state: dict[str, Any]) -> None:
    if path is None:
        return
    path.parent.mkdir(parents=True, exist_ok=True)
    tmp = path.with_suffix(path.suffix + ".tmp")
    tmp.write_text(json.dumps(state, indent=2) + "\n", encoding="utf-8")
    os.replace(tmp, path)


def _parse_at(value: Any) -> Optional[datetime]:
    try:
        at = datetime.fromisoformat(str(value))
    except ValueError:
        return None
    return at if at.tzinfo is not None else at.replace(tzinfo=timezone.utc)


def _streak_start(previous: Optional[dict[str, Any]], now: datetime) -> Optional[datetime]:
    """When the no-rung-served streak the previous run was in began, or None
    when the previous run served (or is missing, unreadable or too old)."""
    if not previous or not previous.get("no_rung_served"):
        return None
    at = _parse_at(previous.get("at"))
    if at is None or not timedelta(0) <= now - at <= timedelta(hours=CONSECUTIVE_WINDOW_HOURS):
        return None
    return _parse_at(previous.get("no_serve_since")) or at


def evaluate(
    checks: list[Check], previous: Optional[dict[str, Any]], now: datetime,
) -> tuple[list[str], Optional[datetime]]:
    """``(failure reasons, start of the no-rung-served streak or None)``."""
    failures: list[str] = []
    for check in checks:
        if check.state == PARSER_BROKE:
            failures.append(f"{check.name} is parser-broke ({check.note})")
        elif check.kind in ("arctic", "hydrate") and check.state == DOWN:
            failures.append(f"{check.name}: Arctic hydration is down ({check.note})")
    rungs = [check for check in checks if check.kind == "rung"]
    no_rung_served = bool(rungs) and not any(check.state == OK for check in rungs)
    since = (_streak_start(previous, now) or now) if no_rung_served else None
    if rungs and all(check.state == DOWN for check in rungs):
        failures.append("every discovery rung is down")
    elif (
        since is not None
        and any(check.state == CHALLENGED for check in rungs)
        and now - since >= timedelta(hours=STREAK_FAIL_HOURS)
    ):
        failures.append(
            f"no discovery rung served since {since.isoformat(timespec='minutes')} "
            "(challenged two days running)"
        )
    return failures, since


def run(
    *,
    fetch: Fetch = http_fetch,
    hydrate: HydrateFn = reddit_hydrate.hydrate,
    topics: Iterable[str] = TOPICS,
    state_file: Optional[Path] = None,
    now: Optional[datetime] = None,
    sleep: Callable[[float], None] = time.sleep,
    pause: float = PAUSE_SECONDS,
) -> tuple[int, dict[str, Any]]:
    """Run every check; returns ``(exit code, report)``."""
    now = now or datetime.now(timezone.utc)
    previous = read_state(state_file)
    reddit_health.reset_run_state()
    web_search_keyless.reset_rung_health()
    checks: list[Check] = []
    for topic in topics:
        refs: dict[str, ThreadRef] = {}
        for rung in RUNGS:
            check = check_rung(rung, topic, fetch)
            checks.append(check)
            for ref in check.refs:
                refs.setdefault(ref.post_id, ref)
            sleep(pause)
        hydration = check_hydration(topic, list(refs.values()), hydrate)
        if hydration is not None:
            checks.append(hydration)
    checks.append(check_known_ids(fetch))
    failures, since = evaluate(checks, previous, now)
    report = {
        "at": now.isoformat(timespec="seconds"),
        "no_rung_served": since is not None,
        "no_serve_since": since.isoformat(timespec="seconds") if since else None,
        "failures": failures,
        "checks": [check.to_dict() for check in checks],
    }
    write_state(state_file, report)
    return (1 if failures else 0), report


def render(report: dict[str, Any]) -> str:
    lines = [
        f"Reddit canary {report['at']}",
        "",
        "| Check | State | HTTP | Results | Note |",
        "|---|---|---:|---:|---|",
    ]
    for check in report["checks"]:
        status = check["status"] if check["status"] is not None else "-"
        lines.append(f"| {check['name']} | {check['state']} | {status} | {check['results']} | {check['note']} |")
    lines.append("")
    if report["failures"]:
        lines.append("FAIL")
        lines.extend(f"- {reason}" for reason in report["failures"])
    else:
        lines.append("PASS")
    return "\n".join(lines) + "\n"


def main(argv: Optional[list[str]] = None) -> int:
    parser = argparse.ArgumentParser(description=__doc__.split("\n", 1)[0])
    parser.add_argument("--state-file", help="previous-run state, read then rewritten (JSON)")
    parser.add_argument("--report", help="also write the full report as JSON here")
    args = parser.parse_args(argv)
    clean_environment()
    state_file = Path(args.state_file) if args.state_file else None
    code, report = run(state_file=state_file)
    text = render(report)
    sys.stdout.write(text)
    if args.report:
        Path(args.report).parent.mkdir(parents=True, exist_ok=True)
        Path(args.report).write_text(json.dumps(report, indent=2) + "\n", encoding="utf-8")
    summary = os.environ.get("GITHUB_STEP_SUMMARY")
    if summary:
        with open(summary, "a", encoding="utf-8") as handle:
            handle.write(text)
    return code


if __name__ == "__main__":
    raise SystemExit(main())
```


---

## Inlined file: `scripts/setup-keychain.sh`

```bash
#!/bin/bash
# Store last30days API keys in the macOS Keychain.
#
# Keys are stored as generic passwords with service name `last30days-<KEY>`
# for the current user. The lib/env.py loader picks them up automatically as
# the lowest-priority credential source on Darwin.
#
# Usage:
#   ./setup-keychain.sh              # interactive: prompts for each key
#   ./setup-keychain.sh KEY [KEY..]  # prompt only for the listed keys
#   ./setup-keychain.sh --list       # list which last30days-* items exist
#   ./setup-keychain.sh --delete KEY # remove a stored key
#
# Existing values are shown as "(set)" and skipped unless --replace is passed.
# Skip any prompt with empty input.

set -euo pipefail

PREFIX="last30days-"
# Mirrors lib/env.py::KEYCHAIN_KEYS — kept in sync via
# tests/test_env_keychain.py::test_keychain_keys_match_setup_script.
ALL_KEYS=(
  OPENAI_API_KEY
  XAI_API_KEY
  GOOGLE_API_KEY
  GEMINI_API_KEY
  GOOGLE_GENAI_API_KEY
  SCRAPECREATORS_API_KEY
  APIFY_API_TOKEN
  AUTH_TOKEN
  CT0
  BSKY_HANDLE
  BSKY_APP_PASSWORD
  TRUTHSOCIAL_TOKEN
  BRAVE_API_KEY
  EXA_API_KEY
  SERPER_API_KEY
  OPENROUTER_API_KEY
  PERPLEXITY_API_KEY
  PARALLEL_API_KEY
  XQUIK_API_KEY
  XIAOHONGSHU_API_BASE
  GITHUB_TOKEN
  BRIGHTDATA_API_KEY
  X_BEARER_TOKEN
  DEEPLINE_API_KEY
)

if [[ "${OSTYPE:-}" != darwin* ]]; then
  echo "setup-keychain.sh requires macOS (security command). Got: ${OSTYPE:-}" >&2
  exit 1
fi

if [[ -x /usr/bin/security ]]; then
  SECURITY_BIN="/usr/bin/security"
else
  SECURITY_BIN="${LAST30DAYS_TEST_SECURITY_BIN:-/usr/bin/security}"
fi
if [[ "$SECURITY_BIN" != /* || ! -x "$SECURITY_BIN" ]]; then
  echo "security binary not found at ${SECURITY_BIN}" >&2
  exit 1
fi

matches_regex() {
  local LC_ALL=C
  local value="$1"
  local pattern="$2"
  [[ "$value" =~ $pattern ]]
}

USER_NAME="${USER:-}"
if [[ -z "$USER_NAME" && -x /usr/bin/id ]]; then
  USER_NAME="$(/usr/bin/id -un 2>/dev/null || true)"
fi
if [[ -z "$USER_NAME" ]]; then
  echo "Unable to determine current username (set USER)." >&2
  exit 1
fi
cntrl_re='[[:cntrl:]]'
if [[ "$USER_NAME" == *$'\n'* || "$USER_NAME" == *$'\r'* ]] || matches_regex "$USER_NAME" "$cntrl_re"; then
  echo "Invalid USER value." >&2
  exit 1
fi

is_valid_key() {
  local candidate="$1"
  local allowed
  for allowed in "${ALL_KEYS[@]}"; do
    if [[ "$candidate" == "$allowed" ]]; then
      return 0
    fi
  done
  return 1
}

hex_encode() {
  local LC_ALL=C
  local s="$1"
  local i ch n h out=""
  for (( i = 0; i < ${#s}; i++ )); do
    ch="${s:i:1}"
    printf -v n "%d" "'${ch}"
    printf -v h "%02x" $(( n & 0xff ))
    out+="${h}"
  done
  HEX_VALUE="${out}"
}

REPLACE=0
ACTION="prompt"
TARGETS=()

while [[ $# -gt 0 ]]; do
  case "$1" in
    --list) ACTION="list"; shift ;;
    --delete) ACTION="delete"; shift ;;
    --replace) REPLACE=1; shift ;;
    --help|-h) sed -n '2,/^$/p' "$0" | sed 's/^# //; s/^#//'; exit 0 ;;
    --) shift; if [[ $# -gt 0 ]]; then TARGETS+=("$@"); fi; break ;;
    -*) echo "unknown flag: $1" >&2; exit 2 ;;
    *) TARGETS+=("$1"); shift ;;
  esac
done

if [[ ${#TARGETS[@]} -gt 0 ]]; then
  for key in "${TARGETS[@]}"; do
    if ! is_valid_key "$key"; then
      echo "unknown or invalid key: $key" >&2
      exit 2
    fi
  done
fi

case "$ACTION" in
  list)
    echo "Stored last30days-* keychain items:"
    for key in "${ALL_KEYS[@]}"; do
      # Existence checks do not need to decrypt or return the password.
      if "$SECURITY_BIN" find-generic-password -a "$USER_NAME" -s "${PREFIX}${key}" >/dev/null 2>&1; then
        echo "  $key"
      fi
    done
    exit 0
    ;;
  delete)
    if [[ ${#TARGETS[@]} -eq 0 ]]; then
      echo "--delete needs at least one KEY name" >&2; exit 2
    fi
    for key in "${TARGETS[@]}"; do
      if "$SECURITY_BIN" delete-generic-password -a "$USER_NAME" -s "${PREFIX}${key}" >/dev/null 2>&1; then
        echo "deleted: $key"
      else
        echo "not found: $key"
      fi
    done
    exit 0
    ;;
esac

if [[ ${#TARGETS[@]} -eq 0 ]]; then
  TARGETS=("${ALL_KEYS[@]}")
fi

escaped_user="${USER_NAME//\\/\\\\}"
escaped_user="${escaped_user//\"/\\\"}"

added=0; skipped=0; replaced=0
for key in "${TARGETS[@]}"; do
  if "$SECURITY_BIN" find-generic-password -a "$USER_NAME" -s "${PREFIX}${key}" >/dev/null 2>&1; then
    existed=1
  else
    existed=0
  fi
  if [[ "$existed" -eq 1 && "$REPLACE" -eq 0 ]]; then
    printf "  %-28s (set, skipping — use --replace to overwrite)\n" "$key"
    skipped=$((skipped + 1))
    continue
  fi
  printf "  %-28s " "$key"
  value=""
  if ! IFS= read -rs value && [[ -z "$value" ]]; then
    echo
    skipped=$((skipped + 1))
    continue
  fi
  echo
  if [[ -z "$value" ]]; then
    skipped=$((skipped + 1))
    continue
  fi
  # Hex-encode in pure bash builtins and pipe via stdin to `security -i` so the
  # secret never enters argv or a bash-3.2 heredoc temp file in /tmp.
  HEX_VALUE=""
  hex_encode "$value"
  printf 'add-generic-password -U -a "%s" -s "%s" -X %s\n' \
    "$escaped_user" "${PREFIX}${key}" "$HEX_VALUE" | "$SECURITY_BIN" -i
  value=""
  HEX_VALUE=""
  if [[ "$existed" -eq 1 ]]; then
    replaced=$((replaced + 1))
  else
    added=$((added + 1))
  fi
done

echo
echo "Done. added=$added replaced=$replaced skipped=$skipped"
echo "Verify with: $0 --list"
```


---

## Inlined file: `scripts/setup-pass.sh`

```bash
#!/usr/bin/env bash
# Store last30days API keys in a pass(1) store.
#
# Keys are stored at pass path `last30days/<KEY>` (the Linux/Unix analog of the
# Keychain `last30days-<KEY>` convention). The lib/env.py loader picks them up
# automatically as a lowest-priority credential source wherever `pass` exists.
# Honors PASSWORD_STORE_DIR; override the path prefix with LAST30DAYS_PASS_PREFIX
# (must match what the loader uses).
#
# Usage:
#   ./setup-pass.sh              # interactive: prompts for each key
#   ./setup-pass.sh KEY [KEY..]  # prompt only for the listed keys
#   ./setup-pass.sh --list       # list which last30days/* entries exist
#   ./setup-pass.sh --delete KEY # remove a stored key
#
# Existing values are shown as "(set)" and skipped unless --replace is passed.
# Skip any prompt with empty input.

set -euo pipefail

PREFIX="${LAST30DAYS_PASS_PREFIX:-last30days/}"
STORE_DIR="${PASSWORD_STORE_DIR:-${HOME}/.password-store}"
# Mirrors lib/env.py::KEYCHAIN_KEYS — kept in sync via
# tests/test_env_pass.py::test_pass_keys_match_setup_script.
ALL_KEYS=(
  OPENAI_API_KEY
  XAI_API_KEY
  GOOGLE_API_KEY
  GEMINI_API_KEY
  GOOGLE_GENAI_API_KEY
  SCRAPECREATORS_API_KEY
  APIFY_API_TOKEN
  AUTH_TOKEN
  CT0
  BSKY_HANDLE
  BSKY_APP_PASSWORD
  TRUTHSOCIAL_TOKEN
  BRAVE_API_KEY
  EXA_API_KEY
  SERPER_API_KEY
  OPENROUTER_API_KEY
  PERPLEXITY_API_KEY
  PARALLEL_API_KEY
  XQUIK_API_KEY
  XIAOHONGSHU_API_BASE
  GITHUB_TOKEN
  BRIGHTDATA_API_KEY
  X_BEARER_TOKEN
  DEEPLINE_API_KEY
)

REPLACE=0
ACTION="prompt"
TARGETS=()

while [[ $# -gt 0 ]]; do
  case "$1" in
    --list) ACTION="list"; shift ;;
    --delete) ACTION="delete"; shift ;;
    --replace) REPLACE=1; shift ;;
    --help|-h) sed -n '2,/^$/p' "$0" | sed 's/^# //; s/^#//'; exit 0 ;;
    --) shift; if [[ $# -gt 0 ]]; then TARGETS+=("$@"); fi; break ;;
    -*) echo "unknown flag: $1" >&2; exit 2 ;;
    *) TARGETS+=("$1"); shift ;;
  esac
done

matches_regex() {
  local LC_ALL=C
  local value="$1"
  local pattern="$2"
  [[ "$value" =~ $pattern ]]
}

# Validate PREFIX: relative segments only (no leading '/', '-', or '.'; no '..'
# or hidden segments; no control chars or whitespace), used verbatim to match lib/env.py.
# Regexes live in variables because macOS Bash 3.2 rejects inline (...) in `=~`.
prefix_re='^[A-Za-z0-9_][A-Za-z0-9._-]*(/[A-Za-z0-9_][A-Za-z0-9._-]*)*/?$'
if [[ "$PREFIX" == *$'\n'* || "$PREFIX" == *$'\r'* ]] || ! matches_regex "$PREFIX" "$prefix_re"; then
  echo "invalid LAST30DAYS_PASS_PREFIX: must be a relative path prefix like 'last30days/'" >&2
  exit 2
fi

key_re='^[A-Z0-9_]+$'
is_valid_key() {
  local candidate="$1"
  local allowed
  if ! matches_regex "$candidate" "$key_re"; then
    return 1
  fi
  for allowed in "${ALL_KEYS[@]}"; do
    if [[ "$candidate" == "$allowed" ]]; then
      return 0
    fi
  done
  return 1
}

if [[ ${#TARGETS[@]} -gt 0 ]]; then
  for key in "${TARGETS[@]}"; do
    if ! is_valid_key "$key"; then
      echo "unknown or invalid key: $key" >&2
      exit 2
    fi
  done
fi

# Checked after flag parsing so `--help` works on a box without pass installed.
if ! command -v pass >/dev/null 2>&1; then
  echo "setup-pass.sh requires the pass(1) password manager (not found on PATH)." >&2
  exit 1
fi

case "$ACTION" in
  list)
    echo "Stored ${PREFIX}* pass entries:"
    for key in "${ALL_KEYS[@]}"; do
      if pass show -- "${PREFIX}${key}" >/dev/null 2>&1; then
        echo "  $key"
      fi
    done
    exit 0
    ;;
  delete)
    if [[ ${#TARGETS[@]} -eq 0 ]]; then
      echo "--delete needs at least one KEY name" >&2; exit 2
    fi
    for key in "${TARGETS[@]}"; do
      if pass rm -f -- "${PREFIX}${key}" >/dev/null 2>&1; then
        echo "deleted: $key"
      else
        echo "not found: $key"
      fi
    done
    exit 0
    ;;
esac

if [[ ${#TARGETS[@]} -eq 0 ]]; then
  TARGETS=("${ALL_KEYS[@]}")
fi

added=0; skipped=0; replaced=0
for key in "${TARGETS[@]}"; do
  # Existence must not depend on GPG decryption or a successful pinentry prompt.
  entry="${STORE_DIR}/${PREFIX}${key}.gpg"
  if [[ -e "${entry}" || -L "${entry}" ]]; then
    existing=1
  else
    existing=0
  fi
  if [[ "$existing" -eq 1 && "$REPLACE" -eq 0 ]]; then
    printf "  %-28s (set, skipping — use --replace to overwrite)\n" "$key"
    skipped=$((skipped + 1))
    continue
  fi
  printf "  %-28s " "$key"
  value=""
  if ! IFS= read -rs value && [[ -z "$value" ]]; then
    echo
    skipped=$((skipped + 1))
    continue
  fi
  echo
  if [[ -z "$value" ]]; then
    skipped=$((skipped + 1))
    continue
  fi
  # pass treats piped input as overwrite consent, even without --force.
  if [[ "${REPLACE}" -eq 0 && (-e "${entry}" || -L "${entry}") ]]; then
    printf "  %-28s (set while prompting, skipping — use --replace to overwrite)\n" "${key}"
    skipped=$((skipped + 1))
    continue
  fi
  # Don't let one failed insert (gpg misconfig, missing store key, disk) abort
  # the whole batch under `set -e`; report it and move on.
  insert_args=(-m)
  if [[ "${REPLACE}" -eq 1 ]]; then
    insert_args+=(-f)
  fi
  if ! printf '%s\n' "$value" | pass insert "${insert_args[@]}" -- "${PREFIX}${key}" >/dev/null; then
    echo "  failed: $key (pass insert error)" >&2
    skipped=$((skipped + 1))
    continue
  fi
  if [[ "$existing" -eq 1 ]]; then
    replaced=$((replaced + 1))
  else
    added=$((added + 1))
  fi
done

echo
echo "Done. added=$added replaced=$replaced skipped=$skipped"
echo "Verify with: $0 --list"
```


---

## Inlined file: `scripts/store.py`

```python
#!/usr/bin/env python3
"""SQLite research accumulator for last30days.

Stores topics, research runs, and findings with:
- WAL mode for safe concurrent access (cron + user)
- FTS5 full-text search with porter+unicode61 tokenizer
- URL-based dedup with engagement metric updates on re-sighting
- Lightweight schema migrations without external dependencies

Database location: ~/.local/share/last30days/research.db
"""

import argparse
import json
import math
import re
import sqlite3
import sys
from contextlib import contextmanager
from datetime import datetime, timedelta, timezone
from decimal import Decimal, InvalidOperation
from pathlib import Path
from typing import Any, Dict, Iterator, List, Optional

SCRIPT_DIR = Path(__file__).parent.resolve()
sys.path.insert(0, str(SCRIPT_DIR))

from lib import dedupe, entity_extract, schema
from lib.private_files import prepare_private_sqlite_files

DB_DIR = Path.home() / ".local" / "share" / "last30days"
DB_PATH = DB_DIR / "research.db"

# Allow override for testing
_db_override = None


def _get_db_path() -> Path:
    return _db_override or DB_PATH


@contextmanager
def scoped_db(db_path: Optional[Path]) -> Iterator[None]:
    """Route all store access inside the block to ``db_path``.

    ``None`` keeps the shared store. Scoped runs (``--save-dir``) use this so
    their findings land next to their briefs instead of leaking into the
    shared research.db that unscoped searches read.
    """
    global _db_override
    if db_path is None:
        yield
        return
    previous = _db_override
    _db_override = Path(db_path)
    try:
        yield
    finally:
        _db_override = previous


def ensure_private_db_files(db_path: Optional[Path] = None) -> Path:
    """Create/harden the research database and SQLite sidecars owner-only."""
    path = db_path or _get_db_path()
    path.parent.mkdir(parents=True, exist_ok=True)
    return prepare_private_sqlite_files(path, create=True)


SCHEMA_V1 = """
PRAGMA journal_mode=WAL;
PRAGMA synchronous=NORMAL;
PRAGMA cache_size=-64000;

CREATE TABLE IF NOT EXISTS schema_version (
    version INTEGER PRIMARY KEY,
    applied_at TEXT DEFAULT (datetime('now'))
);

CREATE TABLE IF NOT EXISTS topics (
    id INTEGER PRIMARY KEY,
    name TEXT UNIQUE NOT NULL,
    search_queries TEXT,
    schedule TEXT,
    enabled INTEGER DEFAULT 1,
    created_at TEXT DEFAULT (datetime('now')),
    updated_at TEXT DEFAULT (datetime('now'))
);

CREATE TABLE IF NOT EXISTS research_runs (
    id INTEGER PRIMARY KEY,
    topic_id INTEGER REFERENCES topics(id),
    run_date TEXT NOT NULL,
    source_mode TEXT,
    prompt_tokens INTEGER,
    completion_tokens INTEGER,
    token_cost REAL,
    duration_seconds REAL,
    status TEXT DEFAULT 'completed',
    error_message TEXT,
    findings_new INTEGER DEFAULT 0,
    findings_updated INTEGER DEFAULT 0,
    created_at TEXT DEFAULT (datetime('now'))
);

CREATE TABLE IF NOT EXISTS findings (
    id INTEGER PRIMARY KEY,
    run_id INTEGER REFERENCES research_runs(id),
    topic_id INTEGER REFERENCES topics(id),
    source TEXT NOT NULL,
    source_url TEXT UNIQUE,
    source_title TEXT,
    author TEXT,
    content TEXT,
    summary TEXT,
    engagement_score REAL,
    relevance_score REAL,
    first_seen TEXT DEFAULT (datetime('now')),
    last_seen TEXT DEFAULT (datetime('now')),
    sighting_count INTEGER DEFAULT 1,
    dismissed INTEGER DEFAULT 0
);

CREATE INDEX IF NOT EXISTS idx_findings_topic ON findings(topic_id, first_seen);
CREATE INDEX IF NOT EXISTS idx_findings_source ON findings(source, topic_id);
CREATE INDEX IF NOT EXISTS idx_findings_url ON findings(source_url);

CREATE VIRTUAL TABLE IF NOT EXISTS findings_fts USING fts5(
    content, summary, source_title, author,
    tokenize='porter unicode61',
    content='findings',
    content_rowid='id'
);

CREATE TRIGGER IF NOT EXISTS findings_ai AFTER INSERT ON findings BEGIN
    INSERT INTO findings_fts(rowid, content, summary, source_title, author)
    VALUES (new.id, new.content, new.summary, new.source_title, new.author);
END;

CREATE TRIGGER IF NOT EXISTS findings_ad AFTER DELETE ON findings BEGIN
    INSERT INTO findings_fts(findings_fts, rowid, content, summary, source_title, author)
    VALUES ('delete', old.id, old.content, old.summary, old.source_title, old.author);
END;

CREATE TRIGGER IF NOT EXISTS findings_au AFTER UPDATE ON findings BEGIN
    INSERT INTO findings_fts(findings_fts, rowid, content, summary, source_title, author)
    VALUES ('delete', old.id, old.content, old.summary, old.source_title, old.author);
    INSERT INTO findings_fts(rowid, content, summary, source_title, author)
    VALUES (new.id, new.content, new.summary, new.source_title, new.author);
END;

CREATE TABLE IF NOT EXISTS settings (
    key TEXT PRIMARY KEY,
    value TEXT,
    updated_at TEXT DEFAULT (datetime('now'))
);
"""

_DEFAULT_SETTINGS = {
    "daily_budget": "5.00",
    "delivery_channel": "",
    "delivery_mode": "announce",
    "briefing_format": "concise",
    "default_schedule": "0 8 * * *",
}

_UPDATABLE_RUN_COLUMNS = frozenset({
    "source_mode",
    "prompt_tokens",
    "completion_tokens",
    "token_cost",
    "cost_unknown",
    "duration_seconds",
    "status",
    "error_message",
    "findings_new",
    "findings_updated",
})
_RUN_ACCOUNTING_COLUMNS = frozenset({"token_cost", "cost_unknown"})

_UPDATABLE_FINDING_COLUMNS = frozenset({
    "source",
    "source_url",
    "source_title",
    "author",
    "content",
    "summary",
    "engagement_score",
    "relevance_score",
    "last_seen",
    "sighting_count",
    "dismissed",
})

# Future migrations keyed by version number
MIGRATIONS: Dict[int, str] = {
    2: """
CREATE TABLE IF NOT EXISTS finding_sightings (
    id INTEGER PRIMARY KEY,
    finding_id INTEGER NOT NULL REFERENCES findings(id) ON DELETE CASCADE,
    run_id INTEGER REFERENCES research_runs(id) ON DELETE CASCADE,
    topic_id INTEGER REFERENCES topics(id) ON DELETE CASCADE,
    source TEXT NOT NULL,
    source_url TEXT NOT NULL,
    source_title TEXT,
    engagement_score REAL,
    relevance_score REAL,
    seen_at TEXT DEFAULT (datetime('now')),
    UNIQUE(run_id, finding_id)
);

CREATE INDEX IF NOT EXISTS idx_finding_sightings_run
    ON finding_sightings(run_id, topic_id);
CREATE INDEX IF NOT EXISTS idx_finding_sightings_topic_seen
    ON finding_sightings(topic_id, seen_at);
CREATE INDEX IF NOT EXISTS idx_finding_sightings_url
    ON finding_sightings(source_url);
""",
    3: """
CREATE TABLE IF NOT EXISTS discovery_topics (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    normalized_name TEXT NOT NULL UNIQUE,
    entity_key TEXT,
    domain TEXT,
    first_surfaced TEXT NOT NULL,
    last_surfaced TEXT NOT NULL,
    surface_count INTEGER NOT NULL DEFAULT 1,
    status TEXT NOT NULL DEFAULT 'surfaced' CHECK(status IN ('surfaced','covered')),
    covered_at TEXT,
    last_run_ref TEXT
);

CREATE INDEX IF NOT EXISTS idx_discovery_topics_status_surfaced
    ON discovery_topics(status, last_surfaced);
""",
    4: """
ALTER TABLE research_runs ADD COLUMN cost_unknown INTEGER NOT NULL DEFAULT 1;
UPDATE research_runs SET cost_unknown = 0 WHERE token_cost > 0;
""",
    5: """
CREATE TABLE IF NOT EXISTS removed_run_usage (
    run_id INTEGER PRIMARY KEY,
    run_day TEXT,
    token_cost REAL,
    cost_unknown INTEGER NOT NULL
);

CREATE INDEX IF NOT EXISTS idx_removed_run_usage_day ON removed_run_usage(run_day);
""",
}


def _connect(db_path: Optional[Path] = None) -> sqlite3.Connection:
    """Open a connection with WAL mode and row factory."""
    path = ensure_private_db_files(db_path)
    conn = sqlite3.connect(str(path))
    conn.row_factory = sqlite3.Row
    conn.execute("PRAGMA journal_mode=WAL")
    conn.execute("PRAGMA synchronous=NORMAL")
    conn.execute("PRAGMA foreign_keys=ON")
    # WAL lets readers coexist with one writer, but two writers (cron + user)
    # still contend for the write lock. Default busy_timeout is 0, so the loser
    # raises "database is locked" instantly; wait instead.
    conn.execute("PRAGMA busy_timeout=5000")
    return conn


def init_db(db_path: Optional[Path] = None) -> Path:
    """Create database and tables if they don't exist. Returns the DB path."""
    path = db_path or _get_db_path()
    conn = _connect(path)
    try:
        conn.executescript(SCHEMA_V1)
        if not conn.execute("SELECT 1 FROM schema_version WHERE version = 1").fetchone():
            conn.execute("INSERT OR IGNORE INTO schema_version (version) VALUES (1)")
        existing_settings = {row["key"] for row in conn.execute("SELECT key FROM settings")}
        missing_defaults = [
            (key, value) for key, value in _DEFAULT_SETTINGS.items()
            if key not in existing_settings
        ]
        if missing_defaults:
            conn.executemany(
                "INSERT OR IGNORE INTO settings (key, value) VALUES (?, ?)",
                missing_defaults,
            )
        conn.commit()
        _run_migrations(conn)
        conn.commit()
        _backfill_owner_sightings(conn)
    finally:
        conn.close()

    return path


def _run_migrations(conn: sqlite3.Connection):
    """Apply pending schema migrations."""
    current = conn.execute("SELECT MAX(version) FROM schema_version").fetchone()[0] or 0
    if current >= max(MIGRATIONS, default=0):
        return
    conn.execute("BEGIN IMMEDIATE")
    try:
        current = conn.execute(
            "SELECT MAX(version) FROM schema_version"
        ).fetchone()[0] or 0
        for version in sorted(MIGRATIONS):
            if version <= current:
                continue
            # executescript commits before running; keep DDL and its marker atomic.
            statement = ""
            for character in MIGRATIONS[version]:
                statement += character
                if character == ";" and sqlite3.complete_statement(statement):
                    conn.execute(statement)
                    statement = ""
            if statement.strip():
                conn.execute(statement)
            conn.execute("INSERT INTO schema_version (version) VALUES (?)", (version,))
        conn.commit()
    except BaseException:
        conn.rollback()
        raise


def _backfill_owner_sightings(conn: sqlite3.Connection) -> None:
    """Preserve legacy first observations before aggregate ownership can change."""
    marker = "_topic_sightings_backfilled_v1"
    if conn.execute("SELECT 1 FROM settings WHERE key = ?", (marker,)).fetchone():
        return
    with conn:
        conn.execute("BEGIN IMMEDIATE")
        if conn.execute("SELECT 1 FROM settings WHERE key = ?", (marker,)).fetchone():
            return
        conn.execute(
            """INSERT INTO finding_sightings
               (finding_id, run_id, topic_id, source, source_url, source_title,
                engagement_score, relevance_score, seen_at)
               SELECT f.id, NULL, f.topic_id, f.source, COALESCE(f.source_url, ''),
                      f.source_title, f.engagement_score, f.relevance_score, f.first_seen
               FROM findings f
               WHERE f.topic_id IS NOT NULL AND f.first_seen IS NOT NULL
                 AND NOT EXISTS (
                     SELECT 1 FROM finding_sightings s
                     WHERE s.finding_id = f.id AND s.topic_id = f.topic_id
                       AND s.seen_at <= f.first_seen
                 )"""
        )
        conn.execute("INSERT INTO settings (key, value) VALUES (?, '1')", (marker,))


# --- Topics ---


# Ledger dates survive aggregate ownership reassignment; references are a legacy fallback.
_FINDING_TOPICS_SQL = """
SELECT finding_id, topic_id,
       COALESCE(MIN(sighting_seen), MIN(legacy_first_seen)) AS first_seen
FROM (
    SELECT id AS finding_id, topic_id, NULL AS sighting_seen, first_seen AS legacy_first_seen
    FROM findings WHERE topic_id IS NOT NULL
    UNION ALL
    SELECT finding_id, topic_id, seen_at, NULL
    FROM finding_sightings WHERE topic_id IS NOT NULL
    UNION ALL
    SELECT f.id, r.topic_id, NULL, r.run_date FROM findings f
    JOIN research_runs r ON r.id = f.run_id WHERE r.topic_id IS NOT NULL
)
GROUP BY finding_id, topic_id
"""


def add_topic(
    name: str,
    search_queries: Optional[List[str]] = None,
    schedule: str = "0 8 * * *",
    *,
    update_existing: bool = True,
) -> Dict[str, Any]:
    """Add a topic, optionally preserving an existing topic's configuration."""
    init_db()
    conn = _connect()
    try:
        queries_json = json.dumps(search_queries) if search_queries else None
        conn.execute(
            """INSERT INTO topics (name, search_queries, schedule)
               VALUES (?, ?, ?)
               ON CONFLICT(name) DO UPDATE SET
                   search_queries = excluded.search_queries,
                   schedule = excluded.schedule,
                   updated_at = datetime('now')
               WHERE ?""",
            (name, queries_json, schedule, update_existing),
        )
        conn.commit()
        row = conn.execute(
            "SELECT * FROM topics WHERE name = ?", (name,)
        ).fetchone()
        return dict(row)
    finally:
        conn.close()


def remove_topic(name: str) -> bool:
    """Remove a topic from the watchlist. Returns True if found."""
    init_db()
    conn = _connect()
    try:
        conn.execute("BEGIN IMMEDIATE")
        row = conn.execute(
            "SELECT id FROM topics WHERE name = ?", (name,)
        ).fetchone()
        if not row:
            return False
        topic_id = row["id"]
        findings = conn.execute(
            f"""WITH memberships AS ({_FINDING_TOPICS_SQL})
                SELECT f.id, f.topic_id, f.run_id, r.topic_id AS run_topic_id,
                       (SELECT MIN(m.topic_id) FROM memberships m
                        WHERE m.finding_id = f.id AND m.topic_id != ?) AS survivor
                FROM findings f
                LEFT JOIN research_runs r ON r.id = f.run_id
                WHERE f.id IN (SELECT finding_id FROM memberships WHERE topic_id = ?)""",
            (topic_id, topic_id),
        ).fetchall()
        for finding in findings:
            if finding["survivor"] is None:
                conn.execute("DELETE FROM findings WHERE id = ?", (finding["id"],))
                continue
            owner_id = finding["topic_id"]
            if owner_id == topic_id:
                owner_id = finding["survivor"]
            run_id = finding["run_id"]
            if finding["run_topic_id"] == topic_id:
                surviving_run = conn.execute(
                    """SELECT s.run_id FROM finding_sightings s
                       JOIN research_runs r ON r.id = s.run_id
                       WHERE s.finding_id = ? AND s.topic_id != ? AND r.topic_id != ?
                       ORDER BY s.seen_at DESC, s.id DESC LIMIT 1""",
                    (finding["id"], topic_id, topic_id),
                ).fetchone()
                run_id = surviving_run["run_id"] if surviving_run else None
            conn.execute(
                "UPDATE findings SET topic_id = ?, run_id = ? WHERE id = ?",
                (owner_id, run_id, finding["id"]),
            )
        conn.execute(
            """INSERT INTO removed_run_usage (run_id, run_day, token_cost, cost_unknown)
               SELECT id, date(run_date), token_cost, cost_unknown
               FROM research_runs WHERE topic_id = ?""",
            (topic_id,),
        )
        conn.execute("DELETE FROM research_runs WHERE topic_id = ?", (topic_id,))
        conn.execute("DELETE FROM topics WHERE id = ?", (topic_id,))
        conn.commit()
        return True
    finally:
        conn.close()


def list_topics() -> List[Dict[str, Any]]:
    """List all topics with stats."""
    init_db()
    conn = _connect()
    try:
        rows = conn.execute(
            f"""WITH memberships AS ({_FINDING_TOPICS_SQL})
               SELECT t.*,
                      (SELECT COUNT(*) FROM memberships WHERE topic_id = t.id) as finding_count,
                      (SELECT MAX(run_date) FROM research_runs WHERE topic_id = t.id) as last_run,
                      (SELECT status FROM research_runs WHERE topic_id = t.id
                       ORDER BY created_at DESC LIMIT 1) as last_status
               FROM topics t
               ORDER BY t.name"""
        ).fetchall()
        return [dict(r) for r in rows]
    finally:
        conn.close()


def get_topic(name: str) -> Optional[Dict[str, Any]]:
    """Get a topic by name."""
    init_db()
    conn = _connect()
    try:
        row = conn.execute(
            "SELECT * FROM topics WHERE name = ?", (name,)
        ).fetchone()
        return dict(row) if row else None
    finally:
        conn.close()


# --- Research Runs ---


def record_run(
    topic_id: int,
    source_mode: str = "both",
    status: str = "completed",
    error_message: Optional[str] = None,
    duration_seconds: float = 0,
    prompt_tokens: int = 0,
    completion_tokens: int = 0,
    token_cost: Optional[float] = None,
) -> int:
    """Record a research run. Returns the run ID."""
    conn = _connect()
    try:
        # A worker can flush its usage journal after topic deletion. Retain the
        # identity across both tables so a late update cannot hit a newer run.
        cursor = conn.execute(
            """INSERT INTO research_runs
               (id, topic_id, run_date, source_mode, status, error_message,
                duration_seconds, prompt_tokens, completion_tokens, token_cost, cost_unknown)
               VALUES (
                   max(coalesce((SELECT max(id) FROM research_runs), 0),
                       coalesce((SELECT max(run_id) FROM removed_run_usage), 0)) + 1,
                   ?, datetime('now'), ?, ?, ?, ?, ?, ?, ?, ?
               )""",
            (
                topic_id, source_mode, status, error_message,
                duration_seconds, prompt_tokens, completion_tokens, token_cost,
                int(token_cost is None),
            ),
        )
        conn.commit()
        return cursor.lastrowid
    finally:
        conn.close()


def update_run(run_id: int, **kwargs):
    """Update a research run's fields."""
    conn = _connect()
    try:
        invalid_columns = sorted(set(kwargs) - _UPDATABLE_RUN_COLUMNS)
        if invalid_columns:
            raise ValueError(
                f"Invalid run update fields: {', '.join(invalid_columns)}"
            )
        sets = ", ".join(f"{k} = ?" for k in kwargs)
        values = list(kwargs.values()) + [run_id]
        updated = conn.execute(f"UPDATE research_runs SET {sets} WHERE id = ?", values)
        if updated.rowcount == 0:
            usage = {key: value for key, value in kwargs.items() if key in _RUN_ACCOUNTING_COLUMNS}
            if usage:
                sets = ", ".join(f"{key} = ?" for key in usage)
                conn.execute(
                    f"UPDATE removed_run_usage SET {sets} WHERE run_id = ?",
                    [*usage.values(), run_id],
                )
        conn.commit()
    finally:
        conn.close()


def get_latest_completed_runs(topic_id: int, limit: int = 2) -> List[Dict[str, Any]]:
    """Return newest completed runs for a topic."""
    conn = _connect()
    try:
        rows = conn.execute(
            """SELECT * FROM research_runs
               WHERE topic_id = ? AND status = 'completed'
               ORDER BY datetime(run_date) DESC, id DESC
               LIMIT ?""",
            (topic_id, limit),
        ).fetchall()
        return [dict(r) for r in rows]
    finally:
        conn.close()


# --- Findings ---


_SUPPORTS_RETURNING = sqlite3.sqlite_version_info >= (3, 35, 0)


def _merge_finding_scores(target: Dict[str, Any], incoming: Dict[str, Any]) -> None:
    """Keep the higher engagement and relevance scores when collapsing duplicate URLs."""
    prev_eng = target.get("engagement_score") or 0
    new_eng = incoming.get("engagement_score") or 0
    if new_eng > prev_eng:
        target["engagement_score"] = new_eng
    prev_rel = target.get("relevance_score") or 0
    new_rel = incoming.get("relevance_score") or 0
    if new_rel > prev_rel:
        target["relevance_score"] = new_rel


def store_findings(
    run_id: int,
    topic_id: int,
    findings: List[Dict[str, Any]],
) -> Dict[str, int]:
    """Store findings with URL-based dedup. Returns counts of new/updated."""
    # Collect findings that have a URL, preserving first-seen order while
    # collapsing same-batch duplicate URLs so one run never self-conflicts on
    # source_url or double-increments sighting_count.
    by_url: Dict[str, Dict[str, Any]] = {}
    for f in findings:
        url = f.get("source_url") or f.get("url")
        if not url:
            continue
        existing_in_batch = by_url.get(url)
        if existing_in_batch is None:
            by_url[url] = dict(f)
        else:
            _merge_finding_scores(existing_in_batch, f)
    with_urls: List[tuple[str, Dict[str, Any]]] = list(by_url.items())

    if not with_urls:
        conn = _connect()
        try:
            conn.execute(
                "UPDATE research_runs SET findings_new = 0, findings_updated = 0 WHERE id = ?",
                (run_id,),
            )
            conn.commit()
        finally:
            conn.close()
        return {"new": 0, "updated": 0}

    conn = _connect()
    try:
        conn.execute("BEGIN IMMEDIATE")
        upsert_sql = """INSERT INTO findings
               (run_id, topic_id, source, source_url, source_title,
                author, content, summary, engagement_score, relevance_score)
               VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
               ON CONFLICT(source_url) DO UPDATE SET
                   last_seen = datetime('now'),
                   sighting_count = max(coalesce(sighting_count, 1), 1) + 1,
                   engagement_score = max(
                       coalesce(engagement_score, 0), excluded.engagement_score),
                   run_id = excluded.run_id"""
        upsert_rows = [
            (
                run_id,
                topic_id,
                f.get("source", "unknown"),
                url,
                f.get("source_title") or f.get("title", ""),
                f.get("author", ""),
                f.get("content") or f.get("text", ""),
                f.get("summary", ""),
                f.get("engagement_score") or 0,
                f.get("relevance_score", 0),
            )
            for url, f in with_urls
        ]
        if _SUPPORTS_RETURNING:
            new_count = 0
            updated_count = 0
            rows_by_url: Dict[str, sqlite3.Row] = {}
            returning_sql = f"{upsert_sql} RETURNING id, source_url, sighting_count"
            for params in upsert_rows:
                row = conn.execute(returning_sql, params).fetchone()
                rows_by_url[params[3]] = row
                if row["sighting_count"] == 1:
                    new_count += 1
                else:
                    updated_count += 1
            _record_sightings(conn, run_id, topic_id, with_urls, rows_by_url)
        else:
            # SQLite < 3.35 fallback: BEGIN IMMEDIATE prevents concurrent
            # inserts or deletes between this lookup and the upsert.
            urls = [url for url, _ in with_urls]
            placeholders = ",".join("?" for _ in urls)
            existing_urls = {
                row["source_url"]
                for row in conn.execute(
                    f"SELECT source_url FROM findings WHERE source_url IN ({placeholders})",
                    urls,
                ).fetchall()
            }
            unique_new = len(set(urls) - existing_urls)
            new_count = unique_new
            updated_count = len(with_urls) - unique_new
            conn.executemany(upsert_sql, upsert_rows)
            _record_sightings(conn, run_id, topic_id, with_urls)
        conn.execute(
            "UPDATE research_runs SET findings_new = ?, findings_updated = ? WHERE id = ?",
            (new_count, updated_count, run_id),
        )
        conn.commit()
    except sqlite3.IntegrityError as exc:
        if conn.in_transaction:
            conn.rollback()
        if exc.sqlite_errorcode != sqlite3.SQLITE_CONSTRAINT_FOREIGNKEY:
            raise
        if conn.execute("SELECT 1 FROM removed_run_usage WHERE run_id = ?", (run_id,)).fetchone():
            return {"new": 0, "updated": 0}
        raise
    except BaseException:
        if conn.in_transaction:
            conn.rollback()
        raise
    finally:
        conn.close()

    return {"new": new_count, "updated": updated_count}


def _record_sightings(
    conn: sqlite3.Connection,
    run_id: int,
    topic_id: int,
    findings_with_urls: List[tuple[str, Dict[str, Any]]],
    existing_by_url: Optional[Dict[str, sqlite3.Row]] = None,
) -> None:
    """Record the findings observed during this run.

    The aggregate findings table keeps one row per URL and updates that row on
    re-sighting. This ledger preserves the run/topic membership needed for
    watchlist deltas and dossiers.
    """
    if not findings_with_urls:
        return

    by_url = {url: finding for url, finding in findings_with_urls}
    rows_by_url = dict(existing_by_url or {})

    missing_urls = [url for url in by_url if url not in rows_by_url]
    if missing_urls:
        placeholders = ",".join("?" for _ in missing_urls)
        rows = conn.execute(
            f"SELECT id, source_url FROM findings WHERE source_url IN ({placeholders})",
            missing_urls,
        ).fetchall()
        rows_by_url.update({row["source_url"]: row for row in rows})

    sighting_rows = []
    for url, finding in by_url.items():
        row = rows_by_url.get(url)
        if row is None:
            continue
        sighting_rows.append((
            row["id"],
            run_id,
            topic_id,
            finding.get("source", "unknown"),
            url,
            finding.get("source_title") or finding.get("title", ""),
            finding.get("engagement_score") if finding.get("engagement_score") is not None else 0,
            finding.get("relevance_score") if finding.get("relevance_score") is not None else 0,
        ))

    if not sighting_rows:
        return

    conn.executemany(
        """INSERT INTO finding_sightings
           (finding_id, run_id, topic_id, source, source_url, source_title,
            engagement_score, relevance_score)
           VALUES (?, ?, ?, ?, ?, ?, ?, ?)
           ON CONFLICT(run_id, finding_id) DO UPDATE SET
             topic_id = excluded.topic_id,
             source = excluded.source,
             source_url = excluded.source_url,
             source_title = excluded.source_title,
             engagement_score = excluded.engagement_score,
             relevance_score = excluded.relevance_score""",
        sighting_rows,
    )


def get_sightings_for_run(topic_id: int, run_id: int) -> List[Dict[str, Any]]:
    """Return findings observed for a topic during a specific run."""
    conn = _connect()
    try:
        rows = conn.execute(
            """SELECT * FROM finding_sightings
               WHERE topic_id = ? AND run_id = ?
               ORDER BY id""",
            (topic_id, run_id),
        ).fetchall()
        return [dict(r) for r in rows]
    finally:
        conn.close()


def compute_topic_delta(topic_id: int) -> Dict[str, Any]:
    """Compare the latest completed watchlist run with the previous run."""
    runs = get_latest_completed_runs(topic_id, limit=2)
    topic = _get_topic_by_id(topic_id)
    topic_name = topic["name"] if topic else str(topic_id)
    if len(runs) < 2:
        return {
            "topic": topic_name,
            "status": "insufficient_history",
            "message": "Need at least two completed runs to compute a delta.",
        }

    current_run, previous_run = runs[0], runs[1]
    current = _sightings_by_url(get_sightings_for_run(topic_id, current_run["id"]))
    previous = _sightings_by_url(get_sightings_for_run(topic_id, previous_run["id"]))

    current_urls = set(current)
    previous_urls = set(previous)
    new_urls = sorted(current_urls - previous_urls)
    continued_urls = sorted(current_urls & previous_urls)
    dropped_urls = sorted(previous_urls - current_urls)

    findings = {
        "new": [current[url] for url in new_urls],
        "continued": [current[url] for url in continued_urls],
        "dropped": [previous[url] for url in dropped_urls],
    }

    return {
        "topic": topic_name,
        "status": "ok",
        "current_run_id": current_run["id"],
        "previous_run_id": previous_run["id"],
        "new": len(new_urls),
        "continued": len(continued_urls),
        "dropped": len(dropped_urls),
        "sources": _delta_source_counts(findings),
        "findings": findings,
    }


def _get_topic_by_id(topic_id: int) -> Optional[Dict[str, Any]]:
    conn = _connect()
    try:
        row = conn.execute("SELECT * FROM topics WHERE id = ?", (topic_id,)).fetchone()
        return dict(row) if row else None
    finally:
        conn.close()


def _sightings_by_url(sightings: List[Dict[str, Any]]) -> Dict[str, Dict[str, Any]]:
    """Index sightings by stable URL identity for run-to-run delta comparisons.

    URL-less sightings are intentionally excluded because there is no stable
    cross-run identity to classify them as new, continued, or dropped.
    """
    return {
        sighting["source_url"]: sighting
        for sighting in sightings
        if sighting.get("source_url")
    }


def _delta_source_counts(
    findings: Dict[str, List[Dict[str, Any]]]
) -> Dict[str, Dict[str, int]]:
    sources = sorted({
        finding.get("source") or "unknown"
        for group in findings.values()
        for finding in group
    })
    counts = {
        source: {"new": 0, "continued": 0, "dropped": 0}
        for source in sources
    }
    for group_name, group in findings.items():
        for finding in group:
            source = finding.get("source") or "unknown"
            counts[source][group_name] += 1
    return counts


def get_new_findings(
    topic_id: int,
    since: Optional[str] = None,
    before: Optional[str] = None,
) -> List[Dict[str, Any]]:
    """Get findings by their first observation for this topic within the date bounds."""
    conn = _connect()
    try:
        date_filter = ""
        parameters: List[Any] = [topic_id]
        if since:
            date_filter += " AND m.first_seen >= ?"
            parameters.append(since)
        if before:
            date_filter += " AND m.first_seen < ?"
            parameters.append(before)
        rows = conn.execute(
            f"""WITH memberships AS ({_FINDING_TOPICS_SQL})
                SELECT f.*, m.first_seen AS topic_first_seen FROM findings f
                JOIN memberships m ON m.finding_id = f.id
                WHERE m.topic_id = ? AND f.dismissed = 0{date_filter}
                ORDER BY m.first_seen DESC""",
            parameters,
        ).fetchall()
        findings = [dict(r) for r in rows]
        for finding in findings:
            finding["first_seen"] = finding.pop("topic_first_seen")
        return findings
    finally:
        conn.close()


_FTS_TOKEN = re.compile(r"[^\W_]+", re.UNICODE)


def _fts_query_expression(query: str) -> str:
    """Build a literal FTS5 AND-query expression from arbitrary user text."""
    if not isinstance(query, str):
        return ""
    tokens = _FTS_TOKEN.findall(query)
    return " AND ".join(f'"{token.replace(chr(34), chr(34) * 2)}"' for token in tokens)


def search_findings(query: str, limit: int = 20) -> List[Dict[str, Any]]:
    """FTS5 search across all findings with BM25 ranking."""
    expression = _fts_query_expression(query)
    if not expression or limit <= 0:
        return []
    conn = _connect()
    try:
        rows = conn.execute(
            """SELECT f.*, bm25(findings_fts) as rank, t.name as topic_name
               FROM findings_fts
               JOIN findings f ON f.id = findings_fts.rowid
               LEFT JOIN topics t ON t.id = f.topic_id
               WHERE findings_fts MATCH ? AND f.dismissed = 0
               ORDER BY rank
               LIMIT ?""",
            (expression, limit),
        ).fetchall()
        return [dict(r) for r in rows]
    except sqlite3.OperationalError:
        return []
    finally:
        conn.close()


def update_finding(finding_id: int, **kwargs):
    """Update a finding's fields."""
    conn = _connect()
    try:
        invalid_columns = sorted(set(kwargs) - _UPDATABLE_FINDING_COLUMNS)
        if invalid_columns:
            raise ValueError(
                f"Invalid finding update fields: {', '.join(invalid_columns)}"
            )
        sets = ", ".join(f"{k} = ?" for k in kwargs)
        values = list(kwargs.values()) + [finding_id]
        conn.execute(f"UPDATE findings SET {sets} WHERE id = ?", values)
        conn.commit()
    finally:
        conn.close()


def delete_finding(finding_id: int):
    """Delete a finding."""
    conn = _connect()
    try:
        conn.execute("DELETE FROM findings WHERE id = ?", (finding_id,))
        conn.commit()
    finally:
        conn.close()


def dismiss_finding(finding_id: int):
    """Mark a finding as dismissed."""
    update_finding(finding_id, dismissed=1)


# --- Discovery topic queue ---

# Conservative floor for fuzzy queue matching (overlap coefficient of entity
# tokens via entity_extract.entity_overlap). Tunable: raise toward 1.0 for
# stricter matching, lower for looser. Matching is annotate-only - a fuzzy
# match stamps prior-surfacing context onto an incoming topic but NEVER merges
# queue rows, so a too-loose threshold can mislabel a card yet never lose data.
DISCOVERY_QUEUE_OVERLAP_THRESHOLD = 0.6


def _normalize_discovery_name(name: str) -> str:
    """Queue identity: lowercased, punctuation-stripped, whitespace-collapsed
    (thin alias for dedupe.normalize_text)."""
    return dedupe.normalize_text(name)


def _discovery_entity_key(name: str) -> str:
    """Sorted joined significant tokens, computed once at write time."""
    return " ".join(sorted(entity_extract.extract_text_entities(name)))


def _discovery_anchor_entities(name: str) -> set[str]:
    """Anchor tokens for fuzzy matching: capitalized, all-caps, or
    digit-bearing words minus stopwords (product/person/version anchors).

    Generic lowercase words ("chat", "templates") are excluded so two angles
    on the same subject ("Gemma 4 chat templates" / "Gemma 4 tool calling
    fixes") cross-match while different subjects sharing filler words don't.
    """
    anchors = set()
    for word in re.sub(r"[^\w\s]", " ", name).split():
        lower = word.casefold()
        if lower in entity_extract.ENTITY_STOPWORDS:
            continue
        if entity_extract.has_anchor_signal(word):
            anchors.add(lower)
    return anchors


def record_discovery_surfacing(
    name: str,
    domain: str = "",
    run_ref: str = "",
    as_of: str = "",
    inherit_covered_at: Optional[str] = None,
) -> Dict[str, Any]:
    """Upsert a queue row by normalized name.

    A fresh topic inserts with surface_count 1; re-surfacing the same
    normalized name increments the count and refreshes last_surfaced and
    last_run_ref (first_surfaced never changes). Returns the resulting row.

    A resurfacing with a blank domain (e.g. a global-trending sweep with no
    domain) never blanks a domain recorded by an earlier, domain-scoped
    surfacing - the stored domain only changes when the incoming domain is
    non-empty. ``domain`` is normalized to "" here (never NULL bound) so the
    column's storage convention stays consistent regardless of whether a
    caller passes "" or None.

    ``inherit_covered_at`` makes a FRESH row be born covered (status
    'covered', covered_at set to the given date). Callers pass it when this
    name fuzzy-matched an already-covered prior row, so a user's covered
    mark survives judge naming drift instead of forking into a fresh
    uncovered row. An existing row's status/covered_at are never modified
    by this function - the ON CONFLICT path deliberately ignores it.

    Idempotency guard: when the existing row's last_run_ref already equals
    this call's (non-blank) run_ref, the surfacing was ALREADY counted by
    this run identity - a retry (e.g. a --finalize re-run with a corrected
    angles file) returns the row unchanged instead of double-counting.
    Blank run_refs never guard, so callers without a run identity keep the
    every-call-increments behavior.
    """
    init_db()
    domain = domain or ""
    normalized = _normalize_discovery_name(name)
    entity_key = _discovery_entity_key(name)
    status = "covered" if inherit_covered_at else "surfaced"
    conn = _connect()
    try:
        if run_ref:
            existing = conn.execute(
                "SELECT * FROM discovery_topics WHERE normalized_name = ?",
                (normalized,),
            ).fetchone()
            if existing is not None and existing["last_run_ref"] == run_ref:
                return dict(existing)
        conn.execute(
            """INSERT INTO discovery_topics
               (name, normalized_name, entity_key, domain, first_surfaced,
                last_surfaced, surface_count, last_run_ref, status, covered_at)
               VALUES (?, ?, ?, ?, ?, ?, 1, ?, ?, ?)
               ON CONFLICT(normalized_name) DO UPDATE SET
                   surface_count = surface_count + 1,
                   last_surfaced = excluded.last_surfaced,
                   last_run_ref = excluded.last_run_ref,
                   domain = CASE WHEN excluded.domain <> '' THEN excluded.domain ELSE domain END""",
            (name, normalized, entity_key, domain, as_of, as_of, run_ref, status, inherit_covered_at),
        )
        conn.commit()
        row = conn.execute(
            "SELECT * FROM discovery_topics WHERE normalized_name = ?",
            (normalized,),
        ).fetchone()
        return dict(row)
    finally:
        conn.close()


def match_discovery_topic(name: str) -> Optional[Dict[str, Any]]:
    """Find the queue row a topic name refers to, or None.

    Exact normalized-name match wins; otherwise the best entity-overlap match
    at or above DISCOVERY_QUEUE_OVERLAP_THRESHOLD. Overlap is the better of
    the full entity_key token overlap and the anchor-token overlap (see
    _discovery_anchor_entities) - full-token overlap alone dilutes the subject
    anchor with generic words, so same-subject near-duplicates would never
    clear a conservative floor. Matching NEVER merges rows: a fuzzy match only
    annotates the incoming topic with the prior row's context.
    """
    init_db()
    normalized = _normalize_discovery_name(name)
    conn = _connect()
    try:
        row = conn.execute(
            "SELECT * FROM discovery_topics WHERE normalized_name = ?",
            (normalized,),
        ).fetchone()
        if row:
            return dict(row)

        entities = entity_extract.extract_text_entities(name)
        anchors = _discovery_anchor_entities(name)
        if not entities and not anchors:
            return None
        best: Optional[sqlite3.Row] = None
        best_overlap = 0.0
        for candidate in conn.execute("SELECT * FROM discovery_topics").fetchall():
            candidate_entities = set((candidate["entity_key"] or "").split())
            overlap = max(
                entity_extract.entity_overlap(entities, candidate_entities),
                entity_extract.entity_overlap(
                    anchors, _discovery_anchor_entities(candidate["name"])
                ),
            )
            if overlap > best_overlap:
                best, best_overlap = candidate, overlap
        if best is not None and best_overlap >= DISCOVERY_QUEUE_OVERLAP_THRESHOLD:
            return dict(best)
        return None
    finally:
        conn.close()


def list_discovery_queue(status: Optional[str] = None) -> List[Dict[str, Any]]:
    """List queue rows, newest surfacing first, optionally filtered by status."""
    init_db()
    conn = _connect()
    try:
        if status:
            rows = conn.execute(
                """SELECT * FROM discovery_topics WHERE status = ?
                   ORDER BY last_surfaced DESC, id DESC""",
                (status,),
            ).fetchall()
        else:
            rows = conn.execute(
                "SELECT * FROM discovery_topics ORDER BY last_surfaced DESC, id DESC"
            ).fetchall()
        return [dict(r) for r in rows]
    finally:
        conn.close()


def mark_discovery_covered(name: str, as_of: str) -> Optional[Dict[str, Any]]:
    """Mark a queued topic covered by EXACT normalized name.

    Returns the updated row, or None when no row matches - callers must error
    loudly on None, never silently no-op. Fuzzy matching is deliberately not
    offered here: covering mutates state, so it demands the exact name.
    """
    init_db()
    normalized = _normalize_discovery_name(name)
    conn = _connect()
    try:
        cursor = conn.execute(
            """UPDATE discovery_topics
               SET status = 'covered', covered_at = ?
               WHERE normalized_name = ?""",
            (as_of, normalized),
        )
        conn.commit()
        if cursor.rowcount == 0:
            return None
        row = conn.execute(
            "SELECT * FROM discovery_topics WHERE normalized_name = ?",
            (normalized,),
        ).fetchone()
        return dict(row)
    finally:
        conn.close()


# --- Cost Tracking ---


def get_daily_usage(date: Optional[str] = None) -> tuple[float, int]:
    """Get the known cost and count of unknown-cost runs for one UTC day."""
    conn = _connect()
    try:
        date = date or datetime.now(timezone.utc).strftime("%Y-%m-%d")
        row = conn.execute(
            """SELECT coalesce(sum(token_cost), 0), coalesce(sum(cost_unknown = 1), 0)
               FROM (
                   SELECT token_cost, cost_unknown FROM research_runs WHERE date(run_date) = date(?1)
                   UNION ALL
                   SELECT token_cost, cost_unknown FROM removed_run_usage WHERE run_day = date(?1)
               )""",
            (date,),
        ).fetchone()
        return row[0], row[1]
    finally:
        conn.close()


def get_daily_cost(date: Optional[str] = None) -> float:
    """Get total token cost for a given day (default: today)."""
    return get_daily_usage(date)[0]


def get_daily_unknown_cost_runs(date: Optional[str] = None) -> int:
    return get_daily_usage(date)[1]


# --- Settings ---


def get_setting(key: str, default: Optional[str] = None) -> Optional[str]:
    """Get a setting value."""
    init_db()
    conn = _connect()
    try:
        row = conn.execute(
            "SELECT value FROM settings WHERE key = ?", (key,)
        ).fetchone()
        return row["value"] if row else default
    finally:
        conn.close()


def set_setting(key: str, value: str):
    """Set a setting value."""
    init_db()
    conn = _connect()
    try:
        conn.execute(
            """INSERT INTO settings (key, value, updated_at)
               VALUES (?, ?, datetime('now'))
               ON CONFLICT(key) DO UPDATE SET
                   value = excluded.value,
                   updated_at = datetime('now')""",
            (key, value),
        )
        conn.commit()
    finally:
        conn.close()


def parse_budget(raw: object) -> float:
    """Parse and validate a finite non-negative daily budget value."""
    if isinstance(raw, bool) or raw is None:
        raise ValueError(f"Invalid daily_budget value: {raw!r}")
    if isinstance(raw, str):
        text = raw.strip()
        if not text:
            raise ValueError("Invalid daily_budget value: empty")
        try:
            dec = Decimal(text)
        except InvalidOperation as exc:
            raise ValueError(f"Invalid daily_budget value: {raw!r}") from exc
        if not dec.is_finite() or dec < 0:
            raise ValueError(
                f"Invalid daily_budget value: {raw!r} (must be a finite number >= 0)"
            )
        try:
            value = float(dec)
        except OverflowError as exc:
            raise ValueError(f"Invalid daily_budget value: {raw!r} (overflow)") from exc
    elif isinstance(raw, (int, float)):
        if raw < 0:
            raise ValueError(
                f"Invalid daily_budget value: {raw!r} (must be a finite number >= 0)"
            )
        try:
            value = float(raw)
        except OverflowError as exc:
            raise ValueError(f"Invalid daily_budget value: {raw!r} (overflow)") from exc
    else:
        raise ValueError(f"Invalid daily_budget value: {raw!r}")
    if not math.isfinite(value) or value < 0:
        raise ValueError(
            f"Invalid daily_budget value: {raw!r} (must be a finite number >= 0)"
        )
    return 0.0 if value == 0 else value


# --- Stats ---


def get_stats() -> Dict[str, Any]:
    """Get overall database stats."""
    conn = _connect()
    try:
        topic_count = conn.execute("SELECT COUNT(*) FROM topics WHERE enabled = 1").fetchone()[0]
        finding_count = conn.execute("SELECT COUNT(*) FROM findings").fetchone()[0]

        week_ago = (datetime.now(timezone.utc) - timedelta(days=7)).strftime("%Y-%m-%d")
        runs_7d = conn.execute(
            "SELECT COUNT(*) FROM research_runs WHERE run_date >= ?", (week_ago,)
        ).fetchone()[0]
        successful_7d = conn.execute(
            "SELECT COUNT(*) FROM research_runs WHERE run_date >= ? AND status = 'completed'",
            (week_ago,),
        ).fetchone()[0]
        failed_7d = conn.execute(
            "SELECT COUNT(*) FROM research_runs WHERE run_date >= ? AND status = 'failed'",
            (week_ago,),
        ).fetchone()[0]
        cost_7d = conn.execute(
            "SELECT COALESCE(SUM(token_cost), 0) FROM research_runs WHERE run_date >= ?",
            (week_ago,),
        ).fetchone()[0]

        # Source breakdown
        sources = {}
        for row in conn.execute(
            "SELECT source, COUNT(*) as cnt FROM findings GROUP BY source"
        ).fetchall():
            sources[row["source"]] = row["cnt"]

        db_path = _get_db_path()
        db_size = db_path.stat().st_size if db_path.exists() else 0

        return {
            "topics_active": topic_count,
            "total_findings": finding_count,
            "db_size_bytes": db_size,
            "runs_7d": runs_7d,
            "successful_7d": successful_7d,
            "failed_7d": failed_7d,
            "cost_7d": cost_7d,
            "sources": sources,
            "daily_budget": get_setting("daily_budget", "5.00"),
        }
    finally:
        conn.close()


def get_trending(days: int = 7) -> List[Dict[str, Any]]:
    """Get topics ranked by recent finding activity."""
    conn = _connect()
    try:
        since = (datetime.now(timezone.utc) - timedelta(days=days)).strftime("%Y-%m-%d")
        rows = conn.execute(
            f"""WITH memberships AS ({_FINDING_TOPICS_SQL})
               SELECT t.name, t.id,
                      COUNT(f.id) as new_findings,
                      COALESCE(SUM(f.engagement_score), 0) as total_engagement
               FROM topics t
               LEFT JOIN memberships m ON m.topic_id = t.id
               LEFT JOIN findings f ON f.id = m.finding_id AND m.first_seen >= ?
               WHERE t.enabled = 1
               GROUP BY t.id
               ORDER BY new_findings DESC""",
            (since,),
        ).fetchall()
        return [dict(r) for r in rows]
    finally:
        conn.close()


def finding_from_candidate(candidate: schema.Candidate) -> Dict[str, Any]:
    """Convert a ranked candidate into a persisted finding."""
    primary_item = schema.candidate_primary_item(candidate)
    corroborating_sources = [
        source for source in schema.candidate_sources(candidate)
        if source and source != candidate.source
    ]
    summary = candidate.explanation or candidate.snippet or ""
    if corroborating_sources:
        prefix = f"Also seen in: {', '.join(corroborating_sources)}."
        summary = f"{prefix} {summary}".strip()
    body = (
        primary_item.body
        if primary_item and primary_item.body
        else candidate.snippet or candidate.title
    )
    author = primary_item.author if primary_item and primary_item.author else ""
    return {
        "source": candidate.source or "unknown",
        "source_url": candidate.url,
        "source_title": candidate.title,
        "author": author,
        "content": body,
        "summary": summary,
        "engagement_score": candidate.engagement or 0,
        "relevance_score": candidate.final_score or candidate.rerank_score or candidate.local_relevance,
    }


def findings_from_report(
    report: schema.Report,
    *,
    limit: Optional[int] = None,
) -> List[Dict[str, Any]]:
    """Convert report into persisted findings.

    Uses ranked candidates (post-rerank) when available for quality scores and explanations.
    Supplements with raw items from items_by_source for HN/PM that didn't rank highly
    but are valuable for watchlist persistence. When ranked_candidates is empty
    (degraded path — rerank failed or was skipped), falls back to supplementing
    all sources from items_by_source so findings aren't silently dropped.
    """
    findings: List[Dict[str, Any]] = []
    seen_by_url: Dict[str, Dict[str, Any]] = {}

    for candidate in report.ranked_candidates:
        converted = finding_from_candidate(candidate)
        if candidate.url and candidate.url in seen_by_url:
            _merge_finding_scores(seen_by_url[candidate.url], converted)
            continue
        findings.append(converted)
        if candidate.url:
            seen_by_url[candidate.url] = converted

    supplement_sources = (
        list(report.items_by_source)
        if not report.ranked_candidates
        else ["hackernews", "polymarket"]
    )
    for source_name in supplement_sources:
        if source_name not in report.items_by_source:
            continue
        for item in report.items_by_source[source_name]:
            converted = {
                "source": source_name,
                "source_url": item.url,
                "source_title": item.title,
                "author": item.author or "",
                "content": item.body or "",
                "summary": item.snippet or (item.body[:500] if item.body else ""),
                "engagement_score": item.engagement_score or 0.0,
                "relevance_score": item.local_relevance or 0.5,
            }
            if item.url and item.url in seen_by_url:
                _merge_finding_scores(seen_by_url[item.url], converted)
                continue
            findings.append(converted)
            if item.url:
                seen_by_url[item.url] = converted

    return findings[:limit] if limit is not None else findings


# --- CLI interface ---


def _cli_query(args):
    """Handle CLI query command."""
    topic = get_topic(args.topic)
    if not topic:
        print(json.dumps({"error": f"Topic not found: {args.topic}"}))
        return

    since = None
    if args.since:
        # Parse duration like "7d", "30d". Use UTC to match SQLite's
        # datetime('now') which writes first_seen in UTC.
        days = int(args.since.rstrip("d"))
        since = (datetime.now(timezone.utc) - timedelta(days=days)).strftime("%Y-%m-%d")

    findings = get_new_findings(topic["id"], since)
    print(json.dumps({"topic": topic["name"], "findings": findings, "count": len(findings)}, default=str))


def _cli_search(args):
    """Handle CLI search command."""
    results = search_findings(args.query, limit=args.limit)
    print(json.dumps({"query": args.query, "results": results, "count": len(results)}, default=str))


def _cli_trending(args):
    """Handle CLI trending command."""
    results = get_trending(args.days)
    print(json.dumps({"trending": results}, default=str))


def _cli_stats(args):
    """Handle CLI stats command."""
    stats = get_stats()
    print(json.dumps(stats, default=str))


def main():
    parser = argparse.ArgumentParser(description="Query the last30days research database")
    sub = parser.add_subparsers(dest="command")

    # query
    q = sub.add_parser("query", help="Query findings for a topic")
    q.add_argument("topic", help="Topic name")
    q.add_argument("--since", help="Duration like '7d' or '30d'")
    q.set_defaults(func=_cli_query)

    # search
    s = sub.add_parser("search", help="Full-text search across findings")
    s.add_argument("query", help="Search query")
    s.add_argument("--limit", type=int, default=20, help="Max results")
    s.set_defaults(func=_cli_search)

    # trending
    t = sub.add_parser("trending", help="Show trending topics")
    t.add_argument("--days", type=int, default=7, help="Look back N days")
    t.set_defaults(func=_cli_trending)

    # stats
    st = sub.add_parser("stats", help="Show database stats")
    st.set_defaults(func=_cli_stats)

    args = parser.parse_args()
    if not args.command:
        parser.print_help()
        sys.exit(1)

    # Ensure DB exists
    init_db()
    args.func(args)


if __name__ == "__main__":
    main()
```


---

## Inlined file: `scripts/test-v1-vs-v2.sh`

```bash
#!/bin/bash
set -euo pipefail

# === V1 vs V2 Skill Test Harness ===
# Runs all 17 test queries through both v1 and v2 SKILL.md
# using `claude --print` to capture real end-to-end output.

SKILL_DIR="$HOME/.claude/skills/last30days"
REPO_DIR="${REPO_DIR:-$(cd "$(dirname "$0")/.." && pwd)}"
CLAUDE="${CLAUDE:-$(command -v claude || echo claude)}"

# Safety: always restore V2 SKILL.md on exit/crash
cleanup() {
  if [ -f "$SKILL_DIR/SKILL.md.v2.bak" ]; then
    echo ""
    echo "⚠️  Restoring V2 SKILL.md from backup (script interrupted)..."
    cp "$SKILL_DIR/SKILL.md.v2.bak" "$SKILL_DIR/SKILL.md"
    rm -f "$SKILL_DIR/SKILL.md.v2.bak"
    echo "  ✅ V2 restored"
  fi
}
trap cleanup EXIT
TIMESTAMP=$(date +%Y%m%d-%H%M%S)
OUT_DIR="$REPO_DIR/docs/test-results/v1-vs-v2-${TIMESTAMP}"
V1_DIR="$OUT_DIR/v1"
V2_DIR="$OUT_DIR/v2"

mkdir -p "$V1_DIR" "$V2_DIR"

echo "📁 Output directory: $OUT_DIR"
echo ""

# All 17 test queries
QUERIES=(
  "prompting techniques for chatgpt for legal questions"
  "best clawdbot use cases"
  "how to best setup clawdbot"
  "prompting tips for nano banana pro for ios designs"
  "top claude code skills"
  "using ChatGPT to make images of dogs"
  "research best practices for beautiful remotion animation videos in claude code"
  "photorealistic people in nano banana pro"
  "What are the best rap songs lately"
  "what are people saying about DeepSeek R1"
  "best practices for cursor rules files for Cursor"
  "prompt advice for using suno to make killer songs in simple mode"
  "how do I use Codex with Claude Code on same app to make it better"
  "kanye west"
  "howie.ai"
  "open claw"
  "nano banana pro prompting"
)

TYPES=(
  "PROMPTING+TOOL"
  "RECOMMENDATIONS"
  "HOW-TO"
  "PROMPTING+TOOL"
  "RECOMMENDATIONS"
  "GENERAL"
  "PROMPTING"
  "PROMPTING"
  "RECOMMENDATIONS"
  "NEWS"
  "PROMPTING"
  "PROMPTING"
  "HOW-TO"
  "NEWS"
  "GENERAL"
  "GENERAL"
  "PROMPTING"
)

slugify() {
  echo "$1" | tr '[:upper:]' '[:lower:]' | sed 's/[^a-z0-9]/-/g' | sed 's/--*/-/g' | cut -c1-50
}

run_version() {
  local version="$1"
  local outdir="$2"
  local total=${#QUERIES[@]}

  echo ""
  echo "=========================================="
  echo "  Running $version — $total queries"
  echo "=========================================="
  echo ""

  for i in "${!QUERIES[@]}"; do
    local query="${QUERIES[$i]}"
    local type="${TYPES[$i]}"
    local slug
    slug=$(slugify "$query")
    local num=$((i + 1))
    local outfile="$outdir/${num}-${slug}.txt"
    local errfile="$outdir/${num}-${slug}.stderr.txt"

    echo "[$version] ($num/$total) $query [$type]"

    local start_time
    start_time=$(date +%s)

    # Run claude --print with the skill invocation
    # No timeout — claude --print exits on its own; kill manually if stuck
    if "$CLAUDE" --print \
      "/last30days $query" \
      > "$outfile" 2>"$errfile"; then
      local end_time
      end_time=$(date +%s)
      local duration=$((end_time - start_time))
      local lines
      lines=$(wc -l < "$outfile")
      echo "  ✅ Done — ${lines} lines, ${duration}s"
    else
      local exit_code=$?
      echo "  ❌ Failed (exit $exit_code)" | tee -a "$outfile"
    fi

    # Brief pause between queries to avoid rate limits
    sleep 3
  done
}

# === Phase 1: Test V1 ===
echo "📦 Backing up current V2 SKILL.md..."
cp "$SKILL_DIR/SKILL.md" "$SKILL_DIR/SKILL.md.v2.bak"

echo "📥 Installing V1 SKILL.md from upstream..."
cd "$REPO_DIR"
git show upstream/main:SKILL.md | sed '/^context: fork$/d; /^agent: Explore$/d; /^disable-model-invocation: true$/d' > "$SKILL_DIR/SKILL.md"
cp "$SKILL_DIR/SKILL.md" "$OUT_DIR/v1-SKILL.md"
echo "  ✅ V1 installed (stripped: context:fork, agent:Explore, disable-model-invocation)"

run_version "V1" "$V1_DIR"

# === Phase 2: Test V2 ===
echo ""
echo "📥 Restoring V2 SKILL.md..."
cp "$SKILL_DIR/SKILL.md.v2.bak" "$SKILL_DIR/SKILL.md"
cp "$SKILL_DIR/SKILL.md" "$OUT_DIR/v2-SKILL.md"
echo "  ✅ V2 restored"

run_version "V2" "$V2_DIR"

# === Phase 3: Generate summary ===
echo ""
echo "=========================================="
echo "  Generating comparison summary"
echo "=========================================="

SUMMARY="$OUT_DIR/comparison-summary.md"

cat > "$SUMMARY" << EOF
# V1 vs V2 Comparison Results

Generated: $(date)
Output directory: $OUT_DIR

## Output Files

| # | Query | Type | V1 Lines | V2 Lines | V1 Time | V2 Time |
|---|-------|------|----------|----------|---------|---------|
EOF

for i in "${!QUERIES[@]}"; do
  query="${QUERIES[$i]}"
  type="${TYPES[$i]}"
  slug=$(slugify "$query")
  num=$((i + 1))

  v1file="$V1_DIR/${num}-${slug}.txt"
  v2file="$V2_DIR/${num}-${slug}.txt"

  v1lines=$(wc -l < "$v1file" 2>/dev/null || echo "ERR")
  v2lines=$(wc -l < "$v2file" 2>/dev/null || echo "ERR")

  echo "| $num | \`$query\` | $type | $v1lines | $v2lines | — | — |" >> "$SUMMARY"
done

cat >> "$SUMMARY" << 'EOF'

## Quick Check: Key Features

For each query, check these v2 improvements:

- [ ] Query parsing display (`🔍 **{TOPIC}** · {QUERY_TYPE}`)
- [ ] Sparse citations (not every sentence)
- [ ] Bold topic headers in summary
- [ ] Emoji stats tree (`├─ 🟠 Reddit:`)
- [ ] Quality checklist applied to prompts
- [ ] Self-check (research grounding, not generic)

## Scoring Guide

Use the full scoring rubric from:
`docs/plans/2026-02-06-test-v1-vs-v2-comparison-plan.md`

## Next Step

Have Claude read all 34 output files and generate scored comparison:
```
Read all files in docs/test-results/v1-vs-v2-*/v1/ and v2/
Score each on the 7 dimensions from the test plan
Write the final analysis to docs/test-results/v1-vs-v2-*/analysis.md
```
EOF

# Cleanup backup
rm -f "$SKILL_DIR/SKILL.md.v2.bak"

echo ""
echo "✅ All done!"
echo ""
echo "📁 Results:  $OUT_DIR"
echo "📊 Summary:  $SUMMARY"
echo "📄 V1 files: $V1_DIR/"
echo "📄 V2 files: $V2_DIR/"
echo ""
echo "To review:"
echo "  open $OUT_DIR"
```


---

## Inlined file: `scripts/test_device_auth.py`

```python
#!/usr/bin/env python3
"""Test ScrapeCreators GitHub device auth flow from the CLI.

Usage:
    python3 scripts/test_device_auth.py

Flow:
    1. Starts device code request
    2. Shows user code + opens GitHub auth URL in browser
    3. Polls for token until you complete auth
    4. Fetches your profile and prints your API key
"""

import json
import sys
import time
import webbrowser
from urllib.request import Request, urlopen
from urllib.error import HTTPError, URLError

BASE = "https://api.scrapecreators.com/v1/github/device"


def _post(url, data=None):
    body = json.dumps(data).encode() if data else None
    req = Request(url, data=body, method="POST")
    req.add_header("Content-Type", "application/json")
    with urlopen(req, timeout=15) as resp:
        return json.loads(resp.read())


def _get(url, token):
    req = Request(url)
    req.add_header("Authorization", f"Bearer {token}")
    with urlopen(req, timeout=15) as resp:
        return json.loads(resp.read())


def main():
    # Step 1: Start device flow
    print("Starting ScrapeCreators GitHub device auth...\n")
    try:
        code_resp = _post(f"{BASE}/code")
    except (HTTPError, URLError) as e:
        print(f"Failed to start device flow: {e}")
        sys.exit(1)

    device_code = code_resp.get("device_code")
    user_code = code_resp.get("user_code")
    verification_uri = code_resp.get("verification_uri")
    interval = code_resp.get("interval", 5)
    expires_in = code_resp.get("expires_in", 900)

    if not device_code or not user_code:
        print(f"Unexpected response: {json.dumps(code_resp, indent=2)}")
        sys.exit(1)

    print(f"Your code:  {user_code}")
    print(f"Open:       {verification_uri}")
    print(f"Expires in: {expires_in}s\n")

    # Open browser
    if verification_uri:
        webbrowser.open(verification_uri)
        print("Opened browser. Enter the code above, then authorize.\n")

    # Step 2: Poll for token
    print("Waiting for authorization", end="", flush=True)
    deadline = time.time() + expires_in
    access_token = None

    while time.time() < deadline:
        time.sleep(interval)
        print(".", end="", flush=True)
        try:
            token_resp = _post(f"{BASE}/token", {"device_code": device_code})
        except HTTPError as e:
            # Some APIs return 4xx while pending
            if e.code in (400, 403, 428):
                continue
            print(f"\nPoll error: {e}")
            sys.exit(1)
        except URLError:
            continue

        if token_resp.get("access_token"):
            access_token = token_resp["access_token"]
            break

        # Check for explicit error states
        error = token_resp.get("error")
        if error == "authorization_pending" or error == "slow_down":
            if error == "slow_down":
                interval = min(interval + 2, 30)
            continue
        if error in ("expired_token", "access_denied"):
            print(f"\n\nAuth failed: {error}")
            sys.exit(1)

    if not access_token:
        print("\n\nTimed out waiting for authorization.")
        sys.exit(1)

    print(f"\n\nAuthorized! Access token: {access_token[:12]}...\n")

    # Step 3: Fetch profile
    print("Fetching profile...")
    try:
        profile = _get(f"{BASE}/profile", access_token)
    except (HTTPError, URLError) as e:
        print(f"Failed to fetch profile: {e}")
        print(f"(access_token was: {access_token})")
        sys.exit(1)

    print(f"\nProfile response:\n{json.dumps(profile, indent=2)}\n")

    api_key = profile.get("api_key")
    if api_key:
        print("=" * 50)
        print(f"Your ScrapeCreators API key: {api_key}")
        print("=" * 50)
        print(f"\nTo use it: echo 'SCRAPECREATORS_API_KEY={api_key}' >> ~/.config/last30days/.env")
    else:
        print("No api_key in profile response. Full response printed above.")


if __name__ == "__main__":
    main()
```


---

## Inlined file: `scripts/verify_v3.py`

```python
#!/usr/bin/env python3
"""Run the v3 verification bundle for last30days."""

from __future__ import annotations

import argparse
import json
import os
import statistics
import subprocess
import sys
import time
from pathlib import Path


SKILL_ROOT = Path(__file__).resolve().parents[1]
REPO_ROOT = Path(__file__).resolve().parents[3]
PYTHON = sys.executable
ENGINE = SKILL_ROOT / "scripts" / "last30days.py"
EVALUATOR = SKILL_ROOT / "scripts" / "evaluate_search_quality.py"

SMOKE_TOPIC = "openclaw skills"
SMOKE_CASES = [
    ("gemini", ["--quick", "--search=grounding,hackernews"]),
    ("openai", ["--quick", "--search=reddit,hackernews"]),
    ("xai", ["--quick", "--search=reddit,hackernews"]),
    ("auto", ["--quick", "--search=reddit,grounding,hackernews"]),
]

LATENCY_TOPICS = [
    "openclaw skills",
    "codex vs claude code",
    "anthropic odds",
]
LATENCY_PROFILES = [
    ("quick", ["--quick", "--search=grounding,hackernews"]),
    ("default", ["--search=grounding,hackernews"]),
    ("deep", ["--deep", "--search=grounding,hackernews"]),
]


def run_command(cmd: list[str], *, env: dict[str, str] | None = None, timeout: int = 600) -> subprocess.CompletedProcess[str]:
    return subprocess.run(
        cmd,
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
        timeout=timeout,
        check=True,
    )


def verify_unit() -> dict[str, str]:
    run_command([PYTHON, "-m", "pytest", "tests"], timeout=600)
    run_command(
        [
            PYTHON,
            "-m",
            "py_compile",
            *subprocess.run(
                [
                    "rg",
                    "--files",
                    "skills/last30days/scripts",
                    "tests",
                    "-g",
                    "*.py",
                    "-g",
                    "!skills/last30days/scripts/lib/vendor/**",
                ],
                cwd=REPO_ROOT,
                text=True,
                capture_output=True,
                check=True,
            ).stdout.split(),
        ],
        timeout=600,
    )
    return {"status": "ok"}


def verify_diagnose() -> dict[str, object]:
    result = run_command([PYTHON, str(ENGINE), "--diagnose"], timeout=120)
    return json.loads(result.stdout)


def verify_smoke() -> list[dict[str, object]]:
    rows: list[dict[str, object]] = []
    for provider, extra in SMOKE_CASES:
        env = os.environ.copy()
        env["LAST30DAYS_REASONING_PROVIDER"] = provider
        # This smoke exercises the engine's own planner providers on purpose.
        env["LAST30DAYS_ALLOW_ENGINE_PLAN"] = "1"
        start = time.time()
        result = run_command(
            [PYTHON, str(ENGINE), SMOKE_TOPIC, "--emit=json", "--json-profile=raw", *extra],
            env=env,
            timeout=240,
        )
        duration = round(time.time() - start, 2)
        report = json.loads(result.stdout)
        rows.append(
            {
                "provider": provider,
                "duration_seconds": duration,
                "reasoning_provider": (report.get("provider_runtime") or {}).get("reasoning_provider"),
                "cluster_count": len(report.get("clusters") or []),
                "candidate_count": len(report.get("ranked_candidates") or []),
                "error_sources": sorted((report.get("errors_by_source") or {}).keys()),
            }
        )
    return rows


def verify_latency() -> dict[str, dict[str, object]]:
    results: dict[str, dict[str, object]] = {}
    env = os.environ.copy()
    env["LAST30DAYS_ALLOW_ENGINE_PLAN"] = "1"
    for profile, extra in LATENCY_PROFILES:
        timings = []
        for topic in LATENCY_TOPICS:
            start = time.time()
            run_command(
                [PYTHON, str(ENGINE), topic, "--emit=json", "--json-profile=raw", *extra],
                env=env,
                timeout=300,
            )
            timings.append(time.time() - start)
        results[profile] = {
            "times": [round(value, 2) for value in timings],
            "median_seconds": round(statistics.median(timings), 2),
            "max_seconds": round(max(timings), 2),
        }
    return results


def verify_eval(
    *,
    baseline: str,
    candidate: str,
    output_dir: str,
    quick: bool,
    limit: int,
    timeout: int,
) -> dict[str, object]:
    cmd = [
        PYTHON,
        str(EVALUATOR),
        f"--baseline={baseline}",
        f"--candidate={candidate}",
        f"--output-dir={output_dir}",
        f"--limit={limit}",
        f"--timeout={timeout}",
    ]
    if quick:
        cmd.append("--quick")
    run_command(cmd, timeout=max(timeout * 8, 600))
    output = Path(output_dir)
    metrics = json.loads((output / "metrics.json").read_text())
    summary = (output / "summary.md").read_text()
    return {"metrics": metrics, "summary": summary}


def build_parser() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(description="Run the v3 verification bundle")
    parser.add_argument("--skip-eval", action="store_true", help="Skip the judged evaluator")
    parser.add_argument("--skip-latency", action="store_true", help="Skip live latency sampling")
    parser.add_argument("--baseline", default="HEAD~1")
    parser.add_argument("--candidate", default="WORKTREE")
    parser.add_argument("--output-dir", default="/tmp/last30days-v3-verify")
    parser.add_argument("--quick-eval", action="store_true", help="Use evaluator quick mode")
    parser.add_argument("--eval-limit", type=int, default=20)
    parser.add_argument("--eval-timeout", type=int, default=240)
    return parser


def main() -> int:
    args = build_parser().parse_args()
    summary: dict[str, object] = {}
    summary["unit"] = verify_unit()
    summary["diagnose"] = verify_diagnose()
    summary["smoke"] = verify_smoke()
    if not args.skip_latency:
        summary["latency"] = verify_latency()
    if not args.skip_eval:
        summary["eval"] = verify_eval(
            baseline=args.baseline,
            candidate=args.candidate,
            output_dir=args.output_dir,
            quick=args.quick_eval,
            limit=args.eval_limit,
            timeout=args.eval_timeout,
        )
    print(json.dumps(summary, indent=2, sort_keys=True))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```


---

## Inlined file: `scripts/watchlist.py`

```python
#!/usr/bin/env python3
"""Topic watchlist management for last30days."""

from __future__ import annotations

import argparse
from decimal import Decimal
import json
import math
import os
import secrets
import subprocess
import sys
import time
import tempfile
import urllib.parse
from pathlib import Path

SCRIPT_DIR = Path(__file__).parent.resolve()
sys.path.insert(0, str(SCRIPT_DIR))

import store
from lib import env as envlib, health, http, public_host, schema, usage

_parse_budget = store.parse_budget


# --- Webhook Delivery Functions ---

_RESERVED_WEBHOOK_SUFFIXES = (
    ".localhost",
    ".local",
    ".internal",
    ".localdomain",
    ".arpa",
)


def _refuse_webhook_redirect(_url: str) -> bool:
    """Webhooks must never follow 3xx redirects."""
    return False


def _validate_webhook_url(url: str) -> urllib.parse.ParseResult:
    """Require a public https:// webhook URL with no userinfo or non-public literals.

    DNS resolution and IP pinning happen fresh at connect time inside
    ``http.post_raw(..., public_only=True)`` so offline configuration stays
    network-free and DNS rebinding cannot bypass the check.
    """
    err = "delivery_channel must be a public https:// URL"
    if not isinstance(url, str) or not url or url != url.strip():
        raise ValueError(err)
    if any(ch.isspace() or ord(ch) < 0x20 or 0x7F <= ord(ch) <= 0x9F for ch in url):
        raise ValueError(err)
    try:
        parsed = urllib.parse.urlparse(url)
        port = parsed.port
    except ValueError:
        raise ValueError(err) from None
    if port is not None and not (1 <= port <= 65535):
        raise ValueError(err)
    if "\\" in parsed.netloc or "%" in (parsed.hostname or ""):
        raise ValueError(err)
    if parsed.scheme.lower() != "https":
        raise ValueError(err)
    if parsed.username is not None or parsed.password is not None:
        raise ValueError(err)

    raw_host = parsed.hostname or ""
    if not raw_host:
        raise ValueError(err)

    bare_literal = raw_host.rstrip(".").lower()
    if ":" in bare_literal:
        ip = public_host._parse_ip_literal(bare_literal)
        if ip is None or not public_host._is_public_ip(ip):
            raise ValueError(err)
    else:
        try:
            ascii_host = raw_host.encode("idna").decode("ascii").lower()
        except UnicodeError:
            raise ValueError(err) from None
        bare_host = ascii_host[:-1] if ascii_host.endswith(".") else ascii_host
        if not bare_host or ".." in bare_host:
            raise ValueError(err)
        ip = public_host._parse_ip_literal(bare_host)
        if ip is not None:
            if not public_host._is_public_ip(ip):
                raise ValueError(err)
        else:
            if "." not in bare_host:
                raise ValueError(err)
            if bare_host == "localhost" or bare_host.endswith(_RESERVED_WEBHOOK_SUFFIXES):
                raise ValueError(err)

    if not public_host.is_public_address_syntax(url):
        raise ValueError(err)
    return parsed


def _deliver_findings(topic_name: str, counts: dict, *, degraded: bool = False) -> None:
    """Send webhook notification if delivery is configured and there are new findings."""
    channel = store.get_setting("delivery_channel", "")
    if not channel or counts.get("new", 0) == 0:
        return
    
    mode = store.get_setting("delivery_mode", "announce")
    message = _format_delivery_message(topic_name, counts, mode)
    if degraded:
        message += "\nResearch completed with degraded coverage."
    
    # Require a public https:// host before routing. Match Slack on the exact
    # normalized hostname rather than a substring.
    try:
        parsed = urllib.parse.urlparse(channel)
        _ = parsed.port
    except ValueError as error:
        print(f"Delivery failed: {type(error).__name__}", file=sys.stderr)
        return
    try:
        _validate_webhook_url(channel)
    except ValueError:
        print("Delivery skipped: delivery_channel must be a public https:// URL", file=sys.stderr)
        return
    try:
        if (parsed.hostname or "").rstrip(".").lower() == "hooks.slack.com":
            _send_slack_webhook(channel, message)
        else:
            _send_generic_webhook(channel, message)
    except http.HTTPError as error:
        detail = f"HTTP {error.status_code}" if error.status_code is not None else error.outcome_state
        print(f"Delivery failed: {detail}", file=sys.stderr)
    except Exception as error:
        print(f"Delivery failed: {type(error).__name__}", file=sys.stderr)


def _format_delivery_message(topic: str, counts: dict, mode: str) -> str:
    """Format notification message based on delivery mode."""
    new = counts.get("new", 0)
    updated = counts.get("updated", 0)
    
    if mode == "announce":
        return f"📰 *last30days update: {topic}*\n{new} new, {updated} updated"
    elif mode == "silent":
        return f"last30days: {new} new findings for '{topic}'"
    else:
        return f"last30days: Research complete for '{topic}'"


def _send_slack_webhook(url: str, text: str) -> None:
    """POST to Slack incoming webhook."""
    _validate_webhook_url(url)
    http.post_raw(
        url,
        json_data={"text": text},
        timeout=10,
        retries=1,
        sensitive_url=True,
        redirect_guard=_refuse_webhook_redirect,
        public_only=True,
        decode_errors="replace",
    )


def _send_generic_webhook(url: str, text: str) -> None:
    """POST JSON payload to generic webhook."""
    _validate_webhook_url(url)
    http.post_raw(
        url,
        json_data={
            "message": text,
            "source": "last30days",
            "timestamp": time.time(),
        },
        timeout=10,
        retries=1,
        sensitive_url=True,
        redirect_guard=_refuse_webhook_redirect,
        public_only=True,
        decode_errors="replace",
    )


# --- Command Handlers ---

def cmd_add(args):
    schedule = "0 8 * * 1" if args.weekly else (args.schedule or "0 8 * * *")
    queries = [query.strip() for query in (args.queries or "").split(",") if query.strip()] or None
    topic = store.add_topic(args.topic, search_queries=queries, schedule=schedule)
    sched_desc = "weekly (Mondays 8am)" if args.weekly else f"daily ({schedule})"
    print(json.dumps({
        "action": "added",
        "topic": topic["name"],
        "schedule": sched_desc,
        "message": f'Added "{topic["name"]}" to watchlist. Schedule: {sched_desc}.',
    }, default=str))


def cmd_remove(args):
    removed = store.remove_topic(args.topic)
    if not removed:
        print(json.dumps({"action": "not_found", "topic": args.topic, "message": f'Topic not found: "{args.topic}"'}))
        return
    remaining = store.list_topics()
    print(json.dumps({
        "action": "removed",
        "topic": args.topic,
        "message": f'Removed "{args.topic}" from watchlist.',
        "remaining": len(remaining),
    }))


def _read_daily_budget() -> tuple[float | None, str | None]:
    raw_budget = store.get_setting("daily_budget", "5.00")
    try:
        return _parse_budget(raw_budget), None
    except ValueError as exc:
        return None, str(exc)


def cmd_list(args):
    del args
    topics = store.list_topics()
    budget_used, budget_unknown_runs = store.get_daily_usage()
    budget_limit, budget_error = _read_daily_budget()
    payload = {
        "topics": topics,
        "budget_used": budget_used,
        "budget_limit": budget_limit,
        "budget_unknown_runs": budget_unknown_runs,
    }
    if budget_error is not None:
        payload["budget_error"] = budget_error
    print(json.dumps(payload, default=str))


def cmd_delta(args):
    topic = store.get_topic(args.topic)
    if not topic:
        print(json.dumps({"error": f'Topic not found: "{args.topic}"'}))
        sys.exit(1)
    print(json.dumps(store.compute_topic_delta(topic["id"]), default=str))


def cmd_run_one(args):
    topic = store.get_topic(args.topic)
    if not topic:
        print(json.dumps({"error": f'Topic not found: "{args.topic}"'}))
        sys.exit(1)
    print(json.dumps(_budget_skip(topic) or _run_topic(topic), default=str))


def cmd_run_all(args):
    del args
    topics = [topic for topic in store.list_topics() if topic["enabled"]]
    if not topics:
        print(json.dumps({"message": "No enabled topics to research."}))
        return

    budget_limit, budget_error = _read_daily_budget()
    results = []
    for topic in topics:
        results.append(_budget_skip(topic) or _run_topic(topic))

    budget_used, budget_unknown_runs = store.get_daily_usage()
    payload = {
        "action": "run_all",
        "results": results,
        "budget_used": budget_used,
        "budget_limit": budget_limit,
        "budget_unknown_runs": budget_unknown_runs,
    }
    if budget_error is not None:
        payload["budget_error"] = budget_error
    print(json.dumps(payload, default=str))


def _budget_skip(topic: dict) -> dict | None:
    limit, budget_error = _read_daily_budget()
    if limit is None:
        return {
            "topic": topic["name"],
            "status": "skipped",
            "reason": (
                f"Invalid daily_budget setting ({budget_error}); "
                "refusing to run until reconfigured"
            ),
        }
    cost, unknown = store.get_daily_usage()
    if cost >= limit:
        reason = f"Budget exceeded: ${cost:.2f}/${limit:.2f}"
    elif unknown:
        reason = f"Budget unknown: {unknown} run(s) today have unreported provider charges"
    else:
        return None
    return {"topic": topic["name"], "status": "skipped", "reason": reason}


def _has_unknown_cost_marker(stderr: object, nonce: str | None = None) -> bool:
    if not stderr:
        return False
    if isinstance(stderr, bytes):
        text = stderr.decode("utf-8", errors="replace")
    elif isinstance(stderr, str):
        text = stderr
    else:
        return False
    return usage.unknown_cost_marker(nonce) in text


def _run_topic(topic: dict) -> dict:
    topic_id = topic["id"]
    with tempfile.TemporaryDirectory(prefix="last30days-usage-") as temp_dir:
        journal = Path(temp_dir) / "usage.db"
        usage.create_journal(journal)
        usage_nonce = secrets.token_hex(8)
        # A scheduled run: the logged-in Reddit session stays off (its Keychain
        # prompt cannot be answered unattended), and --no-browser-cookies below
        # keeps every cookie read off besides.
        child_env = dict(os.environ, **{
            usage.JOURNAL_ENV: str(journal),
            usage.NONCE_ENV: usage_nonce,
            "LAST30DAYS_STORE": "0",
            "LAST30DAYS_SCHEDULED_RUN": "1",
        })
        run_id = store.record_run(topic_id, source_mode="v3", status="running")
        unknown_cost_flag = [False]
        try:
            result = _research_topic(
                topic,
                run_id,
                child_env,
                unknown_cost_flag=unknown_cost_flag,
                usage_nonce=usage_nonce,
            )
        finally:
            costs = usage.read_journal(journal)
            if unknown_cost_flag[0]:
                costs["cost_unknown"] = 1
            store.update_run(run_id, **costs)
        result.update(costs)
        return result


def _validate_utf8_text(value: object, field: str) -> None:
    if not isinstance(value, str):
        raise ValueError(f"expected {field} to be text")
    value.encode("utf-8")


def _findings_from_output(output: str) -> list[dict]:
    payload = json.loads(output)
    if not isinstance(payload, dict):
        raise ValueError("expected a research report object")
    if payload.get("comparison") is True:
        entries = payload.get("reports")
        if not isinstance(entries, list) or len(entries) < 2:
            raise ValueError("expected at least two reports in a comparison")
        reports = []
        for entry in entries:
            _validate_utf8_text(entry["entity"], "comparison entity")
            reports.append(entry["report"])
    else:
        reports = [payload]
    findings = []
    for raw_report in reports:
        report = schema.report_from_dict(raw_report)
        _validate_utf8_text(report.topic, "report topic")
        findings.extend(store.findings_from_report(report, limit=25))
    for finding in findings:
        for field in ("source", "source_url", "source_title", "author", "content", "summary"):
            _validate_utf8_text(finding[field], f"finding {field}")
        for field in ("engagement_score", "relevance_score"):
            score = finding[field]
            if type(score) not in (int, float) or not math.isfinite(score):
                raise ValueError(f"expected finding {field} to be a finite number")
            finding[field] = float(score)
    return findings


def _research_topic(
    topic: dict,
    run_id: int,
    child_env: dict,
    *,
    unknown_cost_flag: list[bool] | None = None,
    usage_nonce: str | None = None,
) -> dict:
    start_time = time.time()
    topic_id = topic["id"]

    try:
        search_queries = json.loads(topic["search_queries"]) if topic.get("search_queries") else None
        search_term = search_queries[0] if search_queries else topic["name"]
        result = subprocess.run(
            [
                sys.executable,
                str(SCRIPT_DIR / "last30days.py"),
                "--research-only",
                "--emit=json",
                "--json-profile=raw",
                "--require-local-report",
                "--quick",
                "--lookback-days",
                "90",
                # Watchlist is an unattended cron host: never probe browser
                # cookies (matches the MCP server). Avoids a silent Chromium
                # read / unattended macOS Keychain prompt when a user has set
                # FROM_BROWSER=auto for interactive use.
                "--no-browser-cookies",
                "--",
                search_term,
            ],
            capture_output=True,
            text=True,
            timeout=300,
            env={**child_env, envlib.ALLOW_ENGINE_PLAN_VAR: "1"},
        )
    except subprocess.TimeoutExpired as exc:
        if unknown_cost_flag is not None and _has_unknown_cost_marker(exc.stderr, usage_nonce):
            unknown_cost_flag[0] = True
        duration = time.time() - start_time
        store.update_run(
            run_id,
            status="failed",
            error_message="Research timed out after 300s",
            duration_seconds=duration,
        )
        return {"topic": topic["name"], "status": "failed", "error": "timeout"}
    except json.JSONDecodeError as exc:
        store.update_run(
            run_id,
            status="failed",
            error_message=f"Invalid saved search queries: {exc}",
            duration_seconds=time.time() - start_time,
        )
        return {"topic": topic["name"], "status": "failed", "error": f"parse error: {exc}"}

    if unknown_cost_flag is not None and _has_unknown_cost_marker(result.stderr, usage_nonce):
        unknown_cost_flag[0] = True

    duration = time.time() - start_time
    degraded = result.returncode == health.STRICT_EXIT_CODE and any(
        line.startswith(health.STRICT_EXIT_PREFIX) and line.removeprefix(health.STRICT_EXIT_PREFIX).strip()
        for line in result.stderr.split("\n")
    )
    if result.returncode != 0 and not degraded:
        store.update_run(
            run_id,
            status="failed",
            error_message=result.stderr[:500],
            duration_seconds=duration,
        )
        return {
            "topic": topic["name"],
            "status": "failed",
            "error": result.stderr[:200],
            "duration": duration,
        }

    try:
        findings = _findings_from_output(result.stdout)
    except (AttributeError, KeyError, OverflowError, TypeError, ValueError) as exc:
        error = f"Invalid research output ({type(exc).__name__})"
        store.update_run(run_id, status="failed", error_message=error, duration_seconds=duration)
        return {"topic": topic["name"], "status": "failed", "error": error, "duration": duration}

    counts = store.store_findings(run_id, topic_id, findings)
    status = health.DEGRADED if degraded else "completed"
    store.update_run(
        run_id,
        status=status,
        duration_seconds=duration,
        findings_new=counts["new"],
        findings_updated=counts["updated"],
    )

    # Deliver webhook notification if configured
    _deliver_findings(topic["name"], counts, degraded=degraded)

    return {
        "topic": topic["name"],
        "status": status,
        "new": counts["new"],
        "updated": counts["updated"],
        "duration": duration,
    }


def cmd_config(args):
    if args.key == "budget":
        try:
            value = _parse_budget(args.value)
        except ValueError:
            raise SystemExit("daily_budget must be a finite non-negative number")
        canonical = format(Decimal(str(value)), "f")
        store.set_setting("daily_budget", canonical)
        print(json.dumps({"action": "config", "key": "daily_budget", "value": canonical}))
        return
    if args.key == "delivery":
        value = str(args.value)
        # Reject invalid, non-https, or private webhook channels at write time
        # so the operator gets immediate feedback. Matches _deliver_findings.
        if value:
            try:
                _validate_webhook_url(value)
            except ValueError:
                raise SystemExit("delivery_channel must be a public https:// URL")
        store.set_setting("delivery_channel", value)
        print(json.dumps({"action": "config", "key": "delivery_channel", "configured": bool(value)}))
        return
    raise SystemExit(f"Unknown config key: {args.key}")


def build_parser() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(description="Manage the last30days watchlist")
    sub = parser.add_subparsers(dest="command")

    add = sub.add_parser("add")
    add.add_argument("topic")
    add.add_argument("--schedule")
    add.add_argument("--weekly", action="store_true")
    add.add_argument("--queries")
    add.set_defaults(func=cmd_add)

    remove = sub.add_parser("remove")
    remove.add_argument("topic")
    remove.set_defaults(func=cmd_remove)

    list_parser = sub.add_parser("list")
    list_parser.set_defaults(func=cmd_list)

    delta = sub.add_parser("delta")
    delta.add_argument("topic")
    delta.set_defaults(func=cmd_delta)

    run_one = sub.add_parser("run-one")
    run_one.add_argument("topic")
    run_one.set_defaults(func=cmd_run_one)

    run_all = sub.add_parser("run-all")
    run_all.set_defaults(func=cmd_run_all)

    config = sub.add_parser("config")
    config.add_argument("key", choices=["delivery", "budget"])
    config.add_argument("value")
    config.set_defaults(func=cmd_config)

    return parser


def main() -> int:
    parser = build_parser()
    args = parser.parse_args()
    if not getattr(args, "command", None):
        parser.print_help()
        return 1
    args.func(args)
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```


---

## Inlined file: `scripts/x_lane_parity.py`

```python
#!/usr/bin/env python3
"""Compare the X results of two saved last30days report JSON files.

Dev tool for checking one X lane against another on the same topic and
window. Each input is the output of ``last30days.py <topic> --emit=json
--json-profile=raw``; the optional envelope is the candidate's ``--x-posts``
file, so a baseline post the candidate fetched but did not keep still counts
toward recall.

    python3 scripts/x_lane_parity.py baseline.json candidate.json [--envelope x-posts.json]
"""

from __future__ import annotations

import argparse
import json
import re
import sys
from pathlib import Path

_STATUS_RE = re.compile(r"/status/(\d+)")
_METRICS = ("likes", "reposts", "replies", "quotes")
TOP_N = 10


def _load(path: str) -> dict:
    return json.loads(Path(path).read_text(encoding="utf-8"))


def _x_items(report: dict) -> list[dict]:
    return list((report.get("items_by_source") or {}).get("x") or [])


def _require_same_run_shape(base: dict, cand: dict, envelope: dict | None) -> None:
    """Refuse to compare reports that cover different topics or windows."""
    for key in ("topic", "range_from", "range_to"):
        if base.get(key) != cand.get(key):
            raise ValueError(f"reports differ on {key}: {base.get(key)!r} vs {cand.get(key)!r}")
    if envelope is not None and envelope.get("topic") != cand.get("topic"):
        raise ValueError(
            f"envelope topic {envelope.get('topic')!r} does not match the candidate report {cand.get('topic')!r}"
        )


def _post_id(item: dict) -> str | None:
    match = _STATUS_RE.search(str(item.get("url") or ""))
    return match.group(1) if match else None


def _likes(item: dict) -> int:
    value = (item.get("engagement") or {}).get("likes")
    return int(value) if isinstance(value, (int, float)) else 0


def _envelope_ids(payload: dict | None) -> set[str]:
    if not payload:
        return set()
    return {
        str(post.get("id"))
        for call in payload.get("calls") or []
        for post in call.get("posts") or []
        if post.get("id")
    }


def _ratio(numerator: float, denominator: float) -> float:
    return round(numerator / denominator, 3) if denominator else 0.0


def compare(baseline: str, candidate: str, *, envelope: str | None = None) -> dict:
    """Counts, top-liked recall, field completeness, and author spread."""
    base, cand = _load(baseline), _load(candidate)
    env = _load(envelope) if envelope else None
    _require_same_run_shape(base, cand, env)
    base_items = _x_items(base)
    cand_items = _x_items(cand)
    cand_ids = {pid for pid in map(_post_id, cand_items) if pid} | _envelope_ids(env)
    top = sorted(base_items, key=_likes, reverse=True)[:TOP_N]
    top_ids = [pid for pid in map(_post_id, top) if pid]
    complete = sum(
        1 for item in cand_items
        if all(isinstance((item.get("engagement") or {}).get(m), (int, float)) for m in _METRICS)
    )
    return {
        "baseline_count": len(base_items),
        "candidate_count": len(cand_items),
        "count_ratio": _ratio(len(cand_items), len(base_items)),
        "top_liked_recall": _ratio(sum(1 for pid in top_ids if pid in cand_ids), len(top_ids)),
        "candidate_field_completeness": _ratio(complete, len(cand_items)),
        "baseline_authors": len({item.get("author") for item in base_items}),
        "candidate_authors": len({item.get("author") for item in cand_items}),
    }


def main(argv: list[str] | None = None) -> int:
    parser = argparse.ArgumentParser(description=__doc__.splitlines()[0])
    parser.add_argument("baseline")
    parser.add_argument("candidate")
    parser.add_argument("--envelope")
    args = parser.parse_args(argv)
    json.dump(compare(args.baseline, args.candidate, envelope=args.envelope), sys.stdout, indent=2)
    sys.stdout.write("\n")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```


---

## Inlined file: `skill.yaml`

```yaml
name: "last30days"
title: "last30days — 过去30天多平台调研"
description: "Research what people actually say about any topic in the last 30 days. Pulls posts and engagement from Reddit, X, YouTube, TikTok, Hacker News, Polymarket, GitHub, and the web. Includes a doctor health check to diagnose broken or missing sources. Use when the user asks for last-30-days research, what people are saying about a topic recently, or a meeting/company/person brief from recent community signal. Chinese triggers: 查最近30天 / 过去30天 / 最近一个月 / 最近有什么 / XXX最近怎么样 / 30天 / 查一下XXX最近. The user only sends a topic, never flags or a slash command; the agent picks all defaults."
category: "Work and knowledge"
include_in_prompt: false
```
