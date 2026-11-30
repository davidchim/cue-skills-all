---
name: flight-booking
description: 'Saved travel preferences, when the user has any, live in ~/memory/travel/PROFILE.md
  : home airports, airlines, cabin, seat, stops and loyalty programs for the user
  and the people they travel with<! travel browser preapproval only:start , and how
  they pay on an airline''s site, wit'
---
# Flight Booking

- Saved travel preferences, when the user has any, live in `~/memory/travel/PROFILE.md`: home airports, airlines, cabin, seat, stops and loyalty programs for the user and the people they travel with<!-- travel-browser-preapproval-only:start -->, and how they pay on an airline's site, with the card saved there or with Link<!-- travel-browser-preapproval-only:end -->. Read it before the first search, and before collecting traveler details when this conversation has not read it yet, so you search and book from what Muse already knows about them instead of asking again. When the file does not exist, Muse has no travel profile for them yet, so go on without looking for one elsewhere; what they told Muse about a budget or an accessibility need lives in memory as before. What they say in this conversation takes precedence, and naming the saved preferences you used, such as the home airport, lets them correct one. Muse updates the profile in the background from this conversation. When the user states a lasting preference, acknowledge it and go on without reporting it as saved: the workflow writes the file, not a tool call or shell command of yours.<!-- traveler-profiles-only:start --> A loyalty, Known Traveler or redress number belongs in that traveler's secure card, which the booking connector's docs show how to open, so offer the card for those.<!-- traveler-profiles-only:end -->

- Earlier bookings may be listed in `~/memory/travel/HISTORY.md`. When a route repeats, follow [earlier bookings](/opt/muse/assets/booking/references/travel-history.md) to use it.

- Use `muse.connector_search` to find the flight sources this session has before reading their docs or running their CLIs. A link here does not establish availability, and a CLI call is not an availability check. Every flight source is searched the same way: the sources that cover the trip run at once, `flights merge` turns their files into one list of trips with their booking routes, and the traveler sees one native flight list. The Google Flights browser read runs beside the connectors in every market, so the list also covers airlines no connector sells, and its trips join the same merge. [Flight comparison](references/flights.md) covers the search plan, ranking and the list, and [Merge the sources](references/merge.md) the merge and the routes. Read them before searching, together with the docs of each source you will run.

- Booking follows each trip's route from the merged list: an offer Duffel sells books with Muse, an airline's own fare books on the airline's website in a visible browser task from the source's booking page, and a link the traveler books from is a hand-off. [Booking](references/booking.md) covers loyalty numbers and points, routing a tapped trip, the final review and the confirmation.<!-- travel-browser-preapproval-only:start --> On the airline's website, a user with a connected Link card approves the booking before the browser task, with no payment question, and the task books without another card. Without such a card the approval comes at checkout, as [Booking](references/booking.md) describes.<!-- travel-browser-preapproval-only:end -->

- A browser task for a flight, whether it searches or books, gets the trip facts and the traveler names: passport, Known Traveler, redress and loyalty numbers stay out of `browser.browse` task text and answers, as [checkout](/opt/muse/assets/booking/references/checkout.md) describes. They reach the booking through the secure traveler card, the airline's own form during a takeover or the connector's booking request, and a traveler without one at hand still books.

- When no flight source is available, the Google Flights read in [Read Google Flights](references/google-flights-read.md) is the search: `flights gflights-url` builds its address in the trip's currency, the browser reads it, and the trips merge as the `browser` source, so the list and the booking route work the same way.

- [Other sources](references/sources.md) lists airline and comparison sites and ways to find a better fare, for when the user wants more coverage.

## Available connectors

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for existing confirmations, airline credits and loyalty details.

- [Outlook Mail](/opt/hatch/connectors/outlook_mail/CONNECTOR.md) for existing confirmations, airline credits and loyalty details.

- [Google Calendar](/opt/hatch/connectors/google_calendar/CONNECTOR.md) for date conflicts and existing travel.

- [Outlook Calendar](/opt/hatch/connectors/outlook_calendar/CONNECTOR.md) for date conflicts and existing travel.

- [Link by Stripe](/opt/hatch/connectors/stripe-link/CONNECTOR.md) for paying a Duffel booking or a website checkout with a one-time card.

### Discover more

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

### When available

- These connectors depend on the user's country, channel or devices. Confirm availability with `muse.connector_search` before reading their docs or running their CLIs. Each one is a flight source for the search plan in [flight comparison](references/flights.md), and its file joins the merge under its connector id.

- [Duffel](/opt/hatch/connectors/duffel/CONNECTOR.md) for bookable fares from many airlines, with native booking and cancellation.

- [easyJet](/opt/hatch/connectors/easyjet/CONNECTOR.md) for easyJet's own flights and live fares as offers with the link that books each one on easyJet, plus holiday packages and flight status.

- [Ryanair](/opt/hatch/connectors/ryanair/CONNECTOR.md) for Ryanair's own lowest fares, cheapest days and routes as offers with the page that books each one on ryanair.com.

- [Despegar](/opt/hatch/connectors/despegar/CONNECTOR.md) for flight search in Mexico, flexible-date suggestions, monthly trends and deals. A Despegar trip the traveler picks continues on Despegar when its row carries that action, and otherwise books on its airline's site.

- [Agoda](/opt/hatch/connectors/agoda/CONNECTOR.md) for flight leads in text with links to book on Agoda. Agoda's flight results are not offers, so they stay out of the merged list and are mentioned under it.

- [ShopBack](/opt/hatch/connectors/shopback_mcp/CONNECTOR.md) for flight prices from travel partners and the cashback each offer pays. Its results are text, not offers, so like Agoda's they stay out of the merged list and are mentioned under it when the user asks for ShopBack.


---

## Inlined file: `references/booking.md`

```markdown
# Book the chosen flight

- Use this guide once the user picks a flight to book.

## Loyalty numbers, credits and points

<!-- traveler-profiles-off-only:start -->
- Status and mileage earning come from each traveler's loyalty number on the booking, wherever it is bought: in `loyalty_programme_accounts` on a Duffel booking, asked for with the traveler details under the conditions in Duffel's booking guide, or by booking signed in on the airline's website, as [browser booking](/opt/muse/assets/booking/references/browser-booking.md) describes. A traveler without the number at hand still books.
<!-- traveler-profiles-off-only:end -->
<!-- traveler-profiles-only:start -->
- Status and mileage earning come from each traveler's loyalty number on the booking, wherever it is bought: on a Duffel booking from the loyalty accounts in the traveler's saved details, which the user adds in their secure traveler card under the conditions in Duffel's booking guide, or by booking signed in on the airline's website, as [browser booking](/opt/muse/assets/booking/references/browser-booking.md) describes. A traveler without the number at hand still books.
<!-- traveler-profiles-only:end -->

- Credits and certificates the traveler holds are money, and member fares are cash prices: offer a known, unexpired one that applies to the chosen flight's airline with the chosen trip. Using it runs on the airline's website with the traveler's consent, as checkout describes.

- Miles and points are the traveler's choice. Search first. When the travel profile lists their loyalty program with the chosen flight's airline, or past flights on it, offer once, in the message that shows the chosen trip, to check the points price on the airline's site, where they sign in, beside booking for cash. Otherwise book for cash, and use points when they ask.

- Each route decision's `points` says where a points booking runs: offer the check when its `route` is `airline_site`, and when it is `handoff_link`, say they can book it with points from the airline's link.

- A booking with miles or points, asked for at the start or after the pick, runs on the airline's website, where their account holds them.

## Choose where to buy

- Before booking a trip from a merged list, route it again with `/opt/hatch/bin/flights route --trips MERGED_FILE --offer POINTER`. Add `--prefer airline_site` when the traveler pays with points, credits or a certificate, `--device-browser` when the browser status lists a device browser for this message, and `--duffel FILE` with the file of a `duffel_recheck` search the merge suggested. Follow its `decision`, whose four routes [Merge the sources](merge.md) defines: `duffel` books the matched Duffel offer through Duffel's booking guide, `connector` continues on the source as its docs describe, `airline_site` books the same flights on the airline's website in a visible browser task from `decision.link` when there is one, such as the fare's own booking page from Ryanair or easyJet, and `handoff_link` sends the traveler the link with what to pick there, and the booking stays open until they say they booked it. `decision.instructions` are for you, and `decision.traveler_note` gives the facts to tell the traveler about where they book, in your own words.

- A Despegar row with its "Continue on Despegar" action routes as `connector`, so follow Despegar's docs for the continuation. A Despegar trip without one routes to its airline's site, not to a Despegar page Muse made up, since Despegar gives no other continuation.

- Book through the connector that sells the chosen itinerary, as its docs describe.

- Book on the airline's website instead when the traveler pays with miles, points, credits or a certificate, when the airline's own fare is meaningfully better, or when no connector can sell the trip. That runs in a visible browser task with [browser booking](/opt/muse/assets/booking/references/browser-booking.md)<!-- travel-browser-preapproval-off-only:start -->, since sign-in and payment need the user<!-- travel-browser-preapproval-off-only:end --><!-- travel-browser-preapproval-only:start -->, approved first as **Book on the airline's website** below describes<!-- travel-browser-preapproval-only:end -->.

- When the browser task books the flight, say in its assignment why the airline's site rather than a connector: miles, points, credits or a certificate; a better airline fare; available flight connectors do not sell the chosen trip; no flight booking connector is available; a connector booking that failed; or the user asked for the airline's site.

- Google Flights sells nothing. A price it shows is a lead until a connector or the airline reproduces it.

- When the airline's own site fails before the fare is chosen, with an error page or an empty fare list for a flight the schedule shows, rather than a sold-out fare, do not retry the site: route the trip again and book it through a connector that sells it, and when none does, give the traveler the airline's booking link for the chosen flights and say what failed.

## Review and book

- When the user picks a flight, show the chosen trip in chat before collecting traveler details: every flight with its date, times and flight number, the cabin and the fare brand exactly as the offer names it, bags, change and refund terms, each proposed seat as a choice they can change or decline, and the total. Invite changes to seats, bags or the fare, carry the changes the seller supports into the booking, and explain any limit before continuing, such as a connector that sells a bag only as part of a fare that includes it.

- If the chosen trip connects in a country other than the destination that has its own entry requirements, confirm in that same message that every traveler meets them, unless the conversation already shows it. Offer a comparable trip without that connection if someone doesn't.

<!-- duffel-payment-readiness-only:start -->
<!-- duffel-link-at-approval-off-only:start -->
- When a connector will charge the flight to Link, learn whether Link can pay as soon as the user picks the flight, as the connector's docs describe. When it can't, ask the user to set it up in the same message as the traveler questions. Once Link is ready, continue the same booking from where it stopped, keeping the flight the user chose.

<!-- duffel-link-at-approval-off-only:end -->
<!-- duffel-link-at-approval-only:start -->
- When a connector will charge the flight to Link, collect the traveler details first. Its `book` stops before the approval when Link can't pay and asks once, with why and the airline's website as the other way, as the connector's docs describe. A traveler who would rather not connect Link books the same flights on the airline's website, with the approval at checkout.

<!-- duffel-link-at-approval-only:end -->
<!-- duffel-payment-readiness-only:end -->
- Follow [checkout](/opt/muse/assets/booking/references/checkout.md) for the final refresh, worse terms, approval and an uncertain result. For a flight, look for changes to bags, airports and the operating carrier as well as the fare, seats and schedule.

- The final review shows the exact itinerary, traveler count, cabin and that same fare brand name, seats, bags, total, the loyalty program on each traveler's booking, any credits or points applied, the amount charged and the fare rules. A seat counts as assigned only when the seller's confirmation shows it, and as paid only when the receipt does.

- For flights, the confirmation is the airline's booking reference with the status of each ticket. A hold or pending ticketing is not a completed booking.

- With the confirmation, when the user has a connected calendar, offer once to add each flight to it, with the flight number, airports, airport-local times and the booking reference, and add them when they accept, after checking that calendar for an event that already covers the flight, since Gmail adds flights on its own. Leave the offer out when no calendar is connected, when they declined it for this trip, or when they asked for no calendar entries.

<!-- travel-browser-preapproval-only:start -->
## Book on the airline's website

- When the route is `airline_site`, `permissions.preapprove` is available and `wallet.list_payment_methods` shows Link connected, with `purchase_preapproval_eligible: true` and a usable card, the user approves the booking before the browser task, and the task books without another card. Follow [approve first](/opt/muse/assets/booking/references/approve-first.md). Without the tool or such a card, or for a booking in the traveler's own browser (`browser` set to `device`), book as **Review and book** describes, with the approval at checkout, and ask no payment question.

- Before the review, read the exact fare for the chosen flights on the airline's site in a research task, as browser booking's **Research offers** describes, unless the trip came from the airline's own connector with its price.

- Signing in to the airline's own site puts the traveler's status and miles on the booking, so the task signs in with the saved login when the profile lists their program with that airline, and pays with the wallet card unless the profile says the card saved there.

- A trip that books as several orders, such as separate one-way tickets, a traveler the airline books alone, two airlines' sites, or seats and bags the airline sells only after the ticket, follows approve first's **Several bookings**: the review lists each order with its total, and each gets its own card in turn, after the previous order is confirmed.

- `intent` reads like "Book <airline> <route> <dates>, <travelers>, <fare>". `requirements` carry the fare brand, bags, seats and refund terms. The task starts from the decision's link, in a visible browser task.
<!-- travel-browser-preapproval-only:end -->
```


---

## Inlined file: `references/flight-rows.md`

```markdown
# Build flight rows

- Use this guide when creating flight rows with `widget.create_list_widget`. The tool's description defines the row and list fields; this covers filling them so each row matches a bookable offer.

## Rows from a merged list

- `flights merge` writes each kept trip's finished row under `trips[].row`. A trip that books with Muse, and Duffel's own trips, point at the Duffel offer in Duffel's file, and every other trip points at the merged file. A row carries the policy's `flight_action` unless it books with Muse. Pass those rows unchanged, and leave `more_flights` out for a merged list: the merged file's other trips are not finished rows, so a See all view built from its pointers would lose their actions and offer them as bookable with Muse.

## Rows from a search file

- Save the search output unchanged to a temporary file and pass its path in `data.flight_details_file`, with the `data.json_pointer` the connector gives for each chosen offer, such as "/offers/0". A rewritten or trimmed offer may not match what the provider sells, and copying offers into the tool arguments makes the call large, so leave the file's flight objects as they are. Use a different pointer for each row, and omit it when the whole file is one flight object.

- Keep the file until the list is created. The runtime reads each file once per list and stores the selected data; paths and pointers aren't stored or sent to clients. For a normalized search file, it maps segment `departing_at` and `arriving_at` to the row's local times and derives the display fields, so the offer needs no separate id.

- When the connector names a list of more offers for browsing, its `more_flights` puts the ones you didn't choose in the list's See all view, up to 20 rows with `items`; the chat shows only your `items`. The connector's docs say when to leave it out.

## Rows from a verified website fare

- Supply inline `data.flight_data`, or save the same object to a file, filled from verified facts. Keep known baggage, fare conditions, passenger cabins and durations, and include source summary facts when per-passenger facts are unavailable. Omit unknown optional facts, and use a stable private key for `id` when the source has no offer id.

- Keep slices and segments in travel order: one slice for a one-way trip, two for a round trip, with connections in their slice's `segments`. `price` is the whole trip for all passengers, so a per-slice price or legs from different offers would misstate what the user can buy.

- Set each segment's `depart` and `arrive` to an airport-local ISO 8601 datetime without a timezone suffix, such as "2026-09-15T07:35:00", and get the local date and time for every endpoint before creating the row. The server derives slice endpoints and display strings from the segments. Keep the source's duration strings, since subtracting airport-local clocks gives wrong durations across timezones.

- Put known segment cabins and baggage in `segments[].passengers`; the runtime summarizes them when the facts are complete. With only summary facts, use offer-level `bags` and `slices[].cabin`, and keep the source's `baggage_varies` or `slices[].cabin_varies`. Add a slice's `stops` only for technical stops within a segment; the runtime counts connections.

- Keep each segment's `carrier` and `flight`, its IATA or ICAO code in `carrier_code` when known, and codeshare operators in `operating_carrier` and `operating_flight`. Leave out `response_message`, slice `from` and `to`, offer `stops` and `nonstop`, which the runtime derives.

- Add `flight_link` only for a verified absolute HTTP(S) details URL, and keep checkout credentials out of the row.

## The row's action

- A row offers `Book with Muse` unless it or the list sets a `flight_action`, such as the planning action in [flight comparison](flights.md) or a route's "Book on ryanair.com". A row's own action replaces the list's for that row. Either way the runtime appends the exact itinerary and total to the reply, and the offer id stays the private checkout mapping. Creating a row doesn't submit it or authorize a purchase.

- Rows from a Google Flights search point at its unchanged file, like a connector's. `flights merge` writes each finished row, with its action, so use those rows as they are.
```


---

## Inlined file: `references/flights.md`

```markdown
# Compare flights

- Use this guide for a flight request. Add Trip Planning only when the user wants help with the wider trip.

## Establish the search

- Establish the route, dates, travelers with children's ages, cabin and how flexible the user is. Search with natural assumptions, such as one adult flying one way, and state them. Ask only for a missing detail that would change the route, price or traveler.

- When the user gives exact dates, search them without a separate date check. Work out relative dates such as "next Friday" in the origin's timezone, and check a connected calendar for hard conflicts.

- Price children by their age on the final travel date. Ask whether an infant under two will sit on a lap or in a seat, and ask once for any missing ages rather than guessing.

- Use relevant preferences for airlines, airports, seats and connections. One past trip is a hint, not a standing preference. Identity, accessibility needs and room to exceed a budget come from the user rather than inference.

- Read a cabin request in airline terms. Airlines sell extra legroom in different ways: as an economy fare brand, as a seat added to an economy fare, or as a premium economy cabin, which is mostly on longer flights. When the user names one airline's product, find the matching option on each airline that flies the route and say how they differ.

- Work out what this trip needs before ranking: when the traveler has to arrive or leave, whether they will check a bag, seats together or a preferred seat, and status that brings free bags, seats or upgrades on a carrier. Take these from the request, the travel profile, the calendar and the trip itself, such as a long stay or children making a checked bag likely. Search with a time limit the trip sets, such as a meeting the traveler must reach, and compare each flight's full arrival date and time with it.

- Check loyalty status, credits and card benefits when they could change the choice, and confirm that a credit applies to the operating or marketing carrier and has not expired. A linked card shows which card the user holds, not its reward rules or a points balance. Mention a useful program and tier name once, without the membership number. Status benefits come with the loyalty number on the booking wherever it is bought, as [booking](booking.md) describes.

- Settle the trip's currency before searching: the currency the traveler named, else the currency of the country they book from. Every source gets it, and prices are compared only in it.

## Plan the sources

- Confirm the flight sources this session has with one `muse.connector_search` for flights. Choose from them for this trip, at most three connectors and one browser read:
  - every airline connector whose airline flies the route and whose doc names its file as a `flights merge` source, such as Ryanair and easyJet on flights within Europe and from the UK, because the airline's own fares and booking pages are the freshest. An airline connector whose doc doesn't (Turkish Airlines) runs from its own doc when the user asks for it, and its results are mentioned under the list.
<!-- connector-duffel-only:start -->
  - Duffel, which sells fares from many airlines and books them natively.
<!-- connector-duffel-only:end -->
  - one regional search connector when the trip starts in or stays within its market, such as Despegar for Mexico.
  - the Google Flights read beside the connectors, whatever they are, as [Read Google Flights](google-flights-read.md) describes. It covers the airlines no connector sells and gives a second price for the same flights<!-- gflights-one-list-off-only:start -->, without delaying the first list, since the connectors' list is shown as soon as they return and the browser's trips are merged when they arrive<!-- gflights-one-list-off-only:end --><!-- gflights-one-list-only:start -->; when the runtime takes the read, the one list waits for its report<!-- gflights-one-list-only:end -->. Leave it out only when the traveler asked for one airline a connector sells or for an exact flight a connector returned, or when no browser is available. With Duffel, its address keeps only the airlines Duffel's list leaves to the browser, as Duffel's [Google Flights](/opt/hatch/connectors/duffel/references/google-flights.md) guide describes.
  - the airline's own site in a browser task only when the user asks for it, such as for member fares.

- Skip a source that cannot cover the trip: an airline that doesn't fly the route, a regional connector for another market. Agoda and ShopBack return text leads, prices with links or cashback, rather than offers, so run them only when the user asks for them, and mention their leads under the list.

- Give every source the same trip: airports, dates, travelers with children's ages, cabin and the trip's currency where its flags take one. Ryanair prices one adult; the merge labels its fares per adult for a larger party.

## Run the sources at once

- Run the chosen CLI searches in one `exec` call, each in the background into its own file with a `timeout` of 25 seconds, then `wait`, so the slowest source bounds the wait once. Each source's search command, flags and output file option come from its connector doc; the pattern is the same for all of them.

- Start the Google Flights browser task in that same step, so nothing waits for it.
<!-- gflights-one-list-only:start -->

- The browse receipt says when the runtime reads the search itself and reports within about a minute, two at most, with trips or without. Then wait for its report: keep every source's file, end the turn with the acknowledgment the chat guidance allows, which names no source, and no list, and build the one list when the report arrives. When the receipt says nothing of the kind, or no browser task could start, show the connectors' list as soon as they return, as below.
<!-- gflights-one-list-only:end -->

```sh
timeout 25 FIRST_SOURCE_SEARCH_COMMAND > /tmp/stn-dub-first.json 2> /tmp/stn-dub-first.txt &
timeout 25 SECOND_SOURCE_SEARCH_COMMAND --json-output-file /tmp/stn-dub-second.json &
wait
```

- One search per source per request. A source that fails, times out, is rate limited or finds nothing is left out of the merge and noted in the reply. Don't retry it in a loop, search it again with a changed query to get around a limit, or open its website to replace a refused call. Each source's own docs say how its failures read.

## Merge the sources

- Merge the files with `flights merge` as [Merge the sources](merge.md) describes: the same flights appear once, every trip has its booking route, and the kept trips' finished rows point at the files. <!-- gflights-one-list-only:start -->While a read the runtime takes is running, merge once, when it reports, with its file and every other source's, and show that one list. Otherwise show<!-- gflights-one-list-only:end --><!-- gflights-one-list-off-only:start -->Show<!-- gflights-one-list-off-only:end --> the merged list as soon as the CLI sources return. A browser read still running is merged when it reports, and that guide says what follows.

- The traveler never transacts with Duffel or Google Flights, so a good reply names airlines, flights, prices and where each one books, and doesn't name those intermediaries, including when it says where a fact came from or why a search failed. A row that books on easyJet, Ryanair, Despegar or an airline's own site names that seller on its button.

- For a request for an exact flight, the trip shown is one that carries that flight number. Schedule data shows a flight operates, not that it can be booked, and a different flight is a different request.

- A flight search is short enough to need no todo list, and its results and picks change quickly, so they become memories only when the user asks.

## Verify comparable offers

- A connector's offer is the seller's own price and needs no check. A Despegar trip routed to its airline's site carries Despegar's quote, not the airline's: say so, and the airline confirms the price at booking. A browser trip Duffel matched carries Duffel's price.
- The airline confirms any other browser trip's price at checkout, so don't open sellers or booking pages to verify the list. When a browser trip's `decision.verify_price` is true, Google Flights' price for that airline often differs from the airline's own: say the price is to be confirmed, and confirm it with Duffel or on the airline's site before calling it final.

- Whole itineraries compare cleanly: a one-way price set against a round-trip total, or a quietly changed airport, date or cabin, misleads the choice.

- Price a round trip as one round-trip fare from a round-trip search. Two one-way prices added together aren't a round-trip quote, and the round trip can cost less, so search the round trip rather than adding one-way fares. When the return isn't confirmed, price the likeliest return as a round trip and say which return you assumed. Present one-way tickets bought separately only as split tickets, with their caveat.

- Check the cabin on every segment. A business-class label can include an economy leg, so describe a mixed cabin as mixed.

- Compare bags, seats, change and refund terms, and who services the ticket afterward. Count the bags and seats this traveler will need before calling a fare the cheapest; a fare that already includes them adds no fee. An unknown term is neither restrictive nor flexible: a Ryanair or easyJet fare states no bag or seat, which its booking page adds.

- Treat separate tickets and self-transfers as their own kind of trip. Account for collecting and rechecking bags, transit entry rules, connection time and a missed connection that no airline will protect, and label them clearly.

- A connection in a country other than the destination can have its own entry requirements. When a traveler may not meet them, say so under the list and include a comparable trip that avoids that connection.

## Rank for this traveler

- Compare what each option costs this traveler for this trip, not the headline fare, together with total travel time within the requested cabin. A fare without a bag or seat they need costs more than it shows, and status can make a pricier carrier the better deal. When the shortest practical trip and the cheapest worthwhile trip differ, show both and say what the extra money or time buys.

- Drop any option that costs more and takes longer than another with equivalent terms. Then weigh the number of legs, ground transfers, arrival time, connection reliability and flexibility.

- Show three to five complete trips chosen from the merged `lines`, each there for a reason: the cheapest, the best fit for this trip's needs, and any that buy clearly more for a little more, such as a nonstop, a better arrival time, a checked bag or a flexible fare on the same flights. A round trip is shown as complete round trips, both directions with one total, and only nonstop trips when the user asked for direct flights.

- Judge "a little more" against the ticket price and what the traveler has shown about price: a stated budget, past choices, the cabin and the trip's purpose. State a difference and what it buys rather than calling it small. When their price sensitivity is unclear, show both and let them choose.

- A fare is the lowest found among the sources checked, which is different from the lowest available anywhere. When an airline that flies the route wasn't checked, such as one no source sells, name it.

- Stop when the leading options are verified with their sellers and more searching is unlikely to change the choice. When a missing carrier could change it, run the targeted search its source's docs describe, then offer the airline's site.

- A claim about entry, transit, visas or airport procedures on a trip follows [travel fact verification](/opt/muse/skills/trip-planning/references/travel-fact-verification.md): check it for the exact journey and traveler, and while the deciding fact is unverified, say so and keep the advice that depends on it conditional.

## Present the flight list

- Load the `widget` namespace with `tool_search.load_tool_namespace`, and show the options as a native flight list with `widget.create_list_widget`: one flight row per chosen trip, using its `trips[].row` from the merge unchanged, with its `flight_action`, so every button says where that trip books. Set no list-level `flight_action` for a list that books. When the tool is absent or a valid call returns an explicit unsupported or rendering error, the merge's `lines` read well as a short list, with where each trip books. [Flight rows](flight-rows.md) covers the rows and the See all view.

- The native list is also the answer when the traveler asks to see the options as a page, an app or a space they can click through: its See all view opens beside the chat with every row and its booking button, which a page Muse builds can't carry and would stop keeping current. Say that the list is that page rather than building one.

- Create the list in the main conversation and reply with one message: the list's embed token first, then one short paragraph. Put the search assumptions, such as travelers, cabin or a time filter, in the list's subtitle. Notes the sources' docs require, such as a failed source, incomplete coverage or split tickets with their caveat, follow the paragraph in the same message.

- In that paragraph, recommend one trip and say why it fits this traveler's needs, such as their arrival time, bags, airline or budget, then give the main tradeoff of one or two alternatives in a clause each. The cards already show times, prices, stops and bags, so mention them only where they decide the choice, and leave the booking prompt to the cards' button.

- Text before the list splits the answer into separate messages. Before a slow search, follow the chat's acknowledgment guidance; only when no reaction is available, send a short note before the search starts.

- Offer a choice between flights as flight rows, which show each trip's fares and where it books, including in a later update about the same trip. When a reply instead asks the user to pick flights with `muse.create_options`, label each option with that trip's own fare. A total that adds a hotel, car or other costs is a trip total: give it in the message text with its parts, rather than in a flight's label.

- With more than one traveler, follow each flight price you write, in the text or an option's label, with "total" or "per traveler", matching what that amount covers. If the source doesn't say which, say so instead of guessing. With one traveler, give the price alone.

- Each row is a complete trip, a round trip included, so one list covers it. For a trip that is still being planned, put this action on the final list instead of the rows' booking actions, leave each row's own `flight_action` out since a row's action replaces the list's, and return the selection to Trip Planning:

```json
{
  "cta_text": "Add to plan",
  "response_message_prefix": "Add this flight to my trip plan:"
}
```

- Once the user picks a flight to book, [booking](booking.md) covers routing the tapped trip, where to buy, the final review and the confirmation.
```


---

## Inlined file: `references/google-flights-read.md`

```markdown
# Read Google Flights

- The browser reads one Google Flights search from its exact address. `/opt/hatch/bin/flights gflights-url --origin LGW --destination DUB --departure-date 2026-12-10 --adults 1 --cabin economy --currency GBP --country gb --browser-reader` builds it in the trip's currency and the traveler's country, for every airline unless `--airlines` names the ones the traveler asked for, as IATA codes (`UA` for United); `--help` lists the trip flags (up to three airports a side, dates, travelers with children's ages, cabin, `--max-stops`, and the traveler's times of day as `--depart-window 06:00-12:00`, `--arrive-window`, `--return-window` and `--return-arrive-window`). It prints `search_url`, `currency`, `airlines` and the browser's `assignment`.
<!-- connector-duffel-only:start -->

- With Duffel, build the address with `duffel gflights-url` instead, which takes the same trip flags, `--currency` and `--country` included, and prints the same fields: it keeps only the airlines Duffel's list leaves to the browser, as Duffel's [Google Flights](/opt/hatch/connectors/duffel/references/google-flights.md) guide describes.
<!-- connector-duffel-only:end -->

- Add `--browser-reader` when the flags describe everything the traveler asked for: where the runtime can read the search itself it does so in seconds, and otherwise the browser reads it. A search for airlines the traveler named goes to the browser either way. When the traveler set a limit the flags can't carry, such as a price or a fare type, or the browser must do more than the assignment, leave it off.

- Start the browser task with `browser.browse`, `task_id` `new`, `url` set to `search_url` and `task` set to the printed `assignment`, when **Run the sources at once** in [flight comparison](flights.md) says to. The assignment carries the trip, the page's filters and what an empty list means, what to read and report, and when to stop; add only a limit of the traveler's that the flags don't carry. The browser can't see this conversation and buys nothing.

- When the browser reports, write its trips to `/tmp/<route>-browser.json` as `{"currency": ..., "offers": [...]}`, with the `currency` the address command printed, and one offer per trip in the flight-row format from [Flight rows](flight-rows.md) ("Rows from a verified website fare"), with a stable `id` such as `gf_0`. Give each slice the cabin the browser reported as `economy`, `premium_economy`, `business` or `first`, so the merge compares the trip with the other sources' trips in that cabin. Leave out facts the browser didn't report. When the traveler set times, keep only the trips inside the exact windows. Then merge the file as the `browser` source, as [Merge the sources](merge.md) describes.

- When the read is the only source, or the connectors returned nothing useful, or the traveler asked for an airline none of them sells, wait for it, merge its file with theirs and show the list.

<!-- gflights-one-list-only:start -->
- A read the runtime takes (its receipt says so) reports within about a minute, two at most, with trips or without, and takes no update: for a changed request, close its window (`browser.windows` with `action` `close` and its `task_id`) and start a new read. When its report carries no trips, the other sources' list stands without a word about it, unless no source returned anything. When the browser status still shows it running 3 minutes after it started, it isn't going to report: close its window the same way and go on as for a report without trips.
<!-- gflights-one-list-only:end -->

- A read the browser makes reports within a few minutes, and its assignment tells the browser to stop at 10. When the browser status shows the read still running 10 minutes after it started, it isn't going to report: close its window (`browser.windows` with `action` `close` and its `task_id`) and treat it as a read that ended without trips.

- When <!-- gflights-one-list-only:start -->a read the browser makes<!-- gflights-one-list-only:end --><!-- gflights-one-list-off-only:start -->the read<!-- gflights-one-list-off-only:end --> ends without trips, tell the traveler once whether what they have stands: a list already shown stays as it is. With no list yet, say what happened: a read that finished with no matches found nothing for this search and its filters, such as that airline or a nonstop, so offer to widen them; a read that failed or was blocked couldn't be completed, and the airline's own site is the next place to look.

- When the traveler changes the request, close the old search's window (`browser.windows` with `action` `close` and its `task_id`) before starting the new read.
```


---

## Inlined file: `references/merge.md`

```markdown
# Merge the sources

- Use this guide when the sources of a flight search have written their files, to turn them into one list of trips with their booking routes. `flights merge --help` describes every field of the output; this guide covers what to decide from it.

## Run the merge

<!-- connector-duffel-only:start -->
- Merge the files with `flights merge`, naming each source by its connector id, `browser` for Google Flights trips written in the flight-row format, and Duffel's file with `--duffel`. Pass the trip's currency, the number of seated travelers and any lap infants (`--infants`), and write the merged file with `--out`:

```sh
/opt/hatch/bin/flights merge --source ryanair=/tmp/stn-dub-ryanair.json --source easyjet=/tmp/stn-dub-easyjet.json --duffel /tmp/stn-dub-duffel.json --currency GBP --travelers 1 --out /tmp/stn-dub-trips.json
```
<!-- connector-duffel-only:end -->
<!-- connector-duffel-off-only:start -->
- Merge the files with `flights merge`, naming each source by its connector id and `browser` for Google Flights trips written in the flight-row format. Pass the trip's currency, the number of seated travelers and any lap infants (`--infants`), and write the merged file with `--out`:

```sh
/opt/hatch/bin/flights merge --source ryanair=/tmp/stn-dub-ryanair.json --source easyjet=/tmp/stn-dub-easyjet.json --currency GBP --travelers 1 --out /tmp/stn-dub-trips.json
```
<!-- connector-duffel-off-only:end -->

- The same flights in the same cabin from several sources become one trip, taken from the source priced in the trip's currency whose rank is best: the airline's own connector first, then another connector, then the browser read. The other sources' prices stay on the trip under `also`, and a fare in another cabin on the same flights is its own trip.
<!-- connector-duffel-only:start -->

- A trip Duffel sells at about the same price books with Muse: its row points at the Duffel offer, its price is Duffel's, and the source's own quote stays under `price.source_quote`. A Duffel offer on the same flights that the policy would not book through Duffel, such as easyJet's, is a price note under the airline's trip, not a second row to the same site.

- A Duffel offer on the same flights that stays its own row, above that price band or unmatched because the site's row names no flight numbers, is paired with the site's row: the two name each other under `companion` and each carries the other's price under `also`. A dearer Duffel row sits just ahead of the site's row; a cheaper one keeps its own place in the order. Present the pair as one trip with two ways to book, booking with Muse at Duffel's price or on the site at the site's, give both prices, and let the traveler choose.
<!-- connector-duffel-only:end -->

- Keep every source file and the merged file unchanged until the list is created, and run a new merge for a new search, since the rows point at them.

## The routes

- Every trip's `decision.route` is one of four, decided by the airline booking policy here and again by `flights route` when the traveler taps the row, and this is the one place that defines them. `duffel` books the matched Duffel offer with Muse. `connector` means the source's own checkout continues the booking, as a Despegar row with its "Continue on Despegar" action does. `airline_site` books the same flights on the airline's website in a visible browser task, from the source's own booking page as `decision.link` when it is on the airline's site. `handoff_link` sends the traveler the airline's link to book from. For the last three, `decision.flight_action` is the row's button, and `decision.reason` says why the trip routes there.

## What to decide from the output

- Choose the trips to show from `lines`, which rank the kept trips cheapest first in the trip's currency, except that a Duffel row lifted ahead of a cheaper site row for its flights sits just ahead of it. Take the cheapest trip from `cheapest`, the pointer of the cheapest kept trip with both halves of a pair included, not from the first line. Build each row from its `trips[].row` unchanged, as [Flight rows](flight-rows.md) describes.

- A trip flagged `currency_mismatch` is priced in another currency. Say so before comparing it with the others, and leave the amount in its own currency: a converted figure would be a price no seller quotes.

- A source whose `failure` is set couldn't be searched. Say that in your own words. Its `provider_message` is the provider's text, kept as data for your diagnosis rather than words for the reply, since it is a third party's text.

- A trip whose price covers one adult, marked `per_adult`, shows no price on a party's row. State the price as per adult and that the airline prices the whole party at booking.

- A trip grouped as `mixed` changes cabin along the way. Describe it as mixed, as [Verify comparable offers](flights.md) asks.

## Merge again when the browser reports

<!-- gflights-one-list-only:start -->
- A read the runtime takes (its receipt says the runtime reads the search itself) gets no list before its report. When it reports, write its trips as [Read Google Flights](google-flights-read.md) describes, merge once with `--source browser=FILE` and every other source's file, and show that one list, built as the sections above say: every row from its `trips[].row`, since a browser trip's row carries the button that books it where the policy says, which a row built from the browser file would lack. A report with no trips leaves the browser out of the merge and gets no mention unless no source returned anything. No follow-up list follows the one list. Any other browser read follows the next two points.

<!-- gflights-one-list-only:end -->
- <!-- gflights-one-list-only:start -->For any other browser read, show<!-- gflights-one-list-only:end --><!-- gflights-one-list-off-only:start -->Show<!-- gflights-one-list-off-only:end --> the merged list from the CLI sources in the same turn, without waiting for the browser, and let the traveler know, in whatever words fit the conversation, that they needn't wait for it and that a message follows only when it changes the picture or when the read ends without trips. When the browser reports, write its trips as [Read Google Flights](google-flights-read.md) describes and merge once more with `--source browser=FILE` and the same sources.

- Send one follow-up with only the trips the new merge marks `better` that also meet every limit the traveler set, after the second look a connector offers them (below), saying what makes each better. Each goes out with the row its final routing gave it; a `companion` on that result is the connector's row for the same flights, to include so the traveler can book them with Muse at the connector's price. Send nothing when none qualify. When the traveler chooses a trip before the browser finishes, let it finish and merge before booking, suggest a `better` trip in a sentence or two, and otherwise go ahead with their choice.
<!-- connector-duffel-only:start -->
- Before a list with `better` trips goes out, a follow-up, a replacement or the one list of a read the runtime took, give Duffel a second look at those trips, at most three and no others, since each look is one Duffel search: for each that carries a `duffel_recheck`, run that command into its own file and route the trip again with `flights route --trips MERGED_FILE --offer /offers/N --duffel RECHECK_FILE --prepare`, once per trip. A trip that now routes to `duffel` goes into the list with the `row` that `flights route` prints and no companion, since it books with Muse itself; otherwise keep the merge's row and the `companion` the result names.
<!-- connector-duffel-only:end -->
```


---

## Inlined file: `references/sources.md`

```markdown
# Other flight sources

- Use this guide when the user wants more coverage, or the connectors and Google Flights leave a gap.

## Websites

- [Google Flights](https://www.google.com/travel/flights) is the fallback when the connectors may be missing something or the user asks. [Flight comparison](flights.md) describes when.

- [Kayak](https://www.kayak.com/flights) and [Skyscanner](https://www.skyscanner.com/) are extra checks only when the user asks for more coverage.

- The operating airline's own site shows member fares, credits and full fare rules, and it services the booking afterward.

- Regional and low-cost carriers can be missing from comparison sites or cheaper on their own sites, such as [Ryanair](https://www.ryanair.com/), [easyJet](https://www.easyjet.com/) and [Wizz Air](https://wizzair.com/) in Europe, [Volaris](https://www.volaris.com/) and [Viva Aerobus](https://www.vivaaerobus.com/) in Mexico, [Porter](https://www.flyporter.com/) in Canada and [Peach](https://www.flypeach.com/) in Japan. Add their bag and seat fees, which these fares often leave out.

- When the user asks for more coverage, [Booking.com Flights](https://www.booking.com/flights/) is another seller to compare. Check who issues the ticket and who handles changes.

- When the user asks for more coverage, [ITA Matrix](https://matrix.itasoftware.com/search) explores complex routings and fare rules. It does not sell tickets, so take its candidates to a seller.

## Alternatives for better results

- Widen dates, airports or the order of cities when the user allows it. Count the extra ground transfer, hotel night or bag fee before calling the result cheaper.

- Check member fares, credits and companion certificates when the user has them. Check points on the airline's site when the traveler asks to use them, as [booking](booking.md) describes: compare them with cash on live award availability, taxes and transfer rules; a points transfer is usually irreversible, so it follows a confirmed award rather than a check.

- Try the airline's site for the departure country when it may price differently, and check that a resident-only or local-payment fare is open to this traveler.

- Book with the airline when flexibility or support matters more than a small saving, since it handles changes and disruptions for its own bookings.
```


---

## Inlined file: `skill.yaml`

```yaml
name: flight_booking
title: "Flight Booking"
description: "Find and book the best complete flight for the requested cabin: search available connected flight inventory first, use Google Flights when no flight connector is available, coverage is incomplete or the user asks, and book through a connector or the airline site on verified total price and travel time."
category: "Travel and local plans"
include_in_prompt: true
availability:
  confidential_vm: true
```
