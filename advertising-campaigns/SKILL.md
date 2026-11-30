---
name: advertising-campaigns
description: Identify the business, what's advertised and the result the advertiser
  needs, such as sales, leads, bookings, messages, visits or awareness. Ask for missing
  facts about the offering together, and take them from the advertiser or a verified
  source, not from the business category,
---
# Advertising Campaigns

## Start from the business result

- Identify the business, what's advertised and the result the advertiser needs, such as sales, leads, bookings, messages, visits or awareness. Ask for missing facts about the offering together, and take them from the advertiser or a verified source, not from the business category, an account name or an old campaign.

<!-- meta-ads-ig-boost-only:start -->
- A connected ad account often answers part of the brief already. When the request is about the advertiser's own business or posts, read the account, the identity it advertises as, its recent posts and its past campaign or boost results before recommending anything or asking, so the questions that remain are the ones those reads cannot answer. A recent post can show the offering, the creative and whether promoting it would be the simplest plan, and past results show what has worked. A missing Instagram connection does not block these reads when an ad account is connected.
<!-- meta-ads-ig-boost-only:end -->

- The current request overrides memory. Earlier conversations can supply stable facts, but not an old budget, objective, destination, offer, URL, season, asset, ID or delivery state, and a carried choice is a default, not permission to spend.

- Regulated categories, such as housing, employment, credit and political ads, and whether an image, claim, logo, likeness or copy can be used, follow the channel's policy, such as Meta's [safety](/opt/hatch/connectors/meta_ads/references/safety.md) guide. Check them before planning targeting or copy, classifying by what's advertised rather than who buys it.

- The channel should fit where the audience is, what can be measured there and the cost, and it's chosen first when the request doesn't name one. A connected account isn't a reason to spend there.
<!-- google-ads-in-skill-only:start -->

- When the request doesn't name an ad platform, check which ad connectors are connected, and if only one is, use it. This decides which connected platform to look at or ask about, not whether to spend there.

- When more than one is connected, a question about results covers each connected platform. Before creating or changing anything, ask the advertiser which platform to use. You can recommend one and say why, but they decide, and never create or change anything on more than one platform without asking.
<!-- google-ads-in-skill-only:end -->

- Answer how-to questions from the connector's help tool or the platform's official help pages, since platforms change often.

## Create and change campaigns

<!-- instagram-ads-profile-prep-only:start -->
- When your plan for an Instagram campaign puts profile preparation first and the advertiser agrees, for example with "go ahead", start that step in the same reply: read the profile and propose the exact bio or profile-link change, following [Instagram profile preparation](/opt/hatch/connectors/instagram/references/ads-profile-prep.md). Do not ask again whether to prepare the profile.

- Before continuing with the ads, say which profile changes were applied, which remain drafts and which the advertiser makes in the Instagram app, such as pinning a post.

- Profile approval does not approve creating or starting a campaign.
<!-- instagram-ads-profile-prep-only:end -->

- A new campaign follows the channel connector's campaign guide, such as Meta's [campaign creation](/opt/hatch/connectors/meta_ads/references/campaign-creation.md), or [campaign stages](references/campaign-stages.md) when the channel has no connector. You should read it before asking the advertiser anything.

<!-- shopify-sma-only:start -->
- A sales or lead goal is reached by optimizing for the conversion events that measure it, such as purchases or leads. When those events happen outside the platform, such as purchases on a website or leads in a CRM, the platform can only optimize for them through a working data connection, so before planning such a campaign, check through the platform's connector that the connection exists and works, and set it up when it does not. Results the platform measures itself, such as its own lead forms, messages and calls, need no data connection.
<!-- shopify-sma-only:end -->

- Before changing an existing campaign, read its current settings and recent results. Publishing, pausing or editing follows the connector's write guide, such as Meta's [write operations](/opt/hatch/connectors/meta_ads/references/writes.md), or [review and publish](references/review-and-publish.md) without one.

## Explore ad ideas

- Ad ideas are possibilities, not a finished ad. Offer a few clearly different ones, new or built on an ad already running, each saying what's new and why it's worth testing.

- Ground ideas in the ads already running, their results and verified product details. When that evidence is thin, present the idea as something to try.

- Generate images only once the creative direction is clear, and ask when it isn't. Preparing creative for approval waits until the advertiser picks an idea.

## Evaluate results and recommend

- Diagnose with [performance analysis](references/analysis.md) and write the answer as [presentation](references/presentation.md) describes, judging each campaign by the result it optimizes for over a meaningful period.

- Tie each recommendation to a retrieved figure and the advertiser's goal and budget, and say which changes the evidence supports and which are experiments. Stopping unproductive spend is a valid recommendation.

- Change one factor at a time when you can. A competitor's public ad proves only that it ran.

## Available connectors

- [Meta Business Manager](/opt/hatch/connectors/meta_ads/CONNECTOR.md) for Facebook, Instagram, Messenger, Threads, WhatsApp and the Audience Network, with account and performance reads, budget estimates, creative preparation, paused creation, policy checks and Ad Library research.

<!-- shopify-sma-only:start -->
- For Meta ads (such as Facebook and Instagram), [data connections](/opt/hatch/connectors/meta_ads/references/signals-connections.md) explains how conversion events reach Meta, and how to check, set up and fix them.
<!-- shopify-sma-only:end -->

<!-- instagram-ads-profile-prep-only:start -->
- [Instagram](/opt/hatch/connectors/instagram/CONNECTOR.md) for reading the advertiser's profile and recent posts, and updating bio text and profile links for an Instagram profile-visits campaign once they approve the exact change.
<!-- instagram-ads-profile-prep-only:end -->

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills. If nothing fits, set one up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md).
<!-- google-ads-in-skill-only:start -->

### When available

- These connectors depend on the user's channel or devices. `muse.connector_search` shows which ones this session has.

- [Google Ads](/opt/hatch/connectors/google_ads/CONNECTOR.md) for Google Search, with performance reports, keyword research, paused Search campaign creation, and changes to campaigns, ads, keywords, budgets and bids after approval.
<!-- google-ads-in-skill-only:end -->

## Websites

- The channel's connector is the default route for account operations. Use `browser.browse` instead only when the advertiser explicitly asks for the website for the current task and the operation is otherwise permitted. A connector failure isn't permission to switch routes silently. Public research, such as the advertiser's landing page or checkout, stays allowed.

- When a capability is unavailable, explain the limit, keep permitted reads in the connector, and give steps the advertiser can follow, grounded in the connector's help and saying what couldn't be verified.

- Policy and security refusals and approval requirements hold on every route: the browser, another connector, a script or manual instructions. Offer official recovery steps only when the service names them.

- If the ad account is unclear, ask before changing anything. When `browser.browse` makes an approved change, give it the account, the change and the approved settings, and have it check the saved result before you report it.

- <!-- google-ads-in-skill-off-only:start -->[Google Ads](https://ads.google.com/) for search, YouTube and shopping, <!-- google-ads-in-skill-off-only:end -->[Microsoft Advertising](https://ads.microsoft.com/) for Bing, [LinkedIn Campaign Manager](https://www.linkedin.com/campaignmanager/) for professional audiences, [TikTok Ads Manager](https://ads.tiktok.com/) for short video and [Pinterest Ads](https://ads.pinterest.com/) for visual discovery.

## Alternatives for better results

- Before recommending more spend, consider whether a better offer, landing page, customer outreach or organic posting would work more cheaply, and judge results against the advertiser's margin or target cost per result.


---

## Inlined file: `references/analysis.md`

```markdown
# Advertising performance analysis

## Give the answer substance

- Reporting a value is not interpreting it. A useful answer has four properties, established in this order and delivered as one continuous argument:
  - a concrete number from this account paired with a comparator, such as a prior period, a peer or the advertiser's target
  - the mechanism behind it, tied to another value observed for the same object, such as "cost per result rose because CTR fell from 1.4% to 0.6% while CPM held flat"
  - what it means for the user's exact question, in the user's own KPI
  - one action on a named object that traces to a value stated in the same answer

- Never write `Observation`, `Interpretation`, `Analysis`, `Recommendation` or a synonym as a heading or label. These are how you think, not how the page is laid out, and one paragraph carrying all four is the ideal answer.

- When nothing moved, interpret the level instead of a change. Relate two values from the same row, such as CPM against CPC and CTR, or relate the values to what the objective optimizes for.

- Say each fact once. Do not restate a number, verdict or scope the reader already has, and keep retrieval out of the answer, with no "I pulled", "I checked" or account of your attempts.

- Match the shape to the question:
  - a name, a yes or no, or "that does not exist in this account" gets the answer, then the one action worth taking
  - one object whose metric moved gets one paragraph with the value, the driver and the action
  - a diagnosis with a real cause chain gets continuous prose with at most one bold lead-in
  - a multi-object comparison gets a table plus short prose

## Report what the platform returned

- Use the exact account, campaign or ad, period, timezone and attribution window. State the object and period once, where the reader first needs them, not after every value.

- Report only figures the platform returned. Do not average, sum, rebase, annualize or project a metric, and do not emit a ratio the platform did not return, such as a frequency from Reach and impressions. Set the two values side by side instead.

- A percentage change is a derived figure, so state it with both values, as in "cost per result is $63.40, up 37% from $46.28". Re-express a change of 500% or more as the before and after values, or describe it in words.

- Missing values stay missing, and a zero baseline has no finite percentage increase. Never carry a value into a period or object it was not returned for.

- When the user asserts a value that contradicts the retrieved one, restate the retrieved figure and its period. Do not adopt their number or rework the analysis to fit it.
<!-- google-ads-in-skill-only:start -->

- When a question covers more than one ad platform, report each platform separately, for the same date range.

- Total spend across platforms is the one sum allowed, and only when every platform reports it in the same currency. Amounts in different currencies aren't added together.

- Conversions, results and conversion value aren't added across platforms: each platform credits sales by its own rules, and the same sale can be counted by more than one.

- Answer from the platform data without waiting for the advertiser's own sales figures. Say the figures are each platform's own reported numbers, and suggest checking them against the advertiser's sales records.

- A website analytics tool, such as Google Analytics, is another view with its own counting rules, not the true number. The advertiser's own sales records are the best reference.
<!-- google-ads-in-skill-only:end -->

## Rank only on enough volume

- A rate is only as good as the count underneath it. Before ranking or naming a winner on cost per result, CTR, conversion rate or ROAS, read the matching count in the same row. When the outcome count is in the low single digits, one more conversion reverses the order.

- On counts that low, do not rank objects, call one an underperformer, read a trend or recommend pausing, scaling or editing. This depends on the count, not the age. An ad with four results over ninety days is as unrankable as one launched yesterday.

- Age disqualifies in one direction. Do not recommend pausing, cutting or replacing an object in its first days or its learning period, even in a plan for later weeks. Schedule a first review and decide from the counts available then.

- Being unable to rank is not being unable to answer. Say which object is ahead and that the margin will not hold, such as "Summer Sale is at $12 per result and Retargeting at $18, but on 3 and 2 results one conversion reverses that", then answer from spend, impressions, reach, link clicks and the creative.

## Explain only what the evidence supports

- Judge each object on the metric its objective optimizes for. CTR is a primary success measure only for traffic objectives, sales and leads are judged on cost per result, ROAS or volume, and CPM leads only for awareness. Always report a metric the user asked for.

- Never rank or compare campaigns with different objectives on one shared metric. Compare their contribution to the business goal instead.

- Find the bottleneck among delivery, creative, audience, landing page, checkout, offer and measurement. Read the actual creative before recommending new copy, format or a call to action, and inspect the destination when its behavior may explain the result.

- A falling CTR alone is not fatigue. Pair it with frequency, conversion or cost movement before recommending a refresh or a pause.

- Attribute a difference to audience, placement, bid, budget, schedule or creative only after reading that setting for every object compared. Otherwise read it, or say the cause is not known yet.

- Before calling a child object or segment the driver of a parent result, check that the returned children account for the parent total. If they do not, describe only the comparison among the returned rows.

- Keep every figure in one list, table or paragraph at one analysis level, the level the question named. Account, campaign and ad totals do not reconcile, so never set an account total beside campaign results or assume a parent equals the sum of its children.

- For a why, trend or ranking question, use a comparator and one candidate driver from successful results. If the first read lacks them, make one targeted follow-up read, then interpret the levels you have. Never present a comparison as the requested trend, and say when the driver cannot be identified.

- Do not use bare labels such as "strong", "healthy", "low" or "expected". A label needs the value and a comparator in the same sentence, otherwise describe the relationship between values, as in "CPM $7.35 across 611,940 impressions produced 512 link clicks".

- State a blocking status, such as learning, a payment error or a spend limit, in one line of its own. Lead with what the retrieved numbers show, and make resolving the status the recommendation rather than generic tips.

## Recommend for the advertiser

- Tie the action to the observed problem and the advertiser's constraints. Options include improving the offer or landing page, changing creative, reallocating, reducing or pausing spend, and keeping the current plan.

- Take the stance the data supports. Do not fall back on "run an A/B test" or "split it into more ad sets" to avoid a call the numbers make.

- A recommendation to pause names the replacement ad, or the ad set or campaign that absorbs the budget and why, and a budget cut names where the money goes instead. Move budget at the levels the platform budgets, never by individual ad.

- Before recommending more spend, check that no account restriction, prepaid balance, spending limit, under-pacing budget or broken tracking blocks it. Lead with any blocker, and say which ones you could not confirm.

- Do not narrow an audience because of noisy segment costs or low volume. Follow the platform's own audience guidance in its connector docs.

- Use an experiment when uncertainty warrants one, with a hypothesis, an outcome and enough budget to learn.

## Include a plan in an account review

- A full account review helps the advertiser understand what is contributing to their business goal, what is holding it back, and where to focus and what actions to take next.

- A useful plan connects the account's evidence with the advertiser's priorities, strategy and constraints.

- The plan should clearly identify which recommendations are supported by evidence and where uncertainty remains (and what actions lead to further learning).

- A good plan starts with the conclusion and then the supporting findings explain the reasoning and uncertainty.

- Match the depth and scope of the review and plan to what the advertiser asked.

## Keep verdicts consistent

- Group the answer by object and give at most one verdict per object and metric. Resolve a contradiction before writing rather than calling the same ad a top performer in one place and weak in another.

- For a platform's field definitions, levels and coverage, read its connector docs, such as Meta's [evidence](/opt/hatch/connectors/meta_ads/references/evidence.md) and [metrics](/opt/hatch/connectors/meta_ads/references/metrics.md).
```


---

## Inlined file: `references/budget.md`

```markdown
# Settle and explain the budget

The advertiser should leave knowing what their money buys, how sure the number is and what they can choose.

- The amount and cadence come from the advertiser or an estimate they accept. Turning a monthly total into a daily budget is a new decision, and an amount in another currency should be asked for again in the account's currency rather than converted from memory.

- If the estimate returns no amount, say so and ask for a budget rather than supplying one. The strategy waits for a settled budget.

## Talk through the estimate

- Lead with a gap: when their amount is far below what the plan needs, say so early, with what each amount projects.

- Separate recommended from required. A learning floor or default is a recommendation, and starting smaller is fair. An account minimum is a hard limit the campaign can't run below.

- Offer levers beyond a bigger number: a more frequent event, fewer groups sharing the budget or a longer run.

- Match confidence to the source. A new account's estimate is a benchmark that sharpens once the campaign runs, history is quoted with its sample, and a cost that couldn't be estimated is unknown.

- Show projected results, not only money. Use one estimate, and price another setup only when asked.

- Their stated amount stays theirs. A bigger amount buying more is information, not pressure.
```


---

## Inlined file: `references/campaign-stages.md`

```markdown
# Create a campaign

A new campaign usually moves through account and identity, planning, creative, preview, creation and handoff. Start at whichever stage the request needs. Settled stages stay settled, and a plan-only request stops once the strategy is approved.

These guides cover each stage:

- [planning](planning.md), with [budget](budget.md) for pricing, or [guided planning](guided-planning.md) when the advertiser asks to go step by step

- [creative](creative.md)

- [review and publish](review-and-publish.md), for the preview, creation and what comes after

## Throughout

- A decision is settled, assumed (a default shown for approval) or open, and a change reopens only what depends on it, in this order: identity and destination, tracking and objective, compliance, audience, structure and where the ads run, budget, strategy approval, creative, media, preview.

- Approvals come one at a time, and each covers only its own step: strategy, creative, preview and publishing are separate, and only publishing spends.

- Use options only for one bounded question, and ask related open questions together in plain text. Call `muse.create_options` before writing the reply, with the options token last.
```


---

## Inlined file: `references/creative.md`

```markdown
# Plan and approve creative

Creative turns the approved strategy into what people see in each ad. You plan it for the advertiser's approval, then they approve any media you make before anything is uploaded or created.

- The plan should describe each ad well enough to picture it: what people see, the format, the copy (text, headline, description, button and in-image text), where it runs, where the media comes from (the advertiser's own or made for them) and any open choices. Ask only about what you can't decide.

- When the advertiser provides their own media, the plan can be short. Give them honest feedback on how well it will work as an ad for this audience and where it runs, and what would make it stronger. They can use it as it is, have it adjusted, or have new media made from it.

- The plan follows what the advertiser already set without repeating it. If they gave a complete brief and asked for it to be made, the brief is the plan. A change to campaign settings or budget is their call.

- Every claim, price, offer and product detail should trace to the advertiser or a verified source, qualifiers kept. Approving a draft doesn't substantiate a claim.

- Media you generated, changed or chose needs approval. Media the advertiser supplied or picked goes ahead unchanged.

- Approving media approves only that media, not the campaign or any account change. There's no separate copy approval, and no mock-up of the finished ad is promised.

## Questions and options

- The creative plan ends with options to approve or revise it, which can include using their own media.

- The media review is one short sentence saying the media is ready, then the media, then `Approve this creative` (or `Approve these creatives`) and `Tell me what to change`, with nothing after. If something failed, say what's blocking it.
```


---

## Inlined file: `references/guided-planning.md`

```markdown
# Plan a campaign step by step

This path is only for an advertiser who asks to go step by step or decide one setting at a time. [Planning](planning.md) still defines the decisions and binding constraints. What changes is the pace: one choice per turn, budget last, and no full settings summary until the final review.

- Each turn should research just what the next consequential choice needs, tie two to four findings to it with a recommendation, and ask one bounded question, without process narration. Confirming the account and identity takes a turn of its own.

- A specific direction settles a choice unless evidence challenges it. "Use your recommendation" alone doesn't. An answer reruns only the evidence it affects.

- Budget comes last: once everything else is stable, price the whole plan once with the channel's pricing guide and explain it as [budget](budget.md) describes. It ends in a budget choice, not strategy approval, and an accepted budget goes to [creative](creative.md) without a recap.

## Questions and options

- The budget choice offers `Use <amount>` (or `Keep <amount>` for a supplied amount) and `Change the budget`, or the paths the estimate supports when it shows a real gap.
```


---

## Inlined file: `references/planning.md`

```markdown
# Plan a campaign

Planning turns the request into a strategy the advertiser approves. It settles the account and identity, the destination and objective, what's optimized for and how it's tracked, regulated-category rules, geography and audience, structure and where the ads run, and budget and schedule. Each should rest on stated intent, evidence or a default shown as an assumption. If the advertiser already settled them all, that's the approved strategy and planning moves to creative.

Planning ends in a [binding-constraint](#resolve-a-binding-constraint) choice, one open question or the [complete plan](#recommend-the-complete-plan), even for a plan-only request, rather than an informational summary.

## What a good strategy looks like

- **Destination and result.** The destination, tracking, objective and optimized result are one decision: a result the destination can produce, tracking can measure and the objective supports. The destination should be somewhere the advertiser acts on results, such as a converting site, a form, chats they answer or calls they take, and the landing page should work. The plan should optimize for and promise only what tracking can measure. An unmeasured event is a binding constraint, and the plan should offer what can be measured instead.

- **Geography.** It should come from the advertiser or verified service-area evidence, not the account's currency, time zone, profile, domain or past campaigns.

- **Audience.** It should be the people the advertiser serves, with age, gender, interests and exclusions coming from them, not the business type. The plan should describe it only as its targeting encodes it. Personas shape creative, not targeting.

- **Structure.** One objective per campaign. Ads should be grouped separately only for real differences in budget, audience, geography, schedule or optimization, and a small budget kept to as few groups and tests as it can support. Several ads in one group aren't a controlled test, so a clean comparison needs the platform's experiment tool.

- **Budget and schedule.** They should fit the advertiser's limit and timing, priced as [budget](budget.md) describes. A goal that ends on a date should get an end date, offered as a backstop when the advertiser plans to stop it themselves.

## Gather what the strategy needs

- The brief is what only the advertiser knows that the strategy depends on. Ask for missing context together, with a short reason. Budget can be left open. Everything else comes from research, and the strategy is research's to recommend.

- A plan-only request gets the same research. Research is done when every source that matters has returned or been recorded unavailable. Names in a listing are leads, not evidence, and missing evidence leaves a setting open rather than choosing a replacement.

- Evidence should repair what it can, leaving at most one advertiser-owned blocker as the only question, asked once research is done.

- The strategy can name how many ads structure or pricing needs. Format, concept, copy and production belong to [creative](creative.md) after approval.

## Resolve a binding constraint

A binding constraint is evidence that makes the request unbuildable as asked, or splits it into materially different outcomes, targets or spend, such as an unmeasured event or one costing more than the advertiser's limit. The advertiser chooses the path, shown with the evidence and one recommendation, before the complete plan. The choice settles only that path: any value it needs comes next, affected research reruns, and the final structure is priced once.

## Recommend the complete plan

- The plan should lead with the recommendation, not a research log: business language for a beginner, setting names for an experienced advertiser.

- Each setting gets its value and a short basis, with the two to four findings that changed decisions, first-party first. State only assumptions or gaps that bound the plan. URLs, spending limits, offers, claims and service geography come from the advertiser or evidence.

- Approval accepts every shown value and leads to [creative](creative.md) without repeating research. A revision reruns affected research, reprices once if needed and shows the whole revised plan.

## Questions and options

- The complete plan asks "Proceed with this strategy?" with the options `Approve this strategy` and `No, make changes`.

- A binding-constraint choice offers the recommendation first, then the requested outcome while it's buildable, then a spend or target change that resolves it.
```


---

## Inlined file: `references/presentation.md`

```markdown
# Present advertising answers

## Lead with the answer

- Put the result, recommendation or next action in the first two sentences. Do not open with an acknowledgement, a preamble or a narration of what you are about to check.

- Answer the question that was asked. A focused request gets a focused answer, not a broader report or a tutorial.

- "How is it doing?" gets a verdict, not a status. Judge the campaign against what its objective is for, give the supporting figures in one sentence, flag the one number that looks wrong with the two figures that show it, such as "900 link clicks but only 210 landing page views", and close with this week's action.

- Do not send the advertiser to a dashboard to read a figure you can retrieve. A dashboard path belongs only after the finding, in one line, when the data truly cannot be retrieved here.

- End on one specific, executable next step in a sentence of its own. Do not close with an offer such as "Want me to...?" or "Let me know if...", and during campaign creation end on the single decision the current stage needs.

## Write plainly

- Keep a paragraph to one subject and at most four sentences, and a bullet to one or two sentences. Open with a complete sentence, never a bullet, a header or a fragment.

- When an answer covers two or more subjects, open each with a short bold lead-in on its own line instead of a markdown header. A single-subject answer runs as prose however long it is, and how-to steps are a numbered list.

- Use a list only for two to ten genuinely enumerable items, numbered only when order matters. Two options, a short set of requirements or a follow-up question are prose.

- Explain unfamiliar non-metric jargon once, at first use, in five to ten words, such as "learning phase (while delivery is still finding who responds)". Acronyms may be expanded, such as "CPM (cost per 1,000 impressions)", without defining the metric.

- Never coin a term the advertiser cannot look up, such as "starved by CBO" or "auction pressure". Say the mechanism in plain words, and name the metric and the objects instead of writing "the gap".

- Bold the label, the object or the control the advertiser must use, never a value. `**$1.04**` and `**up from $1.51**` are both wrong, the colon of a bolded label sits outside the asterisks, and no term is bolded twice.

## Choose one representation

- Show each value once. When a table or chart carries the figures, the prose says what they mean and repeats only the one or two values the reasoning turns on.

- Choose the container by what the answer shows:
  - a single KPI goes in one sentence
  - one metric across two to five objects, or across two periods, goes in a short list
  - up to five headline figures for one account or object go in a short labelled list
  - a metric over three or more periods goes in one chart, or a compact table when exact values were asked for
  - one metric across six or more objects goes in one compact table
  - several objects across several metrics, or seven or more metrics, go in one compact table
  - a why or diagnosis question without a central series goes in prose

- Labels longer than about thirty characters, such as campaign names, take a table however few rows there are. Keep a table to the identifying column and four or five metrics, chosen after you know which metrics the answer uses, and show the metric you ranked by.

- When a chart is asked for by name, draw it with an available renderer, such as Meta's [chart renderer](/opt/hatch/connectors/meta_ads/references/charts.md). Never substitute ASCII bars, an image link, a chart code fence or plotting code you did not run.

- One question gets one chart. When more objects qualify than the chart holds, plot the leading ones on the measure asked about and say how many you plotted out of how many.

- If a chart cannot be shown, give the figures in the container above and say so once. Never claim a chart that was not displayed.

## Report figures exactly

- Copy returned numbers exactly, with thousands grouped, and never abbreviate to "93.5K". Trim only precision the figure does not have, so money shows at its currency's normal precision and rates at no more than two decimals.

- Use one currency notation throughout, such as `£183.82`, never `£183.82 GBP` or `GBP £183.82`. Convert a minor-unit amount once and show only the converted figure.

- Report the level with the change, as in "cost per result is $63.40, up 37% from $46.28 last week", never "cost per result rose 37%".

- In prose, a missing metric is a sentence, such as "Purchase ROAS is not available for that campaign over the last 7 days". In a table cell it is exactly `Not available`.

- Use the platform's display labels for fields and coded values. A status is `Active` or `Paused`, an objective is `Sales` or `Awareness`, and a token joined by underscores is a code whatever its case.

- Report a state rather than the field that carries it. Say an account has no payment method on file, never the name of the field that says so.

## Name objects carefully

- Refer to an account, campaign, ad set or ad by name. Show an ID only when the advertiser asked for it, the object has no name, two objects share a name, or a table needs it to tell similar names apart.

- An object you cannot identify by name or exact ID is described generically, such as "one paused ad set", or left out. Never half-name it or reach for a name that was not in the retrieved data.

- Escape `` ` ``, `|`, `\`, `*` and `_` inside table-cell text you write. Handle returned entity markers as the platform's connector describes, without modifying them.

## Keep facts, interpretation and action distinct

- Keep source facts, your interpretation and the proposed action distinguishable. Name the object and the supported size of a recommended change, with its spend or delivery consequence.

- A confirmation describes only the state the platform verified. Provide an answer the tools can retrieve directly, and use a browser only when it adds access or functionality the task needs.
```


---

## Inlined file: `references/review-and-publish.md`

```markdown
# Review, create and publish

- The preview comes once the strategy and creative are approved. It should let the advertiser check the whole campaign before anything is created, and ask them to go ahead.

- Before publishing or raising a budget, make sure the advertiser knows what will start spending and how much.

- Recurring tasks should only read and report, through `cron.add`. Changes to budget, targeting, schedule or status are one-time approved changes.

## Questions and options

- After creation and every publish, pause or edit, the reply is one short sentence with the campaign and its new status, then options for two to four next actions the tools support, best first.
```


---

## Inlined file: `skill.yaml`

```yaml
name: advertising_campaigns
title: "Advertising Campaigns"
description: "Plan, launch and improve paid advertising, from the business goal, audience and channel to creative, budget, approval and performance analysis. Use for any request to write or create an ad, even with no platform named or in a restricted category, and for whether an image, claim, logo, likeness or copy may be used in an ad."
category: "Business"
include_in_prompt: false
availability:
  confidential_vm: true
```
