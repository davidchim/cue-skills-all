---
name: flight-tracking
description: Identify the operating carrier, flight number, local departure date and
  airports from the request, memory or an authorized confirmation. Codeshares, repeated
  flight numbers and local dates make a flight number alone ambiguous. Use Flight
  Booking when the user is choosing a new fl
---
# Flight Tracking

## Answer a status question

- Identify the operating carrier, flight number, local departure date and airports from the request, memory or an authorized confirmation. Codeshares, repeated flight numbers and local dates make a flight number alone ambiguous. Use Flight Booking when the user is choosing a new flight.

- Read the dated flight's live status with the [FlightAware](/opt/hatch/connectors/flightaware/CONNECTOR.md) connector CLI, even for "when's my flight?" or a remembered time, since memory identifies the trip but does not verify its schedule. When the CLI returns no record, check the identifier, the local date and the airports as the connector doc says before concluding anything, then say so and read the operating airline's or airport's page. flightaware.com is not a page to open. Confirm a consequential change with the operating airline or airport. Label scheduled, estimated and actual times as such, and add the terminal, gate or connection impact when it helps.

- A missing signal or a delayed feed establishes neither a cancellation nor a safe connection.

- A seat, an upgrade or a payment is selected, assigned or paid, three different states. For a question about one, read the booking record or the receipt and say which state it shows; the boarding pass settles the seat.

- A one-time status check does not create a watch, a goal or a Tracking item.

## Start monitoring a booked trip

- Start monitoring when the user asks for ongoing updates on a booked flight, or when the runtime hands off a validated booking for an upcoming flight. Either one authorizes the watch, so after a runtime handoff start without asking. A connected mailbox is not required.

- A boarding pass, ticket or confirmation the user shares in chat, and a request such as "tell me if my flight is delayed", also authorize monitoring. Resolve the exact dated legs from what they shared, then start it; a memory note is not a watch. When monitoring starts within 48 hours of departure, say so once in the reply.

- Ask, in a live conversation, only for the flight or booking facts that monitoring needs and the context lacks. Resolve each exact dated leg before scheduling anything.

- Find the trip's owner before scheduling. Search with `user_goal.search` and `tracking.search`, use a matching user goal, otherwise reuse a matching active Tracking item, and otherwise create one with `tracking.create`. Never create a shadow goal, a duplicate Tracking item, a travel database or a price-tracker entry.

- Keep confirmation references, ticket numbers and connector identifiers out of user-visible goal text.

## Keep the trip state

- Store the minimum machine-readable state in `~/workspace/goals/<goal-slug>/hidden_files/travel/flight.json`. Use it only as the owner's job state.

- Record the booking and source fingerprints, the traveler relationship and count, the as-booked itinerary, the paid total and currency, the fare terms, the current facts, the last comparison and any pending fare candidate, the last notified facts and fingerprints, failure counts, the ids of the jobs that exist, the monitoring rules version from the FlightAware connector docs, and under `notices` the fingerprint and time of each notice sent. Keep each leg's last notified facts in their own `last_notified` object, with at least `departure_gate`, `terminal`, `departure_estimate` and `status`, and the first gate ever seen for the leg in `first_observed.departure_gate`, both apart from the `current` facts any run may overwrite: the comparison rules read them, a sent notice that names the gate updates `last_notified`, and nothing else does. A state file from before these objects existed gets `last_notified` rebuilt from the gates its recorded notices carried, and `first_observed` from the first gate the next run sees.

- Keep a top-level `trip` object current on every write: `first_departure_at` and `last_arrival_at` are RFC 3339 times with offsets from the current itinerary across every leg, and `cancelled` is `true` once a cancellation with no replacement is confirmed. Ideas reads this object to find trips that still need a stay or car booked, so it describes the whole trip rather than the next leg.

- Never store full messages, raw provider output, names, ticket numbers, identity documents, contact or payment details, loyalty numbers, Known Traveler Numbers or CLEAR identifiers.

## Schedule monitoring

- List the owner's jobs with `cron.list` and reuse an equivalent goal-owned job instead of adding another. Each job has the owner `goal:<goal-slug>`.

- The status job, `flight-status-<goal-slug>`, reads the next active leg from FlightAware on the cadence in the [FlightAware](/opt/hatch/connectors/flightaware/CONNECTOR.md) connector docs.

- When `cron.add` offers `notification_requested`, set it to `true` when the user asked for updates on the flight in chat, so the main agent delivers its alerts under the user's conditions, and to `false` when Muse starts the watch on its own, from a booking found in the mailbox or a ticket shared without an ask. When the user later asks for updates on a watch Muse started, set it to `true` on that `cron.update`; leave it out of an unrelated update, such as a cadence or itinerary change, which keeps the stored intent.

<!-- flight-compensation-only:start -->
- Write two compensation steps into the status job's body, and leave `/opt/muse/skills/flight-tracking/references/compensation.md` unread on runs where neither applies. A journey runs from one place the traveler stays to the next, connections included: the outbound, the return, a one-way trip or one part of a multi-city trip. When the last leg of a journey lands or its cancellation is confirmed, and that journey ended in a cancellation, a diversion, a missed connection or an arrival 2 hours 45 minutes or more late, read that reference, check the journey under its **Scheduled runs** and record it as checked in the trip state. On the first run, when `~/memory/travel/HISTORY.md` exists and the **Flight compensation** item records that the user asked for the past-flights check, read the same section, start the travel history check it describes, and record in the trip state that it was started.
<!-- flight-compensation-only:end -->

<!-- preflight-brief-only:start -->
- Write the pre-flight notice step from [Pre-flight notice](references/preflight.md) into the status job's body, with the guide's path, `/opt/muse/skills/flight-tracking/references/preflight.md`, so a run reads it only when the notice is due. The run reads the guide before sending it, and an empty or missing guide means the feature is off, so the run skips the notice. Leave it out for a pickup, where the user is not the traveler.
<!-- preflight-brief-only:end -->

- The optional fare job, `flight-price-<goal-slug>`, requires Duffel to be returned by `muse.connector_search` before reading its docs or scheduling any calls. If it is unavailable or the lookup fails, continue with status monitoring and record the fare-coverage limitation in the trip's monitoring activity. Explain the limitation in a live conversation; background reconciliation records it without messaging the user. Do not call the CLI to test availability.

- When Duffel is available, create the fare job only when the paid total, currency and fare terms are known, using its fare-check guide under **When available**. Otherwise record the trip, run the status job, and ask a present user for the missing facts.

- Write each job's body so it stands alone, because the cron worker sees neither this skill nor the conversation. Include the owner, the state file path, the exact legs and booked baseline, the exact commands each run needs, the monitoring rules version and its per-run check, the comparison and alert rules from the connector docs and from **Decide what to tell the user**, including that a gate comparison reads the leg's `last_notified.departure_gate`, or `first_observed.departure_gate` while no notice has named a gate, and not the previous run's reading, the deduplication rule, failure handling, cadence changes and stop conditions.

- Record the ids of the jobs that exist in the state file and read each job back with `cron.view` after `cron.add` or `cron.update`.

## Decide what to tell the user

- Keep unchanged and below-threshold checks silent. Notify only for the alert conditions in the FlightAware and Duffel connector docs and below, or for routine updates the user explicitly asked for.

- For a departure gate change, follow the gate rules in the FlightAware connector docs, which set when gate alerts start and how often they repeat.

- For a leg the traveler reaches from the ground, not a connection, read the origin's weather forecast once between 12 and 4 hours before departure, which leaves time to plan, and once more between 4 and 2 hours before departure, which catches a forecast that has changed. Make each read on the first run inside its window, and try a failed read again on a later run in that window, at most once an hour. The airport delay reads follow the FlightAware connector docs. The status job runs hourly in the first window and every 15 minutes in the second, so record each check and its time in the state file to tell which one is due. The job's schedule still follows the cadence in the FlightAware connector docs, and every run still reads the flight.

- Alert when the forecast for the trip to the airport, about 4 to 2 hours before departure, shows snow, ice, thunderstorms, dense fog or strong winds, because that weather makes the trip slower. Alert when the delay check reports a ground stop or airport-wide delays of 30 minutes or more, because the flight is then likely to leave late. In the alert, say what the condition means for the traveler and what would help.

- Alert once per ongoing weather or airport condition, and again only if it clears and returns.

- A confirmed cancellation, a diversion, a connection at risk and the first qualifying delay are alerts: begin the handoff message with `Alert:` and the change, so the main agent delivers it at once, and keep them out of a no-change report. Name the alternatives the connector docs' next-departures step found.

<!-- preflight-brief-only:start -->
- The pre-flight notice in [Pre-flight notice](references/preflight.md), the trip-prep card with the offer to check the traveler in, goes out once per journey when check-in opens, under the user's proactivity controls, recorded under `notices` in the state file and as one Tracking activity, so the proactive pipeline sees it and the same news is not sent twice. The journey gets no other pre-flight message. A body rewritten from the current rules takes that step from the guide as well.
<!-- preflight-brief-only:end -->

<!-- flight-compensation-only:start -->
- A likely compensation claim under [Flight compensation](references/compensation.md) is also worth one notice.
<!-- flight-compensation-only:end -->

- Before each notice, persist its stable fingerprint in the state file and add one concise activity with `tracking.create_entry`, or `user_goal.create_entry` for a user goal. Never send or log the same fingerprint twice.

- A failed read is not evidence that nothing changed. After three consecutive expected failures from one source, add one activity saying that source's coverage is degraded.

- When sources disagree, verify before calling a flight cancelled, following the cancellation rules in the FlightAware connector docs.

- Monitoring never authorizes changing, cancelling or rebooking a ticket, contacting a provider, accepting terms or spending money.

<!-- preflight-brief-only:start -->
## Check in online

- When the user accepts the check-in offer, or asks Muse to check them in for a flight, follow **Check in for the traveler** in [Pre-flight notice](references/preflight.md): the check-in runs on the airline's website, keeps the booking as it is, buys nothing, and leaves identity documents to the user.
<!-- preflight-brief-only:end -->

## Update and stop

- Apply a validated amendment or rebooking to the same owner. Update the current facts, keep the as-booked baseline, clear a pending fare candidate the change invalidates and add one activity. Compare provider timestamps so an older confirmation never undoes a newer amendment.

- When a trip's status job carries an older monitoring rules version than the FlightAware connector docs, rewrite its body from the current rules with `cron.update` while reconciling, and record the version in the state file.

<!-- flight-compensation-only:start -->
- When a journey ended disrupted, check it under [Flight compensation](references/compensation.md) as the status job's compensation step describes, before moving past it or stopping or completing the trip. A booking the traveler cancelled or changed themselves is not a disruption. Leave out a journey whose flights are more than two days ahead: the check reads FlightAware's record of each flight, and there is none yet.
<!-- flight-compensation-only:end -->

- When a cancellation is confirmed and no replacement exists, set `trip.cancelled` to `true` and stop all of the trip's monitoring jobs.

- Complete or disable a trip's monitoring only after `trip.last_arrival_at` has passed, or every remaining leg is confirmed cancelled or refunded. A quiet run the day before departure is not a reason to stop.

- After the final leg lands, complete a Tracking owner with `tracking.set_status`, which retires its goal-owned jobs. For a user goal, remove the trip's monitoring jobs with `cron.remove` and leave the goal itself to the user.

- Stop the fare job earlier when the useful change or cancellation window closes. Remove either job when the user asks to stop, and check `cron.runs` when a promised update is missing.

<!-- flight-compensation-only:start -->
## Check compensation

- When the user asks whether an airline owes them money for a flight, or asks to check their past flights, follow [Flight compensation](references/compensation.md). It checks the laws that cover the journey, the past flights in the travel history, and how to file a claim with the user's approval.
<!-- flight-compensation-only:end -->

## Available connectors

- [FlightAware](/opt/hatch/connectors/flightaware/CONNECTOR.md) for live status, delays, gates and positions, and the status job.

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for the booking confirmation and airline notices.

- [Outlook Mail](/opt/hatch/connectors/outlook_mail/CONNECTOR.md) for the booking confirmation and airline notices.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

### When available

- Confirm availability with `muse.connector_search` before reading these connector docs or scheduling their commands. Availability can depend on the user's country.

- [Duffel](/opt/hatch/connectors/duffel/CONNECTOR.md) for the daily [fare check](/opt/hatch/connectors/duffel/references/fare-check.md) on a booked trip. It does not report flight status. Copy the guide's availability check and refusal handling into the fare job so each run checks before calling Duffel.

## Websites

- Use `browser.browse` to confirm a change on the operating airline's flight-status page or the airport's departures and arrivals board. These carry gate and rebooking details first, in every country.

- flightaware.com is not a website to browse, in a status answer or in a scheduled job: the FlightAware connector carries the same schedule, status, position and airport data, and the site refuses automated visits. A browser task that reads a live tracker gets the page to read in its brief and the instruction not to open flightaware.com, since the browser agent does not read this skill.

- [Flightradar24](https://www.flightradar24.com/) shows where the aircraft is. Its map position does not confirm boarding, gate or departure instructions.

## Alternatives for better results

- When a delay threatens a connection, look up the airline's next departures on the route so the user has options ready.

- For a pickup, offer landing and arrival-gate updates, since a final landing is otherwise silent.


---

## Inlined file: `references/compensation.md`

```markdown
<!-- flight-compensation-only:start -->
# Flight compensation

## When to check

- Check a journey of a tracked trip when it ends disrupted: a confirmed cancellation, a diversion, a missed connection, or an arrival at its final destination 2 hours 45 minutes or more late. A cancellation counts when the airline cancelled the flight, not when the traveler cancelled or changed the booking. Each journey of the trip is checked when it ends. The status job does this as described under **Scheduled runs**.

- Check when the user asks whether an airline owes them money, compensation or a refund for a flight, or describes a flight that went wrong.

- Check the flights in the travel history when the user asks for it, and once per history build after that, as described under **Past flights in the travel history**.

- Search the mailbox for flights older than the travel history only when the user asks for it.

## Check a journey

- A journey is the legs of one booking, in order, from one place the traveler stays to the next. A connection is inside a journey and a stay ends it, so check an outbound, a return and each part of a multi-city trip separately.

- Check a journey once it has ended: its last flight has landed or been cancelled. Check an upcoming one only when the airline has changed or cancelled it and it leaves within two days, since a retimed flight can already be owed a refund. FlightAware shows a flight from about two days before it leaves, so a change the airline announces earlier has nothing to check yet, and the check refuses a flight further ahead.

- Take the legs, local departure dates, booked arrival time and traveler count from the trip's `flight.json` when Muse tracked it, and otherwise from the booking mail.

- Run the [FlightAware](/opt/hatch/connectors/flightaware/CONNECTOR.md) `compensation check` with each booked leg as `IDENT@YYYY-MM-DD:AAA-BBB`: its flight number, local departure date and airports. One flight number can fly several sectors in a day, and the airports pick the traveler's. Add `--booked-departure` and `--booked-arrival` with the ticket's times when they differ from the current schedule, each as the local time at its airport with the date, such as `2026-03-14T18:05`, and `--passengers` with the travelers on the booking.

- When a cancellation, a missed connection or a rebooking changed the flights the traveler took, add `--flown` for every leg they took, in order, including the booked legs they still flew. The check reads from that list which booked flights they were on.

- For a flight to, from or within Canada, pass `--carrier-size small` when the operating airline is a small Canadian carrier and `large` for a large one. Left out, the check counts the large airlines it knows, such as the major Canadian, US and international carriers, as large, and for any other airline it asks for the size.

## Read the result

- `likely` lists the laws whose amount FlightAware's record supports. The airline still decides the cause first, and weather, air traffic control and other exempt causes can defeat the claim, so present the amount as likely owed rather than guaranteed.

- For `needs_facts`, find what `facts_to_confirm` names in the booking mail or ask the traveler: when they heard about a cancellation, the flight they were rebooked on, or the time the doors opened. Then check again with `--flown`, `--actual-arrival` or `--booked-arrival`.

- When `facts_to_confirm` asks whether a flight's delay is the traveler's, look in the booking mail for when and why they were rebooked. Moved off that flight for the earlier cancellation or missed connection, before it was delayed, its delay is not theirs and there is no claim on it. Still booked on it when it was delayed, the delay is theirs even if they then took another flight. That settles only this fact, and the other facts listed still decide the claim.

- A law with `coverage_uncertain` applies only if the disrupted flight's airline or route qualifies, as on a journey that only connects through the EU. Find in the mail which flight caused the disruption, and present the claim as possible rather than likely.

- When several laws cover one disruption, the traveler can collect under only one. Recommend the larger amount, comparing currencies roughly.

- A `us_refund` verdict of `refund_if_not_flown` means a cash refund for a flight the traveler did not take. US law pays nothing for a delay they flew through.

- `expired` means the law's claim period has passed. Mention it only when the traveler may already have claimed in time.

- Stay silent about a journey no law covers or pays for, unless the user asked about it.

## Tell the traveler

- Send one message per likely claim with the flight and date, what happened, the law, the amount per traveler and in total, the deadline and anything still uncertain, and offer to prepare the claim.

- For a flight from the travel history, add that it applies if they took that flight, since booking mail does not prove the traveler flew.

- Leave out a journey whose mail shows the traveler already claimed for it, whether the airline paid or refused.

- Persist the claim's fingerprint in the compensation state before sending, so each claim is offered once.

- Log each offer with `compensation record --law LAW --status offered --total TOTAL --currency CODE --passengers N`, using the check's law id and total.

## Prepare and file a claim

- Claim from the airline that operated the disrupted flight, through its own claim form or customer relations address, which `browser.browse` can find on its website. Filing directly costs the traveler nothing.

- Draft the claim with each passenger's name as ticketed, the booking reference from the booking mail, each flight number, date and route, what happened, the law and the amount per passenger, and a request for payment by bank transfer or to the original card rather than vouchers.

- Show the draft and get the user's approval before submitting a form or sending an email. Filing a claim contacts a provider, which the monitoring approval does not cover.

- Once the claim is submitted, log it with `compensation record --status filed` and the same law, total and currency.

- Hand the step to the user, with the draft ready, when the form needs their login, an identity check, a CAPTCHA, or payout details such as a bank account.

- Act openly as the traveler's assistant. Muse files as their agent, not as them, so say you are an AI assistant acting for the traveler whenever the airline asks, and let the traveler sign anything the airline wants from them personally.

## Follow a claim

- Add one activity to the **Flight compensation** Tracking item when a claim is filed, with the airline, flight, law and amount. Schedule one follow-up job owned by that item for 30 days later, to check the mailbox for the airline's answer.

- When the airline pays, record it, log `compensation record --status paid` with the total actually paid, and remove the follow-up job. Log `--status refused` when the airline refuses for good and `--status withdrawn` when the traveler drops the claim. Log these three only for a claim Muse filed: a payout or refusal the traveler had before then is not Muse's to count.

- When it refuses or misses its deadline, tell the user the next step: the national enforcement body or an ADR body in the EU, an approved ADR scheme or the CAA in the UK, the Canadian Transportation Agency, small claims court in Israel, or a DOT complaint for an unpaid US refund. A refusal blaming extraordinary circumstances is worth challenging when the cause was a technical fault or the airline's own staff striking.

## Past flights in the travel history

- The travel email bootstrap writes a year of the user's bookings to `~/memory/travel/HISTORY.md`, with routes, airlines and flight numbers but only the month each booking's mail started.

- Check these flights only on the user's request. When they ask, tell them in that conversation that the screen and the dated checks send the airports, airlines, flight numbers and dates of those bookings to FlightAware, which connects through Meta, so Meta can see them.

- Then record the request and its date on the **Flight compensation** item, creating the item, and add the `flight-compensation-history` job as described under **Scheduled runs**.

- A scheduled run stops here unless the **Flight compensation** item records the user's request.

- Run `compensation screen --history ~/memory/travel/HISTORY.md --requested-on DATE` with the date the user asked, from the **Flight compensation** item. The screen refuses to run without it. It reads no mail and looks up only airports and airlines, and it lists the bookings whose routes a law could cover.

- For each candidate, find the travel date and leg order in that booking's mail by searching the connected mailbox for its flight numbers from the booked month on, and read the confirmation or a later change. Then check each journey.

- When a booking's laws are only under `possible_laws`, continue only if its confirmation shows a leg operated by an airline that law covers, in its "operated by" line.

- Skip a candidate whose date the mail does not show rather than guessing one. Skip one whose flights are still to come as well: the history lists bookings by when they were made, so it includes upcoming trips.

- When FlightAware has no flight for a journey's number and date, read the confirmation once more for the operating flight number and the departure date at the origin. If it still has none, count the journey as skipped.

- Mark the build in progress in the compensation state before screening, check off each journey as it is checked or skipped, and mark the build checked only once every candidate is done. When a lookup is refused or answers with an error, keep the build in progress and move the `flight-compensation-history` job a day later with `cron.update`, so it resumes with the journeys still open. After three tries, mark the build checked and add one Tracking activity naming the journeys left unchecked.

## Scheduled runs

- When a trip's status job sees the last leg of a journey land or its cancellation confirmed, run the journey check before moving to the next journey or completing the trip, and keep its notice fingerprint in that trip's `flight.json` like its other notices.

- Add the job `flight-compensation-history` to run once soon when the user asks for the past-flights check, and when a status job starts the travel history check and the **Flight compensation** item records the user's request but no finished check of the history's build date. A `cron.add` answer that the schedule already exists means another run claimed it. Run the past-flight check only in that job, so status jobs running at the same time cannot repeat it.

- The `flight-compensation-history` job follows **Past flights in the travel history**, which stops it unless the **Flight compensation** item records the user's request. It offers every likely claim it found in one message rather than one each, and each claim once by its fingerprint.

## Keep the state

- Keep the user's request to check past flights, the history screen's record and every filed claim under one **Flight compensation** Tracking item. Find it with `tracking.search`, and create it with `tracking.create` when the user asks for the past-flights check or the first claim is filed.

- Store the minimum in `~/workspace/goals/<goal-slug>/hidden_files/travel/compensation.json`: the date the user asked for the past-flights check, the checked history build date, the checked journeys by flight number and date, notified fingerprints, and each claim's airline, law, amount, status, filing date and follow-up job id. Keep booking references, names and payment details out of it.

## Older flights

- When the user asks to check flights older than the travel history, search the mailbox for airline booking confirmations in the period they name and check each journey the same way. The EU, UK and Israeli laws reach back years, and Canada's 1 year.
<!-- flight-compensation-only:end -->
```


---

## Inlined file: `references/preflight.md`

```markdown
<!-- preflight-brief-only:start -->
# Pre-flight notice

- The status job sends one notice before a flight the traveler takes, once per journey, when online check-in opens: a trip-prep card with the flight, the trip's dates, the destination's weather and what to pack, and the check-in state, with an offer to check the traveler in beside it. It is the journey's only pre-flight message. The watch's alerts, requested updates and compensation notices follow their own rules. Copy the rules below into the job body, and read this file in a run only when the notice is due. A run sends it only after reading this file on that run; an empty or missing file means the feature is off, so the run skips the notice and records nothing. For a pickup, where the user is not the traveler, record the notice as skipped under the journey's fingerprint without reading further.

- Write the notice as the text the user reads, with the card's token, the option token and the link inside it, and hand it over as the handoff message, opened with `Unasked:` and with the run's bookkeeping left out. The opener is for the main agent, which delivers the text after it as written under its rules for unasked work, and the user sees neither the opener nor the bookkeeping.

- The notice is help the user did not ask for, even on a watch they asked for, so it follows the user's proactivity controls; the watch's alerts stay as they are. Before sending it, read `~/PROACTIVE_PREFERENCES.md`: a `Pause: all` line holds it, and so does a `Pause: all until YYYY-MM-DD` line until the user's local date reaches that date. A line under **Never tell me about** that covers flights, trips, check-in, weather or packing drops that part or the whole notice. A missing or unreadable file holds nothing. Record a held notice under its fingerprint with the reason, and send it on a later run only when the hold has lifted and it is still due.

- The notice goes out inside waking hours, 06:30 to 21:30 at the user's local time, which the run context reports, or the narrower hours the user wrote under **When**. The file's seeded caption about message hours is not a preference. The notice waits for the first run inside them.

- Record the notice in the state file's `notices` under the fingerprint `checkin:<journey>` with its state: `sent` with the time, `skipped` with the reason, so later runs stay quiet, or `held` with the reason, which later runs look at again until the notice is sent or skipped. An entry from an earlier guide with a time and no state counts as sent, and one with a reason and no state as skipped. Before sending, add one Tracking activity that names the notice, the journey and what it carried, such as the destination's weather and what to pack; the proactive pipeline reads these activities to leave the same news alone. An alert found in the same run goes first, and the notice replaces none of them. A notice that names the gate sets the leg's `last_notified.departure_gate`, since the user has now heard it.

- A job body written from an earlier version of this guide names other notices, windows or contents, such as a check-in notice and an airport brief. On the first run that reads this guide with such a body, rewrite the body's pre-flight step from the rules here with `cron.update`, as the monitoring rules version check does, then follow them. A journey whose `checkin:` fingerprint is recorded as sent or skipped gets no second notice.

## When it goes out

- Check-in opens 24 hours before departure for most airlines; use the airline's own window when the booking or an airline email names one. Send the notice on the first run after it opens, inside waking hours, while online check-in is still open: the airline's cutoff when known, otherwise 90 minutes before departure. When no run inside waking hours falls before that cutoff, record the notice as skipped with the reason.

## What it carries

- One `widget.create_agenda_widget` card in the user's language (the labels below are English examples): the journey's `<Origin city> to <Destination city>` as the title, the trip's dates as `period` for the outbound, from the state file's `trip.first_departure_at` to `trip.last_arrival_at`, or the departure day alone for a one-way trip or the return journey, one summary line on the trip, and these items. `Flight` (icon `flight`): the flight number, the departure day and time, and the terminal and gate when known. `Return` (icon `flight`), when the itinerary has one: the return flight number, day and time. `Weather` (icon `weather`): the destination's conditions with the high and low around arrival and over the stay. `Pack` (icon `shopping`): one light, friendly line on the two or three things the forecast calls for, such as a warm layer for cold evenings or an umbrella for a rainy week. `Check-in` (icon `ticket`): open, with when it closes, or done, or at the counter.

- Read the destination's forecast for the trip's dates with `browser_search` and the `weather` vertical for the destination city, otherwise `airport-weather DEST forecast`. Leave out a fact you could not read, and say so only when it matters, such as no forecast found. Documents, visas and entry rules are the traveler's to check; the notice does not guess them.

- The message beside the card, about 40 words in the user's language, carries the offer to check the traveler in and the airline's online check-in page, from the confirmation email, otherwise `browser_search`, for a traveler who would rather do it themselves. The offer says what the check-in does: check in every traveler on the booking, keep the assigned seats, add no bags or paid extras, and answer the airline's standard safety questions as a traveler carrying no restricted items, so the user's acceptance is their answer. Make it one tap with `create_options` and one option that accepts the check-in, in the user's language, and put the returned token in the handoff message. Tell the main agent in the handoff to follow **Check in for the traveler** in `/opt/muse/skills/flight-tracking/references/preflight.md` when the user accepts.

- The offer and the link give way to a sentence on the check-in state: that check-in is done, when the state file or an airline email shows the traveler checked in, or that the airline wants the traveler at the counter, when the booking email says online check-in is unavailable. The card still goes out.

## Check in for the traveler

- When the user accepts the offer, check them in on the airline's website with `browser.browse`. A request to check in that no accepted offer covers gets the same one-tap offer first, for the travelers the user names or the whole booking when they say so, and the check-in starts on acceptance. The acceptance authorizes the check-in, including the answers the offer named; ask only for a booking fact the context lacks. Take the airline, the flight and its date from the trip, and the confirmation code and a traveler's family name from the confirmation email or the ticket shared in chat.

- Give the task the airline's check-in page, the confirmation code, the family name, the flight and the travelers it covers. It keeps the assigned seats and picks a free seat only where none is assigned, declines bags, seat upgrades, insurance and every other paid extra, and answers the airline's standard safety and dangerous-goods questions as the offer said; any other question about the traveler comes back through `needs_input`. It has the boarding pass emailed to the address on the booking when the site offers it, otherwise reports where the site put it, and changes nothing else about the booking.

- A paid extra the user asks for, such as a bag or a seat, is a purchase: the check-in task leaves it out, and [checkout](/opt/muse/assets/booking/references/checkout.md) covers it afterwards.

- Passport, identity-document, Known Traveler and redress numbers stay out of the task text and the chat. When the site asks for identity-document details, the task stops at that page and reports `needs_input` with what remains; then assign a takeover of that task, so the user types them in the browser themselves, or give the check-in link. A site that refuses the check-in, or a sign-in the task cannot complete, comes back the same way.

- When the check-in completes, tell the user the seat and boarding group when the site showed them and where the boarding pass went, in a sentence or two. When the flight is tracked, record `checked_in` with the time under the leg in the state file and add one Tracking activity, so later runs say check-in is done. A reply that the user checked in themselves is recorded the same way, without a browser task; a declined offer is recorded under `notices`, so it is not made again.
<!-- preflight-brief-only:end -->
```


---

## Inlined file: `skill.yaml`

```yaml
name: flight_tracking
title: "Flight Tracking"
description: "Check a flight's live status, including a trip already in memory, and monitor a booked trip for schedule, gate, cancellation and fare changes worth acting on."
category: "Travel and local plans"
include_in_prompt: true
availability:
  confidential_vm: true
```
