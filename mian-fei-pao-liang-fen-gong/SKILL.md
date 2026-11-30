---
name: mian-fei-pao-liang-fen-gong
description: 用户提跑量或者给一个跑量任务时就调这个技能。
---
# 免费跑量分工

用户提跑量或者给一个跑量任务时就调这个技能。

跑量活一律派免费模型干，Rio 只做拆解、编排和终审，成品先给用户审批，绝不自动对外发送或者发布。

## 版本（2026-11-27 01:42 定）

- 固定用 **OpenCode 1.19.3**，不要升 2.4.1：2.4.1（内嵌 Bun 1.4.4）启动时约四分之三的概率静默挂起，1.19.3（内嵌 Bun 1.3.14）连跑 5 次全通、每次约 6 秒。1.19.3 的发布在 `anomalyco/opencode` 仓库（不是 opencode-ai/opencode），装法是 v1 安装器：`curl -fsSL https://opencode.ai/install | bash -s -- --version 1.19.3 --no-modify-path`，走 CloudCone 代理跑。
- 2.4.1 二进制已备份在目标 hidden_files 的 `opencode-2.4.1.bak`（sha256 前 16 位 ec93043f18f8a6b4，与原文件一致），要恢复就 `cp` 回 `~/.opencode/bin/opencode`。
- 1.19.3 不用登录：`auth list` 显示 0 credentials 也能跑，Zen 免费额度按出口 IP 计。v2 的登录存在别处（不在 auth.json 里），不要动它。
- 1.19.3 自带的模型列表是旧的（还列着已下架的 Tidepool，没有 Seaglass 和 Jev），名单一律以官方页 + 连接器客户端为准，不要信它。
- 1.19.3 的 `run` 没有 `--standalone`，日志级别也没有 TRACE，用 DEBUG；命令见下面“跑模型”一节。

## 铁律

- 每次开跑前先重开官方页复查免费名单，不复查不许开跑。

- 只用当天名单里的模型，名单里没有适合的就停下告诉用户。

- 免费模型被下架或者调用失败就自动换名单内其他免费模型顶上，并在汇报里注明换了哪个。

- 名单内没有可用免费模型时停下问用户，不许自动改用付费模型。

- 中文写作优先 DeepSeek V4.1 Flash Free，只要它在当天名单里。

- Jev 1.13 Free 是结构化判断模型，只做判断不写正文，写作绝不派给它。

- Beam Free 不在中国提供，含港澳，中文任务别选它。

- 质量和限速以官方页为准，跑不动就如实报告，不许编造完成。

## 开跑前检查

- 用 `browser.open` 打开 opencode.ai/docs/zen/ 看 Pricing 表，只取 Input 和 Output 都标 Free 的行，再用连接器客户端核对一遍，两边不一致时以官方页为准。

- 确认隧道还活着，`muse.exec` 跑 `ss -tlnp | grep 18080` 能看到 127.0.0.2:18080 在监听，再用 `curl -s -x http://127.0.0.2:18080 https://ifconfig.me` 验出口是 103.7.139.139。

- 隧道自己会死：2026-11-27 观察到三次无故断开，寿命约 18 分钟、约 40 分钟各一次（另一次是 VM 重启），出口代理疑似会掐长连接。所以每次开跑前都必须按上一条验活，不能假设它还在。看门狗（定时巡检自动重建）还没搭，等用户定要不要装；autossh 本机没装。

- 隧道掉了就重建，命令是 `ssh -f -N -L 127.0.0.2:18080:127.0.0.1:18080 -i ~/.ssh/cloudcone_rio -o ProxyCommand="/home/hatch/workspace/system/proxy_ssh.py %h %p" -o UserKnownHostsFile=/home/hatch/.ssh/known_hosts -o ConnectTimeout=30 -o ExitOnForwardFailure=yes root@103.7.139.139`，重建后按上一条再验一遍。

- 隧道本地必须绑 127.0.0.2，不能绑 127.0.0.1，因为 NO_PROXY 里有 127.0.0.1，绑它会绕过代理。

- 如果 VPS 上 127.0.0.1:18080 的监听也没了，说明 Xray 的 HTTP 入口丢了，按连接器文档里的方法重加再重启 xr。

- 不用登录：1.19.3 跑 Zen 免费模型不需要账号，`auth list` 显示 0 credentials 是正常的，不要向用户要登录、也不要再查登录状态。

- 绝不再向用户要 API Key，凭据已经接通而且不可读回。

## 跑模型

- 在 /tmp 下建一个新目录当工作目录，跑完把日志存到目标 hidden_files 里，因为 /tmp 会被清空。

- 用下面这条命令跑，模型 ID 和提示词按任务换，超时 120 秒。注意 1.19.3 没有 `--standalone`，日志级别用 DEBUG（没有 TRACE）。

- `env -u ALL_PROXY -u all_proxy HTTP_PROXY=http://127.0.0.2:18080 HTTPS_PROXY=http://127.0.0.2:18080 http_proxy=http://127.0.0.2:18080 https_proxy=http://127.0.0.2:18080 timeout 120 /home/hatch/.opencode/bin/opencode run --log-level DEBUG --print-logs --format json --auto --model opencode/deepseek-v4.1-flash-free "提示词"`

- 必须走 CloudCone 出口，绝不能用本机默认代理跑，本机共享出口 IPv6 池的免费额度早就被别人烧完了。

- 免费额度是按出口 IP 计的，每天 00:00 UTC 重置，也就是北京时间 08:00。

- 挂起分两种，先看日志行数再定动作。**A 型（静默挂）**：日志只有 4–6 行，最后一行是子进程或 CLI 的 "cli starting"，之后 90–120 秒零输出、无会话。这是 2.4.1（Bun 1.4.4）的毛病，1.19.3 上已消失（2026-11-27 连跑 5 次全通，每次约 6 秒）；万一在 1.19.3 上又遇到，原样重试，最多三次，三次都挂就停下如实汇报。**B 型（重试挂）**：子进程正常启动、watcher 都订阅了、会话也建了，但模型调用报 `provider.transport` ECONNREFUSED 然后按 1.7 秒→30 秒递增退避重试到死。

- B 型是隧道死了：先停跑，按上面重建隧道并验活，再重试一次。不要对着死隧道盲重试，日志里重试再多次也不会通。

- 拿到 429 FreeUsageLimitError 说明当天额度用完了，记下 retryAfterMs 换算出的下次重置时间，再换一个名单内其他免费模型试一次。

- 换模型也 429 就停下，汇报重置时间，等用户定夺。

- 只有 step_finish 里 reason 是 stop 且 cost 是 0 才算真正拿到回复。

- 汇报里写清每步用了哪个模型，失败换过模型的要注明。

## 交付

- 每次跑量都要拆成小步，每步说清用的模型，全部跑完再终审。

- 成品先给用户审批，不自动对外发送或者发布。

- 1.19.3 的 `run` 自己会起本地服务，不用另开后台服务，也没有 `--standalone` 这个参数。

- 以下几点已验证：2026-11-26 走 CloudCone 出口 DeepSeek 回了你好，cost 0；本机共享出口连着三天一到接口就是 429；2026-11-27 按原文复查名单抓到 Tidepool Alpha Free 已下架，只剩 11 个。挂起排查（2026-11-27 01:01–01:27）结论：A 型静默挂是 opencode 2.4.1（Bun 1.4.4）自身的间歇毛病，约 25 次运行首次通过率约四分之一，磁盘、缓存、隧道、服务、残留进程、内存、工作目录、日志级别都已排除，常驻服务路径也一样挂；B 型重试挂是隧道死了，重建即解。隧道自己会死，寿命 18–40 分钟不等，开跑前必验。**降级已验证（2026-11-27 01:42）：1.19.3（Bun 1.3.14）连跑 5 次全通，每次约 6 秒，DeepSeek 回“你好”，reason stop，cost 0，无需登录。**

- 还没法定论：换模型能不能绕开 429，因为没在同一天同一 IP 上试过两个模型；A 型的根因只定到“2.4.1/Bun 1.4.4 的问题、降级即解”，是启动竞态还是 MLKEM 大握手被中间层丢弃，没法定论。

## Available connectors

- [OpenCode](~/workspace/custom-connectors/custom.opencode/CONNECTOR.md) for the API client, the free model list check, and the CloudCone egress setup.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.


---

## Inlined file: `skill.yaml`

```yaml
name: "mian-fei-pao-liang-fen-gong"
title: "免费跑量分工"
description: "用户提跑量时，用免费 OpenCode Zen 模型跑量活：Rio 拆解编排终审，免费模型干活，成品先给用户审批。"
category: "Work and knowledge"
include_in_prompt: true
```
