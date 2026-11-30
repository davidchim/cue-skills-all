---
name: event-tickets
description: Pin down the exact event and the number of tickets before searching seats.
  A request for three options does not mean three seats.
---
# Event Tickets

## Find the right event and seats

- Pin down the exact event and the number of tickets before searching seats. A request for three options does not mean three seats.

- Read [ticket search and checkout](references/tickets.md) before searching. It covers sources, comparing seats and the review.

- Compare exact seats by their delivered total for the whole party, with primary and resale offers side by side. Verify any feature that decides the choice, such as the view, accessible seating or cover from weather.

## Buy and confirm

- A search result or purchase link does not buy anything. Continue in the seller's checkout with [browser booking](/opt/muse/assets/booking/references/browser-booking.md).

- Follow [checkout](/opt/muse/assets/booking/references/checkout.md) for the final refresh, worse terms, approval and an uncertain result.

## Transfer or resell tickets

- Buy only the quantity the user needs, within the event's purchase limits. Never stockpile tickets or work around limits to create resale stock.

- For tickets the user already owns, check whether the issuer allows transfer or resale, and whether identity checks, local law or price caps apply. Some countries cap resale at face value or require named tickets.

- Compare the net proceeds after fees and the buyer's delivery deadline. Prefer the event's official exchange or supported transfer when it suits.

- Verify the exact tickets and recipient before an authorized transfer or listing. A listing is not a sale and a sale is not a completed transfer, so keep the confirmation for each step.

## Available connectors

- [Ticketmaster](/opt/hatch/connectors/ticketmaster/CONNECTOR.md) for event search, live seat picks with prices, and checkout links for Ticketmaster events.

- [Link by Stripe](/opt/hatch/connectors/stripe-link/CONNECTOR.md) for paying a website checkout with a one-time card.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- Use `browser.browse` for seat selection and checkout with the official seller, found through the venue, team, artist or promoter page. Carry the event, date, quantity and seat requirements, and ask for the exact seats and delivered total.

- Use the Ticketmaster site or app for transferring or reselling tickets in the user's account, which the connector cannot do.

- [AXS](https://www.axs.com/) is the primary seller for many venues. [SeatGeek](https://seatgeek.com/), [StubHub](https://www.stubhub.com/) and [Vivid Seats](https://www.vividseats.com/) add resale in the US, and [Viagogo](https://www.viagogo.com/) internationally.

- In the UK and Europe, check [See Tickets](https://www.seetickets.com/), [Dice](https://dice.fm/) and [Eventim](https://www.eventim.de/) in Germany, with [Twickets](https://www.twickets.live/) and [TicketSwap](https://www.ticketswap.com/) for fan resale with price limits.

- In Japan, use the official route through [eplus](https://eplus.jp/) or [Ticket Pia](https://t.pia.jp/). Tickets are often tied to the buyer's name or a Japanese phone number, so check visitor eligibility before recommending an offer.

## Alternatives for better results

- Check the box office and official presales, such as fan clubs, card offers and venue newsletters, before turning to resale.

- Compare a nearby section, another permitted date or the official exchange when it could offer better value. Resale prices can move close to the event, so weigh waiting against the risk of selling out.

- Prefer a seller with a buyer guarantee and delivery well before the event when paying resale prices.


---

## Inlined file: `references/tickets.md`

```markdown
# Find and book event tickets

## Identify the event and party

- Resolve the exact event, venue, city and local date and time from current official schedules. For "the Patriots' next game", check whether the context means the next game anywhere or the next home game, and ask when both remain plausible and lead to different purchases.

- Use relevant history for seating and price preferences. A usual party size is only a hint, and a ticket count left unanswered after another question is still unresolved.

- Never infer accessibility needs or exceed an established budget.

- Check known memberships, presales or card offers when they could help. Never open a paid membership, season plan or credit account just to unlock inventory.

## Compare available tickets

- Start with the venue's official ticket link or a suitable primary seller, then compare reputable, verified resale when it is useful and legal. Label primary and resale tickets clearly.

- If sales have not opened, report the verified onsale time. A future sale is not sold out. Avoid speculative or unverified listings.

- For each ticket group, compare the count, section, row, assigned seats and how many sit together, the sightline and any stated view restriction, the seller and its guarantee, every fee and the full total, delivery timing and format, transfer rules, refund or postponement terms, and any verified membership or presale benefit.

- Present the shortlist as [booking presentation](/opt/muse/assets/booking/references/presentation.md) describes.

- A venue map alone does not establish availability, and a section name does not establish shade, roof cover or weather exposure. Those need evidence for the actual section or ticket group, and general venue information supports only a labeled estimate, never a guarantee.

- Keep the requested date, venue, performance, party size and seat constraints. Present a material change as a choice for the user.

## Review and confirm

- The final review shows the event, venue, local time, count, section, row, seats, seller, itemized fees, full total, delivery method and material terms. Use the secure saved profile or wallet for identity and payment.

- Return the safe order reference, event and seat details, total and delivery state. If the tickets arrive later, give the expected delivery date or the next deadline.
```


---

## Inlined file: `skill.yaml`

```yaml
name: event_tickets
title: "Event Tickets"
description: "Find the right event and seats, compare primary and resale offers by delivered total, and buy, transfer or resell tickets within the event's rules."
category: "Travel and local plans"
include_in_prompt: true
availability:
  confidential_vm: true
```
