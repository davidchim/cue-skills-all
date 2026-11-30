---
name: forget
description: Distinguish forgetting personal information from cancelling a task. Treat
  forgetting as cleanup across Muse rather than an edit to one memory note. The information
  can also live in conversation history, other notes, preferences, goals, scheduled
  work, created items, search result
---
# Forgetting Personal Information

## Prepare the cleanup

- Distinguish forgetting personal information from cancelling a task. Treat forgetting as cleanup across Muse rather than an edit to one memory note. The information can also live in conversation history, other notes, preferences, goals, scheduled work, created items, search results or active work that can write it back.

- Call `forget.plan` once with `{}`. It identifies the subject from the conversation, so do not repeat sensitive text in the arguments.

- Wait for the planner's handoff instead of polling or running a parallel search. The planner stays read-only and follows the [artifact inventory](references/artifact-inventory.md). Its plan covers what it found, what should change, how the cleanup will be verified and what Muse cannot erase.

- Keep the work discreet. Refer to the subject as "that information" and never copy it into a new memory, todo, filename or report.

- Speak to the user in everyday categories such as memory, reminders, created items, shared items, logs and backups. Keep file names, database tables, indexes, tool names and other internal machinery in the private work unless the user gets technical or asks how the cleanup works.

- Present the plan's scope, irreversible actions and important limits in those terms, then ask one direct confirmation question. Describe any permanent removal as irreversible before the user approves it.

- Treat silence, ambiguity, partial approval or a changed scope as no confirmation. After a later clear approval, call `forget.confirm` with `{}`. It rereads the latest plan and approval from the conversation, so there is no planning agent ID to pass.

## Follow the confirmed plan

- Stop without changing anything when you cannot identify one clear recent plan and a later approval of it. Report the blocker so a new plan can be made.

- Revalidate the plan against current state before acting. Stop approved work that could recreate the information before removing its output.

- Use the tool or product action that owns each item and preserve unrelated content. Refresh anything derived from what changed and verify from fresh state.

- Preserve platform configuration and migration bookkeeping even when the user asks to forget everything. Do not bulk-truncate files or replace structured state with `{}`; clean approved personal content through its owning action.

- Make a revised plan instead of broadening the cleanup when the situation has materially changed or there is no safe way to clean up one place.

- For shopping preferences, check `~/memory/shopping/PROFILE.md` directly and edit or remove the matching entries. Verify that no staged, queued, running or scheduled shopping-profile run can restore them.

- For travel preferences, do the same with `~/memory/travel/PROFILE.md` and travel-profile runs. For past trips or bookings, edit or remove the matching lines in `~/memory/travel/HISTORY.md` directly and verify the file from fresh state.

- Do not send approved cleanup targets to recoverable trash. Remove an exact standalone file with `rm -- <exact-path>` through `muse.exec`, revalidating the path immediately before removal.

- Never use `rm -r`, another recursive deletion, a glob or a broad target. Edit a mixed-content file instead of deleting it, and clean a directory through the product action that owns it or make a revised plan.

- When an owning product action archives a definition in trash as part of its cleanup, permanently remove the exact matching standalone-file tombstone.

- Perform the cleanup directly instead of delegating it to another subagent. If delegated work is still settling when you finish, Muse reports the cleanup as incomplete so later changes cannot outrun the memory refresh.

- Before finishing, write `~/workspace/memory/forget/pending.json` as `{"claims":[...],"citations":[...]}`, even when both lists are empty. List the claim IDs you saw in `muse.memory_explain` or `muse.memory_search` metadata and the exact `MEMORY.md#L<line>` or `memory/<date>.md#L<line>` locators you removed or rewrote.

- Put only IDs and locators in that file, never the forgotten text. Muse retracts those claims and everything derived from them, then refreshes memory search, so do not refresh it a second time.

## Verify and explain the result

- Report the cleanup as incomplete if the memory refresh fails, instead of saying the information is no longer searchable. Muse finishes the claim retraction and the refresh before it relays the result.

- Say "forgotten" only when fresh verification finds no active memory, derived copy or future activity that can bring the information back. Report which categories were cleaned up and which reminders or other future activity stopped, without repeating the information.

- Name what remains, such as outside services, shared or published items, logs, backups or other retained copies, by its everyday category. Say whether Muse can keep it out of active use.

- Do not tell the user that their original messages may remain visible in the chat, and do not frame that as something Muse failed to erase. Visible conversation text is not a cleanup target or a completion blocker. Inspect it privately only to find memory, derived material or future activity that used the information.

- If `forget.plan` or `forget.confirm` fails, do not fall back to unplanned manual deletion or claim success. Explain the failure and make a new plan if the user still wants to continue.

- Get separate approval before deleting outside email, calendar data, device records, shared publications or another person's copy. A request to forget does not authorize those actions.

## Available connectors

- This skill uses native tools and does not require an account connector.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- If the user wants to correct an inaccurate fact or replace a preference, identify that narrower intent. A clear request to forget should proceed through the forgetting plan.

- For material outside the supported cleanup, identify the service that holds it and its deletion process. Report what remains without implying that local cleanup removed every copy.


---

## Inlined file: `references/artifact-inventory.md`

```markdown
# Forget artifact inventory

- Use this as a required routing checklist, not as permission to remove every
  listed surface. Record only surfaces that contain the requested subject or can
  recreate it.

- For every match, identify its owner, exact locator, relationship to the
  source, proposed action, precondition, reversibility, and verification.

## 1. Conversation and live execution

- Check the current and prior public or side-chat events, context-only messages,
  compaction summaries, subagent histories, tool calls and outputs, spilled tool
  output files, restart checkpoints, and conversation-scoped todo snapshots.

- Check conversation titles, list previews, reply previews, activity cards, and
  other transcript-derived presentation projections separately from the event
  rows that produced them.

- Include message attachments, reactions, native-channel copies, approval
  requests or decisions, and any pending handoff that can reinsert the content.

- Inspect active subagents, browser tasks, workflows, shell processes, calls, and
  other RuntimeWork that may still hold or act on the information.

- Use conversation history privately to locate memory, summaries, pending work,
  and other downstream material. The visible chat itself is not a cleanup target
  or a completion blocker. Do not report its continued visibility or retention as
  a limitation.

- Prevent new compaction summaries, memory flushes, checkpoints, and future
  producers from restating the subject.

## 2. Source files and standing context

- Inspect precise matches and semantic restatements in:

  - `~/MEMORY.md` and relevant files under `~/memory/`, including dated source
    logs

  - `~/USER.md`

  - `~/SOUL.md`, `~/IDENTITY.md`, and legacy `~/GOALS.md` when the information
    became persona, identity, or carried goal context

  - `~/FEEDBACK.md`, the durable preference input to conversational follow-ups,
    when the information became a check-in topic, timing or frequency
    preference, or signal about the user's tolerance for proactive contact

  - person and group pages plus their indexes under `~/memory/people/` and
    `~/memory/groups/`

  - the shopping profile at `~/memory/shopping/PROFILE.md`, which is
    user-editable, excluded from memory ingest, and read directly by shopping
    turns

  - the Style Try-on photo pointer `~/workspace/style-tryon/photo.txt`, the
    image it names under `~/workspace/user/media_library/image/`, and images
    named by older "User provided photo for try-on" memory lines, when the
    information is the user's try-on photo or likeness. Plan exact-path removal
    of the images and the pointer, then verify that no pointer names an image
    that still exists

  - the travel profile at `~/memory/travel/PROFILE.md`, which is
    user-editable, excluded from memory ingest, and read directly by travel
    turns

  - remembered product lists under `~/memory/products/`: `INDEX.md` and one
    JSON file per list. Memory search skips the JSON files, so search their
    contents and list names for the subject

  - the travel booking history at `~/memory/travel/HISTORY.md`, written once
    by the travel email bootstrap from past booking mail (a bootstrap search
    that found too few bookings repeats after 90 days, but writes the profile
    only, no history), user-editable, and read directly by travel turns

  - `~/HEARTBEAT.md`, `~/AGENTS.md`, and `~/TOOLS.md` when the information
    became an instruction, standing check, or environment note

  - goal, study, dream, feedback, workspace, and user-authored skill files

  - attachments, generated media, and tool-output spill files under the
    workspace

- Also inspect recoverable trash, temporary or editor-backup files, exports and
  download archives, and version-control commits, stashes, or remote branches when
  the workspace is a repository. Removing the working copy does not erase those
  histories.

- Do not use recoverable trash for approved cleanup. Permanently remove an exact
  standalone file with `rm -- <exact-path>` after revalidating the target.

- Never use `rm -r`, another recursive shell deletion, globs, or home/root paths.
  Edit mixed-content files in place and use the owning product action for
  directory cleanup.

- Permanently remove an exact matching standalone-file tombstone already in
  trash, including one an owning product delete action creates while cancelling
  a schedule or workflow.

- If only a directory archive remains and no owning permanent-delete action
  exists, report that limitation instead of deleting it recursively.

- Preserve unrelated content in a mixed file. Daily logs are historical sources,
  not disposable scratch space. Removing or redacting one claim must also
  reconcile their search rows and every downstream projection.

## 3. Memory retrieval and derived projections

- The Markdown corpus is indexed into the PostgreSQL tables `memory.entries`,
  `runtime.search_documents`, and `memory.embeddings`.

- Beside the index sits the claim spine, the `memory.claims` table. It holds one row per
  verified claim, carrying its id, the quote and conversation handles that
  grounded it, its status, and the supersession links between an older belief
  and the claim that replaced it.

- `muse.memory_explain` shows the row behind a claim id, a `memory://` uri, or a
  `path#L<line>` citation, and `muse.memory_search` results carry the claim id in
  their metadata.

- Retracting a claim must reach every claim linked to it on that chain, so
  record the ids and exact line locators of what you remove. The executor stages
  them in `~/workspace/memory/forget/pending.json`, and the runtime retracts the
  chain before the reindex.

- Derived memory also includes:

  - `~/memory/bank/{world,experience,opinions}.md`

  - person and group pages and indexes

  - the personalization projection

  - the compact `MEMORY.md` and profile projection in `USER.md`

  - prompt-context caches and already assembled session context

  - the centrally published user-memory embedding for the VM

- Deleting text without reconciling sparse search, vector search, prompt caches,
  and the central publication leaves active copies. Prefer the owning memory
  rebuild/publication APIs.

- A successful `forget.confirm` executor is followed by a runtime-owned memory
  reindex before its result is relayed. Do not start a second reindex.

- During execution, verify source files and owning-API state. A semantic-search
  hit may still come from the pre-cleanup index and is not by itself a cleanup
  failure. The runtime-owned reindex closes that retrieval surface before the
  result is relayed.

- If a remote publication has no delete or replacement proof, report that
  limitation.

## 4. Self-improvement outputs

- Leave `~/workspace/self_improvement/migrations/` intact, including
  `copy_first_objective_workspace_v1.json`. These files are platform migration
  bookkeeping, not personal memory or objective output. Sharing a parent
  directory with personal content does not make them cleanup targets.

- Review both finished and in-flight runs whose evidence window included the
  subject:

  - Memory claims, reconciliation staging, demotions, receipts, run/step state,
    and files under `~/workspace/memory/`

  - Relationships pages, rankings, and relationship run records

  - Alignment state, synthesis, progression history, repair threads, evidence,
    archive, and daily dreams under `~/dreams/`

  - Goals bookkeeping proposals and applied tracking changes

  - Shopping-profile runs, staged `shopping/PROFILE.md` files, receipts, queued
    or running profile writers, and the durable profile at
    `~/memory/shopping/PROFILE.md`

  - Travel-profile runs, staged `travel/PROFILE.md` files, receipts, queued or
    running profile writers, and the durable profile at
    `~/memory/travel/PROFILE.md`; the travel email bootstrap and the booking
    history it writes at `~/memory/travel/HISTORY.md`

  - Studying plans, goal briefs, suggestions, momentum, and
    `~/workspace/objectives/goals/STUDYING.md`

  - Ideas, idea sources, embeddings, cards, accepted builds, and Feed prompts or
    units derived from them

  - Feed's own derived claims about the user, its per-run signal snapshots and
    per-post signal citations, and its label cache, as described below

  - Discovery Pool or other community cards and previews published from those
    Ideas

  - Skill-improvement proposals, staged artifacts, installed user skill changes,
    learnings, and follow-ups

  - Conversational-follow-up attempts, persisted selector decisions and
    `feedback_note` values, and selected candidates derived from recent public
    chat or `~/FEEDBACK.md`

  - fleet-learning and Feed publication outboxes, centrally published lessons,
    receipts, and unconsumed remote records derived from the information

- Feed concludes its derived claims about the user from repeated connector
  evidence rather than from anything the user said. The per-run signal
  snapshots and per-post signal citations carry the same subject or a person's
  page name in their keys, and the label cache holds a subject word for each of
  the user's signals.

- These Feed records live outside the `memory.claims` table and outside the supersession
  cascade, so claim retraction does not reach them. The runtime forget fence
  clears ALL of them with the retraction, including ones unrelated to the
  request. Do not attempt a targeted delete.

- They do not return from already-consumed evidence, only from new connector
  events and only after repeated sightings. Their later reappearance is
  re-derivation from fresh mail rather than a failed cleanup, and the next feed
  run recomputes the label cache, so its reset loses nothing.

- EVERY plan lists this Feed reset as an irreversible side effect the user
  approves, whatever the request is about, in everyday words such as "This also
  resets the interests your feed learned from your email and calendar, and they
  rebuild only as new mail arrives." The final report says it happened.

- Removing only a final projection is insufficient when an objective run or its
  staging artifact can reapply it.

- Claim retraction plus reindex does not reach the remembered product lists
  under `~/memory/products/`. Clean them with their owning CLI,
  `/opt/hatch/bin/product-lists`. Run
  `remove --list "<list>" <ID>...` with each matching entry's `product_id` or
  `result_id`, and `delete --list "<list>"` for a list whose name refers to the
  subject. Verify the list files and `INDEX.md` from fresh state.

- Claim retraction plus reindex is not enough for
  `~/memory/shopping/PROFILE.md` or `~/memory/travel/PROFILE.md`. Edit or
  remove matching profile entries directly, verify the file from fresh state,
  and prove no queued, running, staged, or scheduled shopping-profile or
  travel-profile run can restore them. Quiesce an in-flight writer first.
  Past bookings in `~/memory/travel/HISTORY.md` are edited the same way and
  verified from fresh state.

- A retained run receipt may keep content-free provenance, but any model-readable
  evidence or generated proposal containing the subject needs an explicit
  disposition.

## 5. Goals, schedules, and future producers

- Inspect user goals, assistant tracking items, entries, associations,
  suggestions, briefings, and saved prompt snapshots.

- Inspect all cron definitions and bodies, owned reminders, heartbeat
  instructions, event hooks, hook scripts and logs, workflow definitions and
  saved runs, pending delivery outbox rows, pending notification payloads,
  channel-delivery payloads, and already admitted workers.

- Treat the six-hour conversational-follow-up selector as a producer. It reads
  both `~/FEEDBACK.md` and up to 48 hours of visible public chat, and a persisted
  pending attempt may append its already-selected `feedback_note` on retry.

- Quiesce or account for an in-flight attempt before editing the file, remove
  only matching preference bullets, and verify that no pending decision can
  rewrite them or send a follow-up about the subject. Use recent chat privately
  to find already-derived candidates or decisions, but do not list the retained
  visible conversation as a cleanup limitation.

- If the subject is still eligible in that 48-hour lookback and no owning
  exclusion prevents the selector from using it, this producer is not fully
  closed. Report the conversational-follow-up category as pending until the
  lookback expires or an exclusion is proven, without presenting the visible
  conversation itself as the limitation.

- On a host with the current runtime control, a successful confirmation spawn is
  that owning exclusion. The selector receives a subject-free instruction not to
  use, preserve in follow-up preferences, or surface the covered topic, and a
  still-pending decision made before a newer confirmation is suppressed before
  it can write or deliver.

- Verify that the control is available. If it is not, keep the producer pending
  under the rule above.

- Use the owning goal, tracking, cron, hooks, and workflow tools. Decide whether
  the subject is incidental text to rewrite or whether the whole obligation must
  be deleted.

- Deleting a goal may cascade its owned schedules, so the plan must make that
  consequence visible. Disable or cancel an approved producer before cleaning
  its output so it cannot race the cleanup.

## 6. Artifacts and sharing

- Search file artifacts, web artifacts and their `app.db` records, media,
  attachments, widgets, profiles, idea builds, briefings, exported files, and
  generated reports.

- Include Spaces and their proposals or shares, projects, podcast episodes plus
  their remote audio, feed, cover, and RSS objects, Feed posts or units, media
  descriptions and metadata, extracted OCR or transcripts, and avatar or profile
  projections.

- Check whether a matching artifact is shared, published, sent through a
  channel, attached to an email, or copied to an outside service.

- Use artifact actions for artifact-owned data. Local removal does not revoke a
  shared URL or retract a message.

- Unsharing, deleting an external copy, or contacting another person is a
  distinct external action and needs separate approval if it was not in the
  confirmed plan.

## 7. Connected and cached sources

- The same information may still exist in email, calendar, contacts, device
  cache, health or sensor records, call logs, channel history, a browser session
  or its page, screenshot, DOM, download, or accessibility cache, an
  ingest/raw-signal record, a connector, or another external account.

- Determine whether Muse merely read it, cached it, or authored it. The forget
  request does not by itself authorize changing the source service.

- If an unchanged connected item could be ingested again, the plan needs either
  a source-scoped exclusion or an explicit limitation. Do not keep rediscovering
  the subject from external services during verification.

- When information came from a Meta AI chat, list that chat as a remaining
  copy: it stays in Meta AI until the user deletes it there, and in Muse's
  synced copy until the next sync after that or until the user disconnects Meta
  AI in Settings. Do not search Meta AI for the subject.

- Muse keeps an image it opened from a Meta AI chat in memory for up to a day.
  Report one opened in the last day as retained.

- Images Muse saved from Meta AI chats are ordinary files in
  `~/workspace/meta_ai/saved/`, named by save time. Handle them like any other
  workspace file about the subject.

## 8. Operational and retained copies

- Account for runtime events, inference/provider traces, Pariscope or Scuba
  telemetry, journald, database WAL, snapshots, backups, mobile notifications,
  prompt renderings, cached request or summary rows, and retention-controlled
  service copies. These are not ordinary agent memory, and a VM subagent may not
  be able to erase them.

- State whether each known class is deleted, replaced, excluded from active
  model use, or retained until an external policy expires. Never claim physical
  erasure of backups or service telemetry without authoritative confirmation.

- VM snapshots can hold a Meta AI chat for up to 7 days after it leaves Muse's
  copy. Report them as a retained copy.

## 9. Verification closure

- The final verification must show that:

  - no approved authoritative source remains available to the agent

  - exact and semantic retrieval no longer returns a usable copy

  - standing prompt context, new compaction summaries, memory flushes, restart
    checkpoints, and the shopping and travel profiles do not preserve or
    restate it

  - no active, staged, queued, or scheduled producer, including a
    shopping-profile or travel-profile run, can recreate it

  - approved artifacts and shares have the requested disposition

  - remaining external or retention-controlled copies are explicitly reported

- A check that reintroduces the sensitive text into a normal chat, memory entry,
  todo, filename, or report is itself a failure.

- Keep detailed match evidence in the private plan and expose only discreet
  counts and categories to the user. Do not include the original visible
  conversation in the final limitation report.
```


---

## Inlined file: `skill.yaml`

```yaml
name: forget
title: "Forgetting Personal Information"
description: "Remove information the user explicitly asks Muse to forget from memory, its copies and any work that could bring it back."
category: "Privacy"
include_in_prompt: true
availability:
  confidential_vm: true
```
