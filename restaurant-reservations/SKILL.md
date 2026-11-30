---
name: restaurant-reservations
description: Establish the local date, time window and party size, and search where
  the restaurant is rather than where the user is now. Search for useful options before
  asking about optional preferences.
---
# Restaurant Reservations

## Find a suitable table

- Establish the local date, time window and party size, and search where the restaurant is rather than where the user is now. Search for useful options before asking about optional preferences.

- Read [restaurant booking](references/restaurants.md) before searching. It covers reservation routes, comparing tables and the review.

- Only a reservation source establishes that a table is available. Opening hours, a map listing or a search snippet do not.

- Check more than one route for a booked-out restaurant, since each service holds different inventory and an empty result on one does not rule out a table elsewhere.

## Reserve and confirm

- Book through the route that showed the table, whether a connector, the restaurant's own booking page or a call. Follow [checkout](/opt/muse/assets/booking/references/checkout.md) for the final refresh, worse terms, approval, an uncertain result and cancellation.

## Available connectors

- [OpenTable](/opt/hatch/connectors/opentable/CONNECTOR.md) for live availability, booking, changes and cancellations at OpenTable restaurants.

- [Places Search](/opt/hatch/connectors/places/CONNECTOR.md) for finding restaurants and their hours, photos and reviews when the user has not named one. It does not show table availability.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

### When available

- These connectors depend on the user's channel or devices. `muse.connector_search` shows which ones this session has.

- [Grab](/opt/hatch/connectors/grab_mcp/CONNECTOR.md) for finding and booking restaurant tables.

## Websites

- Use `browser.browse` to check live tables on the restaurant's own booking page or its reservation partner. Carry the exact branch, local date and time and party size, and ask for the available times with their deposit and cancellation terms.

- [Resy](https://resy.com/) and [Tock](https://www.exploretock.com/) cover many restaurants in the US and some abroad. Use a [SevenRooms](https://www.sevenrooms.com/) booking page when the restaurant links to one.

- [TheFork](https://www.thefork.com/) covers much of Europe, and [Quandoo](https://www.quandoo.de/) is common in Germany.

- In Japan, use [Tabelog](https://tabelog.com/en/) and [TableCheck](https://www.tablecheck.com/), or [Omakase](https://omakase.in/) for sought-after sushi and kaiseki counters. Expect deposits, strict cancellation windows and sometimes a Japanese phone number.

## Alternatives for better results

- Offer the platform's waitlist or release alert, a walk-in at the bar, or nearby times and a sister restaurant when they fit the user's flexibility.

- When the phone tools are available, a call can secure a table online channels do not show or confirm a special request with the restaurant.


---

## Inlined file: `references/restaurants.md`

```markdown
# Find and reserve a table

## Establish the occasion

- For a named restaurant, confirm the branch.

- Use relevant preferences for cuisine, price, neighborhood, atmosphere and seating. A past reservation can suggest a preference, but it never establishes an allergy, dietary restriction or accessibility need. Ask about those only when the user raised them or the booking requires them.

- If the user says "tomorrow" without a time, use their usual dining time when it is well supported, or search a reasonable dinner window and state the assumption. Ask when the time would change the choice.

- For an unnamed restaurant, use the occasion, location and known tastes to make a useful first recommendation, without exposing unrelated reservation history.

## Choose a reservation route

- For a named restaurant, start with its official reservation link or the service that handled the user's last reservation there.

- Pick the platforms used in the restaurant's country. A miss, an error or an unavailable connector ends only that route. Continue to the restaurant's own site, another platform and then a call when the phone tools are available, without asking whether to try the next one.

- Use an existing authorized session when it helps. Offer a new connection only for a concrete benefit, and never create an account or paid membership without approval.

- Resolve any active hold or uncertain submission before changing routes. Never create a second reservation for the same restaurant, date, time and party.

- Manage a confirmed reservation through the service that owns it. Another platform listing the restaurant cannot change or cancel that booking.

## Compare actual tables

- Show the exact available time and seating, the cuisine and fit, the price level or menu format, and the location with travel time when it matters. Include deposits, prepayment, service charges, cancellation or no-show fees, and conditions such as a set menu, an age limit, outdoor seating or a time limit at the table.

- Present the shortlist as [booking presentation](/opt/muse/assets/booking/references/presentation.md) describes.

- If the requested time is unavailable, offer nearby times. Never quietly switch to another branch, time, seating type or a waitlist, and keep the shortlist to tables that fit the party and place.

## Review and confirm

- The final review shows the restaurant and address, local date and time, party size, seating, any payment obligation, the cancellation terms and any special request being sent. A special-occasion note is not a promise that the restaurant will do anything.

- Use saved contact details where authorized, and ask for a missing contact field only once an exact table requires it.

- Confirm a dietary or access need with the restaurant itself rather than relying on the booking platform.

- Return the restaurant, address, time, party size, seating, safe confirmation reference and cancellation deadline.
```


---

## Inlined file: `skill.yaml`

```yaml
name: restaurant_reservations
title: "Restaurant Reservations"
description: "Find a restaurant with a real available table, then book, change or cancel the reservation through its own booking route or a reservation platform."
category: "Travel and local plans"
include_in_prompt: true
availability:
  confidential_vm: true
```
