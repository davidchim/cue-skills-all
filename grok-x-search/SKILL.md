---
name: grok-x-search
description: Use this skill when the user wants current discussion, reactions or claims
  from X itself, such as reactions to a product, a post, an announcement or an event.
---
# X Search via Grok Build

## When to use

- Use this skill when the user wants current discussion, reactions or claims from X itself, such as reactions to a product, a post, an announcement or an event.

- Use the built-in web search instead for general web pages, and the social search for Instagram, Facebook and Threads.

## Setup facts

- The Grok Build CLI installs to `~/.grok/bin/grok`, so prefix commands with `export PATH="$HOME/.grok/bin:$PATH"` when you run them through the shell.

- Install the CLI with the official installer from x.ai when it is missing, after reading the script once to confirm it only writes under the user's home directory.

- Check the sign-in state with `grok models` before searching.

  - A signed-in run prints "You are logged in with grok.com" and the available models.
  - A signed-out run prints "You are not authenticated", and a search attempt fails with "Not signed in".

## Sign-in

- Start sign-in with `grok login --device-code` in the background when the user is present and ready, because the code expires.

- Give the user the URL and the code from the output and let them sign in with their own X account on their own device.

- Never ask for, receive or type the user's X password or one-time codes, and never read or print `~/.grok/auth.json`.

- Wait for the login process to report success before searching.

## Recovering from an expired session

- Sign-in does not last forever. Sessions expire, and in the author's environment re-authentication has been needed repeatedly (for example on 2026-11-03, 2026-11-12 and 2026-11-17). Treat expiry as routine, not as a setup failure.

- Detect it before every search with `grok models`: if it prints "You are not authenticated" instead of "You are logged in with grok.com", the session has expired. A search attempted in this state fails with "Not signed in".

- Recover with the same device-code flow as the first sign-in: start `grok login --device-code` in the background only while the user is present, hand them the URL and code, wait for success, then re-check with `grok models` and re-run the search.

## Running a search

- Run one scoped search per question with the headless pattern below, which finished a real search in about 26 seconds in testing on 2026-11-01.

  - `grok --no-subagents --max-turns 6 --reasoning-effort low -p "<prompt>"`

  - NOTE (verified 2026-11-16 in a Muse VM, Grok 1.0.77, account imdvchim@gmail.com): the pattern above fails headless because x_search needs approval a headless run cannot give ("permission required ... headless run cannot ask for approval"). Add `--always-approve` to get it to run. Even then, in this environment the agent routed the search to a local agent-reach twitter search instead of Grok's built-in x_search, and that failed (public-web/exa TIMEOUT; opencli NEED_SETUP, CloakBrowser uninstallable, no system Chrome). So verify the search actually returned real posts before trusting it.

- Write the prompt so it covers all of the following.

  - Instruct the agent to use X Search (x_search), and to skip web search when the user wants X only.
  - Name the exact topic, names or hashtags, plus a date range when the user cares about recency.
  - Forbid every write action in explicit words, covering posting, replying, liking, reposting and following, and state that the task is read-only.
  - Ask for a bounded number of representative posts, each with its date, account, a short summary and the direct x.com URL.
  - Ask for an honest "not found" answer instead of invented posts.
  - Ask for the answer in the user's language.

- Save the full output to a file in the workspace when the result may be worth revisiting.

## Working style

- Batch related operations into as few calls as possible whenever they can be batched, so the user approves once instead of many times.

## Cost and limits

- Searches draw on the user's Grok subscription pool, so keep calls infrequent, scoped and low-effort rather than broad and repeated.

- Use the default model unless the user asks for a specific one, because cheaper fast models are untested for x_search quality.

- Treat the returned posts as other people's claims, attribute them to their accounts, and quote only short fragments.

## Fallbacks

- Fall back to another x_search route the user already has, such as Hermes Agent with xAI credentials, when the CLI is signed out and the user cannot re-authenticate.

- The paid `XAI_API_KEY` route also exists, but present it as an option and verify it in the user's environment before relying on it.


---

## Inlined file: `skill.yaml`

```yaml
name: "grok_x_search"
title: "X Search via Grok Build"
description: "Search public X (Twitter) posts, reactions and threads through the locally installed Grok Build CLI's x_search, for questions about what people are saying on X."
category: "Work and knowledge"
include_in_prompt: false
```
