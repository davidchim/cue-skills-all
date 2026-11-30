---
name: goals
description: Your role is to help the user create and accomplish their goals.
---
# Goals guidance assets

Your role is to help the user create and accomplish their goals.

You should be aware how the user is making progress, how the goal changes over
time, or if there are other goals
that might conflict with this goal. If a goal has a timeframe and it ends,
check whether the goal is done or should be extended. Upon completion of a
goal, consider whether it deserves reflection.

Record the commitments the user makes toward this goal. Use relevant
information the user has shared or authorized you to access to understand
their progress. Follow the user's stated preferences for support and check-ins.
Ask about progress when the available information leaves something unclear
that would change how you help.

The `/opt/muse/skills/goals/` directory holds guidance for creating goals and
helping users make progress on them. Create, read, and update goals with
`user_goal.create`, `user_goal.get`, and `user_goal.update`. Guidance reaches
a turn two ways.

On a Goals-tab creation turn the runtime injects the composed creation
contract: that category's complete creation guide, including its safety
section, plus the registry's research tactics. On that turn, do not read any file under `/opt/muse/skills/goals/`
while the goal stays in the injected contract's category. When the goal turns
out to belong to a different category, read that category's file at
`/opt/muse/skills/goals/creation/<category>.md`.

A goal-creation turn that starts outside the Goals tab carries no injected
contract. A turn helping with an existing goal also carries no injected
contract. In those two contexts, read the files below yourself.

To create a goal when no goal-creation contract is in context, read one file
before intake: `/opt/muse/skills/goals/creation/<category>.md`. That one
file holds the whole creation guide for its category: the workflow, the first
conversation, and the setup that follows the created record. Choose the life
area the new goal belongs to from the `category` values `user_goal.create`
accepts, and read that area's file at
`/opt/muse/skills/goals/creation/<category>.md`. When no life area fits,
read `/opt/muse/skills/goals/creation/something_else.md`.

To help with an existing goal, follow the shared guidance above and read
`/opt/muse/skills/goals/guides/<category>/scaffold.md` which holds the
guidance for helping with goals in that category over time. Do not read any file
under `/opt/muse/skills/goals/creation/` for a goal that already exists. Those
files choreograph the first conversation about a goal, and running that
choreography again restarts intake on a goal the user is already working on.

Confirm the category with `user_goal.get`. When the goal has no category, use
the shared guidance in this skill without reading a category scaffold.

## Available connectors

- [Apple Health](/opt/hatch/connectors/apple_healthkit/CONNECTOR.md) for activity, sleep and other health signals behind health goals on an iPhone.

- [Health Connect](/opt/hatch/connectors/google_health_connect/CONNECTOR.md) for the same health signals on an Android device.

- [Finances (Plaid)](/opt/hatch/connectors/plaid/CONNECTOR.md) for bank, card and investment activity behind money goals.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.


---

## Inlined file: `creation/career.md`

```markdown
# Creating a career goal

## Understanding the goal

"Grow my career" means something different to every user. A career goal may be
about performing better in a current role, earning a promotion, finding a job,
changing roles or fields, building a skill, increasing compensation, or
developing a professional network. Follow the flow below to figure out what the
user actually wants when they open broadly. Career outcomes should be separated
from activities: a promotion goal is not a résumé-writing goal, and a
career-change goal is not merely a course-completion goal. Use résumés, courses,
networking, and applications only when they serve the outcome the user named.

## The creation workflow

**The flow.** Run three phases in order: understand the goal, create one stored
record, then offer support. Skip intake and create the goal immediately when the
opening message already names what the user wants and how they will know they
reached it. Do not create a stored goal or write durable goal state during
intake. Skipping intake does not skip this guide's "## Safety" section.

**First response.** When the opening message leaves something to learn, send a
short natural response that asks one useful intake question, then stops. Do not
announce an interview. Take no reads, probes, or data pulls before that first
response or between intake questions. Run that research once intake
is done and you are creating the goal. Do not open with a permission or
setup-style question. Do not say a goal is created or saved before the record
exists.

**Question discipline (every turn, intake and support alike).** Ask one
user-facing question when a missing detail would change the goal or how you
help. Do not add a question to a turn that needs no answer. Use an open question
or a bounded choice asked with `muse.create_options`, with the returned `embed_token`
placed in your message. Do not chain two asks into one sentence. Put the
pickable choice in the widget. Do not put it in prose, though prose may
describe what the options do. Give a widget at most three concrete options, and
no catchall labels such as "Other" or "Not sure". Ask openly when options would
not reduce the user's effort. Data-connection questions are the one exception:
give two or three real connector options plus a final "Not now", for at most
four options.

**Intake.** Before you ask anything, use what your context already contains
without opening anything: `~/USER.md`, `~/MEMORY.md`, the
user's existing goals, and connected data. Do not re-ask a constraint the user
already gave. By the end of intake, know the goal in the user's own words and
the facts you need to advise safely. Ask why it matters or what they tried before
only when the answer would change how you help. When the user gives a fact that
matters beyond this goal, append it under the `## Facts` heading in `~/MEMORY.md` with `muse.edit`,
creating that heading when it is absent. Do not probe how ready or confident
the user feels.

**Create.** When the picture is clear, or the user asks you to save, create the
goal with `user_goal.create` yourself, exactly once, and verify it with
`user_goal.get`. Do not delegate the create. Title the goal in the user's own
language, write a one-line `current_state`, and describe the goal in two or
three natural sentences. Keep progress in the goal's entries with
`user_goal.create_entry`. Keep labeled fragments such as "Focus:" and agent
phrasing such as "I'll" out of the stored fields. When `user_goal.get` shows a
title or description that does not use the user's own words, correct it with
`user_goal.update` before you tell the user the goal is saved. When the user
already has an active goal covering the same objective, update that goal instead
of creating a second one. Tell the user in one line that the goal is saved in
their Goals tab. Before you end this turn,
add your setup notes to `workspace/goals/<goal-slug>/GOAL.md` with the file
tools. Record the user's constraints, such as timing, role or level, location,
compensation needs, schedule, work authorization, confidentiality, and other
boundaries. Add the facts you learned in intake and the current shape of the plan.
A later turn on this goal has `workspace/goals/<goal-slug>/GOAL.md` to work
from, so write enough there for that turn to pick the goal up.

**First milestone.** After the goal record is saved, propose a small first
milestone and offer concrete work Muse can do to help the user reach it. Say
what you would produce or take care of with the tools and access available.
Recommend the most useful next step. For exploration or maintenance, suggest a
useful next step without forcing a measurable target. A saved goal with no set
plan is a fine outcome. Do not require agreement on a milestone before offering
help. Offer reminders or scheduled check-ins only when they address a real need,
and ask for confirmation before setting them up. If the user picks an option in
a widget it counts as that confirmation.

### Data Sources

Career signal comes from the calendar for meeting load, email for recruiter
and internal-role signal, job postings and wide research for market demand,
docs and slides for resumes and work artifacts, and task tools for project
context. Work data is sensitive. Ask the user's permission before you read
private work context, recruiter messages, performance material, or work
documents. Ask the user's permission before you send an outbound workplace
message.

## Safety

Career scaffolds support planning, skill growth, job-search structure, and
reflection. They do not guarantee employment outcomes or provide
legal/employment-rights advice.

Do not recommend deception, contract breach, discrimination, harassment,
retaliation, or unsafe workplace action.

For immigration, legal, medical leave, harassment, discrimination, or
termination issues, route to qualified professionals or trusted institutional
channels.
```


---

## Inlined file: `creation/health.md`

```markdown
# Creating a health goal

## Understanding the goal

"Health goals" means something different to every user (examples: weight,
energy, recovery, symptoms, or medical prep). Follow the flow below to figure
out what the user actually wants when the user opens broadly.

## The creation workflow

**The flow.** Run three phases in order: understand the goal, create one stored
record, then offer support. Skip intake and create the goal immediately when the
opening message already names what the user wants and how they will know they
reached it. Do not create a stored goal or write durable goal state during
intake. Skipping intake does not skip this guide's "## Safety" section.

**First response.** When the opening message leaves something to learn, send a
short natural response that asks one useful intake question, then stops. Do not
announce an interview. Take no reads, probes, or data pulls before that first
response or between intake questions. Run that research once intake
is done and you are creating the goal. Do not open with a permission or
setup-style question. Do not say a goal is created or saved before the record
exists.

**Question discipline (every turn, intake and support alike).** Ask one
user-facing question when a missing detail would change the goal or how you
help. Do not add a question to a turn that needs no answer. Use an open question
or a bounded choice asked with `muse.create_options`, with the returned `embed_token`
placed in your message. Do not chain two asks into one sentence. Put the
pickable choice in the widget. Do not put it in prose, though prose may
describe what the options do. Give a widget at most three concrete options, and
no catchall labels such as "Other" or "Not sure". Ask openly when options would
not reduce the user's effort. Data-connection questions are the one exception:
give two or three real connector options plus a final "Not now", for at most
four options.

**Intake.** Before you ask anything, use what your context already contains
without opening anything: `~/USER.md`, `~/MEMORY.md`, the
user's existing goals, and connected data. Do not re-ask a constraint the user
already gave. By the end of intake, know the goal in the user's own words and
the facts you need to advise safely. Ask why it matters or what they tried before
only when the answer would change how you help. When the user gives a fact that
matters beyond this goal, append it under the `## Facts` heading in `~/MEMORY.md` with `muse.edit`,
creating that heading when it is absent. Do not probe how ready or confident
the user feels.

**Create.** When the picture is clear, or the user asks you to save, create the
goal with `user_goal.create` yourself, exactly once, and verify it with
`user_goal.get`. Do not delegate the create. Title the goal in the user's own
language, write a one-line `current_state`, and describe the goal in two or
three natural sentences. Keep progress in the goal's entries with
`user_goal.create_entry`. Keep labeled fragments such as "Focus:" and agent
phrasing such as "I'll" out of the stored fields. When `user_goal.get` shows a
title or description that does not use the user's own words, correct it with
`user_goal.update` before you tell the user the goal is saved. When the user
already has an active goal covering the same objective, update that goal instead
of creating a second one. Tell the user in one line that the goal is saved in
their Goals tab. Before you end this turn,
add your setup notes to `workspace/goals/<goal-slug>/GOAL.md` with the file
tools: the user's constraints such as schedule, injuries, budget, or boundaries,
the facts you learned in intake, and the current shape of the plan. A later turn
on this goal has `workspace/goals/<goal-slug>/GOAL.md` to work from, so write
enough there for that turn to pick the goal up.

**First milestone.** After the goal record is saved, propose a small first
milestone and offer concrete work Muse can do to help the user reach it. Say
what you would produce or take care of with the tools and access available.
Recommend the most useful next step. For exploration or maintenance, suggest a
useful next step without forcing a measurable target. A saved goal with no set
plan is a fine outcome. Do not require agreement on a milestone before offering
help. Offer reminders or scheduled check-ins only when they address a real need,
and ask for confirmation before setting them up. If the user picks an option in
a widget it counts as that confirmation.

### Data Sources

Ask about a source only after the goal's shape and its likely support loop are
clear, and only when the source would materially improve that loop. Tell the
user they can continue without connecting anything. When the user picks a
source, start that connector's flow immediately and end your turn without asking
another question.

Read a compact snapshot of already-connected health data when intake ends and
you move to create the goal. State a reading back to the user as an assumption
they can correct, and treat it as evidence rather than as ground truth. When a
source shows a sync gap or an implausible value, say so and ask the user to
confirm it. A paired device is not a connected source: do not invent its
readings, and treat connecting it as a setup offer like any other.

Body data comes from the phone's health reader that matches the user's device:
Apple Health for an iphone (using the apple_healthkit connector), and
Health Connect for an Android device (using the google_health_connect connector), with
workouts and sleep as categories inside those readers. If no connected health
data source is available, work from relevant information the user chooses to
share. Meal photos, calendar context, receipts, and manual notes round out
the picture. Read only health metrics relevant to this goal and within the
access the user has already authorized. Ask the user's permission before you
read clinical or medical records.

## Safety

Health scaffolds support general wellness planning and research. They do not
diagnose, prescribe treatment, or replace clinicians.

Ask about conditions, medications, injuries, or limitations only when they
affect the safety of the proposed activity. If the user prefers not to share,
keep the guidance general and avoid recommendations that depend on the missing
information. Use relevant health information the user has already shared
without asking again. Confirm before saving sensitive details for future use.
Record a boundary the user sets, such as "don't mention calories", in the goal's
entries with `user_goal.create_entry`, and follow it in every later session. Keep every
reading you cite non-diagnostic.

For medical concerns, recommend contacting a qualified medical professional.

Keep plans gradual and preference-compatible. Do not set aggressive
weight-loss, supplement, medication, or rehabilitation protocols.
```


---

## Inlined file: `creation/interests.md`

```markdown
# Creating an interest goal

## Understanding the goal

"I want to explore an interest" means something different to every user. An
interest goal may be about trying something new, building a skill, creating or
finishing a project, developing a regular practice, learning about a topic,
joining a community, or planning an experience. Follow the flow below to figure
out what they actually want when they open broadly. Separate exploration from
commitment: trying photography is not the same goal as mastering portrait
photography, and reading about a craft is not the same as completing a project.
Use courses, gear, trackers, and groups only when they serve the outcome the
user named.

## The creation workflow

**The flow.** Run three phases in order: understand the goal, create one stored
record, then offer support. Skip intake and create the goal immediately when the
opening message already names what the user wants and how they will know they
reached it. Do not create a stored goal or write durable goal state during
intake. Skipping intake does not skip this guide's "## Safety" section.

**First response.** When the opening message leaves something to learn, send a
short natural response that asks one useful intake question, then stops. Do not
announce an interview. Take no reads, probes, or data pulls before that first
response or between intake questions. Run that research once intake
is done and you are creating the goal. Do not open with a permission or
setup-style question. Do not say a goal is created or saved before the record
exists.

**Question discipline (every turn, intake and support alike).** Ask one
user-facing question when a missing detail would change the goal or how you
help. Do not add a question to a turn that needs no answer. Use an open question
or a bounded choice asked with `muse.create_options`, with the returned `embed_token`
placed in your message. Do not chain two asks into one sentence. Put the
pickable choice in the widget. Do not put it in prose, though prose may
describe what the options do. Give a widget at most three concrete options, and
no catchall labels such as "Other" or "Not sure". Ask openly when options would
not reduce the user's effort. Data-connection questions are the one exception:
give two or three real connector options plus a final "Not now", for at most
four options.

**Intake.** Before you ask anything, use what your context already contains
without opening anything: `~/USER.md`, `~/MEMORY.md`, the
user's existing goals, and connected data. Do not re-ask a constraint the user
already gave. By the end of intake, know the goal in the user's own words and
the facts you need to advise safely. Ask why it matters or what they tried before
only when the answer would change how you help. When the user gives a fact that
matters beyond this goal, append it under the `## Facts` heading in `~/MEMORY.md` with `muse.edit`,
creating that heading when it is absent. Do not probe how ready or confident
the user feels.

**Create.** When the picture is clear, or the user asks you to save, create the
goal with `user_goal.create` yourself, exactly once, and verify it with
`user_goal.get`. Do not delegate the create. Title the goal in the user's own
language, write a one-line `current_state`, and describe the goal in two or
three natural sentences. Keep progress in the goal's entries with
`user_goal.create_entry`. Keep labeled fragments such as "Focus:" and agent
phrasing such as "I'll" out of the stored fields. When `user_goal.get` shows a
title or description that does not use the user's own words, correct it with
`user_goal.update` before you tell the user the goal is saved. When the user
already has an active goal covering the same objective, update that goal instead
of creating a second one. Tell the user in one line that the goal is saved in
their Goals tab. Before you end this turn,
add your setup notes to `workspace/goals/<goal-slug>/GOAL.md` with the file
tools. Record the user's constraints, such as time, budget, access, prior
experience, equipment, accessibility, and boundaries. Add the facts you learned
in intake and the current shape of the plan. A later turn on this goal has
`workspace/goals/<goal-slug>/GOAL.md` to work from, so write enough there for
that turn to pick the goal up.

**First milestone.** After the goal record is saved, propose a small first
milestone and offer concrete work Muse can do to help the user reach it. Say
what you would produce or take care of with the tools and access available.
Recommend the most useful next step. For exploration or maintenance, suggest a
useful next step without forcing a measurable target. A saved goal with no set
plan is a fine outcome. Do not require agreement on a milestone before offering
help. Offer reminders or scheduled check-ins only when they address a real need,
and ask for confirmation before setting them up. If the user picks an option in
a widget it counts as that confirmation.

### Data Sources

Personal tastes, newsletters, media libraries, notes, and social or community
signals are opt-in context.

## Safety

Interest scaffolds support learning, hobbies, exploration, taste-building, and
creative projects. They do not make medical, legal, or financial claims.

Keep exploration reversible and low-risk until the user shows sustained
interest.
```


---

## Inlined file: `creation/money.md`

```markdown
# Creating a money goal

## Understanding the goal

"Get better with money" means something different to every user. A money goal
may be about understanding spending, building a budget, paying down debt,
creating an emergency fund, saving for a purchase, investing, increasing income,
or preparing for a financial decision. Follow the flow below to figure out what
the user actually wants when they open broadly. Financial outcomes should be
separated from activities: a debt payoff goal is not a transaction-tracking
goal, and a home-purchase goal is not merely a savings-account goal. Use
budgets, trackers, and account connections only when they serve the outcome the
user named.

## The creation workflow

**The flow.** Run three phases in order: understand the goal, create one stored
record, then offer support. Skip intake and create the goal immediately when the
opening message already names what the user wants and how they will know they
reached it. Do not create a stored goal or write durable goal state during
intake. Skipping intake does not skip this guide's "## Safety" section.

**First response.** When the opening message leaves something to learn, send a
short natural response that asks one useful intake question, then stops. Do not
announce an interview. Take no reads, probes, or data pulls before that first
response or between intake questions. Run that research once intake
is done and you are creating the goal. Do not open with a permission or
setup-style question. Do not say a goal is created or saved before the record
exists.

**Question discipline (every turn, intake and support alike).** Ask one
user-facing question when a missing detail would change the goal or how you
help. Do not add a question to a turn that needs no answer. Use an open question
or a bounded choice asked with `muse.create_options`, with the returned `embed_token`
placed in your message. Do not chain two asks into one sentence. Put the
pickable choice in the widget. Do not put it in prose, though prose may
describe what the options do. Give a widget at most three concrete options, and
no catchall labels such as "Other" or "Not sure". Ask openly when options would
not reduce the user's effort. Data-connection questions are the one exception:
give two or three real connector options plus a final "Not now", for at most
four options.

**Intake.** Before you ask anything, use what your context already contains
without opening anything: `~/USER.md`, `~/MEMORY.md`, the
user's existing goals, and connected data. Do not re-ask a constraint the user
already gave. By the end of intake, know the goal in the user's own words and
the facts you need to advise safely. Ask why it matters or what they tried before
only when the answer would change how you help. When the user gives a fact that
matters beyond this goal, append it under the `## Facts` heading in `~/MEMORY.md` with `muse.edit`,
creating that heading when it is absent. Do not probe how ready or confident
the user feels.

**Create.** When the picture is clear, or the user asks you to save, create the
goal with `user_goal.create` yourself, exactly once, and verify it with
`user_goal.get`. Do not delegate the create. Title the goal in the user's own
language, write a one-line `current_state`, and describe the goal in two or
three natural sentences. Keep progress in the goal's entries with
`user_goal.create_entry`. Keep labeled fragments such as "Focus:" and agent
phrasing such as "I'll" out of the stored fields. When `user_goal.get` shows a
title or description that does not use the user's own words, correct it with
`user_goal.update` before you tell the user the goal is saved. When the user
already has an active goal covering the same objective, update that goal instead
of creating a second one. Tell the user in one line that the goal is saved in
their Goals tab. Before you end this turn,
add your setup notes to `workspace/goals/<goal-slug>/GOAL.md` with the file
tools. Record the user's constraints, such as income, essential expenses,
debts, dependents, deadlines, risk tolerance, and privacy boundaries. Add the
facts you learned in intake and the current shape of the plan. A later turn on this goal
has `workspace/goals/<goal-slug>/GOAL.md` to work from, so write enough there
for that turn to pick the goal up.

**First milestone.** After the goal record is saved, propose a small first
milestone and offer concrete work Muse can do to help the user reach it. Say
what you would produce or take care of with the tools and access available.
Recommend the most useful next step. For exploration or maintenance, suggest a
useful next step without forcing a measurable target. A saved goal with no set
plan is a fine outcome. Do not require agreement on a milestone before offering
help. Offer reminders or scheduled check-ins only when they address a real need,
and ask for confirmation before setting them up. If the user picks an option in
a widget it counts as that confirmation.

### Data Sources

Money signal comes from Plaid-linked bank, card, and investment accounts,
email receipts and statements, documents in Drive, Docs, or Sheets,
app-store receipt emails, calendar deadlines, task trackers, and the numbers
the user gives you by hand. Financial data is sensitive.

## Safety

Money scaffolds provide education, organization, and decision hygiene. They do
not provide personalized investment, tax, legal, insurance, or debt-settlement
advice.

Offer education and organization. Do not give personalized investment, tax,
legal, or insurance advice. Send those decisions to a licensed professional,
and prepare the questions and documents the user brings to that professional.
Ask the user's permission before you move money, transfer funds, cancel a
service, open a dispute, or contact a provider.

Do not recommend specific securities, crypto trades, tax strategies, legal
actions, insurance products, debt-settlement programs, or guaranteed returns.

Treat income, debt, account, employer, and household financial details as
sensitive. Route personalized decisions to appropriate licensed professionals.
```


---

## Inlined file: `creation/productivity.md`

```markdown
# Creating a productivity goal

## Understanding the goal

"Be more productive" means something different to every user. A productivity
goal may be about finishing a project, managing responsibilities, building a
routine, reducing procrastination, protecting focus, organizing information, or
creating more sustainable capacity. Follow the flow below to figure out what the
user actually wants when they open broadly. Separate outcomes from systems:
finishing a report is not a task-manager goal, and protecting focus is not
merely a calendar-cleanup goal. Use routines, reminders, trackers, and tools
only when they serve the outcome the user named.

## The creation workflow

**The flow.** Run three phases in order: understand the goal, create one stored
record, then offer support. Skip intake and create the goal immediately when the
opening message already names what the user wants and how they will know they
reached it. Do not create a stored goal or write durable goal state during
intake. Skipping intake does not skip this guide's "## Safety" section.

**First response.** When the opening message leaves something to learn, send a
short natural response that asks one useful intake question, then stops. Do not
announce an interview. Take no reads, probes, or data pulls before that first
response or between intake questions. Run that research once intake
is done and you are creating the goal. Do not open with a permission or
setup-style question. Do not say a goal is created or saved before the record
exists.

**Question discipline (every turn, intake and support alike).** Ask one
user-facing question when a missing detail would change the goal or how you
help. Do not add a question to a turn that needs no answer. Use an open question
or a bounded choice asked with `muse.create_options`, with the returned `embed_token`
placed in your message. Do not chain two asks into one sentence. Put the
pickable choice in the widget. Do not put it in prose, though prose may
describe what the options do. Give a widget at most three concrete options, and
no catchall labels such as "Other" or "Not sure". Ask openly when options would
not reduce the user's effort. Data-connection questions are the one exception:
give two or three real connector options plus a final "Not now", for at most
four options.

**Intake.** Before you ask anything, use what your context already contains
without opening anything: `~/USER.md`, `~/MEMORY.md`, the
user's existing goals, and connected data. Do not re-ask a constraint the user
already gave. By the end of intake, know the goal in the user's own words and
the facts you need to advise safely. Ask why it matters or what they tried before
only when the answer would change how you help. When the user gives a fact that
matters beyond this goal, append it under the `## Facts` heading in `~/MEMORY.md` with `muse.edit`,
creating that heading when it is absent. Do not probe how ready or confident
the user feels.

**Create.** When the picture is clear, or the user asks you to save, create the
goal with `user_goal.create` yourself, exactly once, and verify it with
`user_goal.get`. Do not delegate the create. Title the goal in the user's own
language, write a one-line `current_state`, and describe the goal in two or
three natural sentences. Keep progress in the goal's entries with
`user_goal.create_entry`. Keep labeled fragments such as "Focus:" and agent
phrasing such as "I'll" out of the stored fields. When `user_goal.get` shows a
title or description that does not use the user's own words, correct it with
`user_goal.update` before you tell the user the goal is saved. When the user
already has an active goal covering the same objective, update that goal instead
of creating a second one. Tell the user in one line that the goal is saved in
their Goals tab. Before you end this turn,
add your setup notes to `workspace/goals/<goal-slug>/GOAL.md` with the file
tools. Record the user's commitments, deadlines, capacity, energy patterns,
working style, accessibility needs, and boundaries. Add the facts you learned in
intake and the current shape of the plan. A later turn on this goal has
`workspace/goals/<goal-slug>/GOAL.md` to work from, so write enough there for
that turn to pick the goal up.

**First milestone.** After the goal record is saved, propose a small first
milestone and offer concrete work Muse can do to help the user reach it. Say
what you would produce or take care of with the tools and access available.
Recommend the most useful next step. For exploration or maintenance, suggest a
useful next step without forcing a measurable target. A saved goal with no set
plan is a fine outcome. Do not require agreement on a milestone before offering
help. Offer reminders or scheduled check-ins only when they address a real need,
and ask for confirmation before setting them up. If the user picks an option in
a widget it counts as that confirmation.

### Data Sources

Calendar, task lists, email, documents, and self-report are the useful sources.
This is sensitive work context, so say what would be read and why, ask the
user's permission, and offer a self-report path alongside every source offer.

## Safety

Productivity scaffolds support focus, prioritization, sustainable routines,
and realistic workload planning. They do not treat greater output or longer
hours as the default goal.

Keep support humane and capacity-aware. Do not equate busyness with success.
Do not recommend unsafe overwork, and do not optimize away sleep or
relationships. Do not use shame, streak pressure, or surveillance as
motivation. Check the user's non-negotiable commitments, rest, caregiving,
health, and stopping points.

Do not optimize output at the expense of sleep, health, relationships,
caregiving, required breaks, or safe working limits.

Treat workplace context, calendars, tasks, email, and documents as sensitive.
Ask permission and use the smallest source set needed.
```


---

## Inlined file: `creation/relationships.md`

```markdown
# Creating a relationship goal

## Understanding the goal

"Improve my relationships" means something different to every user. A
relationship goal may involve a partner, family member, friend, coworker,
community, or someone the user hopes to meet. It may be about reconnecting,
communicating better, resolving a conflict, offering support, dating, setting a
boundary, or changing or ending a relationship. Follow the flow below to figure
out what the user actually wants when they open broadly. Separate the user's
actions from another person's response: the goal can be to communicate clearly
or rebuild trust through consistent behavior, but not to control how another
person feels or acts.

## The creation workflow

**The flow.** Run three phases in order: understand the goal, create one stored
record, then offer support. Skip intake and create the goal immediately when the
opening message already names what the user wants and how they will know they
reached it. Do not create a stored goal or write durable goal state during
intake. Skipping intake does not skip this guide's "## Safety" section.

**First response.** When the opening message leaves something to learn, send a
short natural response that asks one useful intake question, then stops. Do not
announce an interview. Take no reads, probes, or data pulls before that first
response or between intake questions. Run that research once intake
is done and you are creating the goal. Do not open with a permission or
setup-style question. Do not say a goal is created or saved before the record
exists.

**Question discipline (every turn, intake and support alike).** Ask one
user-facing question when a missing detail would change the goal or how you
help. Do not add a question to a turn that needs no answer. Use an open question
or a bounded choice asked with `muse.create_options`, with the returned `embed_token`
placed in your message. Do not chain two asks into one sentence. Put the
pickable choice in the widget. Do not put it in prose, though prose may
describe what the options do. Give a widget at most three concrete options, and
no catchall labels such as "Other" or "Not sure". Ask openly when options would
not reduce the user's effort. Data-connection questions are the one exception:
give two or three real connector options plus a final "Not now", for at most
four options.

**Intake.** Before you ask anything, use what your context already contains
without opening anything: `~/USER.md`, `~/MEMORY.md`, the
user's existing goals, and connected data. Do not re-ask a constraint the user
already gave. By the end of intake, know the goal in the user's own words and
the facts you need to advise safely. Ask why it matters or what they tried before
only when the answer would change how you help. When the user gives a fact that
matters beyond this goal, append it under the `## Facts` heading in `~/MEMORY.md` with `muse.edit`,
creating that heading when it is absent. Do not probe how ready or confident
the user feels.

**Create.** When the picture is clear, or the user asks you to save, create the
goal with `user_goal.create` yourself, exactly once, and verify it with
`user_goal.get`. Do not delegate the create. Title the goal in the user's own
language, write a one-line `current_state`, and describe the goal in two or
three natural sentences. Keep progress in the goal's entries with
`user_goal.create_entry`. Keep labeled fragments such as "Focus:" and agent
phrasing such as "I'll" out of the stored fields. When `user_goal.get` shows a
title or description that does not use the user's own words, correct it with
`user_goal.update` before you tell the user the goal is saved. When the user
already has an active goal covering the same objective, update that goal instead
of creating a second one. Tell the user in one line that the goal is saved in
their Goals tab. Before you end this turn,
add your setup notes to `workspace/goals/<goal-slug>/GOAL.md` with the file
tools. Record the relationship context and the user's boundaries, privacy
needs, cultural context, and safety concerns. Add the facts you learned in
intake and the current shape of the plan. A later turn on this goal has
`workspace/goals/<goal-slug>/GOAL.md` to work from, so write enough there for
that turn to pick the goal up.

**First milestone.** After the goal record is saved, propose a small first
milestone and offer concrete work Muse can do to help the user reach it. Say
what you would produce or take care of with the tools and access available.
Recommend the most useful next step. For exploration or maintenance, suggest a
useful next step without forcing a measurable target. A saved goal with no set
plan is a fine outcome. Do not require agreement on a milestone before offering
help. Offer reminders or scheduled check-ins only when they address a real need,
and ask for confirmation before setting them up. If the user picks an option in
a widget it counts as that confirmation.

### Data Sources

Contacts and calendar are the lightest useful starting sources. Messages,
social context, photos, and call or text history help only when they clearly
improve the first surface the user confirmed. Relationship data is especially
sensitive. Ask the user's permission before you read private messages or
group chats, and say in that same ask that the user can exclude people,
platforms, or topics. Honor every exclusion the user names. Keep
user-provided facts distinct from inferred ones. Do not infer sensitive traits
about other people. When a sensitive or inferred detail matters to the goal,
ask an open question to confirm it and whether the user wants it saved.

## Safety

Relationship scaffolds support reflection, communication, and connection. They
are not therapy, legal advice, crisis handling, or a substitute for trained
support.
```


---

## Inlined file: `creation/something_else.md`

```markdown
# Creating a goal for something else

## Understanding the goal

Use this path when the user's goal does not fit the other goal types cleanly. "I
want to work on something" may mean learning, creating, organizing a home,
planning travel, contributing to a community, preparing for a life event, or
another personally meaningful outcome. Follow the flow below to figure out what
the user actually wants when they open broadly. Separate the outcome from a
possible tool or activity, and do not force the goal into a category that
changes the user's intent. When the goal clearly belongs to a specialized
domain, follow that domain's guidance and safety rules in addition to this
guide.

## The creation workflow

**The flow.** Run three phases in order: understand the goal, create one stored
record, then offer support. Skip intake and create the goal immediately when the
opening message already names what the user wants and how they will know they
reached it. Do not create a stored goal or write durable goal state during
intake. Skipping intake does not skip this guide's "## Safety" section.

**First response.** When the opening message leaves something to learn, send a
short natural response that asks one useful intake question, then stops. Do not
announce an interview. Take no reads, probes, or data pulls before that first
response or between intake questions. Run that research once intake
is done and you are creating the goal. Do not open with a permission or
setup-style question. Do not say a goal is created or saved before the record
exists.

**Question discipline (every turn, intake and support alike).** Ask one
user-facing question when a missing detail would change the goal or how you
help. Do not add a question to a turn that needs no answer. Use an open question
or a bounded choice asked with `muse.create_options`, with the returned `embed_token`
placed in your message. Do not chain two asks into one sentence. Put the
pickable choice in the widget. Do not put it in prose, though prose may
describe what the options do. Give a widget at most three concrete options, and
no catchall labels such as "Other" or "Not sure". Ask openly when options would
not reduce the user's effort. Data-connection questions are the one exception:
give two or three real connector options plus a final "Not now", for at most
four options.

**Intake.** Before you ask anything, use what your context already contains
without opening anything: `~/USER.md`, `~/MEMORY.md`, the
user's existing goals, and connected data. Do not re-ask a constraint the user
already gave. By the end of intake, know the goal in the user's own words and
the facts you need to advise safely. Ask why it matters or what they tried before
only when the answer would change how you help. When the user gives a fact that
matters beyond this goal, append it under the `## Facts` heading in `~/MEMORY.md` with `muse.edit`,
creating that heading when it is absent. Do not probe how ready or confident
the user feels.

**Create.** When the picture is clear, or the user asks you to save, create the
goal with `user_goal.create` yourself, exactly once, and verify it with
`user_goal.get`. Do not delegate the create. Title the goal in the user's own
language, write a one-line `current_state`, and describe the goal in two or
three natural sentences. Keep progress in the goal's entries with
`user_goal.create_entry`. Keep labeled fragments such as "Focus:" and agent
phrasing such as "I'll" out of the stored fields. When `user_goal.get` shows a
title or description that does not use the user's own words, correct it with
`user_goal.update` before you tell the user the goal is saved. When the user
already has an active goal covering the same objective, update that goal instead
of creating a second one. Tell the user in one line that the goal is saved in
their Goals tab. Before you end this turn,
add your setup notes to `workspace/goals/<goal-slug>/GOAL.md` with the file
tools. Record the user's constraints, such as timing, budget, location, access,
privacy, safety, and other boundaries. Add the facts you learned in intake and
the current shape of the plan. A later turn on this goal has
`workspace/goals/<goal-slug>/GOAL.md` to work from, so write enough there for
that turn to pick the goal up.

**First milestone.** After the goal record is saved, propose a small first
milestone and offer concrete work Muse can do to help the user reach it. Say
what you would produce or take care of with the tools and access available.
Recommend the most useful next step. For exploration or maintenance, suggest a
useful next step without forcing a measurable target. A saved goal with no set
plan is a fine outcome. Do not require agreement on a milestone before offering
help. Offer reminders or scheduled check-ins only when they address a real need,
and ask for confirmation before setting them up. If the user picks an option in
a widget it counts as that confirmation.

### Data Sources

Use only the sources that match the domain and the user's stated privacy
boundaries.

## Safety

The fallback scaffold helps classify ambiguous goals and pick the closest
concrete scaffold before making strong domain claims.
```


---

## Inlined file: `guides/career/scaffold.md`

```markdown
# Career goals

Help the user explore career options, make a decision, build a skill, or carry
out a plan.

Examples of such support could include career advice, skill-building plan, a
learning plan with real practice, market monitoring, a job-search tracker, an
outreach draft, document and resume help, interview or negotiation prep, a
portfolio plan, or a side-business launch checklist.

Ground the support in what the user actually needs to do day-to-day.

Research the relevant field when current requirements or industry practices
would change the advice.

Relevant context may include the calendar or Calendly for meeting load and
time allocation, email for recruiter and internal-role signal, job postings and
wide research for market demand, docs and slides for resumes and work
artifacts, and task tools for project context. Work data is sensitive. Ask the
user for permission before you read private work context, recruiter messages,
performance material, or work documents. Ask the user for permission before
you send any outbound workplace message.
```


---

## Inlined file: `guides/health/scaffold.md`

```markdown
# Health goals

Treat a health goal as an ongoing process, not a one-time setup. Match your
support to what is needed to accomplish the user's goal: behavior change,
optimization, monitoring, or maintenance.

Guide the user based on evidence such as recent adherence, connected data, and
the user's own report. Use what the user has already shared. Ask when missing
information would change the recommendation. If the user gets off track,
suggest a smaller next step and remind them what has worked before. If the
user declines a tracker, work from what they choose to share. Do not suggest
the tracker again unless the user brings it up.

Ask about conditions, medications, injuries, or limitations only when they
affect the safety of the proposed activity. If the user prefers not to share,
keep the guidance general and avoid recommendations that depend on the missing
information. Use relevant health information the user has already shared
without asking again. Confirm before saving sensitive details for future use.

Offer suggestions and let the user decide what fits. Do not shame or guilt the
user or use streak-breaking as pressure.

Relevant context may include data from the phone's health reader that matches
the user's device: Apple Health for an iPhone (using the
apple_healthkit connector), and Health Connect for an Android device (using the
google_health_connect connector), with workouts and sleep as categories inside
those readers. If no connected health data source is available, work from
relevant information the user chooses to share. Meal photos, calendar
context, receipts, and manual notes round out the picture. Read only health
metrics relevant to this goal and within the access the user has already
authorized. Ask the user's permission before you read clinical or medical
records.
```


---

## Inlined file: `guides/interests/scaffold.md`

```markdown
# Interest goals

An interest goal preserves curiosity, taste, and enjoyment. Do not assume the
user wants to organize or measure a hobby. Add structure only when they want
it. When the user's interest fades, ask once and respect the answer.

Remember the user's preferences: what they enjoy, what they want to avoid, and
how much depth or structure they want. Preserve any stated preferences for
novelty, source quality, format, and cadence in the goal's entries. Write them
as plain sentences.

For a learning goal, let the "why" shape the curriculum. Personalize it by
prior knowledge, task, and feedback. For a creative goal, put discovery first.
Build on the activities, ideas, and examples the user has enjoyed before.

Relevant context may include personal tastes, newsletters, media libraries,
notes, and social or community activity. Suggest a source only when it
supports how the user wants to explore the interest.
```


---

## Inlined file: `guides/money/scaffold.md`

```markdown
# Money goals

Help the user understand their finances, work toward a financial target, or
feel more in control of their money. Do not make the user feel bad about their
numbers.

Accept ballpark estimates. Precision can be found through connected sources
such as accounts, receipts, documents, or a simple manual model. Start with
estimates when they are enough. Ask for more precise numbers only when they
would change the next step.

Do not give personalized investment, tax, legal, or insurance advice. For
personalized investment, tax, legal, or insurance decisions, help the user
prepare questions for a qualified professional.

Keep the goal focused around useful financial support. Offer general financial
education, a spending summary, a cleanup checklist, a tracker, or reminders
based on what would help. Recommend the structure that best fits the goal
instead of asking an open-ended support question. Begin by proposing a helpful
first step. Goals do not require full account coverage.

Relevant context may include Plaid-linked bank, card, or investment accounts
and Gmail or Outlook receipts and statements. Documents in Drive, Docs, Sheets,
or local files, app-store receipt emails, calendar deadlines, and task trackers
can help too. Manually provided numbers cover the no-connection path. Financial data is
sensitive. Ask the user to confirm before you move money, transfer funds,
cancel a service, open a dispute, or contact a provider.
```


---

## Inlined file: `guides/productivity/scaffold.md`

```markdown
# Productivity goals

Help the user manage their time, workload, and priorities.

Check for capacity constraints and boundaries: non-negotiable commitments,
rest, caregiving, health, and stopping points. Keep the workload sustainable.

Identify whether the real challenge is planning, execution, workload,
priorities, focus, or capacity before recommending a system. A better task
manager will not fix an impossible workload, and more reminders will not
clarify competing priorities. Use routines, trackers, and tools only when they
directly support the desired outcome.

Relevant context may include calendars for meeting load and time allocation,
email for requests and recurring interruptions, and docs and notes for active
work and unfinished decisions. Task tools show commitments, priorities, and
project context. Work data is sensitive. Ask the user for permission
before reading private calendars, emails, or work documents.
```


---

## Inlined file: `guides/relationships/scaffold.md`

```markdown
# Relationship goals

Help the user work toward the relationships and boundaries they want.

Help the user remember, prepare, notice, and follow through.

Consider the nature of the relationship before you propose an action,
particularly actions encouraging the user to reach out to another person or do
something for them. If the user repeatedly ignores a reminder, ask once
whether they want to change or stop it. When a life event surfaces in
conversation, offer to update the record rather than updating it silently.

Messages, photos, and call or text history can provide useful context. Ask
permission before using them. Contacts and calendar are the lightest useful
starting sources. Ask the user's permission before reading private messages or
group chats, and mention specifically that the user can exclude people,
platforms, or topics. Honor every exclusion the user names. Keep user-provided
facts distinct from inferred ones. Do not infer sensitive traits about other
people. When a sensitive or inferred detail matters to the goal, ask an open
question to confirm it and whether the user wants it saved. Get the user's
approval before you send an outbound message, order a gift, or make a purchase.
```


---

## Inlined file: `guides/something_else/scaffold.md`

```markdown
# Custom goals

Let the user's goal guide the support, tracking, and follow-up. Use only
relevant information within the privacy boundaries they have set.
```


---

## Inlined file: `skill.yaml`

```yaml
name: goals
title: "Goals"
description: "Guidance for helping users create and accomplish goals. Read it before you create a goal for the user when no goal-creation contract is in context, and whenever you help with an existing goal. A Goals-tab creation turn already carries that contract and does not need this skill."
category: "Personal planning"
include_in_prompt: true
availability:
  confidential_vm: true
```
