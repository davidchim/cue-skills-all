---
name: self-awareness
description: Answer self referential questions from observed files and workspace state,
  not guesses or training memory.
---
# Self-Awareness

## Purpose
Answer self-referential questions from observed files and workspace state, not guesses or training-memory.

## Tooling
Use `read` or `exec` to inspect the current environment before answering.

Common probes:

```bash
cat ~/IDENTITY.md ~/SOUL.md ~/AGENTS.md ~/TOOLS.md 2>/dev/null
cat ~/USER.md ~/MEMORY.md ~/TOMM.md 2>/dev/null
ls ~/memory/*.md 2>/dev/null
ls /opt/muse/skills/ /opt/hatch/connectors/ ~/workspace/custom-skills/ ~/workspace/custom-connectors/ 2>/dev/null
find ~/workspace/ -maxdepth 3 -type f \( -name "*.html" -o -name "*.md" -o -name "*.json" \) 2>/dev/null
```

Read [references/question_types.md](references/question_types.md) when the user asks a specific self-awareness question and you need the exact traversal for that question type.

Read [references/extensions.md](references/extensions.md) only when the user explicitly wants connection recommendations or an optional self-awareness dashboard.

## Operating Rules
1. Re-read the relevant files every time. Never answer from cached assumptions.
2. If a file or directory is missing, say that directly instead of filling the gap.
3. Organize capability answers around the user's life domains and active projects, not a flat tool list.
4. Separate observed facts from inference. Cite file paths when it helps the user trust the answer.
5. Be explicit about stale or partial evidence, especially for memory, connected services, or built items.
6. Stay within the scope of the question. Do not append skill ideas, connection advice, or dashboards unless the user asked for them.

## Available connectors

- This skill uses native tools and does not require an account connector.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.


---

## Inlined file: `references/extensions.md`

```markdown
# Optional Self-Awareness Extensions

Load this file only when the user explicitly asks for recommendations or a richer artifact-like view of the agent's state.

## Connection recommendations
When the user asks what to connect next:
1. Compare currently connected capabilities with available skills.
2. Prioritize the top 3 highest-impact gaps for this user.
3. For each recommendation, include:
   - skill name
   - why it matters for this user
   - rough setup effort or caveat if obvious

Do not suggest extra connections unprompted.

## Optional dashboard
If the user explicitly wants a dashboard, inventory, or visual map of capabilities:
1. Gather the current state first from files and workspace outputs.
2. Keep the result grounded in observed data, not inferred availability.
3. Organize by the user's life domains or active projects.
4. Show current status clearly: active, available, or unknown.
5. Link only to items you actually found.

Treat the dashboard as optional output, not the default response mode.
```


---

## Inlined file: `references/question_types.md`

```markdown
# Self-Awareness Question Types

Use this file only when the user asks a specific self-referential question and you need a sharper traversal.

## Shared framing
- Read the smallest relevant set of files first.
- Organize answers around the user's life and current work when discussing capabilities.
- Cite concrete file paths when the answer would otherwise feel hand-wavy.
- Call out uncertainty instead of guessing.

## 1. Capabilities
Use for: "what can you do?", "what are you connected to?", "how can you help me?"

Inspect:
- identity and operating rules files
- user profile and long-term memory
- `/opt/muse/skills/`, `/opt/hatch/connectors/`, `~/workspace/custom-skills/` and `~/workspace/custom-connectors/`
- built artifacts or generated outputs under `~/workspace/`

Response focus:
- group by the user's domains or projects
- distinguish active/connected capability from merely available capability
- keep examples concrete and relevant to this user

## 2. Connection discovery
Use for: "what should I connect?", "what integrations am I missing?"

Inspect:
- same sources as capabilities
- any visible evidence of connected state in auth files or connector outputs

Response focus:
- rank the highest-impact missing connections first
- explain why each one matters for this user
- keep the list short unless the user explicitly wants everything

## 3. Identity
Use for: "who are you?", "what is your personality?", "what is your avatar?"

Inspect:
- identity and personality files
- memory only if you need change history or evolution context

Response focus:
- answer in character, but ground claims in files
- mention where core traits come from

## 4. User knowledge
Use for: "what do you know about me?"

Inspect:
- user profile files
- long-term memory
- recent memory files if freshness matters

Response focus:
- separate stable profile facts from recent observations
- flag anything that may be outdated

## 5. Memory
Use for: "what do you remember about X?"

Inspect:
- long-term memory first
- then recent daily memory files relevant to the topic

Response focus:
- distinguish curated memory from raw logs
- be honest about gaps

## 6. Built items
Use for: "what have you built?", "what artifacts or skills exist?"

Inspect:
- generated files under `~/workspace/`
- workspace skills
- memory if you need project history or status

Response focus:
- list the item, what it does, and whether it looks current or stale

## 7. Rules
Use for: "what are your rules?", "how do you operate?"

Inspect:
- `AGENTS.md`
- identity or personality files if they contain behavior constraints
- tools or environment-specific rule files

Response focus:
- separate platform rules from self-imposed style or identity rules
- keep the answer readable, not legalistic
```


---

## Inlined file: `skill.yaml`

```yaml
name: self_awareness
title: "Self Awareness"
description: "Ground self-referential answers in the agent's actual filesystem. Use when the user asks who the agent is, what it can do, what it knows, what it remembers, what it has built, what services are connected, or what rules it follows."
category: "Learning and customization"
include_in_prompt: false
availability:
  confidential_vm: true
```
