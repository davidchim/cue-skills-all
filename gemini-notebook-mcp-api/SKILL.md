---
name: gemini-notebook-mcp-api
description: 用官方 Gemini Notebook API（旧 NotebookLM）把研究资料按主题存进笔记本：MCP 管 URL/YouTube/文本，REST
  管文件上传。个人 Google 账号、Public Preview 免费、无删除 API、不能提问/生成。
---
# Gemini Notebook MCP × API 活用技能

来源：用户 2026-11-30 发的 SKILL CARD COLLECTION No.010（6 张，日文），Rio 2026-11-30 按卡面转录并用 Google 官方文档补齐了卡面没给的端点。官方文档核对日 2026-11-30。

## 能做什么 / 不能做什么

能：
- MCP：建笔记本、查、列、改名，加来源（Web 页、YouTube、文本、Markdown），查来源状态
- REST：上面全部 + 文件直接上传（2026-11-20 新增）
- 两路并用：同一笔记本混装 URL（MCP）+ 文件（REST），按主题分笔记本，做成「资料的保管库」

不能（API 里没有，画面侧做）：
- 提问、生成（音频解说等）、删除。无删除 API：笔记本和来源建了就删不掉，测试投入务必用验证用笔记本，投前先确认内容。

## 前提（步骤 0）

- 只限个人 Google 账号，Workspace 账号 403（`WORKSPACE_ACCOUNT_NOT_SUPPORTED`）。
- Public Preview（2026 年 11 月初起），免费，规格可能变。
- 首次用先在浏览器到 notebook.google.com 用该账号登录 1 次；没登录过的账号 API 会报「账号找不到」（404）。

## 端点（卡面没写，官方文档补的）

| 项 | 值 |
|---|---|
| MCP 服务器 | `https://notebook.googleapis.com/mcp`（Streamable HTTP） |
| REST | `https://notebook.googleapis.com/v1` |
| 文件上传 | `POST https://notebook.googleapis.com/upload/v1/{notebook}/sources:upload?uploadType=media` |
| OAuth scope | `https://www.googleapis.com/auth/notebook`（仅 1 个） |
| 认证头 | `Authorization: Bearer <access_token>`；用 ADC 时另加 `x-goog-user-project: <PROJECT_ID>` |
| MCP 工具 | 7 个：`create_notebook` / `get_notebook` / `list_notebooks` / `update_notebook` / `create_source` / `get_source` / `list_sources` |
| REST 方法 | 上面 7 个对应方法 + `UploadSource`（共 8 个） |

## 步骤 1：Google Cloud 做 OAuth 准备（用户本人做）

1. 建 Google Cloud 项目，启用 Gemini Notebook API（`gcloud services enable notebook.googleapis.com`）。
2. 建 OAuth 同意画面，从「添加或移除 scope」登记 `https://www.googleapis.com/auth/notebook`。
3. 同意画面的测试用户里加上要用的 Google 账号（忘了会认证被弹回）。
4. 建 OAuth 客户端（桌面应用）。
5. 授权拿到 refresh token，安全保管。

注意点（卡面实测）：
- gcloud 的 ADC 经由这 scope 会被 Google 拦下（实测），要用自建 OAuth 客户端授权，不要走 ADC。
- client secret / token 绝不贴聊天、不留明文，放权限 600 的文件。
- 用法：refresh token 换 access token，MCP 和 REST 都在头里带 `Authorization: Bearer <access_token>`。

## 步骤 2：MCP 操作笔记本

1. 连 MCP 服务器（认证用步骤 1 的 access token 走 Bearer 头），确认工具一览是 7 个。
2. 找主题相符的已有笔记本，没有就新建。
3. 加之前先查重：同一 URL 是否已在里面。
4. 加来源，确认状态到 ACTIVE 为止。

可加：Web 页、YouTube、文本、Markdown。MCP 不能传文件。

## 步骤 3：REST 传文件

对应格式（全实测过）：PDF / DOCX / PPTX / ODT / EPUB / RTF / HWP / CSV / 文本 / Markdown / 音频 / 图像（视频仅 3GPP 系）。

步骤：
1. 先判格式。不对应就不发，给转换替代方案。
2. 先确认上限：1 文件 200MiB、50 万词以内；开始每分钟 20 件；每笔记本来源数上限 Free 50 / Plus 100 / Pro 300 / Ultra 600。文件大小本地量，当前来源数用 `list_sources` 数了再比。
3. 上传（认证同步骤 1 Bearer 头），确认来源 state 到 ACTIVE 为止。

注意点：
- 导入是非同步：PROCESSING 时绝不报「已入」，看来源的 state 字段，必须等到 ACTIVE 或 FAILED。
- Google Drive 的 URL 不能加为来源。URL 能加的只有 Web 页和 YouTube。
- Excel（xlsx）官方对象外，发了报 400（实测），先转 PDF 或 CSV。
- 音频前提是「发话的文字转写」：无发话的音频（无音、BGM 只有）受理后转写错误（错误码 13）变 FAILED（实测）。
- 3GPP 视频也必须有音轨，只有画面的文件会被判成音频（audio/*），转写错误 FAILED（实测）。

## 步骤 4：并用型「资料的保管库」

1. 研究结果（URL、视频、文件）按主题分到各笔记本。
2. URL 走 MCP、文件走 REST，全件状态对齐后，给持有人（用户）一览报告。
3. 提问、音频解说等生成在 notebook.google.com 画面侧做（API 里没有）。

## 守则

- 无删除 API：测试笔记本、误删的机密来源都删不掉，测试投入集中到验证用笔记本，投前必确认内容。测试笔记本取名要带前提，如 `TEST_删除不可`。
- 个人信息、机密信息只投用户指定的。
- 来源数上限按套餐（数值见步骤 3），超上限时举动未确认，接近上限的笔记本不要大批量投。

## 联调测试（建 Skill 后做 1 次）

建 1 个笔记本（名如 `TEST_删除不可`），加 URL 1 件 + 文件（PDF 等）1 件，两件都到 ACTIVE 才算通，报结果。做不到的（提问、生成、删除）切为画面侧作业说明。

## 本机状态

- Skill 已建（2026-11-30），未联调。
- 联调卡在用户本人 3 步：① notebook.google.com 登录 1 次 ② Cloud 项目 + 启用 API + OAuth 客户端（桌面应用）+ 测试用户 ③ 授权出 refresh token（安全存 600 文件，不发聊天）。这 3 步 Rio 不能代做。
- 免费、不绑卡。已有免费 Gemini key（custom.gemini，AI Studio 的）不能直接当这个用：这个 API 不接受 API key，只接受上面 scope 的 OAuth Bearer token。
