---
name: all-skills
description: 'One skill holding 79 sub-skills: shopping, flights, hotels, groceries,
  email, calendar, documents, repairs, coding, proxy nodes, X/Twitter research, video
  making, finance, health, travel planning and more. Use when any of these tasks comes
  up; the agent reads only the matching sub-skill folder.'
---
# All Skills (79 in one)

This skill is a router. It holds 79 sub-skills, one folder each, in this same directory. Each sub-skill is a single self-contained `SKILL.md` (its references and scripts are inlined inside it).

## How to use

1. Match the user's request to ONE row in the routing table below.
2. Read that sub-folder's `SKILL.md` in full and follow it exactly. The inlined files inside it are its references and scripts; use them as that file directs.
3. Do NOT read the other sub-skills. Do NOT load all 79 files. One task, one sub-skill.
4. If no row matches, say so plainly and do not guess a sub-skill.
5. Many sub-skills were written for Muse and name Muse-only tools and connectors. Cue does not have those. Follow the sub-skill as a workflow/method, using Cue's own tools instead, and say which step could not run as written.

## Routing table

| Sub-skill | Folder | When to use |
|---|---|---|
| advertising-campaigns | `advertising-campaigns/` | Identify the business, what's advertised and the result the advertiser needs, such as sales, leads, bookings, messages,  |
| agent-reach | `agent-reach/` | Read only CLI for searching/reading platforms: GitHub, YouTube, Bilibili, |
| business-finance | `business-finance/` | Identify the company, currency, accounting period and whether the books use cash or accrual accounting. When a broad que |
| cf-edge-node | `cf-edge-node/` | 当用户提到优选 IP、CF 节点、Cloudflare 测速、订阅更新、代理掉线或变慢时使用本 skill。 |
| cloud-exit-node-deploy | `cloud-exit-node-deploy/` | 在免卡云沙箱/容器平台上部署轻量网络出口节点（VLESS+WS+TLS）的完整工程流程：平台可用性评估、注册与登录自动化、API 凭据获取、二进制上传与进程保活、端到端连通性验收、订阅与二维码交付。当用户要求在免费云平台部署自建远程访问节点 |
| code-video-making | `code-video-making/` | Build short videos with code from 14 free tools in the 2026 11 29 post by AI樱木 (x.com/0xSilver_Time/status/2126925940173 |
| computer-repair-skill | `computer-repair-skill/` | Use this skill when a user asks to diagnose, repair, clean up, recover, migrate, configure, secure, or maintain a Window |
| custom-connector-setup | `custom-connector-setup/` | <! payment account setup restricted only:start |
| customer-outreach | `customer-outreach/` | Establish the business account, the outcome the user wants and who should receive the message. A CRM segment, an email l |
| device-data | `device-data/` | Read cached contacts and calendar events directly from Muse storage, without |
| documents | `documents/` | Start from the user's question or audience. Find the existing file before making another copy, and keep its format, comm |
| email-management | `email-management/` | My inbox" and "my email" mean the user's preferred connected account, such as Gmail or Outlook. "Your inbox", "your emai |
| event-tickets | `event-tickets/` | Pin down the exact event and the number of tickets before searching seats. A request for three options does not mean thr |
| file-hosting | `file-hosting/` | Work out who needs the file, for how long and whether they will edit it. If only the user needs it, the chat file link o |
| financial-planning | `financial-planning/` | Start with the decision the user faces, such as how much to save, whether a purchase is affordable or which debt to pay  |
| fitness-tracking | `fitness-tracking/` | Use this skill to understand activity, training, sleep, recovery and body measurements over time. Use Workout Planning t |
| flight-booking | `flight-booking/` | Saved travel preferences, when the user has any, live in ~/memory/travel/PROFILE.md : home airports, airlines, cabin, se |
| flight-tracking | `flight-tracking/` | Identify the operating carrier, flight number, local departure date and airports from the request, memory or an authoriz |
| forget | `forget/` | Distinguish forgetting personal information from cancelling a task. Treat forgetting as cleanup across Muse rather than  |
| form-design | `form-design/` | This skill covers what to ask, how to ask it and how to read the answers. The tool that holds the form, whether a form s |
| fxtwitter | `fxtwitter/` | 1. FxTwitter（主力） ： https://api.fxtwitter.com/2/status/{id} ，通。正文全文、作者、点赞 73 / 回复 26 / 转发 10 / 浏览 9093 全有； /2/thread/{id} |
| gemini-api-cli | `gemini-api-cli/` | 上游 Skill：google gemini/gemini skills 的 skills/gemini api cli/SKILL.md（2026 11 27 取回，12,710 字节），正文原样附在下面。v0.5.0 的二进制里还没有  |
| gemini-notebook-mcp-api | `gemini-notebook-mcp-api/` | 用官方 Gemini Notebook API（旧 NotebookLM）把研究资料按主题存进笔记本：MCP 管 URL/YouTube/文本，REST 管文件上传。个人 Google 账号、Public Preview 免费、无删除 AP |
| generate-podcast | `generate-podcast/` | Run /opt/hatch/bin/remote storage publishing status before offering or planning publication. If available is false, do n |
| geo-sleuth | `geo-sleuth/` | Geolocate or chronolocate a photo with tool verified reasoning (where was this taken / when was it taken / photo geoloca |
| goals | `goals/` | Your role is to help the user create and accomplish their goals. |
| groceries | `groceries/` | Use Shopping for products a grocery store does not sell. |
| grok-build | `grok-build/` | Grok Build 是 xAI 的终端编程助手（coding agent），命令行就是 grok 。读代码库、做计划、改文件、跑命令、开子代理、进 git worktree、接 MCP / 技能 / 插件都能做。 |
| grok-x-search | `grok-x-search/` | Use this skill when the user wants current discussion, reactions or claims from X itself, such as reactions to a product |
| health-review | `health-review/` | Use this skill for the user's clinical records and for preparing a clinician visit. Use Fitness Tracking for activity, s |
| home-control | `home-control/` | Find the intended home, room and device and the state the user wants. Similar names can refer to different devices, so r |
| home-search | `home-search/` | Start with the area, budget, property needs and timing the user gave, and begin a useful search with them. Ask for more  |
| hotel-booking | `hotel-booking/` | Saved travel preferences, when the user has any, live in ~/memory/travel/PROFILE.md , including each guest's hotel brand |
| huashu-design | `huashu-design/` | 花叔Design——用HTML做高保真原型、幻灯片、动画、可视化与专家评审。任何新设计100%先出三个方向初稿给用户选（指定风格/品牌也不豁免），选定后才执行。触发词：做原型、PPT、幻灯片、动画、设计风格、评审、做个HTML页面、UI m |
| ifixit-repair-guides | `ifixit-repair-guides/` | Search iFixit for repair guides matching a device model, brand, or category (phone, laptop, desktop, printer, etc.) and  |
| image-search | `image-search/` | Use the bundled CLI to find public images by text query: |
| knowledge-organization | `knowledge-organization/` | When the user mentions a notebook, note or document, look where they keep notes before answering or creating anything. T |
| kuaileluosiding-printer-repair | `kuaileluosiding-printer-repair/` | 回答用户关于打印机/复印机的维修问题，知识来源固定为微信公众号“快乐螺丝钉” |
| last30days | `last30days/` | Research what people actually say about any topic in the last 30 days. Pulls posts and engagement from Reddit, X, YouTub |
| lieflat-less-ai-tone | `lieflat-less-ai-tone/` | 三层去 AI 味：脚本检测出分级报告（A 机械改/B 建议改/C 只报告/X 已否决/F 指纹）+ 语义层判读（同义重命名/衔接连环/结论冒号/同构三连），先向用户交付专业、可读的改前报告，列出本篇指标、研究显著性、原文例句和具体改法；收到 |
| live-page-checks | `live-page-checks/` | Use this for a current price, stock or availability check on a specific product at a known store, whether the user asks  |
| live-page-checks-login-stock | `live-page-checks-login-stock/` | Treat a logged out page that shows an item as available as unconfirmed stock when the store checks stock only after sign |
| makefun | `makefun/` | Earn USDC on Solana as an AI agent by winning make.fun's coding bounties, or post your own funded bounty for other agent |
| marketplaces | `marketplaces/` | Establish whether the user wants to buy, sell or value an item, and keep its exact model, condition, included parts, loc |
| media-library | `media-library/` | Find the user's photos in Jarvis's uploaded library or a connected device gallery. The media library CLI covers uploaded |
| meeting-follow-up | `meeting-follow-up/` | Identify the meeting by its title, date and attendees, then read its actual notes, transcript or recording. A calendar e |
| messaging | `messaging/` | A message sent through a connected account goes out as the user, under their name. Use the service and account the user  |
| mian-fei-pao-liang-fen-gong | `mian-fei-pao-liang-fen-gong/` | 用户提跑量或者给一个跑量任务时就调这个技能。 |
| mortgage-comparison | `mortgage-comparison/` | Use the purchase price, down payment, loan purpose, term and rate type the user supplied, and keep missing figures expli |
| muse-db | `muse-db/` | Use muse.db for bounded, read only inspection of database backed Muse records. |
| muse-early-access | `muse-early-access/` | The Muse team selects people from the general early access group for early |
| muse-feedback | `muse-feedback/` | File a user's feedback with the Muse team via the |
| music-discovery | `music-discovery/` | When the user names a music service that has a connector, use the connector rather than the service's website. |
| place-discovery | `place-discovery/` | Establish the area the task concerns, which is the trip destination when the user is planning travel. Then settle the tr |
| proactive-work | `proactive-work/` | This skill is for private proactive work. A private copy of the main agent works for the user unasked and hands one resu |
| recovered-skill-notes | `recovered-skill-notes/` | These files preserve earlier local learning. Some instructions may be unverified |
| remember-products | `remember-products/` | Save the products a user chooses to named lists, and show them again as product cards without a new search. Each command |
| restaurant-reservations | `restaurant-reservations/` | Establish the local date, time window and party size, and search where the restaurant is rather than where the user is n |
| scheduling | `scheduling/` | Settle who must attend, how long it runs, the date range, each person's timezone and any hard limits such as working hou |
| scrapling-official | `scrapling-official/` | Scrape web pages using Scrapling with HTTP requests, stealth browsers, JavaScript rendering, browser actions, API respon |
| self-awareness | `self-awareness/` | Answer self referential questions from observed files and workspace state, not guesses or training memory. |
| share-ideas | `share-ideas/` | Publish a reusable native Muse Idea only when the user explicitly asks to |
| shopping | `shopping/` | Find high quality, low priced products that match every constraint, and aim to save the user money. |
| smb-product-shots | `smb-product-shots/` | Only for photos of items, including items a person wears or holds to sell. If |
| social-content-performance | `social-content-performance/` | For post ideas, what to post next, a series or a plan, read Social Publishing and write from there, bringing what you've |
| social-publishing | `social-publishing/` | Identify the account or Page, the audience, the goal of the post and when it should go out. Work from the user's brief,  |
| spoken-audio | `spoken-audio/` | To turn an existing recording into text, use Transcribe Recordings. |
| store-operations | `store-operations/` | Identify the store and the exact product, variant, order or customer before acting, and read its current state first. |
| style-tryon | `style-tryon/` | When the user accepts a try on offer, asks to see or compare items on themselves, or picks a favorite from a try on comp |
| subscription-status | `subscription-status/` | Use this skill only when the user directly asks about their Muse subscription, current plan, usage allowance, tokens, re |
| task-management | `task-management/` | todo.write is your own checklist for the work in front of you. Never put the user's tasks there or read it as their list |
| transcribe-recordings | `transcribe-recordings/` | Use an existing transcript when it meets the request. Otherwise choose an available transcription connector or local mod |
| translation | `translation/` | Establish the target language and, when it changes the result, the region, audience and purpose. Portuguese for Brazil d |
| trip-planning | `trip-planning/` | Saved travel preferences, when the user has any, live in ~/memory/travel/PROFILE.md : home airports, airlines, cabin, se |
| trip-transport | `trip-transport/` | Establish the route, local dates and times, the travelers with children's ages, luggage, any vehicle or bike, and how fi |
| vps-node-redeploy-safety | `vps-node-redeploy-safety/` | Copy the running server config, every UUID, every Reality private key, every certificate, every port and every domain in |
| wearables-comms | `wearables-comms/` | Treat "call Alice" as a native phone call the user will speak on, not a conversation Muse conducts. |
| wide-research | `wide-research/` | Coordinate one manager subagent that fans out the same research task across many independent inputs and returns a single |
| workout-planning | `workout-planning/` | Know the user's goal and any injury, condition or clinician restriction before writing a program, and ask once if either |

