---
name: live-page-checks-login-stock
description: Treat a logged out page that shows an item as available as unconfirmed
  stock when the store checks stock only after sign in or at the deploy or checkout
  step.
---
# Price and Stock Checks: Logged-In Stock Confirmation

## Confirm stock in the signed-in state

- Treat a logged-out page that shows an item as available as unconfirmed stock when the store checks stock only after sign-in or at the deploy or checkout step.

- Report that read as the public page showing the item as available with stock not confirmed, and do not call the item in stock from that read alone.

- Verify stock in the signed-in state with a live browser task before you report the item as in stock, and name the state you checked in your answer.

- Ask the user to check in a signed-in browser when no signed-in session is available, and keep the item unconfirmed until that check lands.

- Write a restock watch on such a store so each run checks the signed-in deploy or checkout step and not the public product page alone.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Check the store checkout page for a stock line when the product page hides it, and quote the exact line you saw.


---

## Inlined file: `.write-lock`

```

```


---

## Inlined file: `skill.yaml`

```yaml
name: live_page_checks_login_stock
title: 'Price and Stock Checks: Logged-In Stock Confirmation'
description: Confirm stock in the signed-in state before reporting an item in stock when the store only validates stock after sign-in or at the deploy or checkout step.
category: Shopping
include_in_prompt: false
amends:
  skill: live_page_checks
  reviewed_revision: 98b4a66ff1663283a88a4b41173f5d8889fe33b1d0507ac6f59fb0e3220c1fc7
skill_improvement:
  managed: true
  status: active
  evidence_handles:
  - message:assistant-msg-abd4bef5-5119-0041-d5db-1016bf0aca56
  - message:a83d7cca-db4d-4733-9693-3d677dc583ae
  - message:assistant-msg-086814cd-e336-416a-8e21-95c016bff013
  - message:assistant-msg-37ecc6ad-56f9-4ca5-b9c6-a8020bbbad59
  measurement:
    proxy_metric_id: objective_success_rate
    success_criterion: No further stock claim in the window reports an item in stock from a logged-out page read alone on a store that validates stock only after sign-in, and each such stock report names the login state that was checked.
    window_days: 14
  needs_review: false
  rationale: 'The live_page_checks base changed from reviewed revision 9f1b481b5e233d5ada93ce447869bcddd321c4a93c56c3cdcc6dd2b147d9cd1a to current revision 98b4a66ff1663283a88a4b41173f5d8889fe33b1d0507ac6f59fb0e3220c1fc7, marking the amendment for review. I read the current base at /opt/muse/skills/live-page-checks/SKILL.md: it still instructs answering from the page when its text states the stock, with live-browser fallback only when the text does not state stock or the answer depends on a sign-in. It does not contain the amendment''s rule that logged-out availability is unconfirmed when stock is validated only after sign-in or at deploy/checkout. The amendment is therefore still needed and is renewed at the new reviewed revision with unchanged instructions. No other proposal is made: only one managed active learned skill exists so consolidation does not trigger, the OpenCode step-3 skill is explicitly pending the user''s decision on the long-term tunnel form, the cron failures are user-blocked logins or verification challenges, and the 120 terminal tool failures carry no groundable error detail.'
  review_after: 2026-12-10T10:47:44.981126+00:00
  reviewed_at: 2026-11-26T10:47:44.981126+00:00
  run_id: sirun_10dbb1844fc847a5b7cd14e9d9a59c96
```
