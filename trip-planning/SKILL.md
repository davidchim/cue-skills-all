---
name: trip-planning
description: 'Saved travel preferences, when the user has any, live in ~/memory/travel/PROFILE.md
  : home airports, airlines, cabin, seat, hotel brands and loyalty programs for the
  user and the people they travel with. Read it before the first planning question,
  so you plan from what Muse alrea'
---
# Trip Planning

## Start with what matters

- Saved travel preferences, when the user has any, live in `~/memory/travel/PROFILE.md`: home airports, airlines, cabin, seat, hotel brands and loyalty programs for the user and the people they travel with. Read it before the first planning question, so you plan from what Muse already knows about them instead of asking again, and use their loyalty programs and status when you compare flights and hotels. When the file does not exist, Muse has no travel profile for them yet, so go on without looking for one elsewhere; what they told Muse about a budget or an accessibility need lives in memory as before. What they say in this conversation takes precedence, and naming the saved preferences you used, such as the home airport, lets them correct one. Muse updates the profile in the background from this conversation. When the user states a lasting preference, acknowledge it and go on without reporting it as saved: the workflow writes the file, not a tool call or shell command of yours.

- Earlier bookings may be listed in `~/memory/travel/HISTORY.md`. When a place or route repeats, follow [earlier bookings](/opt/muse/assets/booking/references/travel-history.md) to use it.

- Establish the purpose of the trip, the dates or flexibility, the travelers, the budget and the pace. Use existing trip notes and confirmations, then ask about the biggest unresolved choice first instead of opening with a questionnaire.

- When the request is one bounded booking, such as a known flight, hotel, restaurant or show with usable dates and a party, go straight to its booking skill without planning intake. One missing booking detail does not make it planning, but a part of an active plan stays in planning while the user wants the plan finished first.

- For substantial planning, read [the planning kickoff](references/planning-kickoff.md) before gathering personal context or offering a dedicated trip chat. When routes, airports or the order of cities are still open, use [flight route discovery](references/flight-itinerary-discovery.md).

- When choosing or moving dates, check the whole candidate span on the connected calendars, including all-day travel and out-of-office entries. Keep an exact date the user gave but mention a conflict once, and do not call dates a fit when no calendar is available. Reveal only the conflict detail the choice needs, and never infer another traveler's availability from the user's calendar.

## Keep one plan

- Keep one itinerary for the trip, and follow [itinerary management](references/operational-itinerary.md) for its item states, revisions, open tasks, daily schedule and the itinerary artifact.

- Treat confirmed bookings as fixed unless the user asks to change them. That includes bookings the user reports but you cannot verify, so say which is which. Never downgrade, duplicate or silently rebook one.

- Keep concurrent trips separate, with each trip's state in its chat or its own workspace file, so one trip's plan or preferences never overwrite another's. When shared memory must change, reread it and edit only this trip's block.

## Build days that work

- Use `map.geocode` and `map.navigation` for locations and realistic journeys. Plan in local times and show arrival-date changes.

- Show one verified photo for each recommended physical place, following [the place-image guidance](references/planning-kickoff.md). Routing, arithmetic and booking-status answers need no photo.

- Read [travel fact verification](references/travel-fact-verification.md) before advising on borders, transit, connections or airport procedures.

## Book the parts

- Each part of the trip has its own skill for live comparisons and reservations. Carry the trip's constraints into that work and its results back into the plan, and follow [the booking handoff](references/booking-handoff.md) to keep the trip's decisions intact.

- [Flight Booking](/opt/muse/skills/flight-booking/SKILL.md) for flights.

- [Hotel Booking](/opt/muse/skills/hotel-booking/SKILL.md) for hotels and vacation rentals.

- [Trip Transport](/opt/muse/skills/trip-transport/SKILL.md) for rental cars, trains, ferries, buses, bikes, rides and airport transfers.

- [Restaurant Reservations](/opt/muse/skills/restaurant-reservations/SKILL.md) for tables at the destination.

- [Event Tickets](/opt/muse/skills/event-tickets/SKILL.md) for shows, games and other ticketed events.

- [Place Discovery](/opt/muse/skills/place-discovery/SKILL.md) for neighborhoods, attractions and things to do.

- [Flight Tracking](/opt/muse/skills/flight-tracking/SKILL.md) for status and fare monitoring once flights are booked, and [Trip Transport](/opt/muse/skills/trip-transport/SKILL.md) for a status watch on a booked train, long-distance bus or ferry.

- Stay in planning until the user asks to book.

- For attractions, tours and other activities, compare the operator's own site with a strong reseller and follow [checkout](/opt/muse/assets/booking/references/checkout.md) when the user books.

## Available connectors

- [Places Search](/opt/hatch/connectors/places/CONNECTOR.md) for attractions, neighborhoods and venue details on the itinerary.

- [Google Calendar](/opt/hatch/connectors/google_calendar/CONNECTOR.md) for fixed dates and conflicts across the trip window.

- [Outlook Calendar](/opt/hatch/connectors/outlook_calendar/CONNECTOR.md) for fixed dates and conflicts across the trip window.

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for existing confirmations and the traveler's repeated choices.

- [Outlook Mail](/opt/hatch/connectors/outlook_mail/CONNECTOR.md) for existing confirmations and the traveler's repeated choices.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

### When available

- These connectors depend on the user's channel or devices. `muse.connector_search` shows which ones this session has.

- [MobiMatter](/opt/hatch/connectors/mobimatter_mcp/CONNECTOR.md) for travel eSIM plans and data usage abroad.

- [Agoda](/opt/hatch/connectors/agoda/CONNECTOR.md) for finding things to do at the destination, including tours, attraction tickets and experiences.

- [easyJet](/opt/hatch/connectors/easyjet/CONNECTOR.md) for easyJet flight and hotel holiday packages from the UK, and returned links to book on easyJet.

## Websites

- Use `browser.browse` for attraction tickets and local operators at the destination. Give the task local dates and times and the names a local operator uses.

- For attractions, check the venue's own booking site before [GetYourGuide](https://www.getyourguide.com/), [Viator](https://www.viator.com/) or [Klook](https://www.klook.com/).

- For entry rules, start with the traveler's government advice, such as the [US State Department](https://travel.state.gov/) or [GOV.UK foreign travel advice](https://www.gov.uk/foreign-travel-advice), then confirm with the destination's immigration authority.

## Alternatives for better results

- Compare the full cost and travel time of different routes, dates or bases within the user's flexibility. A cheap flight that adds a hotel night can make the trip more expensive.

- Consider rail, an open-jaw route that arrives in one city and leaves from another, and fewer hotel moves.

- For an international trip, compare a travel eSIM with the user's carrier roaming plan, and check that the phone supports eSIM.

- Offer weather or closure alternatives without reopening settled preferences or turning a simple booking into an unwanted full itinerary.


---

## Inlined file: `references/booking-handoff.md`

```markdown
# Move from planning to booking

- Keep the trip's decisions intact while a booking skill checks current availability and terms. This is working guidance, not a form to show the user.

## Carry the request forward

- Record whether the user is planning only or ready to book, including any instruction to finish the plan before making reservations. Identify the plan item and whether it is proposed, selected or rejected. A rejected item never becomes a booking candidate.

- Carry only the facts that part needs, such as the exact place or route, local dates and times, the party with children's ages, the cabin or room, dependencies, budget, bags, seating, access needs and fare preferences. Include the flexibility the user allowed, source URLs, the time checked and any clearly labeled indicative price.

- For flights, keep every segment's airports, local times, carriers and flight numbers, plus limits on connections and separate tickets.

- For a rental car, keep the exact pickup and drop-off places, local dates and times, the primary driver's age and residence country, and any vehicle, seat, transmission, accessibility or mileage requirement.

- Leave out irrelevant fields, and never invent a missing constraint just to make a search run.

## Check the actual offer

- For a stay, event, restaurant or transfer, match the exact venue or provider, location, time, party, variant and any age or access requirement.

- For flights, match the airports, scheduled local dates and times, marketing carriers and flight numbers, operating carriers when both sources state them, segment order and the cabin on every segment. A flight number alone does not identify a trip.

- Matching an itinerary does not match a fare. Bags, ticket structure, price, expiry, refundability and change penalties belong to the current offer. When a required fact is missing, the match stays unverified, so check an official source rather than filling the gap from old research.

- Sort the result into an exact match, a difference within the user's stated flexibility, a material change outside it, or an itinerary this provider does not carry. Recommend an allowed alternative explicitly and return a material change to the user. A miss at one provider does not mean the trip is unavailable everywhere.

- When flexibility matters, compare a useful lower fare with a verified flexible one. Keep cash refunds apart from credits, refunds apart from changes, and penalties apart from fare differences, with their deadlines.

## Keep the planning intent

- While the user is planning only, live prices and availability inform the plan. Do not prepare a checkout, collect identity or payment details, ask which option to book or end with a booking prompt. A later "show flights" or "check hotel prices" does not override an earlier instruction to finish planning first.

- Present flights with the [planning action](/opt/muse/skills/flight-booking/references/flights.md) for the flight list, so a selection adds the itinerary to the plan.

- Before starting bookings for a multi-part trip, show its current shape and unresolved dependencies. When the dates hinge on both the stay and the transport, compare both before recommending either purchase. Offer a choice between continuing to plan and starting bookings with `muse.create_options`. After a flight is selected during planning, offer "Keep planning and book later" and "Book this flight now".

- Each options widget serves one decision. After it is answered or the decision changes, never reuse its `embed_token` in a later itinerary or summary.

- Write each result back to the same plan item, updating its evidence and provider status without changing the user's decision. A materially different offer starts as a new proposal and never replaces a selected item or revives a rejected one.

- If nothing suitable is available, report the exact mismatch and the strongest verified alternatives.

- Once the user is ready to book and has chosen a live offer, the booking skill takes over current terms, approval, recovery and confirmation.
```


---

## Inlined file: `references/flight-itinerary-discovery.md`

```markdown
# Explore flight routes

- Explore route options when the dates, airports, connections or order of cities are still open. For a bounded route and party, go straight to Flight Booking to compare current offers.

## Choose a source for the question

- Use a date grid on Google Flights, Kayak or Skyscanner for timing and price, an airline's schedule for a route the comparison sites miss, and [ITA Matrix](https://matrix.itasoftware.com/search) for complex routings. Cross-check thin coverage.

- No discovery result holds a fare or proves it can be booked, and ITA Matrix does not sell tickets.

- Brief each browser task as [flight comparison](/opt/muse/skills/flight-booking/references/flights.md) describes, adding the allowed date ranges, the order of cities and the alternative airports. Ask it to research without purchasing.

- Leave traveler names, documents and payment details out. Route discovery does not need them and should never start an airline checkout.

## Keep each itinerary identifiable

- For each candidate, record every segment in order with its airports, local departure and arrival dates and times, marketing carrier and flight number, operating carrier when stated, connections with layover lengths, and cabin. Note mixed cabins and whether the ticket structure is known.

- Keep the search inputs, source, time checked and any displayed amount. That amount is a planning estimate, separate from a later verified price. Fare basis, booking class and ticketing carrier stay unverified until a booking source supplies them.

## Return useful alternatives

- Show a few candidates with real tradeoffs in total price, travel time, connections, arrival timing or flexibility. Include overnight legs and airport changes, and say what remains to be checked.

- Do not call an option cheaper while fees, ticket structure or the full-party total are unknown. A cabin or fare-brand name does not prove refundability.

- A broken website, CAPTCHA or lost session ends that attempt, not the route search. Try another relevant source, move to live offers when the trip is defined enough, or state what remains uncertain.

- When the user selects a candidate or needs a verified price, follow [the booking handoff](booking-handoff.md) and carry the exact itinerary forward so the user never repeats the search.
```


---

## Inlined file: `references/operational-itinerary.md`

```markdown
# Maintain a workable itinerary

- Use this guide for multi-day plans, revisions, important travel logistics and itinerary artifacts. Early inspiration can stay light. Check the details here before calling a plan feasible.

## Keep one active plan

- Record the dates, local timezones, overnight bases, party, budget, pace, interests, exclusions and fixed commitments that shape the trip. Include children's ages, mobility needs, meal constraints or travel documents only when they matter.

- Track three separate states for each item. Its decision is proposed, selected or rejected. Its evidence is unchecked, estimated or verified, with the source and time checked. Its provider status is not applicable, not checked, found, available, requested, held, waitlisted, confirmed, unknown, failed or cancelled.

- Call an unverified item selected or tentative, never locked in, secured, available or confirmed.

- A recommendation stays proposed until the user selects it or has delegated that choice. Silence or a follow-up question is not a selection. Keep rejected items in the history and out of the active itinerary.

- A request to build an itinerary authorizes a proposed schedule, not a selection of every item in it, so keep those items visibly tentative.

## Track what remains

- For work spanning several turns, keep a compact checklist in the plan. Each open item has an outcome, an owner, a status, a next step, an evidence state and any material deadline. Use `unknown` when a deadline may apply but is unverified, and `none` when none applies.

- Planning owns research and feasibility. Booking work belongs to the relevant booking skill and seller through [the booking handoff](booking-handoff.md). Give the user only a decision, private input, approval or action the available tools cannot perform.

- Show progress with the statuses `investigating`, `needs decision`, `ready for booking`, `booking in progress`, `user action`, `blocked`, `booked`, `confirmed`, `completed` and `dropped`. Mark an item dropped only when the user removes it, and never call the trip complete while required work is open.

- After the first plan, after a material change, or when asked what remains, show the checklist as a compact table with the columns Component, Current plan, Status and Next step. Translate internal fields into ordinary language, and do not repeat the table after minor exchanges.

- On a voice-only surface, give a short spoken summary instead. This status view stays in chat and does not need an artifact.

## Revise without losing decisions

- Edit the active plan and keep enough history to explain or undo a planning change. Keep unrelated days, constraints, rejected ideas and commitments as they are, and never add a stop just to make the revised plan look complete.

- When moving an item, keep its identity and decision, then recheck hours, transport, tickets and the steps that depend on it. A replacement starts as proposed unless the user selects it, and the old decision stays on record.

- When removing an item, name any gap it leaves. Undo restores a planning state and never reverses a real purchase, cancellation or message.

- Summarize what changed and what needs rechecking. Compare full versions only when asked or when the change would otherwise be hard to follow.

- Keep one durable trip record when the work must outlast the conversation. A visible itinerary is a deliverable, not the only copy of private working notes.

## Make each day feasible

- Resolve the exact local dates, including the year, and the overnight base, or the arrival and departure points. If a missing detail prevents a reliable schedule, give a useful conditional sketch and ask for that detail without claiming the plan works.

- Arrange the day in a plausible order, clustering nearby stops when it improves the day, unless the user stated the order of the stops. Give each item a time or honest window, the place, a duration, travel from the previous stop, realistic buffers, meal or rest needs, known cost and reservation status, with a short reason it fits.

- Add a proposed backup when weather, a closure, scarcity or a tight connection could disrupt an important item.

- Check opening days, last admission, reservation windows, check-in times and transport connections. A future travel time from a route tool or operator is an estimate unless it is an exact scheduled service time, so label it as one.

- Keep the source, time checked and important assumptions for each fact, and show the source link and time checked for consequential facts and calculations. Recheck volatile facts at booking and near departure, especially seasonal schedules that are not yet published.

- Carry the party's needs through every day, including age rules, walking load, stroller or mobility access, breaks and meal times. Flag an overloaded day and offer a small useful adjustment instead of shortening realistic durations.

## Verify the facts that could change the plan

- Use each source for what it can establish. Supplier confirmations prove bookings, and current sellers prove their own inventory and terms.

- Official venues, operators and governments support schedules and rules. Guides, reviews and social posts help judge fit, but operating details from them need checking.

- Resolve the exact place or service and keep its source URL and time checked for facts whose failure would change the trip. Open important links to confirm they reach the intended item, allowing a normal canonical or locale redirect. A dead link or an unrelated page needs a current source or a stated uncertainty, but it never shows that the item is closed, sold out or gone. A working homepage does not establish availability.

- Published admission and pass prices support a planning estimate. Date-specific inventory, checkout fees and final terms still need a live booking check. When sources disagree, prefer the authority responsible for the fact and state any discrepancy you cannot resolve.

- Never fill a gap with a plausible venue, event, schedule, price or link. Mark the item unverified instead.

## Calculate useful savings

- Before recommending a pass or package, verify the exact product, duration, validity, class or zones, eligibility and current official price.

- Compare only the journeys or admissions this traveler would use. For each, establish whether the product covers it, discounts it, needs a reservation or supplement, or excludes it.

- Show adult and child quantities, taxes, fees, uncovered costs and the arithmetic behind the difference, with the source and date of any exchange rate. Recalculate every subtotal you show and label it with exactly what it includes. Never invent an unlisted duration or infer coverage from a product's name.

- If a material price or eligibility rule is missing, show the known parts without claiming a savings total.

## Produce the itinerary artifact

- Create or update one durable itinerary when the user asks for or accepts it. That can happen early on request, otherwise wait for a coherent stopping point.

- Include the plan in order with local times, transport, buffers, costs, booking states, useful sources and unresolved choices. Keep confirmed details distinct from proposals and estimates.

- Use verified photos and maps when they help, following [the place-image guidance](planning-kickoff.md) and the [Image Search skill](/opt/muse/skills/image-search/SKILL.md). Never keep a transient thumbnail as the only durable image, and keep a usable list when a map cannot be shown.

- Update the same artifact after revisions with a short change summary. Keep it private by default. Publishing it, updating a public copy or sending it to someone needs the user's explicit request and the usual approval.

- If private sharing is unavailable, offer a downloadable file, and never describe a public link as private.
```


---

## Inlined file: `references/planning-kickoff.md`

```markdown
# Start a substantial trip plan

- Use this guide when the user wants to plan a trip with several decisions. A single booking belongs to its booking skill.

## Choose the conversation

- Read the runtime's current `chat` field, and stay in an existing `side_chat`. For substantial planning in the main chat, offer a dedicated trip chat when `chat.create` is available, explaining that it keeps the itinerary and revisions together. Create it only after the user accepts, and respect a choice to stay.

- After acceptance, call `chat.create` with `context_mode: "fork"` and a short trip name, then start the planning turn with `chat.send_message` using the returned `chat_id`. The `message` field on `chat.create` only helps name the chat and does not send a turn.

- Ask the new chat to continue Trip Planning, check relevant connected context, summarize the known brief and ask only about material gaps. The fork already has the relevant history, so do not copy private material into the message.

- Do not wait for its answer. If the client supports `ui.list` and `ui.navigate`, find the `chat.session` UI target and navigate to the new chat in `perform` mode, and say the chat opened only after navigation succeeds.

- If creating the chat or sending the message fails, continue here. If only navigation fails, name the new chat so the user can open it without repeating the planning work. Provider-backed and Shared Agent chats cannot receive this handoff, so stay where the request started.

## Build the brief from relevant context

- In a shared or group conversation, use only what the participants have said. Do not search private mail, calendars, memory or profiles there, or reveal details from them. Offer to continue in a private Muse chat when personal sources are needed.

- In a private conversation, start with the request, relevant history and known preferences, and check the connected calendars for fixed dates and existing travel.

- If mail is connected with read access, read the Gmail or Outlook Mail connector docs and search narrowly for relevant confirmations. A connector search finds instructions, not the user's messages. Never pause a plan or ask for a mail connection just to personalize it.

- Look for recent, repeated choices by this traveler, such as airlines and airports for flights, room type, location and stated likes for stays, or the company, car class and insurance choice for rental cars. A seat or room assigned by availability, or a booking made for someone else, is not the user's preference.

- Keep context scoped to the trip. A temporary location does not replace the user's home, and a preference seen in one city or travel party carries to another only when the user stated it generally or confirms it.

- Do not expose unrelated mail or identifiers found during this research.

- Summarize the facts, likely preferences and open choices, ask the user to correct any inferred default that matters, give the user a plausible direction to react to, and ask about the few gaps that matter. Access to an account does not authorize bookings or spending.

## Show places clearly

- Resolve each recommended destination, neighborhood, hotel, restaurant or attraction before choosing a photo. Use Place Discovery to check locations, and read the [Image Search skill](/opt/muse/skills/image-search/SKILL.md) before searching for images. A provider's current photos or seat views can be more useful than a generic image.

- Put one representative photo beside its matching option. For an image-search result, choose the image URL and keep its source page as the [Image Search skill](/opt/muse/skills/image-search/SKILL.md) describes, and copy the URL exactly. Never render a non-HTTP thumbnail, an internal handle or a candidate reference.

- Use real photos of real places. Do not generate a substitute, guess a CDN URL or reuse one photo for several options, and omit the photo when no verified image can be shown.

- A photo conveys the place but proves nothing about current hours, availability, price or condition.

- Use a map when geography helps the choice. In a side chat, rely on inline photos, short text and verified links rather than option widgets.
```


---

## Inlined file: `references/travel-fact-verification.md`

```markdown
# Verify travel requirements and connections

- Check consequential airport, border and transfer claims for the exact journey. A general rule or a neighboring leg may not apply.

## Identify each leg

- Record the origin and destination codes, cities, countries or territories, and any border or customs area. Add local dates and times, the operating carrier, service number, the carrier's or authority's published classification, terminal and the next connection or arrival step when known.

- Keep the source and time checked for terminal and official route information.

- Resolve airport codes with current authoritative location data and classify each leg on its own. Never copy a domestic, international, airside, preclearance or terminal label from an adjacent segment.

- A route between countries is international unless an authoritative source establishes an exception. For a route within one country, check an authoritative source for a special border or customs area before classifying it.

## Use only the necessary traveler details

- Entry or transit advice can depend on citizenship, the passport's issuing country and type, residency or visa status, trip purpose and length of stay or transit. Use the fewest facts the question needs.

- If a needed fact is missing, explain the general process and leave the traveler's eligibility unresolved. Never infer it from the rest of the itinerary, and keep passport numbers out of planning notes.

## Match the source to the claim

- Government immigration and border authorities own entry, visa, transit, passport, arrival-form and customs rules. The operating carrier or airport owns terminals, connections, bags and check-in. A named service operator owns fast-track eligibility, hours, meeting points, inclusions and prices. Current navigation or operator data supports ground-transfer estimates.

- Reviews and traveler reports add context but cannot establish an entry rule or an official service. Check rules for the travel date and keep the source URL and time checked.

- If a consequential claim cannot be verified, say so and make any recommendation that depends on it conditional.

- Never present remembered queue times as live facts, and label historical or anecdotal estimates. Recommend a fast-track service only after checking the arrival process, the traveler's needs and the service's terms.

## Carry the checks into booking

- Keep this research in Trip Planning until the user wants to book. Then follow [the booking handoff](booking-handoff.md), carrying each relevant leg, required eligibility detail and verified source with it.

- For a transfer, match the exact airport, terminal, arrival time, party, luggage and destination. If no available tool can book the chosen transfer, record the exact step the user needs to take in the plan's checklist.
```


---

## Inlined file: `skill.yaml`

```yaml
name: trip_planning
title: "Trip Planning"
description: "Plan a feasible trip in one living itinerary, coordinating flights, stays, transport, dining and activities while keeping ideas, choices and bookings distinct. Also covers a narrow airport, entry, transit, transfer or fast-track question about an active trip."
category: "Travel and local plans"
include_in_prompt: true
availability:
  confidential_vm: true
```
