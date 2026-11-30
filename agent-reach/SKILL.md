---
name: agent-reach
description: 'Read only CLI for searching/reading platforms: GitHub, YouTube, Bilibili,'
---
# Agent Reach (installed 2026-10-26, v1.6.0; upgraded to 1.6.1 on 2026-11-27 by user order "升级")

Read-only CLI for searching/reading platforms: GitHub, YouTube, Bilibili,
V2EX, web (default channels), plus optional Twitter/X, Reddit, Facebook,
Instagram, Xiaohongshu, LinkedIn, BOSS, Xueqiu, Xiaoyuzhou (add on demand).

## How Rio uses it in this VM

- Binary: `agent-reach` via uv tool install, in `~/.local/bin`
  (also exported in `~/.bashrc`; in a fresh shell run
  `export PATH="$HOME/.local/bin:$PATH"` first if not found).
- Full upstream skill: `~/.agents/skills/agent-reach/SKILL.md`
  (installed by `agent-reach setup`; read it for login/browser/error rules).
- State: `~/.agent-reach/` (config, installation report).

```bash
agent-reach channels                      # actions and params per channel
agent-reach <channel> <action> [args]     # e.g. agent-reach github search "x" --limit 5
agent-reach read <url>                    # picks channel from URL
agent-reach doctor --text                 # channel status
agent-reach add <channel>                 # add an optional channel (may need user login/key)
agent-reach update                        # update program + channels + skill
```

## Rules

- Read-only only: never post, comment, like, or DM. Never log in for the
  user, never ask for or output passwords/cookies.
- Public content first with Rio's own search/read; use Agent Reach when
  that fails or the user wants a channel-specific action.
- `ok: false` -> follow `error.hint`; do not loop retries, do not swap
  backends/accounts to bypass a block, rate limit, or login wall.

## Verified in this VM on 2026-10-26

- Working: GitHub search, V2EX hot (real results returned).
- Broken here (VM egress proxy, not necessarily on the user's own
  machine): Bilibili search fails with an SSL error to api.bilibili.com;
  web search timed out via its Exa backend. Re-test before promising
  those two channels; do not claim a platform "needs login" from a
  network failure alone.
- Not added yet (need user login or a key when actually wanted):
  Xiaohongshu, Twitter, Reddit, LinkedIn, BOSS, Xueqiu, Xiaoyuzhou
  (Groq key for transcription).
- 2026-11-27 upgrade 1.6.0 → 1.6.1 verified: `agent-reach update` ok, method uv,
  doctor shows 1.6.1, `agent-reach check github` 2/2 PASS via github-api,
  GitHub search returns Panniantong/Agent-Reach 115,027 stars. Upgrade removed
  cloakbrowser from tools list (bili-cli 0.6.2 remains); no channels dropped,
  no login/posting done.
