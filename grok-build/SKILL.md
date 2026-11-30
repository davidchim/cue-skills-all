---
name: grok-build
description: Grok Build 是 xAI 的终端编程助手（coding agent），命令行就是 grok 。读代码库、做计划、改文件、跑命令、开子代理、进
  git worktree、接 MCP / 技能 / 插件都能做。
---
# Grok Build — xAI 终端编程助手

## 是什么

- Grok Build 是 xAI 的终端编程助手（coding agent），命令行就是 `grok`。读代码库、做计划、改文件、跑命令、开子代理、进 git worktree、接 MCP / 技能 / 插件都能做。
- 官方名 Grok Build，别跟网上同名的 grok-cli（superagent-ai 那个）混淆。
- 三种用法：交互式全屏 TUI（`grok`）、无头脚本（`grok -p "..."`）、Agent 模式给外部程序集成（`grok agent stdio`，ACP 协议）。
- 本地权威文档在 `~/.grok/docs/user-guide/`（01-getting-started 到 28-moving-from-rhai-workflows），拿不准先翻这里，再看 `grok --help` / `grok <命令> --help`，以本机装的版本为准。

## 本机现状（2026-11-18 实测）

- 已装 `grok 1.0.77`，在 `~/.grok/bin/grok`。shell 里用先加 PATH：
  `export PATH="$HOME/.grok/bin:$PATH"`
- 默认模型 `grok-4.7`（`grok models` 列出的唯一可用模型）。
- **登录已掉**：2026-11-18 `grok models` 报 `You are not authenticated`。此前 2026-11-16 是 imdvchim@gmail.com 登录态。2026-11-18 22:20 再验仍未登录。需要用户本人重新登录后才能用，登录前别假装能跑。

## 安装 / 升级

```bash
curl -fsSL https://x.ai/cli/install.sh | bash   # 先读一遍脚本，确认只写用户 home 目录再跑
grok --version
grok update
```

## 登录

- 首选浏览器登录（本机能开浏览器时）：`grok login` 或 `grok login --oauth`。
- 无头 / 远程环境用 device-code：`grok login --device-auth`（别名 `--device-code`），后台跑，码会过期——用户在场、准备好扫码 / 输码时再启动，把 URL 和码给用户，让用户在他自己设备上登。
- 也可以用 API key 走无头：设 `XAI_API_KEY` 环境变量（按需另付费，与订阅分开计费）。
- 绝不问、绝不收、绝不输用户的 X 密码或一次性码；绝不读、绝不打印 `~/.grok/auth.json`。
- 登录前先验：`grok models` —— 登录态会打印 “You are logged in with grok.com” 和可用模型；未登录打印 “You are not authenticated”，搜 / 干活都会失败。

## 三种跑法

### 交互 TUI

```bash
grok            # 当前目录开全屏 TUI
```

常用斜杠命令（全表见 `~/.grok/docs/user-guide/04-slash-commands.md`）：

- `/model <名字>` 换模型，如 `/model grok-4.7`；`/plan [描述]` 进计划模式，先出计划、批了再动手；`/view-plan` 看当前计划
- `/compact` 压缩上下文；`/usage` 看用量 / 计费；`/new`、`/resume` 开新 / 续会话；`/rewind` 回到 earlier turn
- `/skills`、`/plugins`、`/mcps` 开扩展页；`/goal <目标>` 给长活定一个可验收的终点

### 无头（脚本 / 自动化，Rio 平时用的形态）

```bash
export PATH="$HOME/.grok/bin:$PATH"
grok --no-subagents --max-turns 6 --reasoning-effort low --always-approve -p "<任务>"
```

- `-p` / `--single`：单次 prompt，跑完打印结果退出。
- `--always-approve`：无头跑必须加，否则工具调用要审批、无头批不了会卡住。
- `--output-format json` / `--json-schema <schema>`：要结构化输出时用；`streaming-json` 给流式。
- `-m <模型>` 指定模型；`--reasoning-effort low` 省用量。
- `--cwd <目录>` 指定工作目录；`--add-dir <目录>` 再加一个目录。
- 写 prompt 要写清：目标、目录、禁做什么、要什么格式的产出、找不到就直说找不到别编。

### Agent 模式

```bash
grok agent stdio     # 给 IDE / 外部程序集成，ACP 协议
grok agent headless  # 经 Grok WebSocket relay 无头跑
grok agent serve     # 起 WebSocket 服务
```

## 会话 / 恢复

- `grok sessions` 列会话；`grok -r [<会话ID或标题>]` / `grok --continue` 续最近的会话；`grok export` 导出会话记录为 Markdown。
- 长活结果值得留的，存一份到 workspace，免得会话丢了没处找。

## 扩展：技能 / 插件 / MCP / 子代理

- 兼容 Anthropic Skills 格式，Claude Code 的技能基本能直接用。
- `grok plugin list/install/uninstall/update/enable/disable` 管插件；`grok mcp list/add/remove/doctor` 管 MCP 服务。
- 子代理默认开着；无头简单活加 `--no-subagents` 省用量；`--agent <名字或定义文件>` 用自定义 agent profile。
- 项目规则放 `AGENTS.md`，Grok 会当项目级系统提示读。
- 沙箱：`--sandbox <profile>` 做文件系统 / 网络隔离；不确定的外部操作先开沙箱。

## 费用与用量

- 走用户的 Grok 订阅用量池（SuperGrok / X Premium+ 一类），或单独计费的 `XAI_API_KEY`。不是免费的。
- 省着用：任务一次说清、范围收窄、`--reasoning-effort low`、简单活 `--no-subagents`、别反复重跑同一搜索。
- `grok usage` 在本机报 “can't show your plan's usage here yet”，用量进 TUI 里用 `/usage` 看。

## X 搜索（x_search）—— 已知坑

- 专门搜 X 讨论的走 `grok_x_search` 技能（已装的窄技能），它就是本技能的 X 搜索分工。
- 无头跑 x_search 必须加 `--always-approve`，否则报 “permission required ... headless run cannot ask for approval”。
- **实测结论（2026-11-16，Grok 1.0.77，imdvchim@gmail.com）：原生 x_search 在这个号上不出结果——号被封只读很可能就是原因。别再烧用量反复试。**
- 替代路线：读用户发来的单条帖子走 `fxtwitter` 技能（免登录、免费）；搜 X 讨论走 `grok_x_search` 技能里的备用路线。

## 对 chim 的硬边界

- 只读：绝不发帖、回复、点赞、转发、关注。用户的 X 号 @imdvchim 已被封、永久只读，这条是红线，prompt 里也要明文禁掉这些写操作。
- 登录 / 2FA 由用户本人做；订阅 / 付费 / 绑卡先问用户。

## 排障

- `grok models` 报未登录 → 按上面重新登录。
- 无头卡住不动 → 检查是不是缺 `--always-approve`，或登录掉了。
- 命令行为怪 → `grok --help` / `grok <命令> --help` 看本机版本的实际参数，别信网上旧版文章。
- `grok doctor` 检查终端、剪贴板、颜色支持。


---

## Inlined file: `skill.yaml`

```yaml
name: "grok-build"
title: "Grok Build CLI — xAI 终端编程助手"
description: "Use xAI's Grok Build terminal coding agent (the grok CLI) for coding, planning, editing, running commands, headless automation and ACP agent mode. Installed at ~/.grok/bin/grok, default model grok-4.7. Login is by the user; read-only on X — never post, reply, like, repost or follow."
category: "Work and knowledge"
include_in_prompt: false
```
