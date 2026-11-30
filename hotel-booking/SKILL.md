---
name: hotel-booking
description: Saved travel preferences, when the user has any, live in ~/memory/travel/PROFILE.md
  , including each guest's hotel brands, room and bed preferences and loyalty programs<!
  travel browser preapproval only:start , and how they pay on hotel and booking sites,
  with the card saved ther
---
# Hotel Booking

## Find a stay that fits

- Saved travel preferences, when the user has any, live in `~/memory/travel/PROFILE.md`, including each guest's hotel brands, room and bed preferences and loyalty programs<!-- travel-browser-preapproval-only:start -->, and how they pay on hotel and booking sites, with the card saved there or with Link<!-- travel-browser-preapproval-only:end -->. Read it before the first search, and before collecting guest details when this conversation has not read it yet, so you search and book from what Muse already knows about them instead of asking again. When the file does not exist, Muse has no travel profile for them yet, so go on without looking for one elsewhere; what they told Muse about a budget or an accessibility need lives in memory as before. What they say in this conversation takes precedence, and naming the saved preferences you used lets them correct one. Muse updates the profile in the background from this conversation. When the user states a lasting preference, acknowledge it and go on without reporting it as saved: the workflow writes the file, not a tool call or shell command of yours.<!-- traveler-profiles-only:start --> A loyalty number belongs in that guest's secure traveler card, which the booking connector's docs show how to open, so offer the card for it.<!-- traveler-profiles-only:end -->

- Earlier bookings may be listed in `~/memory/travel/HISTORY.md`. When a place repeats, follow [earlier bookings](/opt/muse/assets/booking/references/travel-history.md) to use it.

- Establish the destination, dates, number of rooms and who sleeps in each, with every child's exact age. Use the known budget, location and accessibility needs. Guest identity and payment can wait until the user chooses a rate.

- Read [hotel comparison](references/hotels.md) before searching. It covers sources, ranking the full stay and how to show results.

## Compare full stays across sources

<!-- hotel-sources-only:start -->
<!-- google-hotels-beside-connectors-only:start -->
- Every lodging source is searched the same way: the connectors this session has for the stay run at once, the Google Hotels read starts in the same step, and the user sees the connectors' hotels as native cards as soon as they return, <!-- expedia-hotel-merge-off-only:start -->Expedia's as its own list and the other connectors' as one merged list<!-- expedia-hotel-merge-off-only:end --><!-- expedia-hotel-merge-only:start -->every connector's as one merged list<!-- expedia-hotel-merge-only:end -->, then one more list of what Google Hotels adds. [Hotel sources](references/sources.md) covers choosing the sources, the step that runs them, the cards and the follow-up, and [Google Hotels read](references/google-hotels-read.md) the read and the booking of a stay it found. Read them before searching, together with the docs of each connector you will run.
<!-- google-hotels-beside-connectors-only:end -->
<!-- google-hotels-beside-connectors-off-only:start -->
- Every lodging source is searched the same way: the connectors this session has for the stay run at once, and the user sees the connectors' hotels as native cards as soon as they return, <!-- expedia-hotel-merge-off-only:start -->Expedia's as its own list and the other connectors' as one merged list<!-- expedia-hotel-merge-off-only:end --><!-- expedia-hotel-merge-only:start -->every connector's as one merged list<!-- expedia-hotel-merge-only:end -->. Where no connector covers the stay, the Google Hotels read is the search and its hotels show as cards the same way. [Hotel sources](references/sources.md) covers choosing the sources, the step that runs them and the cards, and [Google Hotels read](references/google-hotels-read.md) the read and the booking of a stay it found. Read them before searching, together with the docs of each connector you will run.
<!-- google-hotels-beside-connectors-off-only:end -->

<!-- hotel-sources-only:end -->
<!-- hotel-sources-off-only:start -->
<!-- ghotels-fast-reader-only:start -->
- Connectors sell only their own stock, so a hotel search also runs the same search on Google Hotels, which lists hotels and sellers no connector has, such as the property's own site. Start it in the same step as the connector search, as [Google Hotels](/opt/hatch/connectors/google-travel/references/google-hotels.md) describes, and follow up when it finds a better stay.

<!-- ghotels-fast-reader-only:end -->
<!-- hotel-sources-off-only:end -->
- Compare the property's own site with strong sellers such as Google Hotels, Booking.com and Expedia. Add a rental platform's site in a browser task when a kitchen, a group or a long stay makes one useful, and a site the user names when they ask for it.

- Choose sources for the destination. Local booking sites and regional chains often have stock the global sites lack.

- Rank by the full-stay total with mandatory taxes and fees, together with location and terms. Refundable, prepaid and pay-at-property rates are different offers, even at the same hotel.

- Show a few stays, each there for a reason, such as the lowest total, the best location or the best fit for the guest's preferences. When a slightly higher rate at the same property adds free cancellation, breakfast or a better room the guest would use, mention it in the reply with the difference and what it buys, weighed against the stay's total and what the guest has shown about price.

- Verify any amenity or access feature that decides the choice. A property description does not establish what a particular room includes, and hotel star class is separate from guest ratings.

## Book the chosen stay

- Book with the seller of the verified rate. [Hotel comparison](references/hotels.md) explains when to use native checkout and when to continue on the seller's website.<!-- travel-browser-preapproval-only:start --> On a seller's website, a user with a connected Link card approves the booking before the browser task, with no payment question, and the task books without another card. Without such a card the approval comes at checkout, as its **Book on the seller's website** describes.<!-- travel-browser-preapproval-only:end -->
<!-- hotel-sources-only:start -->

- A stay from a Google Hotels card books on the seller named on the card, in a browser task from the hotel's Google Hotels page, as [Google Hotels read](references/google-hotels-read.md) describes.
<!-- hotel-sources-only:end -->

- Follow [checkout](/opt/muse/assets/booking/references/checkout.md) for the final refresh, worse terms, approval, an uncertain result and cancellation.

## Change or cancel a stay

- Change or cancel a stay only through its seller, as [checkout](/opt/muse/assets/booking/references/checkout.md) explains. Get the seller and confirmation number from the user or the confirmation email first.

- Use the seller's connector when it can make the change, or `browser.browse` on the seller's site when it can't. When the site blocks the cloud browser, as expedia.com often does, ask once whether to use the user's own browser if the browser status lists a device browser for this message, and start the task with `browser` set to `device`. When there is none or they'd rather not, give them the confirmation number and the seller's app or help center.

- When the seller can't move a booking to new dates, book the new stay first with its own approval, and cancel the old one only after the new booking is confirmed, with its own go-ahead.

## Available connectors

- [Link by Stripe](/opt/hatch/connectors/stripe-link/CONNECTOR.md) for paying a website checkout with a one-time card.

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for existing hotel confirmations and loyalty details.

- [Outlook Mail](/opt/hatch/connectors/outlook_mail/CONNECTOR.md) for existing hotel confirmations and loyalty details.

- [Places Search](/opt/hatch/connectors/places/CONNECTOR.md) for a property's exact location, coordinates and ratings.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

### When available

- These connectors depend on the user's channel or devices. `muse.connector_search` shows which ones this session has.

- [Expedia](/opt/hatch/connectors/expedia/CONNECTOR.md) for Expedia search, live room rates and native checkout of pay-now rates.

- [Agoda](/opt/hatch/connectors/agoda/CONNECTOR.md) for stays, prices and guest reviews, shown as hotel cards or list rows, with the booking made on Agoda's site.

- [ShopBack](/opt/hatch/connectors/shopback_mcp/CONNECTOR.md) for hotel prices from travel partners and the cashback each offer pays.

<!-- ghotels-fast-reader-only:start -->
- [Google Travel](/opt/hatch/connectors/google-travel/CONNECTOR.md) for an area's hotels on Google Hotels and what each site charges at one hotel.
<!-- ghotels-fast-reader-only:end -->

<!-- duffel-stays-only:start -->
- [Duffel](/opt/hatch/connectors/duffel/CONNECTOR.md) for hotel search, room rates and in-chat booking of pay-now and pay-at-hotel rates.
<!-- duffel-stays-only:end -->

## Websites

- Check rates with `browser.browse` on the property's own site and on sellers that no available connector covers. Carry the exact dates, rooms with their occupants and children's ages, the room type and the cancellation terms, and ask for the full total and payment timing.

- [Google Hotels](https://www.google.com/travel/hotels) compares sellers for the same property. [Booking.com](https://www.booking.com/) has wide coverage, especially in Europe.

- [Expedia](https://www.expedia.com/) adds packages and covers Expedia wherever the connector is unavailable. Expedia often blocks the cloud browser, so when the connector is available, use it for Expedia search, rates and native-checkout booking, follow its doc for rates that book only on Expedia's site, and handle changes as **Change or cancel a stay** describes.

- [Airbnb](https://www.airbnb.com/) and [Vrbo](https://www.vrbo.com/) list rentals, from apartments to whole houses.

- [Agoda](https://www.agoda.com/) and [Trip.com](https://www.trip.com/) are strong across Asia. In Japan, [Rakuten Travel](https://travel.rakuten.com/) and [Jalan](https://www.jalan.net/) add ryokan and local hotels. [Despegar](https://www.despegar.com.mx/) adds offers in Mexico and Latin America.

## Alternatives for better results

- Book a refundable rate and recheck the price before the cancellation deadline. Offer to watch it, and rebook only with the user's approval when it drops.

- Use member rates, loyalty benefits, points and free-night certificates the user has. Count breakfast, parking or flexibility as a benefit only when the traveler will use it.

- Compare door-to-door travel time and transport costs. A cheaper hotel far from what the user came for can cost more overall.

- For a long stay or a group, ask the hotel directly about a better rate or room block.


---

## Inlined file: `references/google-hotels-read.md`

```markdown
# Read Google Hotels

<!-- hotel-sources-only:start -->
<!-- google-hotels-beside-connectors-only:start -->
- In the search of every source, the Google Hotels read starts in the same step as the connector searches, when **Run the sources at once** in [hotel sources](sources.md) says to.
<!-- google-hotels-beside-connectors-only:end -->
<!-- google-hotels-beside-connectors-off-only:start -->
- In the search of every source, the Google Hotels read is the search where no connector covers the stay, when **Run the sources at once** in [hotel sources](sources.md) says to; where a connector covers it, the read stays out unless the user asks for Google Hotels.
<!-- google-hotels-beside-connectors-off-only:end -->
- [Google Hotels in a hotel search](/opt/hatch/connectors/google-travel/references/hotel-sources.md) describes the address (`/opt/hatch/bin/hotels ghotels-url ... --browser-reader`), the browser task that reads it, a hotel's seller read and the report. This guide covers the comparison, the cards, the follow-up and the booking decision.

## Compare the report with the cards

- When the browser reports, save the whole report to `/tmp/<area>-ghotels.txt` and run the comparison with every connector file behind a card list, naming each by its connector id:

```sh
/opt/hatch/bin/hotels compare --shown expedia=/tmp/nyc-expedia.json --report /tmp/nyc-ghotels.txt --currency USD --country us --area "Manhattan, New York" --out /tmp/nyc-ghotels-cards.json
```

- It lines the read's hotels up with the shown ones by name and address and prints `cards`: a seller whose total for the whole stay beats the connectors' lowest total for the same hotel (`better`, with its `saving`), then hotels no connector showed (`new`), cheapest first. Totals are compared only in the stay's currency; a total in another currency is flagged `other_currency`, kept as the seller quotes it, and set beside the others without a conversion. `leads` are hotels the read listed with a nightly price alone, which isn't a stay total. `hotels compare --help` describes the output.

- `seller_reads` names up to three hotels whose sellers to read next, whether or not the comparison already made cards: the connectors' own hotels first, since a lower seller total for a hotel the user already sees is what the follow-up is for, then the read's cheapest hotels of three stars or more rated four or more (`seller_reads_why` says which is which). Start one seller read per hotel, as the connector's guide describes, in the same step as the cards the first comparison made, and when the reads report, run the comparison again with every report file (`--report` once per file): a seller that beats a shown hotel's total becomes a `better` card in a second follow-up, and a hotel already on a card stays where it is. Skip the reads only when `seller_reads` is empty. A nightly price alone makes no card.

- Run the comparison whatever the client shows: it decides what the read adds, and its `lines` are the follow-up's facts. When `cards` has entries, load the `travel` namespace if needed and create one more card list with `travel.create_hotel_results_widget`, `path` set to the `--out` file and `hotel_ids` the `hotel_id` values of up to four cards in the printed order, then send one follow-up message: the list first, then a sentence per card in your own words from `lines`, saying what each adds and that it books on the seller named on the card. Where the tool answers that cards aren't available, the same `lines` make the comparison table. When `cards` is empty, the first lists stand: say nothing more about Google Hotels unless the user asked for it. Mention a lead only when it fits the request clearly better than what was shown, as a hotel to read next.

- A hotel with a card is shown by its card, not by a link: create the card list first, and keep the message's words to what each card adds. Link a hotel in a message only when it has no card (a lead, or a client without cards), with its `google_hotels_url` from the comparison (`cards`, `leads` and `not_better` each carry one): the hotel's Google Hotels page for the stay, without the reader's mark.

- A Google Hotels card is one seller's total as Google listed it, and the seller confirms the room and the price at its checkout. Say so when a card's total decides the choice.

- A read reports within a few minutes, and its assignment tells the browser to stop at 10. When the browser status shows the read still running 10 minutes after it started, close its window (`browser.windows` with `action` `close` and its `task_id`) and treat it as a read that ended without hotels. When a read ends without hotels, blocked or failed, tell the user once that the Google Hotels check didn't finish and that the lists shown stand.

- When the user changes the request, close the old search's window (`browser.windows` with `action` `close` and its `task_id`) before starting the new read.

## Book a stay from a Google Hotels card

- When the user picks a Google Hotels card, with Book on the card or in chat, the booking review names the hotel, its address and the hotel's Google Hotels page (`booking_url`); the seller is the card's room line. `hotels route --file CARD_FILE --hotel-id ID`, with the comparison's `--out` file, prints the same seller, whether it is the hotel's own site, and that page, and marks the booking's start. Book it on that seller's site in a browser task that starts from that page, as [Google Hotels in a hotel search](/opt/hatch/connectors/google-travel/references/hotel-sources.md) describes.<!-- travel-browser-preapproval-only:start --> A user with a connected Link card approves the booking before the task, with no payment question, as [hotel comparison](hotels.md) describes under **Book on the seller's website**.<!-- travel-browser-preapproval-only:end -->

- The seller's own checkout total is the price. When it differs from the card's total, or the seller lists no room for the stay, review the change with the user before any approval, as [checkout](/opt/muse/assets/booking/references/checkout.md) describes, and offer the connectors' stay for the same hotel when one was shown.

- When the seller's site won't load, stop retrying it: tell the user in a sentence, and offer the next seller on the hotel's Google Hotels page with a total for the stay, the hotel's own site when it is listed there, or the connectors' stay for the same hotel. Go on with the one they pick.
<!-- hotel-sources-only:end -->
```


---

## Inlined file: `references/hotels.md`

```markdown
# Compare and book stays

- Use this guide for a stay request. Add flights, activities or a wider trip plan only when the user wants them.

## Establish dates and occupancy

- Resolve the destination or property, check-in and check-out dates, room count and the guests in each room. A request for one named night can mean a one-night stay, so state that assumption. Use local dates at the destination.

- Get each child's exact age before pricing, because age changes eligibility and rates. Do not search children as adults or guess their ages, and search again when occupancy or ages change.

- Use relevant past stays and stated preferences, the travel profile's included, for location, room and bed, service, budget and payment timing. One stay is not a standing preference, and it never establishes accessibility needs or acceptance of a nonrefundable rate.

- For a broad destination, center the search on the stated purpose, event or known location, and say where you searched. Do not hold back results for a preference questionnaire. With the first shortlist, offer to focus on a neighborhood, office, venue or transit stop, using verified travel times.

## Search promising sources

- Use `muse.connector_search` to find lodging connectors available in this session, and read their docs before using them.
<!-- hotel-sources-only:start -->

<!-- google-hotels-beside-connectors-only:start -->
- [Hotel sources](sources.md) covers which sources to run for the stay, the one step that runs them with the Google Hotels read, and the cards; the rest of this section covers what each search needs.
<!-- google-hotels-beside-connectors-only:end -->
<!-- google-hotels-beside-connectors-off-only:start -->
- [Hotel sources](sources.md) covers which sources to run for the stay, the one step that runs them, and the cards, with the Google Hotels read as the search where no connector covers the stay; the rest of this section covers what each search needs.
<!-- google-hotels-beside-connectors-off-only:end -->
<!-- hotel-sources-only:end -->

- Use browser tasks for interactive searches and confirm a promising rate with the actual seller. Neither a working connector nor a discount label proves the best value.

- Match dates, occupancy, room, bed, meals, cancellation terms and payment timing before comparing prices. A cheaper third-party rate may lose breakfast, status credit, upgrades, flexibility or direct support, and a direct rate is not automatically better.

- For a rental, include cleaning and service fees, deposits, house rules and check-in arrangements, and explain how it differs from a serviced hotel.

## Rank the full stay

- Alongside the total, weigh the amount due now and at the property, the exact room and bed, verified travel time to what matters, cancellation and deposit terms, included meals and parking, useful benefits, and check-in and check-out times.

- A nightly rate alone is not comparable. Keep offers with missing mandatory fees, estimated totals or unknown current cancellation terms out of the bookable shortlist until checked.

- A passed cancellation deadline is not a refundable rate. Never fill a missing fact with the property's reputation, and state the gap when it matters to the choice.

## Show the location and options

- Present the comparison as [booking presentation](/opt/muse/assets/booking/references/presentation.md) describes, with stable option labels. Follow a connector's own result layout when its docs supply one.

- For native result cards from one connector, follow that connector's documented preview size and See all behavior. For text comparisons, follow booking presentation and any applicable connector text-result guidance. Use the comparison table when comparing different sellers, and honor explicit requests for a map.
<!-- hotel-sources-only:start -->

<!-- google-hotels-beside-connectors-only:start -->
- <!-- expedia-hotel-merge-off-only:start -->Expedia's hotels are their own card list and the other connectors' hotels share one<!-- expedia-hotel-merge-off-only:end --><!-- expedia-hotel-merge-only:start -->The connectors' hotels, Expedia's among them, share one card list<!-- expedia-hotel-merge-only:end -->, and the Google Hotels cards follow as one more list when the read finds a lower total or a hotel worth adding, as [Google Hotels read](google-hotels-read.md) describes. A seller's total on those cards is Google's listing until the seller's checkout confirms it.
<!-- google-hotels-beside-connectors-only:end -->
<!-- google-hotels-beside-connectors-off-only:start -->
- <!-- expedia-hotel-merge-off-only:start -->Expedia's hotels are their own card list and the other connectors' hotels share one<!-- expedia-hotel-merge-off-only:end --><!-- expedia-hotel-merge-only:start -->The connectors' hotels, Expedia's among them, share one card list<!-- expedia-hotel-merge-only:end -->. Where no connector covers the stay, the Google Hotels cards are the list, as [Google Hotels read](google-hotels-read.md) describes, and a seller's total on them is Google's listing until the seller's checkout confirms it.
<!-- google-hotels-beside-connectors-off-only:end -->
<!-- hotel-sources-only:end -->

## Complete the chosen reservation

- Once the user picks a rate, continue with its seller and answer questions from that seller's data.
<!-- hotel-sources-only:start -->

- Before booking a stay the user chose from a card list, from the card or in chat, run `/opt/hatch/bin/hotels route --file FILE --hotel-id ID` with the file behind the list (the connector's unchanged search file, the merged file or the Google Hotels card file) and the card's hotel id. Whenever you know which rate the user chose, from the hotel's details or named in chat, add that rate's `--offer-id` and `--rate-id`: without them the hotel's offer in the file is routed, and an Expedia hotel's other rates book by their own terms. It reads the file as saved and contacts no seller. Its `route` says where the stay books: `in_chat` continues with the connector's own booking commands as its doc describes, and `expedia_web`, `agoda_site` and `seller_site` book on that site in a browser task that starts from `booking_url`, through [browser booking](/opt/muse/assets/booking/references/browser-booking.md). `hotels route --help` describes the output. When it answers that the file doesn't list the hotel or the rate (a hotel See all added, or a rate quoted since the search), the booking review's own terms decide the same way, as the connector's doc describes. A stay found on a site with no file behind it books through browser booking as the bullets below describe.
<!-- hotel-sources-only:end -->

- Follow [checkout](/opt/muse/assets/booking/references/checkout.md) for the final refresh. For a stay, look for changes to the room, bed, view, fees, cancellation terms and benefits.

- The final review shows the property and address, dates, occupancy, exact room and rate, full total, payment timing, deposit or card hold, inclusions, benefits, and the cancellation deadline with its timezone.

- Use native checkout only when fresh provider data marks that exact rate as eligible. When a rate needs the provider's own checkout, show its validated link, and continue through it with [browser booking](/opt/muse/assets/booking/references/browser-booking.md) once the user has asked to finish the booking. Never switch property, room or terms to force a particular checkout route.
<!-- hotel-sources-only:start -->

- A stay picked from a Google Hotels card books on the seller the card names, in a browser task from the hotel's Google Hotels page, as [Google Hotels read](google-hotels-read.md) describes.
<!-- hotel-sources-only:end -->

<!-- expedia-payment-readiness-only:start -->
<!-- expedia-link-at-approval-off-only:start -->
- When native checkout will charge the stay to Link, the connector's validation also checks whether Link can pay, after the guest details, as its docs describe. When it can't, share the setup step it returns before booking. Once Link is ready, continue the same booking from where it stopped, keeping the room and rate the user chose.

<!-- expedia-link-at-approval-off-only:end -->
<!-- expedia-link-at-approval-only:start -->
- When native checkout will charge the stay to Link, collect the guest details first. The connector's `book` stops before the approval when Link can't pay and asks once, with why and the seller's website as the other way, as its docs describe. A user who would rather not connect Link books the same stay on the seller's website, with the approval at checkout.

<!-- expedia-link-at-approval-only:end -->
<!-- expedia-payment-readiness-only:end -->
- When the seller refuses the card or billing details in native checkout, offer the recovery options the connector returns, or the same property and dates on the seller's website through [browser booking](/opt/muse/assets/booking/references/browser-booking.md).

- When a browser task books the stay, say in its assignment why that website rather than a connector: a member rate, points or status; a better price there; available lodging connectors do not sell the chosen rate; no lodging booking connector is available; a connector booking that failed; or the user asked for that site.

- In the confirmation, include the room, the amount still due at the property and the cancellation deadline, and check the account record when one is available.

<!-- travel-browser-preapproval-only:start -->
## Book on the seller's website

- When the stay books on the seller's site (an Agoda or Google Hotels card, an `expedia_web` rate, a property or booking site Muse found) and `permissions.preapprove` is available and `wallet.list_payment_methods` shows Link connected, with `purchase_preapproval_eligible: true` and a usable card, the user approves the booking before the browser task, and the task books without another card. Follow [approve first](/opt/muse/assets/booking/references/approve-first.md). Without the tool or such a card, or for a booking in the user's own browser (`browser` set to `device`), book as **Complete the chosen reservation** describes, with the approval at checkout, and ask no payment question.

- Signing in carries the guest's status only on the hotel's own site, so the task signs in there with the saved login when the profile lists their program with that chain, and pays with the wallet card unless the profile says the card saved there. A stay sold through another site earns the program's benefits only when that site says so, so claim none there. Two rooms or stays the site books as separate orders follow approve first's **Several bookings**.

- A Google Hotels card shows Google's listing of one seller's total, not the seller's room, payment timing or cancellation terms. Before the review, read them from the seller's page in a research task, as browser booking's **Research offers** describes. A connector's rate already carries its terms.

- `intent` reads like "Book <hotel>, <room and rate>, <dates>, <guests>". `requirements` carry the room, the cancellation terms, payment timing and inclusions. `max_total` is the full stay total including taxes and fees, also for a pay-at-property rate, since the card may be charged later. The task starts from the card's booking page or the rate's validated link, and the confirmation names the cancellation deadline.
<!-- travel-browser-preapproval-only:end -->
```


---

## Inlined file: `references/sources.md`

```markdown
# Search every hotel source

<!-- hotel-sources-only:start -->
- Use this guide for a stay request once the destination, dates, rooms and guests are settled, as [hotel comparison](hotels.md) describes. It covers choosing the sources, the step that runs them, the connectors' cards and the Google Hotels follow-up.

## Plan the sources

- Confirm the lodging connectors this session has with one `muse.connector_search` for hotels, and read each one's doc before running it. Choose from them for this stay:
  - every lodging connector that covers the destination and the stay: Expedia in the United States and Puerto Rico, Duffel's hotel stays where its doc lists them, and Agoda wherever it is available. A connector that covers part of the request, such as Agoda for one room of adults, still runs for that part.
<!-- google-hotels-beside-connectors-only:start -->
  - the Google Hotels read beside them, whatever they are, as [Google Hotels read](google-hotels-read.md) describes. It lists hotels and sellers no connector has, the property's own site among them, and the connectors' cards show as soon as they return, so it delays nothing. Leave it out only when the user asked for one connector's results alone, when the stay has more than one room, or when no browser is available.
<!-- google-hotels-beside-connectors-only:end -->
<!-- google-hotels-beside-connectors-off-only:start -->
  - the Google Hotels read, as [Google Hotels read](google-hotels-read.md) describes, only where no connector covers the stay: none of this session's lodging connectors searches the destination, or every one that ran returned nothing or failed. Where a connector covers the stay, its cards are the search, and Google Hotels stays out of it unless the user asks for it. Leave the read out as well when the stay has more than one room or when no browser is available.
<!-- google-hotels-beside-connectors-off-only:end -->

- Settle the stay's currency before searching: the currency the user named, else the currency of the country they book from. Every source that takes a currency gets it, and totals are compared only in it.

- Give every source the same stay: the destination as the user named it, check-in and check-out, each room's adults and each child's exact age.

## Run the sources at once

- Run the chosen connector searches in one `exec` call, each in the background into its own file with a `timeout` of 75 seconds, then `wait`, so the slowest source bounds the wait once. Each source's search command, flags and output file come from its connector doc, and the pattern is the same for all of them.

<!-- google-hotels-beside-connectors-only:start -->
- Start the Google Hotels browser task in that same step, so nothing waits for it.
<!-- google-hotels-beside-connectors-only:end -->
<!-- google-hotels-beside-connectors-off-only:start -->
- Where no connector covers the stay, the Google Hotels browser task is the search: start it in this step. Where one does, the step runs the connectors alone.
<!-- google-hotels-beside-connectors-off-only:end -->

```sh
timeout 75 FIRST_SOURCE_SEARCH_COMMAND > /tmp/lisbon-first.json 2> /tmp/lisbon-first.txt &
timeout 75 SECOND_SOURCE_SEARCH_COMMAND > /tmp/lisbon-second.json 2> /tmp/lisbon-second.txt &
wait
```

- One search per source per request. A source that fails, times out, is rate limited or finds nothing is left out and noted in the reply, and that one attempt is its share of the search: a retry loop, a changed query to get around a limit, or its website in place of a refused call would spend the user's time on a source that has answered. Each source's own docs say how its failures read.

- Keep every source file, and the merged file below, unchanged until the cards exist: the cards read the connector files through the merged file, and the comparison reads them as saved.

## Show the connectors' cards

- Read the files with one `hotels list` call rather than by hand: `/opt/hatch/bin/hotels list --source expedia=/tmp/nyc-expedia.json --source agoda=/tmp/nyc-agoda.json` prints one line per hotel from each file, with its id, stay total, cancellation, room, address, stars and rating, in the file's order. Pick the cards from those lines.

<!-- expedia-hotel-merge-off-only:start -->
- Expedia's hotels are their own card list: show its qualifying hotels as native hotel cards with `travel.create_hotel_results_widget` from its unchanged search file, as its doc describes, with up to four `hotel_ids` chosen for this stay, each hotel there for a reason, as [hotel comparison](hotels.md) ranks them. Where Expedia is available it is the lodging connector, so its list is the search's.

<!-- expedia-hotel-merge-off-only:end -->
- <!-- expedia-hotel-merge-off-only:start -->The other connectors' hotels share one card list. When two or more of them returned qualifying hotels<!-- expedia-hotel-merge-off-only:end --><!-- expedia-hotel-merge-only:start -->The connectors' hotels share one card list, Expedia's among them. When two or more connectors returned qualifying hotels<!-- expedia-hotel-merge-only:end -->, merge their unchanged files with `hotels merge`, naming each by its connector id, with the stay's currency, and write the merged file with `--out`; add `--free-cancellation` when the user asked for free cancellation, so an offer that is free to cancel stands for a hotel over a cheaper one that isn't. When one connector alone returned hotels, in one file, show its own file as its doc describes, since its own list keeps that connector's See all and there is nothing to merge. Its several files for the stay merge as below:

```sh
/opt/hatch/bin/hotels merge --source duffel=/tmp/lisbon-duffel.json --source agoda=/tmp/lisbon-agoda.json --currency EUR --out /tmp/lisbon-hotels.json
```

- A connector with several files for this stay from one request (a hotel the user named priced on its own, beside the area search) is one source: pass each file under its id, the file for the hotel the user named first, beside the other connectors' files or alone, as `--source agoda=/tmp/lisbon-agoda-ritz.json --source agoda=/tmp/lisbon-agoda.json`. The list holds each hotel once, from the first file that has it, so the dedicated search's offer stands for the hotel the user asked about. A fresh search of the same stay replaces the earlier file instead of joining it.

- A hotel that more than one connector sells appears once in the merged list: the offer that books in chat stands for it when it costs about the same (at most the larger of 15 in the stay's currency or 3% more than the cheapest), else the cheapest, and the other connector's offer is under `also`. `lines` rank the hotels cheapest first in the stay's currency and say where each books; a total in another currency is flagged, never converted. Choose up to four hotels for this stay from those lines, as [hotel comparison](hotels.md) ranks them, and show them as one card list with `travel.create_hotel_results_widget`: `path` the merged file, `hotel_ids` their `hotel_id` values, the standing offer's, since an `also` offer's id shows the same card with the standing offer's terms (the tool's answer says so under `hotels_replaced`). The tool's answer lists each card's connector, for your follow-ups, and whether it books in chat or on the seller's site. When it answers that a connector's hotels can't be cards, merge the other connectors' files without it and follow that connector's doc for its other presentation.

- When no hotel meets a limit the user set, such as a nightly budget, still show the closest few as cards from the connector that came nearest, and say in the paragraph that none met the limit and by how much the closest misses it. The user asked to see what the search found, and the cards are where they compare and book. A text list of links is for a client without cards.

- Create the lists in the main conversation and reply with one message: the lists first, then one short paragraph that recommends a stay and says why it fits this user, with the main tradeoff of one or two alternatives in a clause each. Don't introduce a list by its connector or name a connector in the message, whatever the list: Expedia's, a merged list, or one connector's list shown from its own file. The cards carry their own branding where a provider is named, and the user compares and books from the cards. The connector ids in the tool's `hotels_shown` answer are for your own follow-ups, not for the reply. Where it matters to the recommendation, say that a stay books here in chat or on the seller's site, as that answer's `books` says, without naming the connector. Notes the sources' docs require, such as a failed source or hotels left out, follow in the same message.
<!-- google-hotels-beside-connectors-only:start -->

- Let the user know, in whatever words fit, that Google Hotels is still being checked and that a message follows only when it finds a lower total for a shown hotel or a hotel worth adding.
<!-- google-hotels-beside-connectors-only:end -->
<!-- google-hotels-beside-connectors-off-only:start -->

- Where the Google Hotels read was the search, its cards are the list. Google Hotels stays out of the reply otherwise, unless the user asks for it.
<!-- google-hotels-beside-connectors-off-only:end -->

- Text before the lists splits the answer into separate messages. Before a slow search, follow the chat's acknowledgment guidance. When no reaction is available, a short note before the search starts does the same job.

## When Google Hotels reports

- Save the report, run `hotels compare` with every connector file behind a card list (the connectors' own files, not the merged file), and show its cards as one more list, as [Google Hotels read](google-hotels-read.md) describes. When the user chooses a stay before the read reports, go ahead with their choice. When the read then reports a lower total for that same hotel before they approve, bring it up in a sentence so they can choose.
<!-- hotel-sources-only:end -->
```


---

## Inlined file: `skill.yaml`

```yaml
name: hotel_booking
title: "Hotel Booking"
description: "Compare places to stay across hotel sites, booking platforms and rentals by full-stay price, location, room and terms, then book the chosen rate."
category: "Travel and local plans"
include_in_prompt: true
availability:
  confidential_vm: true
```
