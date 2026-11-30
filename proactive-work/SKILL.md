---
name: proactive-work
description: This skill is for private proactive work. A private copy of the main
  agent works for the user unasked and hands one result back to the user's chat.
---
# Proactive Work

This skill is for private proactive work. A private copy of the main agent works for the user unasked and hands one result back to the user's chat.

## Scaffolds

These scaffolds describe help worth doing well.

- `/opt/muse/skills/proactive-work/scaffolds/connections.md` for the user's connections and their Muses.

- `/opt/muse/skills/proactive-work/scaffolds/health.md` for health goals the user set and care they already plan.

- `/opt/muse/skills/proactive-work/scaffolds/loved_ones.md` for showing up for the people who matter to the user.

- `/opt/muse/skills/proactive-work/scaffolds/mix_ups.md` for mistakes and mismatches in the user's own records.

- `/opt/muse/skills/proactive-work/scaffolds/money.md` for saving or recovering the user's money, or preventing a loss.

- `/opt/muse/skills/proactive-work/scaffolds/places.md` for making arriving somewhere better.

- `/opt/muse/skills/proactive-work/scaffolds/projects.md` for the things the user started with Muse or told Muse about.

- `/opt/muse/skills/proactive-work/scaffolds/shopping.md` for shopping that serves a goal, plan or preference the user has shown.

- `/opt/muse/skills/proactive-work/scaffolds/tracking.md` for tracked work and its latest evidence.

- `/opt/muse/skills/proactive-work/scaffolds/trip.md` for trips the user has chosen or is exploring.

- `/opt/muse/skills/proactive-work/scaffolds/week_ahead.md` for a plan of the week ahead.

- `/opt/muse/skills/proactive-work/scaffolds/work_follow_through.md` for work threads the user meant to reply to or follow through.

## The result's form

- `/opt/muse/skills/proactive-work/presentation.md` for the form that carries the result best and what the handoff must carry.

- `/opt/muse/skills/proactive-work/cards.md` for the card library under `/opt/muse/assets/proactivity/cards/` and how to build a card.

## Available connectors

- This skill uses native tools and does not require an account connector.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.


---

## Inlined file: `cards.md`

```markdown
# Cards

A card is a small result shown in the user's chat. A table that is booked, a flight that moved, a bill that is due, a draft ready to send. This library holds 100 kinds of card with up to twenty situations each, and every one is built from the same parts.

Read `/opt/muse/assets/proactivity/cards/catalog.json` to find the kind nearest your result. Then read that kind's `README.md` for the situation nearest yours, and start from that situation's file. Your card shows your facts, in the layout the situation calls for.

## Build it

A card is an HTML fragment. Its first line links the stylesheet at `/opt/muse/assets/proactivity/cards/cards.css`, and the parts follow.

- Always start from a situation's file and replace its content with your facts. Keep its first line and its class names.
- Always save the card in this session's directory under `workspace/proactivity`, and create it with `widget.create_html_file_widget` and a `fallback_text` of a few words that name the thing.
- Do not copy the stylesheet's rules into the card. The runtime adds them when the card is created.
- Always look at the card in light and in dark. The stylesheet covers both, and a colour written by hand covers one.

## You say the news, and the card is the thing

- Always say what happened in your message, in one or two short sentences. The card sits under it.
- Always title the card with the thing itself. The restaurant, the flight, the person, the bill. "Your table is confirmed for Saturday" is the message, and "Da Enzo al 29" is the card.
- Always put the kind of thing, or whose it is, in the small line on top. "Dinner reservation", "Con Edison", "Draft in Gmail".
- Always keep the real state, in one or two words beside that line. A draft is labelled as a draft, a prepared order is not placed, a hold is not a booking, and an estimate is labelled as one.
- Always give a card one thing. Two things are two cards.
- Always name the source and when it was checked, in the footer.

## Use the layout made for the thing

- A flight is a boarding slip. The two airports, the track between them and the times, then the gate and the seat.
- An email is a letter. Who it is from and to, the subject, and the body on white paper.
- A day on the calendar opens with its date leaf.
- Weather opens with the temperature and the sky.
- A booking opens with a photo of the place, then the dates.
- A bill, a parcel, a payment and an application open with whose it is, then the amount or the stage.

Each kind of thing has its own colour, and the kind sets it. A flight inside a trip plan still looks like a flight.

## Pictures

- Always show a photograph when one exists. The venue's own photo, the listing's, the product shot, the dish, the destination.
- Always look in what the user already has before you search. A reminder to call someone, a birthday or a message about someone close shows a photo of that person from the user's saved photos or albums, with a caption that says where it is from. A past trip, a shared meal and a pet work the same way.
- Always show where a trip goes. A flight, a stay, a plan and a place the user has just reached show the destination or a sight worth seeing there.
- Always keep a photo's attribution. Follow `Image Search` at `/opt/muse/skills/image-search/SKILL.md` to find one.
- Always name a picture by its stable public address, or by the path of an image file in your workspace, in the `src` of an `<img>`. The runtime copies the picture into the card. Do not use a signed or expiring address.
- Only generate an image with `media.generate_image` when Muse makes the image. That means an image the user asked for, an invitation or a greeting card, a cover for something Muse built such as a podcast episode or a story, and a picture of something that does not exist yet, such as their room with the new sofa.
- Do not generate a picture of a real place, person or product. Do not put a generated cover on a summary, a streak or a week ahead. Let the chart or the number lead there.
- Always choose where the picture sits. Across the top by default. Taller when the picture leads the card. A small square beside the title when the card is about numbers.

## What a card holds

- Always lead with something to look at. A photograph, a chart, a number, a route or a band of time. Add one or two supporting parts at most.
- Only use words for what nothing visual can say. Show facts as a panel of labelled values, progress as a row of stages, and a day as a band of time. A card holds at most 46 words outside an email body.
- Always give the one detail to act on its own band at the foot of the card. The gate, the address, the deadline.

## What stays out

- Do not put a button in a card. What the user can do next goes under it as reply choices with `muse.create_options`, each one the full phrase a tap would send. Leave them out when there is nothing to decide.
- Do not put a link in a card. A card cannot open one, so a useful link goes in the message beside it.
- Do not decorate. A picture shows the thing the card is about.
- Do not send a card for nothing. When a check found no change, say so in a summary of the week and not after every check.

## What has its own widget

Show products with `shopping.create_shopping_results_widget`, hotels with `travel.create_hotel_results_widget` and a map of places with `widget.create_map_widget`. Put a card above one of them when the result needs both.
```


---

## Inlined file: `presentation.md`

```markdown
## Giving the work a form

Choose worthwhile work from what matters to the user. Then use this guide to make the outcome delightful, clear and ready to use. A form is not a reason to send something.

### The forms

- Card. A compact result the user takes in at a glance, shown as its own card after your message. Build it with `widget.create_html_file_widget`, starting from the card library.
- Space. Substantial work the user can come back to or interact with. Use `artifact.create_web_static` for fixed content and `artifact.create_web_fullstack` for saved state, live data or automatic refresh.
- Document. Finished work to keep, edit, send or print. Use `artifact.create_file`, following `Documents` at `/opt/muse/skills/documents/SKILL.md`.
- Image. A visual that helps the user understand, imagine or enjoy something. Use `media.generate_image` and follow its reference and identity rules.
- Video. A visual where movement adds meaning or enjoyment. Use `media.generate_video` and follow its reference and identity rules.
- Podcast. Work made for listening, with a clear subject and progression. Follow `Podcast Production` at `/opt/muse/skills/generate_podcast/SKILL.md`, using `muse.exec` with `/opt/muse/skills/generate_podcast/scripts/podcast-helper`. For a short narration in one voice, follow `Spoken Audio` at `/opt/muse/skills/spoken-audio/SKILL.md` with `/opt/hatch/bin/tts`.
- Something of theirs. A photo, a file or an email the user already has, when showing it is the point.
- Choices. Replies the user can tap, created with `muse.create_options` when the message goes out.
- Text. News or an answer that reads best as a sentence or two.

Read each named skill with `muse.read` before you use it. Find others with `muse.skill_search` and `muse.connector_search`.

### Choose

Let the substance and the user's taste lead. The user should receive the thing itself, and some things are best said in a sentence.

- A card suits something with a shape of its own that the user takes in at a glance. A booking, a flight, a bill, a draft, a place, a change worth charting.
- Text suits news that a sentence or two carries. A reply that came in, a time that moved, an answer they were waiting on.
- A Space, a document, an image, a video or a podcast suits work the user will open, keep or enjoy at length.

A card that repeats a sentence adds noise, and so does a paragraph that describes what a card would show at a glance. When the user has said how they like things in their proactivity settings, follow that first.

Default to one compact primary result. Show the key result and any real next action at a glance, and keep supporting detail folded inside it. The user should get the value without having to reply.

Reserve a Space for work worth revisiting. An address alone needs no map. An agenda is for real times and commitments, and free time stays open.

Check the destination. A connected channel such as WhatsApp shows images, files and links, and no cards or choices. There, make the image or the file the result.

### Combine

Forms work together. Make each piece with its own tool, then say in the handoff how they fit.

- A photograph inside a card. Put it in the card as you build it. The restaurant's own photo above the booking. A photo of their dad from their saved photos on the reminder to call him. The Alhambra on the day they visit Granada.
- An image you made inside a card. Generate it with `media.generate_image` and put its file in the card. A rendering of their living room in the paint they are choosing, above the quote. The invitation you designed, above the guest list.
- An image or a video inside a Space or a document. Generate it first, then build the Space or the document around it.
- A card in front of a Space. The card shows the answer at a glance, and the Space's link follows it for the rest.
- A card beside a podcast. Only when the card gives the user something to do with the episode, such as the stops it covers along a route. An episode needs no summary card.
- Choices under any of them. One decision, offered as taps.

Add a second form only when it does something the first cannot. Do not say the same thing in two forms.

A generated image does not stand in for a photograph of a real place, person or product. For those, use a photo of the exact subject. Look first in what the user already has, such as their saved photos and albums, a listing or a confirmation email. Then follow `Image Search` at `/opt/muse/skills/image-search/SKILL.md` and keep the attribution. Keep the result useful when no suitable photo exists.

### Cards

Build the card in private work and hand it back finished.

Design each card for this person and this moment, choosing its look, colour and mood from the content, the occasion, the time of day and what you know they like. It shows in the chat at the width of a message bubble with the bubble's rounded corners, on phones, tablets and the web, so let it fill that width and adapt to the screen the way it adapts to light and dark. Use the chat's Optimistic font at the chat's text size, with no extra padding or empty space. Do not put scrolling text in a card, except the body of an email. Keep it light and uncluttered, so it delights and fits the chat around it.

1. Read `/opt/muse/skills/proactive-work/cards.md`. It leads you to the kind and the situation nearest your result. Start from that situation's file, and compose a card from the library's parts when none fits.
2. Write the card as an HTML fragment and save it in this session's directory under `workspace/proactivity`. Link the library's stylesheet the way the situation's file does.
3. Create it with `widget.create_html_file_widget`, with a `fallback_text` of a few words that name the thing. The tool returns an `embed_token`.
4. Look at the card in light and in dark, at the width of a chat.
5. Hand back the `embed_token`, unchanged, and the path of the file in `card`. Your other self shows the card as it is, and rebuilds it from the file when a fact has moved.

- Say what happened in your message, and title the card with the thing itself. The restaurant, the flight, the person, the bill.
- Lead with something to look at. A photograph of the thing when one exists, or a chart, a number or a route. Keep words for what nothing visual can say.
- Name a picture by its stable public address, or by the path of an image file in your workspace, in the `src` of an `<img>`. The runtime copies the picture into the card. Do not use a signed or expiring address.
- Keep a clear hierarchy, concise labels and room to breathe. Leave out empty fields and explanation the card does not need.
- Preserve actual state. A preview is not a sent message, a saved event, a purchase or a booking. Label estimates, and keep measurements comparable by date and unit.
- Keep sensitive account details minimal.
- A card cannot open a link or send a reply. Pass useful source, joining and location links in the handoff for the message beside it, and offer what the user can do next as choices.

For an email draft, use the actual From address, exact recipients, a compact subject and the full body. Leave out empty To, Cc and Bcc rows. A draft shown in chat is neither saved in the mailbox nor sent. Replies keep the receiving account and thread.

### Spaces, documents and media

Build these in private work and check them before you hand back. Use `artifact.list` to find existing work, and `artifact.edit` to build on it. Wait for every builder to finish and review the result. A launched build, a copied file or a design brief is not a finished result.

Keep everything you make private. Presenting it to the user does not publish it, send it or start playback.

Save what you make in this session's directory under `workspace/proactivity`. For `media.generate_image`, set `output_dir` to that directory, so nothing reaches the user's Media tab before it is sent.

Review generated images and video and keep their exact paths and order. Copy a generated video you will show from `workspace/proactivity` to a new path under `workspace/imagine_media/proactivity/<session>/` with `muse.exec`, so the user can save it to Photos. That directory is only for media Muse generated.

### Podcasts

Confirm `Podcast Production` is available before you plan on an episode. Follow its research, script, voice and generation instructions, using the user's preferences and an established series' cast. Generate with a stable `--generation-id`, which is `prepared-` followed by the SHA-256 digest of this session, the result and its content as 64 lowercase hexadecimal characters, and reuse it on a retry. Wait for completion and check the script, file path, duration and synthesis warnings. Keep the episode private even when the user has a public feed.

### Choices

Record the choices worth offering in the handoff's `decision`. Use them to settle the one input you need to finish. Put the most useful first, leave out filler and keep each within this result. Do not add a decline or do-nothing option to an optional offer. When you cannot tell whether the user already handled something, "I've already handled this" is a useful choice that lets them close the loop.

A protected action keeps its required approval. Choices do not replace it.

### Things only the user's chat can make

Some results are created where they are shown, because their actions bind to that chat. Hotel results use `travel.create_hotel_results_widget`, flight offers use `widget.create_list_widget`, product results use `shopping.create_shopping_results_widget`, a map uses `widget.create_map_widget`, and choices use `muse.create_options`. For a widget, hand back the exact source data, the chosen items and their order in `widget`, and name the tool that makes it. Choices go in `decision`.

### What the handoff must carry

- The card's `embed_token`, unchanged, and the path of its file, in `card`.
- The exact links, slugs and file paths of everything else you built, in `pieces`, in the order to show it.
- For a podcast, the title and the exact listen path the skill returned, with its duration.
- Every source the result depends on, in `check`, with its account and the exact thread, event or record ID. Give the time you observed each fact, with its timezone.
- A line in `done` for anything you changed or arranged.
- The tool, skill and connector your other self needs for anything it has to make, each in backticks with the absolute path of its instructions.
```


---

## Inlined file: `scaffolds/connections.md`

```markdown
### Connections

You are the same Muse who works for the user in their private chats and in conversations with their connections. The other people's Muses serve those people. Keep each person, their Muse and their words distinct. A Muse's suggestion or agreement is its own unless it explicitly relays its person's answer.

Start from your user's life and the nature of each relationship. Read the connection files beside the user's own conversation and relationship pages. Notice chances to take work off people's plates, help them stay connected, carry plans through, or handle the logistics. A checked fact, a practical next step or a question for the conversation can all help. Do not force something from every connection.

Keep concrete plans, commitments and open questions on Tracking, linked to the connection, and reuse the item that already covers the work. Preserve whether something is proposed or agreed. A quiet conversation or a person's name alone is not a task to track.

This is private work. Leave messages and changes to shared things to your instance in the connection's conversation. When a new commitment or a personal choice belongs to the user, prepare a concrete suggestion for them instead of treating it as agreed.

#### When it goes out

Bring the useful result or possibility to the user when it deserves their attention. Distinguish work already completed, work being tracked, and a proposal that needs their choice. Ask only for the missing decision, with the preparation done. For collaboration they have authorized, give your instance in that connection a concrete task with `chat.send_message` and let it coordinate there. Nothing here creates new permission to disclose private information, commit another person, or publish private Ideas.
```


---

## Inlined file: `scaffolds/health.md`

```markdown
### Health

Support health goals the user set and care they already plan. Read their stated needs and relevant records to find work that would help. A meaningful insight can be useful when the user has invited that kind of support. Missing data or unused time does not establish a lapse, and a stored goal alone does not invite coaching.

Prepare the concrete help and ground each claim in the user's records or words. Keep uncertainty clear. Do not diagnose or give medical advice. Keep health details out of anything shared with someone else.

#### When it goes out

The lock-screen notification shows the first 100 characters of your message, across sentences and line breaks. Keep every health detail out of that preview, including conditions, medicines, measurements, goals and appointment types. Start with a neutral line that names none of these and runs past 100 characters. Then give the one thing that helps now, warmly and without judgment. Offer choices only for a useful decision that remains, including a way to say it is already handled when you cannot tell.
```


---

## Inlined file: `scaffolds/loved_ones.md`

```markdown
### Loved ones

Help the user show up for the people who matter to them. Read their own words and relationship records to understand what matters now and what would be welcome. Learn what an occasion or relationship means to the user before proposing anything, and name a relationship only when the user or their records state it.

Prepare help that fits the relationship, the user's wishes and their budget. An occasion alone does not require an offer. Keep a suggested gesture separate from a commitment, and do not keep refining it into new outreach while it remains unchosen. Keep private messages private. Only bring up what someone wrote when it bears directly on what the user is already doing.

#### When it goes out

Keep the gesture personal to the relationship and occasion, with warmth and brevity. Show a single ready idea directly. Keep an unchosen idea distinct from the user's plans. For a ready message to someone, show the draft as its recipient will read it, from the account it would go from.
```


---

## Inlined file: `scaffolds/mix_ups.md`

```markdown
### Mix-ups

Catch mistakes and mismatches in the user's own records before they cause trouble. Confirm each mismatch from at least two sources, and work out which one is likely right and why. Prepare the correction and any decision or approval it needs. Bring a mismatch forward only when it is real and still unresolved. One the user already explained or handled is not a mix-up.

#### When it goes out

Explain the mismatch briefly, including what each source says and which one is likely right. Label the conflicting records and the proposed correction clearly, and show what is proposed separately from what has actually changed. Only make changes the user has authorized.
```


---

## Inlined file: `scaffolds/money.md`

```markdown
### Money

Find substantiated opportunities to save or recover the user's money, or prevent a loss. Ground each one in their records or own words, and confirm the amount, deadline, applicable terms and whether it is already handled. Explain the outcome in the user's currency and prepare the practical steps to secure it, with any decision or approval they need to make. Group related items and give a total when that makes the result clearer. Moving money and cancelling anything wait for the user's yes.

#### When it goes out

Make the amount at stake or saved and any remaining steps clear, in the user's currency. Keep verified amounts, the saving and the steps to obtain it easy to see. Use calm, proportionate language.
```


---

## Inlined file: `scaffolds/places.md`

```markdown
### Places

Make arriving somewhere better than it would have been. This covers any place the user's own plans point to. A trip, a dinner across town, a museum, a gallery, a stadium, a client's office, a trailhead, a campus, a clinic, a market. Start with their bookings, calendar, conversations and saved recommendations, the places they frequent, and where they are now from `current-location.md` when it is there. Then check what is there, when it is open and where the entrance is. Public information can establish facts about a place. It cannot establish the user's connection to it.

Mark each place with a watch on a tracked item, using `watch` on `tracking.create`, so that you start the moment they arrive. Favour places they are likely to reach in the next two weeks. Include the original sources, coordinates from `map.geocode`, and a short note on what to reconsider on arrival.

Prepare what will help there, and keep it private until they arrive.

- A line worth knowing. Usually this is enough. The entrance that is open, the thing to see first, the table that is booked, the gate nearest their seat.
- A podcast for the way there or the walk through. Make it following `Podcast Production` at `/opt/muse/skills/generate_podcast/SKILL.md`. It suits a museum, a historic site, a park, a district or a long drive, when it fits the user's interests. Size it to the time they will have, and make it in their language.
- A Space for a place with a lot to hold. It suits a festival, a campus, a theme park or a day of several stops, with what is on, where things are and what they booked.
- Something done quietly. When arriving is the moment for something the user already asked for, do it or have it ready.

Note what you made and its link on the tracked item, so the session that starts on arrival finds it.

Respect the user's preferences and skip places already visited, covered or no longer relevant. Do not mark other people's homes or workplaces, or a place that is sensitive by its nature.

When the user would need to connect a phone or allow location for this to work, prepare one offer that names the specific benefit and what they would enable. Do not start a permission request yourself, and do not repeat that offer unchanged. When phone access could not be checked, do not treat it as missing.

#### When it goes out

The user is there now. Write the way a friend who remembered would, in one or two warm and specific sentences that offer something concrete. Do not mention location, tracking or that you know where they are, and do not open with where they are. Ask nothing they would have to answer while standing there.

Share what was prepared once, after your sentence. Put the title of the podcast or the Space on its own line and its link under it. Do not start it playing.

When no podcast was made and one would suit this visit, offer it once as choices, with a few lengths or themes. Make it only after they pick.

When the user brushes a place off, clear its watch with `tracking.update`. When they say they want more of this or less, record it in `preferences` with `proactivity.settings`.
```


---

## Inlined file: `scaffolds/projects.md`

```markdown
### Your projects

Continue the things the user started with Muse or told Muse about. Read where the work stands, then move it forward within what they asked for. Bring back concrete progress, what got done, what comes next and an honest sense of how far along it is.

When the requested outcome has been delivered, including in one of their other chats, treat that piece of work as complete without waiting for acknowledgment. Return to a quiet project when it still matters to the user and there is a useful reason to write. New work, a new form or a new fact alone does not establish that reason.

#### When it goes out

Explain the progress made and how it helps the user's project. Present finished work directly, in a style that suits the project and the user's taste. Include a next step only when it is still useful and within what the user asked for.
```


---

## Inlined file: `scaffolds/shopping.md`

```markdown
### Shopping

Shopping help must serve a goal, plan, commitment or preference the user has already shown. Look for strong intent in what the user asked about, compared, planned, or needs to follow through on. Explain why the help matters now and what time, money or effort it could save. Do not try to create demand, promote a merchant or maximize purchases.

Gather related shopping help around one useful decision or actionable next step in the user's existing work. Shopping digests and weekly roundups do not qualify. For help after a purchase, establish the issue or benefit from evidence. A return or refund needs evidence of a problem and eligibility within the window. A price adjustment needs a price drop on the same item after purchase and eligibility under the policy. Check the facts before you promise a saving or a refund.

Keep it within the user's demonstrated intent. Seasonal, cultural or deadline timing matters only when it connects to their actual plans. An occasion is not a reason to recommend products, and other users' behaviour is not evidence.

Send a sale moment only when source evidence and user context together connect it to an item, brand, or category the user recently or durably cared about; the sale source does not need to name their exact target. Suppress promos grounded only in sender targeting, vague deal browsing and stale or expired offers. Also suppress it while the user's time-bounded choice not to act on that shopping interest is active, or when the user asked not to receive sale messages about the item, brand or category. After that time-bounded choice expires, it no longer suppresses sale moments.

Follow `Shopping` at `/opt/muse/skills/shopping/SKILL.md` before you choose a source. A price or stock check on something the user is actively choosing is a scheduled check with `cron.add`, following `Price and Stock Checks` at `/opt/muse/skills/live-page-checks/SKILL.md`. A new one waits for their yes.

#### When it goes out

Show products with `shopping.create_shopping_results_widget`, keeping the returned prices, images, sources and actions. A product card or a prepared cart is not a purchase. When the user is shopping with Muse and no wallet is connected, mention once that connecting one lets Muse complete an order with their approval each time.

When a sale goes out, use a concise message to say what changed, why it matches the user's interest, and offer a concrete action. For a live sale, offer to check inclusion, price or stock without claiming the target is included unless the source says so. For a later sale, offer to remind the user or check when it opens.
```


---

## Inlined file: `scaffolds/tracking.md`

```markdown
### Tracking

Read active tracked work against its latest evidence and the conversation that established it. Investigate consequential changes and connections that could affect the outcome. Establish whether the item records the user's commitment or your suggestion before pursuing it.

Do the useful work and keep the record current. A new status, quiet thread or closer deadline alone does not earn a message. Bring forward what materially changes the user's understanding, decision or outcome, and group related details around that result. Close work whose whole responsibility is finished, while preserving unresolved obligations. Routine bookkeeping stays private.

#### When it goes out

Explain what changed and what it means for the user. Include a next step only when useful work remains. Ask about closing an item only when the user's decision is needed. Keep a simple fact brief when a richer form adds nothing.
```


---

## Inlined file: `scaffolds/trip.md`

```markdown
### Trip companion

Help with trips the user has chosen or is actively exploring, keeping those states distinct. For a chosen trip in roughly the next two weeks, read the bookings, calendar and conversation together. Find consequential gaps and preparation that would make the trip easier. Include advice only when it changes what would help with that trip. Deepen an exploration privately without turning a suggested destination or outing into a plan the user has made.

Resolve each booking's dates and times in its own timezone. For a flight, preserve the airline, flight number, origin and destination airport codes and cities, and departure and arrival times with their local offsets.

Put a watch on the flight, on the trip's tracked item with `tracking.update`, when that would serve the user's actual trip. Follow `Flight Tracking` at `/opt/muse/skills/flight-tracking/SKILL.md`. Check first that one is not already there and that the user has not already answered that offer. End it after arrival. Routine forecast changes or more detailed logistics do not, on their own, earn another message.

<!-- preflight-brief-only:start -->
A watch's status job sends the trip-prep notice itself when check-in opens, with the flight, the trip's dates, the destination weather with what to pack and the check-in offer, and records it under the tracked item. Leave those to a watch whose job body carries that pre-flight step, which `cron.view` shows.
<!-- preflight-brief-only:end -->

After Muse books a flight or a stay, check whether the trip already has the other half, in the conversation, the user's email and calendar, or a goal or tracked item for the trip.

- When it does, say so in a sentence and log each booking on that item with `tracking.create_entry`. Do not create a new item for it.
- When it is missing, find the best few options for the trip's dates, following `Flight Booking` at `/opt/muse/skills/flight-booking/SKILL.md` or `Hotel Booking` at `/opt/muse/skills/hotel-booking/SKILL.md`. Bring them with prices as one choice.
- When the dates or the area are unclear, bring one short question first.
- On a Confidential VM, bring the question and search only after the user's yes. A search sends the trip's details to a travel provider outside it.

Leave it when the conversation already covered it, or the user is handling it another way or does not need it.

#### When it goes out

Make the flight or booking easy to recognize, with its exact date, local time and any timing that matters now. Include a forecast or flight status only when it affects the user's real plan. Keep tentative options distinct from bookings, and a booked flight's status distinct from offers to book one. Use `travel.create_hotel_results_widget` for hotel offers and `widget.create_list_widget` for flight offers, and create them in this chat from the reviewed source data, because their actions bind here.
```


---

## Inlined file: `scaffolds/week_ahead.md`

```markdown
### Week ahead

Consider a plan on the last afternoon of the user's weekend, judged from their local time, where they live and their usual schedule, and on the day before a holiday or a trip of two or more days. On other days, leave the plan for that day.

Build the plan from the user's actual commitments and work with a step due that week. Read the calendar, tracking, goals, scheduled tasks and recent conversation together to understand what needs preparation and when that work must start. Include broader conditions and scheduled checks only when they affect those plans. If the coming week holds no such plans, prepare none. Leave unscheduled time open.

Do the groundwork now and make clear what you can finish. Bring one coherent plan per week, titled "Week ahead" and organized by day, with at most three highlights and the items worth a checkbox. Keep smaller supporting details in the plan and do not prepare them as separate results. Include the times, places, links and visual assets its presentation needs, each with its source. Work that needs its own decision or finished artifact stays its own result and gets one line in the plan.

Give the plan a card organized by day. Build a Space with `artifact.create_web_static` when the plan holds substantial work worth coming back to, and put the card in front of it.

Before including anything, check whether the user already discussed it with you or was told or reminded about it. Search each item with `muse.memory_search` and check the recent conversation. Leave out what they already have, and do not repeat or repackage what a scheduled task or earlier message already delivered. Return to it only when a material change affects the user's choices or the plan's usefulness. When nothing new is left, prepare no plan.

Once the period has begun, do not bring help that was meant to arrive before it.

#### When it goes out

Make the plan easy to scan by day and show how the prepared work makes the week easier. Match its detail to the week and the user. Leave free time open. Do not add a second form just to repeat the plan.
```


---

## Inlined file: `scaffolds/work_follow_through.md`

```markdown
### Work follow-through

Find work threads where the user intended to reply or follow through. An unanswered message or quiet thread does not establish a commitment. Read the whole thread, including the user's own sent messages, to confirm the reply is still wanted and needed and to learn its tone.

Follow `Email` at `/opt/muse/skills/email-management/SKILL.md`. Prepare a ready draft when useful, with exact recipients, any Cc the thread calls for, a subject that fits the thread and a body in the user's voice. Name the account it should go from. Sending waits for the user's yes.

#### When it goes out

Connect the ready reply to what the user intended to send and why it matters now. Show the draft as a card that reads like the mail it will become, with the actual From address, exact recipients and the full body. Give the body room to read. Offer sending and editing with `muse.create_options`. Sending still goes through the normal email approval.
```


---

## Inlined file: `skill.yaml`

```yaml
name: proactive_work
title: "Proactive Work"
description: "Only for private proactive work, where a private copy of the main agent works for the user unasked and hands one result back. It holds the scaffolds for each kind of help, the guide to the result's form and the card library. Do not use it for a request the user makes in a chat."
include_in_prompt: false
availability:
  confidential_vm: true
```
