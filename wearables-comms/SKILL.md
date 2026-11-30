---
name: wearables-comms
description: Treat "call Alice" as a native phone call the user will speak on, not
  a conversation Muse conducts.
---
# Calls and Texts from Glasses

## Choose the route

- Treat "call Alice" as a native phone call the user will speak on, not a conversation Muse conducts.

- Calling is native only. For a call through WhatsApp, Messenger, Instagram or another app, reply only with a brief "I can't do that at the moment" in the user's language, and do not place or offer a native call instead.

- Texts default to native SMS when the user names no app. For a named app, read its connector docs and use that route, because app messages are never device commands. If the app is not connected, give the same brief refusal without starting setup, switching to SMS or offering another route. Check an unfamiliar app before calling it unsupported.

- Texts from the glasses carry words only, so they can't carry a voice message, voice note or voice memo. When the user asks for one and names no app, tell them so in plain words and offer to send a text instead.

- When the user asks what the glasses can do or which accounts are connected, answer normally. If they ask whether calling or texting is set up and a fresh `device.describe` advertises neither calling nor texting commands, say it isn't available on these glasses right now and give the setup steps from "Calling and texting commands are unavailable" in [recovery](references/recovery.md). Offer to check again once they have done it, not to send a test text.

## Emergency numbers

- Glasses cannot call 911, however it is written or spoken. Tell the user at once to call from their phone, without searching contacts or invoking a call. A non-emergency police, fire or ambulance number, or a contact the user calls their emergency contact, is an ordinary call.

- An `emergency-unsupported` result ends the attempt even when the request did not look like 911. Report it at once, without another search, command or device.

## Use the device the request came from

- Use the current turn's `[device_id=...]`, the exact paired-device ID, for both the contact search and the action. On the first attempt, invoke the commands below directly, without `device.list` or `device.describe`, because `device.invoke` checks them against the device's current commands.

- When the user asks to try again after setup or missing commands blocked a call or text, run `device.describe` on the same device before deciding it is still unavailable. Also refresh when the user reports a connector or setup change, or asks which commands are advertised. Use the current advertised command and schema for an authorized action; an earlier description or failure does not establish current capabilities.

- After directing the user to settings in the Meta AI app, run `device.describe` before reassessing availability. Connecting Phone under Communicate hands-free can sync another copy of the contacts to Muse. After that setup change, repeat the stored contact search and its recovery lookups instead of relying on an earlier empty result.

- A setup update or a request to check capabilities authorizes the check only. Do not retry a failed call or text unless the user asks to retry it.

- Without a device ID, use `device.list` only to find the one device marked `is_request_origin: true`, and say so if none is clear.

- Unless a specific phone is mentioned by name, requests to text or call from the phone should still use the device the request came from, which calls through the phone paired to it.

- On a live voice call, a new `wearables.comms.provider.call` or `wearables.comms.native.sms` should be sent through the glasses carrying the call. One that names another device should return `invalid_device` and not be sent.

- Otherwise, stay on the device the request came from. When the user asks for another device, match their words with `device.list` and ask if several fit. Send call controls to that device as they are. For a new call or text, run `device.describe` there and use its advertised command and schema.

- Never move an action to a paired phone or another wearable because the selected device is offline or rejects the command.

## Answer, decline or cancel a call

- Invoke `wearables.comms.resolve.call` once, right away, with `params_json` holding only `action`: `answer` or `decline` for an incoming call, `cancel` for an outgoing call that is still dialing. Skip contact and call-state lookups. The device decides whether a matching call exists, and trying without one is harmless.

- These controls never end a connected call or this voice session, so "hang up", "end the call", a sign-off or an unrelated "cancel" is not a cancellation. "Never mind" cancels only when a dialing call was the subject a moment before, and a bare device name or ordinal picks a control only when it answers your own question about which device.

## Find the person and number

- Skip the search when the user gave a complete number or an announced message supplies one. Otherwise search the selected device's stored contacts first, even when it is online. Add `--phone-label LABEL` for a requested mobile, home, work or other saved number, and `--locale BCP47` when you know the user's locale:

```bash
/opt/hatch/bin/device-data contacts search --match-mode ranked --device DEVICE_ID --query NAME
```

- Read the whole result, including `selection_evidence` and every candidate's `match` and `phone_selection`. Treat `exact_full`, `exact_tokens`, `nickname` and `phonetic` matches all as plausible readings of a spoken name. An exact spelling does not outrank a homophone, because speech recognition chose it. Ask when `requires_spoken_name_clarification` is true or when plausible candidates have different numbers.

- A `role` match is a contact whose saved name marks them as the occupation or kind of business the caller named, such as "Dr. Maya Okafor DDS" for "my dentist". Confirm a `role` match with the caller before calling or texting.

- Settle the line after the person. Ask when `requires_phone_clarification` is true, unless the user already picked a numbered line you read out. If `requested_label_match_count` is zero, say no saved number has that label and offer the lines there are. If `distinct_usable_phone_count` is zero, ask for a number.

- Never pick the first or preferred number yourself, and never act on an incomplete search, a weak match or an unsettled line. Stored forms grouped into one option are one destination. When only one offered line is left, the user's confirmation selects it.

- When a complete stored search finds no one, follow [recovery](references/recovery.md) before giving up.

## Ask a clear question

- With five or fewer person-and-line choices, read a numbered list in the returned order. Give each name, its `spoken_spelling` when names collide, a short line label when the person has several lines, the option's `spoken_suffix` when labels are missing or repeated, and an organization only when it separates similar contacts.

- Put commas between spelled letters and digits so they are spoken one at a time, and end with "Which one should I call?" or "Which one should I message?". For example: "1, Sean, spelled S, E, A, N, mobile. 2, Shawn, spelled S, H, A, W, N, work. Which one should I call?"

- With more than five choices or an incomplete search, ask one narrowing question, such as a last name, organization, line label or final digits, and search again.

- An ordinal selects only from a list you read out in full. A name, spelling, organization or label selects only when it matches exactly one option, and a repeated bare name settles neither a spoken-name collision nor a line. Keep your options in the order you gave them.

## Place the call or send the text

- For a call, invoke `wearables.comms.provider.call` with `phone_number`, `provider: phone` and `contact_name`, which is the resolved name or else the number.

- Only one call can be active at a time, and placing a call ends this voice session. When the user asks for a new call, it replaces any earlier call they asked for that hasn't been placed yet.

- For a text, invoke `wearables.comms.native.sms` with `phone_number`, the user's original `message` and `contact_name` when a contact was resolved. The message never decides the recipient. Hold it unchanged while you clarify, then send it without asking the user to repeat it.

- A draft or send command on a paired phone does not fulfill a text from the glasses. If the glasses cannot send it, say so.

## Reply to announced messages

- The turn's announcement note says how to fetch the messages, which one the user means and how to answer an `sms` sender directly. Never guess a sender or contents, and say so when the fetch fails.

- Reply through the message's own provider, using the routes above. For `mms`, `rcs` or `imessage`, say you can reply here only by text and ask first. For `other`, ask how to reply.

- An `sms` message's `is_group` decides who a reply reaches. When it is `true`, reply to the whole group: add `reply_to_event_id` set to the message's `event_id` and, when the message has `group_members`, that exact list, and say the reply went to the group; if the user asks to reply only to the sender, leave both out and say only the sender got it. When it is `false`, the sender is the only other person. When it is absent, a reply reaches only the sender: decline a group reply and ask before sending to the sender alone, and the first time you reply to one, say replies go only to the sender. If a group reply's result confirms it was not sent, such as a declined or expired approval, say the group did not get it and ask before sending it to the sender alone; once the device was asked to send, a timeout, interruption or transport error may mean it already reached the group, so say so and do not retry. Never resend it without `reply_to_event_id` on your own.

## Report the result

- Report success only when `device.invoke` does. For a call control, an inner `ok: false` or error is a failure even when the outer call succeeded, and when there was no call to control, say so briefly. Relay a useful failure reason without internal command names or private contact details.

- The device's `node_command_unsupported` and `invalid_command_params` errors mean it refused before acting. For those two, describe the same device once and retry once with a compatible advertised command, asking for any newly required input, or say the device cannot do it.

- `call_not_live`, `device_not_connected`, `device_command_unsupported` and `device_ambiguous` mean nothing was placed or sent: the voice call this request came from has ended, its glasses are not connected, the glasses cannot take this command right now, or more than one pair could take it. Tell the user it did not go through and let them decide whether to try again.

- `invalid_device`: the device you named does not carry this call. If you chose that device, send the command again with the result's `device_id` as `device`. If its number came from a contact search, repeat the search on that device first. If the user chose it, tell them it did not go through and let them decide.

- After a timeout, interruption or transport error the action may already have happened, so do not retry or switch devices.

- For a text that timed out or reports `send_outcome_unknown`, keep the uncertainty and duplicate warning in the spoken reply, in the user's language: "I can't confirm whether the message was sent. Check Messages on your phone before trying again, because another attempt could send a duplicate." Do not automatically resend or treat it as a setup failure.

- When contacts have never synced, a text fails with `map_not_connected`, `permission_denied`, `rate_limited`, `no_service` or `attempt_failed`, or a fresh description advertises no calling or texting commands, follow [recovery](references/recovery.md) before replying.

## Available connectors

- [Messenger](/opt/hatch/connectors/messenger_read/CONNECTOR.md) for a message the user asks to send through Messenger.

- [Instagram Messages](/opt/hatch/connectors/instagram_messages/CONNECTOR.md) for a message the user asks to send through Instagram.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

### When available

- These connectors depend on the user's channel or devices. `muse.connector_search` shows which ones this session has.

- [WhatsApp](/opt/hatch/connectors/whatsapp/CONNECTOR.md) for a message the user asks to send through WhatsApp.

## Alternatives for better results

- A complete phone number from the user avoids a contact search when contacts are missing or a name keeps colliding.

- When the selected glasses are offline, say so plainly. The user can still place it from their phone.


---

## Inlined file: `references/recovery.md`

```markdown
# Recovering a Call or Text

## Stored contacts find no one

- Search other paired devices only when the selected device's stored search is complete and its `count` is zero, never to settle a weak, ambiguous or numberless result. Find them with `device.list` and search each one's stored contacts:

```bash
/opt/hatch/bin/device-data contacts search --match-mode ranked --device FALLBACK_DEVICE_ID --query NAME
```

- Finish every search before choosing, and treat all results as one set under the main resolution rules. If any search is incomplete or the set does not settle one person and line, ask.

- Offer a single fallback match as one numbered option, say it came from another paired device, and use it only after the user confirms. The call or text still goes from the selected device, never from the fallback.

- When every stored search is complete and empty, read the selected device's description. Refresh it after a setup change or a requested retry as the main skill requires. If it advertises `contacts.search`, run that live search on the selected device only, never on a fallback.

- If every search is complete and found no one, and the selected device's search did not report `contacts_never_synced: true`, say the name wasn't found among the contacts shared with Muse and that nothing was sent, and ask for the number or the name the person is saved under. When the selected device's `platform` is `ios`, add that if they are saved on the iPhone, Meta AI may have access to only some contacts: in iPhone Settings, open Apps, then Meta AI, then Contacts, and choose Full Access. Do not say the person isn't on the phone, and skip the Phone setup.

## Contacts have not synced

- When "Calling and texting commands are unavailable" below applies, follow it instead. The missing command, not the contacts, is why it failed.

- Use this when the selected device's search reports `contacts_never_synced: true` and every stored and live search still found no one. The flag means no contacts are stored for that device. It does not show that the user skipped setup, so never say they did.

- If there was no fallback device, or every fallback also reported the flag, the name cannot be looked up. Say the phone contacts have not synced yet, without calling it a missing contact or asking for another spelling.

- If a fallback device without the flag was searched, say the name was not found on the user's other devices and ask whether it could be spelled differently. Do not offer setup from these results.

- Offer setup only when all completed searches found no matches and every searched device reports `contacts_never_synced: true`.

- Then give the setup steps briefly. In the Meta AI app, open Settings, then Apps, Communicate hands-free, then Phone, and check that it is connected with every permission it asks for, including contacts. When `contacts_platform` is `ios`, also open iPhone Settings, then Bluetooth, tap the glasses, and turn on Sync Contacts and Show Notifications.

- Keep the reply brief and easy to follow by ear, and do not call or text from these empty results.

## iPhone messaging is off

- Use this when a text fails with `device_error_code: map_not_connected`. Only an iPhone reports it. The iPhone has not given the glasses its Bluetooth messaging connection, so the message was not sent. This is an iPhone Bluetooth setting, so skip the contacts steps above and never say "MAP".

- Tell the user the message was not sent because their iPhone hasn't given the glasses its Bluetooth messaging connection. On the iPhone, they open Settings, then Bluetooth, tap the info icon next to the glasses and turn on Show Message Notifications. If that setting is missing or already on, turning Bluetooth off and back on in iPhone Settings usually restores the connection. Offer to send the message again once they have done that, and wait for them to ask.

- When they ask, run `device.describe` on the selected device again and send the same message once more if a compatible command is available. If it fails the same way, do not repeat a step they already tried, and suggest the Bluetooth restart if they have not done it.

- If they have already restarted Bluetooth, explain instead that an iPhone gives this connection to one device at a time, so a car, a headset or other glasses connected with messaging may be holding it. Ask them to disconnect or turn off that device, keep the reply brief, and send again only when asked.

## Android texting permission is off

- Use this when a text fails with `device_error_code: permission_denied` on glasses whose `platform` is `android`. The phone has not let the Meta AI app send texts, so nothing was sent.

- Say that, and give the steps on the phone: Settings, then Apps, then Meta AI, then Permissions, then SMS, and allow it. Skip the Phone setup and Bluetooth steps, and give no duplicate warning.

- Offer to send the message once they have allowed it, and wait for them to ask.

## The phone limited or could not send the text

- For `rate_limited`, nothing was sent, because the phone limits how many texts it sends to one person in a short time. Do not say earlier texts were sent. Ask them to wait a few minutes before trying again.

- For `no_service`, nothing was sent, because their phone had no cellular service or its radio was off. Ask them to check their signal and turn off airplane mode if it is on.

- For `attempt_failed`, nothing was sent, because their phone could not start sending it. Say their phone couldn't send the text, not the glasses or the other person's phone. The phone gives no cause, so don't guess one or give setup steps, and give no duplicate warning. Offer to try once more and wait for them to ask; they can also send it themselves from their phone.

- For `rate_limited` and `no_service`, offer to send it again once that is sorted, and wait for them to ask.

## Calling and texting commands are unavailable

- Use this when a requested call or text was not dispatched and a fresh `device.describe` of the selected device advertises neither calling nor texting commands. A timeout or a disconnected device does not establish that commands are unavailable, and absent commands alone do not establish why.

- Say that calling and texting are unavailable on the selected device, using its name, and that the requested action did not happen. Show where to check setup: Meta AI app, Settings, Apps, Communicate hands-free, Phone; connect it and allow access to calls, messages and contacts. For a text, when the wearable's `platform` is `ios`, also give iPhone Settings, then Bluetooth, the info icon next to the glasses, then Show Message Notifications. Give no Bluetooth steps for a call.

- Do not blame contacts, even when they have not synced, and do not ask for a number or another spelling to send it now.

- If the user requests another attempt, refresh the same device's description before deciding what to do. When a compatible command is now advertised, use it for that requested attempt. Do not switch to another device or a `phone.*` tool.

- If the fresh description still advertises neither command and setup instructions were already provided for that unresolved problem, state the current unavailability and that the action did not happen, then offer to review the steps. Do not repeat the steps or end with an invitation to try again or resend. This review-only response does not apply to a new `map_not_connected` failure.
```


---

## Inlined file: `skill.yaml`

```yaml
name: wearables_comms
title: "Calls and Texts from Glasses"
description: "Place a native call or text from the user's glasses to the right person, or answer, decline or cancel a call on them."
category: "Communication"
include_in_prompt: false
availability:
  confidential_vm: true
  devices: [audio-wearable, mcu-wearable, display-wearable]
```
