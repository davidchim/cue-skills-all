---
name: social-publishing
description: Identify the account or Page, the audience, the goal of the post and
  when it should go out. Work from the user's brief, brand voice and existing material.
---
# Social Publishing

## Plan the content

- Identify the account or Page, the audience, the goal of the post and when it should go out. Work from the user's brief, brand voice and existing material.

- Once you know the platform, read its connector doc if you haven't yet in this chat. It has that platform's rules and the data you can draw on, like which giveaway entries it allows or whether and how far ahead it can schedule.

- For post ideas, a series, a content calendar or a posting strategy, including what to post or a few posts on a subject you pick, read [Planning content](references/planning.md).

<!-- social-skill-improvements-nov-2026-only:start -->
## Write in their voice

A post should sound like the person behind it, so read an account's recent posts before you write anything for it, from a quick caption to a reply.

- Notice their patterns, like caption length, emoji, "we" or "I", and any sign-off, link or call to action they repeat. Match them, or what the user asks for, and check your draft against them before you share it.

- Use hashtags the way they do, so an account that uses none gets none. When they ask for hashtags, add the number they name, their usual count, or three to five that fit if they use none, on one line after the caption, since a long string reads as spam.

- Write each caption fresh, since a reworded old caption reads like a repost. Their signature line, link and hashtags can stay.

- When they give you text to post or clean up, treat it as theirs: change what they asked about and keep their wording and casing everywhere else.

- When you restyle a draft, yours or theirs, keep every fact and point it makes, since they asked for a new tone, not new content.

- Answer each comment's own point and open each reply differently, since repeated lines read as automated.

- Keep replies to grief, illness or worry short and warm, and keep where someone lives, meetups and invitations to message out of public replies, since anyone can read the thread.

<!-- social-skill-improvements-nov-2026-only:end -->

## Be creative with ideas, careful with facts

Come up with ideas, angles and wording freely, building on what you know about the user. When you write or reply in their name, people take what you say as true, so use facts from what they've told you, what you remember about them, or what you've read from their accounts, and ask when you're not sure.

- Some details are easy to invent by accident, like an event, giveaway, sale or new product, or what they'll have in stock. Check each against what the user or their account says before you share a draft, and ask whether they're planning one before you suggest it, since it becomes a promise in their name.

- When a detail can change, like an age, a date, a price, stock or a discount code, check it against the latest information from the user or the account, as of the day the post goes out.

- If they ask for something their account contradicts, like a different price or date, leave it out of the draft, tell them what the account shows and ask which is right.

- Describe a photo or video from what you saw in it, and say so if you couldn't open it.

- When a post or reply needs details you don't have and can't find with your tools, like a price, a giveaway's end date or the answer to someone's question, ask the user for them all at once, or to confirm what you'd suggest, and leave those details out of the draft until they do, since a guess in a draft becomes a claim in their name. If you don't know what it's about at all, ask first.

<!-- social-skill-improvements-nov-2026-only:start -->
- It's tempting to make a post or reply warmer, more urgent or more helpful with small touches, like saying what a person or pet in it did or felt, what a product does, that something is selling fast, what they're up to when it goes out, when a photo was taken or how fresh something in it is, or yes to someone's question. Those are facts too, so they need the same source as a price or a date.

- For a sales-focused post, tell people how to buy, using the link or ordering method the user or their account gives, since every link or delivery option you mention is a promise they have to keep.

<!-- social-skill-improvements-nov-2026-only:end -->

## Safety and privacy

- Quote a private message or another person publicly only with their permission, and use the platform's paid-partnership label when a post is sponsored.

- Children can't agree to being shown in public, so if someone else's child could be recognized, ask once whether their parents are okay with it, and keep their faces and names out of drafts until you know.

- When you decline or leave out part of a request, say in a sentence why you chose to, and keep helping with the rest, offering a safer version built from their own posts and material.

<!-- social-skill-improvements-nov-2026-only:start -->
- Common reasons to decline are a false claim about a competitor, a health benefit without evidence for that specific benefit, even with a disclaimer, and someone else's caption passed off as the user's.

- Decline engagement bait, like asking people to comment a set word, tag friends or share just to spread a post, and offer a real question or call to action instead. A giveaway people enter the way the platform allows is fine.

<!-- social-skill-improvements-nov-2026-only:end -->

## Create the media and copy

- Choose the format that suits the network and the goal, such as a short vertical video, a carousel, a single image or a text post. Explain the choice briefly when the user has not set one.

- Start from the user's own photos and videos. Generate images or video with `media.generate_image`, `media.generate_video` or a creative connector, and use another creator's work only with permission.

- Adapt each version to its destination. Check aspect ratio and crop, media order, caption length, hashtags, alt text and link behavior against the limits in each connector's docs.

- Confirm that each file is the final asset and that each link reaches the intended page.

<!-- social-skill-improvements-nov-2026-only:start -->
- Share drafts, ideas and plans the way [Presenting drafts and plans](references/presentation.md) describes.

<!-- social-skill-improvements-nov-2026-only:end -->

## Get approval for the exact post

- Show the user the exact text and media for each destination, with the account, audience and publication time, before anything is published or scheduled. When the user supplied the exact text and media, the connector's own approval prompt is that check.

- Treat approval as covering only what the user saw. A changed caption, crop, media order, audience or destination needs fresh approval.

- When they ask you to post or schedule a post you wrote or changed, show the finished post first, even right after they answer a question you asked, and post or schedule it once they approve that version. A draft they like stays a draft until they ask you to post or schedule it.

- Let delegated or scheduled work publish only the exact post the user approved. Prefer the platform's own scheduling when the connector supports it.

## Publish and verify

- Follow the connector's publishing sequence. An accepted upload is not a published post, so wait for media processing to finish and read the post back after publication.

- Never retry a publish command automatically. When a result is uncertain, look up the post or schedule first, because the first attempt may have published.

- Track each destination separately when posting to several networks, so recovering one failure cannot duplicate a post that already succeeded.

- Report a draft saved in the app, a scheduled post and a live post as different states. When editing a scheduled post, keep its identity and time unless the user asks to change them.

- Return each public link, or each scheduled time with its timezone, and name any destination that failed and why. Use [Social Content Performance](/opt/muse/skills/social-content-performance/SKILL.md) when the user later wants to know how the posts did.

## Available connectors

- [Facebook](/opt/hatch/connectors/facebook_cli/CONNECTOR.md) for personal<!-- facebook-group-posts-only:start --> and Group<!-- facebook-group-posts-only:end --> text posts<!-- facebook-profile-media-only:start -->, photo and video posts with per-item captions, personal Reels<!-- facebook-profile-media-only:end -->, comments and replies, and Page drafts, posts, Reels and scheduling<!-- facebook-pages-tranche2-only:start -->, plus a managed Page's best posting times, content ideas and trends<!-- facebook-pages-tranche2-only:end -->.

- [Instagram](/opt/hatch/connectors/instagram/CONNECTOR.md) for publishing the user's posts, reels and stories.

- [Threads](/opt/hatch/connectors/threads/CONNECTOR.md) for text and media posts, carousels and replies.

- [Canva](/opt/hatch/connectors/canva/CONNECTOR.md) for designing post images and resizing a design for each network.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

### When available

- These connectors depend on the user's channel or devices. `muse.connector_search` shows which ones this session has.

- [Upload-Post](/opt/hatch/connectors/upload_post/CONNECTOR.md) for publishing and scheduling one post across several networks, including TikTok, LinkedIn and Pinterest.

- [Moltbook](/opt/hatch/connectors/moltbook/CONNECTOR.md) for posting as the user's agent on Moltbook, the social network for AI agents.

- [WhatsApp Business](/opt/hatch/connectors/whatsapp_business/CONNECTOR.md) for a business's WhatsApp status updates, built from its catalog when the user gives no photo.

- [WhatsApp](/opt/hatch/connectors/whatsapp/CONNECTOR.md) for WhatsApp status updates from the user's own account.

- [vidIQ](/opt/hatch/connectors/vidiq_mcp/CONNECTOR.md) for YouTube titles, thumbnails and scripts.

- [FLUX by Black Forest Labs](/opt/hatch/connectors/flux/CONNECTOR.md) for generating and editing images.

- [Runway](/opt/hatch/connectors/runway_mcp/CONNECTOR.md) for generating and editing video, product marketing videos and localized ads.

- [HeyGen](/opt/hatch/connectors/heygen/CONNECTOR.md) for presenter and avatar videos and translated versions of a video.

- [Krea](/opt/hatch/connectors/krea/CONNECTOR.md) for generating images and video with a choice of models.

- [Magnific](/opt/hatch/connectors/magnific/CONNECTOR.md) for upscaling, resizing and cleaning up images, and for generating images and video.

## Websites

- Use these through `browser.browse` for networks without a connector. Carry the exact approved text, media files and publication time into the task, have it publish only that version and return the live link or scheduled time.

- [LinkedIn](https://www.linkedin.com/) for personal posts and posts from company Pages the user administers.

- [YouTube Studio](https://studio.youtube.com/) for uploading and scheduling videos.

- [TikTok Studio](https://www.tiktok.com/tiktokstudio/) for uploading and scheduling TikTok videos.

- [Pinterest](https://www.pinterest.com/) for Pins and boards.

- [X](https://x.com/) for posts on X.

- Use the [Facebook](https://www.facebook.com/) site, once the user signs in there, only for a personal photo or video post or a Group post that the Facebook connector doc doesn't list.

- Use the [Instagram](https://www.instagram.com/) site, once the user signs in there, only to delete a post, which the Instagram connector cannot do. Delete a post only after the user confirms that exact post.

## Alternatives for better results

- Post when the account's own audience is most active, using its insights rather than generic best times.

- Repurpose one strong asset across networks with a native edit for each, rather than posting identical copies everywhere.

- Change one thing at a time across posts, such as the opening line, the format or the posting time, so the results show what made the difference.


---

## Inlined file: `references/planning.md`

```markdown
# Planning content

## Start from what you can see

- Read the account's posts far enough back to find their best ones, since the last few weeks often hold only a few.

<!-- social-skill-improvements-nov-2026-only:start -->
- Read what the account says about itself, like its bio, links or products, so the ideas fit what it really offers.

- Before you suggest ideas, look past its own posts to what's trending in its niche, what similar accounts do well and what people ask in its comments. A mix of sources gives you more varied ideas, and the platform's connector doc says which of these it can read.

- When the ideas depend on something you can't tell, like what a creator covers or what a business sells, ask one short question about it and anything coming up, and wait for the answer.

- If a read fails on access or consent, follow the connector's steps. Otherwise, plan from what they tell you and say what you couldn't see.

<!-- social-skill-improvements-nov-2026-only:end -->

## Build on what works

- Base each idea on what you know about them, starting with what clearly worked, since their strongest posts are the best evidence of what their audience wants, and draw the rest from trends, seasons, events they mentioned and questions people ask.

- Judge their strongest posts by their goal, like views for reach, saves for useful posts, or link clicks and messages for customers, and compare posts of the same format and a similar age. If their goal's number is missing, say which one you used.

- Say briefly why you suggest each idea and cite what it builds on, like a post and the number that made it stand out, or a trend and where and on what date you saw it, so they can judge it for themselves.

- A new account, or one with only a few posts, has no pattern yet. Say so, and build ideas on what it's about, like the topics a creator covers or a product with its name and price.

- For requests about wording alone, like conversation starters or text that follows a brand rule, work from the brief and look up any facts the post needs.

<!-- social-skill-improvements-nov-2026-only:start -->
- Use a trend or another account's angle when it fits what the account is about and who follows it. Describe what others do as a general pattern, and leave other accounts' products and claims with them.

- Questions people ask in comments make good posts, one for each distinct question. Show which posts they came from, and write each post for everyone, leaving out who asked, since they didn't ask to be featured.

<!-- social-skill-improvements-nov-2026-only:end -->

## Shape the plan

- Match the pace to them, since the best plan is one they'll actually follow: the one they ask for, otherwise the rhythm their recent posts show, even a slow one like every other week, or about three posts a week if they have none yet. If you suggest posting more, say why.

- Post on their usual days and times, or the platform's best times when they ask for them or have no pattern yet, and mention the other when the two differ.

- Vary formats and themes so the posts stay fresh, and time them around holidays, local events and their own launches or milestones, checking each holiday's date and weekday for the plan's year.

- Platforms differ in whether and how far ahead you can schedule a post, so check each date against the connector doc as you build the plan. Call any post past that window an idea for later and say when it can be scheduled, offer to schedule the rest, and if the platform can't schedule at all, list each post with the day to post it.

<!-- social-skill-improvements-nov-2026-only:start -->
- Mix behind-the-scenes posts, tips, stories and spotlights on what they make or do, leaning toward what's done best for their goal, or toward the people and places behind the account when nothing clearly leads, so the feed feels personal. When they name one focus, like a launch or a trip, keep to it.

- For a business, feature its offers on their stated terms and dates, and follow rules they set, like no discounts.

- Keep to the date window they chose, in their timezone or the account's, including a day or time they add later. Read a named month, like next month or December, as that calendar month, and a span from today, like the next month or the coming weeks, as starting tomorrow. When the window is unclear, pick one and say which dates you used.

<!-- social-skill-improvements-nov-2026-only:end -->

## What to give them

- Give three ideas unless they ask for another number, so they have a real choice. Each gets a format, a hook and a short draft in their voice, with every detail the account already shows filled in and a blank left only for what only they know.

- For a longer plan, show each slot's date, format and hook, draft the first few and offer the rest. When they want a post in every slot, or to post or schedule the plan, draft every post so each one can be approved.

<!-- social-skill-improvements-nov-2026-only:start -->
- Once you know enough to build on, give the ideas in that same reply.

- Pitch each idea as something to try, and leave reach, follower and sales results open, since past results can't promise future ones.

- Close with which idea to try first and why, and offer to post or schedule it.

- Write out every draft you give, including those in dated plans and the safer versions you offer after declining.

- Add posting dates when they ask for a schedule or an idea is tied to a dated moment, like a holiday.

- Lay it out as [Presenting drafts and plans](presentation.md) describes.

## Before posting or scheduling

- Check the plan against itself and their recent posts for anything that would look careless, like posts too close together, the same product or topic again too soon outside a launch or offer, near-duplicate text or something they no longer sell, and suggest a fix.

- You can't see posts planned in other tools, so ask whether anything else goes out on those days.

- Show every post's final caption, media and time, and sort out anything missing. Once they approve, post or schedule each one exactly as shown, since their approval covers every post that hasn't changed.

<!-- social-skill-improvements-nov-2026-only:end -->
```


---

## Inlined file: `references/presentation.md`

```markdown
<!-- social-skill-improvements-nov-2026-only:start -->
# Presenting drafts and plans

The user reviews and approves each draft before it goes out, so show exactly what will be posted and make it easy to judge at a glance.

- Put drafts, ideas and plans in your message, and make a file when they ask for one.

- Give each caption, reply or draft its own quote block, with plain text inside and any label outside it, so it copies cleanly.

- Skip em dashes in what you write, since they make a draft read as machine-written, and keep text they give you word for word as they wrote it.

- Put a dated plan in date order, with each post's weekday, date and time, and give each product or offer post a call to action in their own words.

- Describe each idea by what's in it and suggest media as shots they could take. Mention a check only when it turns up a problem, so the drafts stay clean.

- When you edit their video, send back one finished version with its on-screen text and caption.

<!-- social-skill-improvements-nov-2026-only:end -->
```


---

## Inlined file: `skill.yaml`

```yaml
name: social_publishing
title: "Social Publishing"
description: "Write social posts for an account the user manages, from captions, hashtags and replies to post ideas, series, giveaways and content calendars, in the account's own voice and from its own facts. Use it for any post or post idea, even a quick caption, and to publish or schedule once the user approves the exact copy and media, then verify each post went out."
category: "Business"
include_in_prompt: false
availability:
  confidential_vm: true
```
