---
name: cloud-exit-node-deploy
description: 在免卡云沙箱/容器平台上部署轻量网络出口节点（VLESS+WS+TLS）的完整工程流程：平台可用性评估、注册与登录自动化、API 凭据获取、二进制上传与进程保活、端到端连通性验收、订阅与二维码交付。当用户要求在免费云平台部署自建远程访问节点、需要自动化完成平台注册与认证、需要从零打通某个平台的部署链路，或需要对已部署节点做端到端验收与交付时使用。
---
# 云出口节点部署

把"在某云平台上线一个自用网络出口节点"这件事拆成可验证的五步。每一步都有明确产出和验收口径，任何一步没过就不要宣称完成。

## 交付标准（缺一不算完成）

一个可用节点必须同时具备四项，缺任何一项都只能算"部署了"而不是"能用了"：

1. **分享链接**：`vless://<uuid>@<host>:443?encryption=none&security=tls&sni=<host>&fp=chrome&type=ws&host=<host>&path=%2Fws#<备注>`
2. **二维码**：690×690 PNG，手机客户端直接扫
3. **实测出口**：真实代理出网后拿到的公网 IP + 归属（国家/城市/ASN）
4. **限额说明**：该平台的时间上限、流量/并发限制、到期行为、失效后如何恢复

只有"进程起来了""端口在 LISTEN"不构成交付。

## 五步流程

### 第 1 步：平台评估

在动手注册之前，先用 5 分钟判断平台能不能承载。**评估顺序很重要，越早否决越省时间**：

| 检查项 | 判据 | 常见否决点 |
|---|---|---|
| 是否要绑卡 | 注册页/条款里搜 `credit_card`、`billing`、`payment method` | 免费档强制验卡 → 直接换 |
| 人机验证 | 注册/登录页是否有 Turnstile、reCAPTCHA、hCaptcha | 硬挑战无法自动过 → 换 |
| 部署自由度 | 能否上传并运行自有静态二进制 | 只接受 git push / 只跑指定 runtime → 看是否可绕过 |
| 公网访问方式 | 是否需要额外开关或 token | 默认关公网、需要 access token → 记录参数名 |
| 进程存活 | 命令返回后进程是否被杀 | 无 `setsid` 就死 → 部署时必须后台化 |
| 时长限制 | 单实例/session 最长多久 | 1 小时上限 → 只能做临时补充，不能当主力 |
| AUP 条款 | 搜 `proxy`、`vpn`、`tunnel`、`prohibited` | 明文禁止 → 不要尝试，会封号 |

详细平台矩阵（含已实测结论，避免重复踩坑）见 [references/platforms.md](references/platforms.md)。

### 第 2 步：认证自动化

目标：拿到一个能调用平台 API 的凭据（API Key / Token），且**不需要人工点击**。

按平台形态选路径：

- **有公开 API Key 页面** → 登录后进控制台创建，从网络响应里抓 key（比读页面 DOM 可靠）
- **Ory / Kratos 体系**（`/self-service/login`）→ 在浏览器页面上下文内 `fetch` 直接 POST，见 [references/auth-automation.md](references/auth-automation.md)
- **Firebase 体系** → `identitytoolkit` 的 `signInWithPassword` 换 idToken，注意该域名在部分网络环境不可达，需先自建可用出口
- **只有 OAuth 第三方登录** → 评估是否可接受；纯 Discord/Google OAuth 且无邮箱注册的，通常不值得投入

凭据到手后，**先用一个最轻的只读接口验证 header 名称**。同名概念在不同平台差别很大，例如：

- `Authorization: Bearer <api_key>` —— 有些平台只认 OAuth access token，传 API key 会报 invalid token
- `X-API-Key: <api_key>` —— 另一些平台只认这个

用错 header 会得到误导性的 401，浪费大量时间。验证方法：拿一个已知应返回 200 或空数组的列表接口试。

### 第 3 步：部署

最小可靠部署序列：

1. 创建实例/沙箱，**把所有 create-only 的网络开关一次配齐**（公网访问、端口白名单、Host 处理），因为这些参数建完就改不了，漏了只能重建
2. 上传二进制与配置（配置里 inbound 监听 `0.0.0.0`，不要 `127.0.0.1`）
3. `chmod +x` 后以 `setsid ... &` 方式后台启动，**同一条命令内 sleep 数秒再检查监听状态**
4. 用 `ss -tln` 或 `netstat -tln` 确认端口在 LISTEN，再取公网域名

配置模板见 [references/config-templates.md](references/config-templates.md)。

### 第 4 步：端到端验收

**必须走真实代理链路，不能在服务端 curl localhost 就算通过。**

1. 先在外部直连测试公网域名：返回 404/400 属正常（说明边缘层通了且转发到了服务）；返回 **403 且 body 提到 token** 说明公网访问没开
2. 本地起一个 xray 客户端（socks 入站 → vless+ws+tls 出站）
3. 通过该 socks 请求 `https://www.gstatic.com/generate_204`，**必须返回 204**
4. 通过该 socks 请求 IP 查询接口，核对出口 IP 与归属
5. 两项目都过才算验收通过

自动化验收脚本：[scripts/verify_node.py](scripts/verify_node.py)。用法：

```bash
python3 scripts/verify_node.py --host <host> --uuid <uuid> --xray /path/to/xray
```

脚本会自建临时客户端配置、起进程、跑两项检测、打印出口归属、最后清理进程。

### 第 5 步：交付

按"交付标准"四件套输出。二维码生成：

```bash
python3 scripts/gen_qr.py --url "<vless链接>" --out node.png
```

**交付时必须主动说明限额**，尤其是时间上限。如果平台单实例只能活 1 小时，要明确告诉用户这是临时节点，并给出两种选择：接受定时重建（域名会变，订阅文件与二维码需要跟着更新），或改用无时长限制的平台做主节点。

## 关键坑（都是实际踩过的）

| 现象 | 根因 | 处理 |
|---|---|---|
| 公网 403，body 含 `traffic access token` | 公网访问默认关闭 | 创建时传 `network={"allow_public_traffic": True}`（Python SDK）/ `network: {allowPublicTraffic: true}`（Node SDK）；**create-only，改不了只能重建** |
| 公网 403/404 反复 | 端口未在白名单 | 创建时一并声明 `https_ports` / `httpsPorts` |
| 命令返回后进程消失 | 前台进程随会话回收 | `setsid ./svc run -c cfg > log 2>&1 &`，并在同一命令内 sleep + 检查 |
| 客户端 accepted 连接但无后续 | 上游 WS 握手失败 | 先直连测域名；403 优先怀疑公网开关，000 怀疑 TLS/Host |
| `pkill -f "xray run"` 让当前 shell 退出 | 匹配到了自己所在命令行 | 改用 `killall xray`，或用精确 pid |
| 浏览器自动化填不进 React 输入框 | headless 下键盘事件无效 | 用 native setter + `dispatchEvent(new Event('input',{bubbles:true}))` |
| Chromium 下载极慢 | 官方源跨境 | 换 npmmirror 的 `chrome-for-testing` 镜像，速度可差三个数量级 |
| 页面内 fetch 报 CSRF 不匹配 | flow 与 cookie 不在同一会话 | 让浏览器从入口完整走一遍，不要用 curl 单独建 flow |

## 安全与边界

- 只使用用户自己注册的账号，不代替用户接受任何付费条款、不绑定任何支付方式
- 涉及费用、绑卡、实名认证时停下来交给用户决定
- 平台 AUP 明文禁止的网络用途，直接放弃该平台，不尝试绕过
- 用户凭据不写入 Skill 文件、不写日志、不在回复中回显

## 参考文件

- [references/platforms.md](references/platforms.md) —— 平台评估矩阵与已实测结论
- [references/auth-automation.md](references/auth-automation.md) —— 登录与 API 凭据自动化套路
- [references/config-templates.md](references/config-templates.md) —— 服务端/客户端配置模板
- [scripts/verify_node.py](scripts/verify_node.py) —— 端到端验收
- [scripts/gen_qr.py](scripts/gen_qr.py) —— 二维码生成


---

## Inlined file: `references/auth-automation.md`

```markdown
# 登录与凭据自动化

目标：在无人点击的前提下拿到平台 API 凭据。

## 通用顺序

1. **先找 API Key 页面**：多数平台在控制台有 "API Keys" 页，登录后创建即可
2. **再找可直接调用的登录 API**：Ory/Kratos、Firebase、自研 `/api/auth/*`
3. **最后才用浏览器点 UI**：UI 自动化最脆弱，作为兜底

## Ory Kratos / Hydra 体系

特征：`/self-service/login/browser`、`/self-service/login?flow=`、`sessions/whoami`。

要点：

- 不要用 curl 单独建 flow 再让浏览器提交，会 CSRF 不匹配
- 正确做法：**让浏览器自己走一遍入口**（带完整 OAuth 参数），拿到 flow id 与 csrf，然后在页面上下文内 fetch 提交

```js
// 浏览器页面上下文内执行
const r = await fetch(`/self-service/login?flow=${fid}`, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Accept': 'application/json',
    'X-CSRF-Token': csrf,
  },
  body: JSON.stringify({
    method: 'password',
    identifier: EMAIL,
    password: PASSWORD,
    csrf_token: csrf,
  }),
});
```

- 密码阶段返回 **422 `browser_location_change_required`** 属于成功信号，`error.reason` 里通常带完整跳转 URL，直接 `page.goto(该URL)` 即可完成 OAuth 落地
- `aal=aal2` 会要求第二因素，账号未配置时返回 "No authentication methods are available"，不要带这个参数

## 从网络响应里抓凭据

比读 DOM 可靠得多：监听 `page.on('response')`，匹配创建 key 的请求（常为 tRPC `?batch=1` 或 REST），直接取响应 JSON 里的 key 字段。

## 浏览器自动化要点（headless shell）

- 下载 Chromium 用镜像，别走官方源：`https://cdn.npmmirror.com/binaries/chrome-for-testing/<version>/linux64/chrome-headless-shell-linux64.zip`
- `page.type()` / `page.keyboard.type()` 在 headless shell 下常常输入值为空
- 填 React 受控组件用 native setter：

```js
const el = document.querySelector('input[name="name"]');
const set = Object.getOwnPropertyDescriptor(window.HTMLInputElement.prototype, 'value').set;
set.call(el, 'value');
el.dispatchEvent(new Event('input', { bubbles: true }));
el.dispatchEvent(new Event('change', { bubbles: true }));
```

- 点按钮优先 `page.evaluate(() => btn.click())`，比 `elementHandle.click()` 稳
- 跨域被重置时给浏览器加代理：`--proxy-server=socks5://127.0.0.1:PORT`

## API header 验证

拿到 key 后，先打一个只读列表接口确认 header 名：

| header | 适用 |
|---|---|
| `X-API-Key: <key>` | 平台自签 API key 的常见形式 |
| `Authorization: Bearer <token>` | OAuth2 access token；部分平台不接受 API key |

用错会得到 `Invalid auth provider token` 之类的误导性 401。判据：同一 key 换 header 后从 401 变 200。

## 凭据落地

- 只存在运行环境的临时文件或密钥管理里，不写进 Skill 文件、不写日志、不在对话里回显
- 记录 key 的作用域（scope），只申请完成任务所需的最小权限
```


---

## Inlined file: `references/config-templates.md`

```markdown
# 配置模板

## 服务端（云上实例内运行）

监听 `0.0.0.0`，端口与平台声明的一致；WS 路径固定 `/ws`，避免与其他服务冲突。

```json
{
  "log": { "loglevel": "warning" },
  "inbounds": [
    {
      "port": 8080,
      "listen": "0.0.0.0",
      "protocol": "vless",
      "settings": {
        "clients": [{ "id": "<UUID>" }],
        "decryption": "none"
      },
      "streamSettings": {
        "network": "ws",
        "wsSettings": { "path": "/ws" }
      }
    }
  ],
  "outbounds": [{ "protocol": "freedom", "settings": {} }]
}
```

平台侧通常以 443 对外提供 TLS 终止，实例内监听明文端口即可，不需要在实例内配置证书。

启动命令（进程必须脱离会话）：

```bash
chmod +x ./xray
(setsid ./xray run -c config.json > xray.log 2>&1 &)
sleep 5
(ss -tln 2>/dev/null || netstat -tln 2>/dev/null) | grep 8080 || echo NOPORT
```

## 客户端（本地验收用）

socks 入站 + vless/ws/tls 出站，`serverName` 与 `host` 都必须填平台分配的公网域名。

```json
{
  "log": { "loglevel": "warning" },
  "inbounds": [
    {
      "tag": "socks",
      "port": 10813,
      "listen": "127.0.0.1",
      "protocol": "socks",
      "settings": { "udp": false }
    }
  ],
  "outbounds": [
    {
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "<host>",
            "port": 443,
            "users": [{ "id": "<UUID>", "encryption": "none", "flow": "" }]
          }
        ]
      },
      "streamSettings": {
        "network": "ws",
        "security": "tls",
        "tlsSettings": { "serverName": "<host>", "fingerprint": "chrome" },
        "wsSettings": { "path": "/ws", "host": "<host>" }
      }
    }
  ]
}
```

注意：`wsSettings.host` 用顶层 `host` 字段，不要写成 `headers: {Host: ...}`（后者已废弃，会有告警）。

## 分享链接

```
vless://<UUID>@<host>:443?encryption=none&security=tls&sni=<host>&fp=chrome&type=ws&host=<host>&path=%2Fws#<备注>
```

`path` 必须 URL 编码为 `%2Fws`。
```


---

## Inlined file: `references/platforms.md`

```markdown
# 平台评估矩阵

按"能否在无人值守的情况下从零跑到可用节点"排序。结论来自实际探测，仅供快速否决，平台策略会变，用前先复核关键项。

## 可用

| 平台 | 形态 | 免卡 | 时长限制 | 公网访问 | 备注 |
|---|---|---|---|---|---|
| E2B（e2b.dev） | Firecracker 沙箱 | 是 | **单 session 上限 1 小时** | 创建时需 `allow_public_traffic=True` | Hobby 档一次性赠送额度，2vCPU/4GiB 约 $0.166/h；出口 Google Cloud；必须定时重建 |
| Unikraft Cloud | unikernel 实例 | 是 | 无（scale-to-zero 可休眠） | 自动分配域名 | 只跑 `kraftcloud/x86_64` 镜像；配额**按 metro 独立**（每 metro 2 live / 5 实例）；适合做长期主力 |

## 已否决

| 平台 | 否决原因 |
|---|---|
| Alwaysdata | 免费档强制验信用卡 |
| blitz.cloud | 注册页 Cloudflare Turnstile |
| Serv00 | reCAPTCHA + 直接 403 |
| ClawCloud Run | 域名不可达（连接超时） |
| Waifly | reCAPTCHA + 条款禁止网络转发用途 |
| Deployxa | 免费档 AUP 明文禁止代理/隧道类负载，上传时静态扫描拦截 |
| Pterodactyl 系面板 | 只支持 Discord OAuth 注册 |
| Hugging Face Spaces | Cloudflare challenge + 需登录态 |
| Back4App Containers | 控制台为 SPA + Google OAuth |
| Vercel / Zeabur / Sevalla / Choreo / Qovery | 只支持 git 部署或需 GitHub 授权，无法跑静态二进制 |
| Railway / Fly / Koyeb / Render / Northflank | 需 GitHub 授权或绑卡 |
| Modal / Beam / Replicate / Fal / Lightning | 需账号审核或绑卡，且不适合长连接 |
| Clever Cloud | 仅 git 部署 |

## 评估清单（新平台按此顺序过）

1. 注册页搜 `credit card`、`billing`、`verify` → 有强制验卡即否决
2. 注册页搜 `turnstile`、`recaptcha`、`hcaptcha`、`challenge` → 有人机挑战即降级
3. 条款搜 `proxy`、`vpn`、`tunnel`、`prohibited`、`restricted` → 明文禁止即否决
4. 文档确认能否上传并运行自有 linux/amd64 静态二进制
5. 文档确认公网访问是否需要额外开关/token，记录准确参数名
6. 文档确认单实例最长存活时间
7. 确认命令执行返回后进程是否保留（是否需要 setsid）

前 3 项任一项命中硬否决，直接换平台，不要试图绕过。
```


---

## Inlined file: `scripts/gen_qr.py`

```python
#!/usr/bin/env python3
"""生成 690x690 二维码 PNG，供手机客户端扫码导入节点。

用法：
    python3 gen_qr.py --url "vless://..." --out node.png
    python3 gen_qr.py --url-file link.txt --out node.png --size 690
"""
import argparse
import sys


def main():
    ap = argparse.ArgumentParser()
    g = ap.add_mutually_exclusive_group(required=True)
    g.add_argument("--url", help="要编码的链接")
    g.add_argument("--url-file", help="从文件读取链接")
    ap.add_argument("--out", required=True, help="输出 PNG 路径")
    ap.add_argument("--size", type=int, default=690)
    args = ap.parse_args()

    try:
        import qrcode
        from PIL import Image
    except ImportError:
        print("缺少依赖，请先执行: pip install qrcode pillow", file=sys.stderr)
        return 2

    url = args.url
    if args.url_file:
        with open(args.url_file) as f:
            url = f.read().strip()
    if not url:
        print("链接为空", file=sys.stderr)
        return 2

    qr = qrcode.QRCode(
        version=None,
        error_correction=qrcode.constants.ERROR_CORRECT_M,
        box_size=10,
        border=4,
    )
    qr.add_data(url)
    qr.make(fit=True)
    img = qr.make_image(fill_color="black", back_color="white").convert("RGB")
    img = img.resize((args.size, args.size), Image.NEAREST)
    img.save(args.out)
    print(f"saved: {args.out} ({args.size}x{args.size})")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```


---

## Inlined file: `scripts/verify_node.py`

```python
#!/usr/bin/env python3
"""端到端验收：本地起 xray 客户端，走真实代理链路检测连通性与出口。

用法：
    python3 verify_node.py --host <host> --uuid <uuid> --xray /path/to/xray
    python3 verify_node.py --host <host> --uuid <uuid> --xray ./xray --path /ws --port 443

通过判据：
    generate_204 返回 204，且能取到出口 IP。
退出码：0 通过，1 失败。
"""
import argparse
import json
import os
import shutil
import subprocess
import sys
import tempfile
import time

GENERATE_204 = "https://www.gstatic.com/generate_204"
IP_ECHO = "https://api.ipify.org"
IP_DETAIL = "http://ip-api.com/json/?fields=query,country,regionName,city,isp,as"


def build_client(host, uuid, socks_port, path, port, server_name):
    return {
        "log": {"loglevel": "warning"},
        "inbounds": [
            {
                "tag": "socks",
                "port": socks_port,
                "listen": "127.0.0.1",
                "protocol": "socks",
                "settings": {"udp": False},
            }
        ],
        "outbounds": [
            {
                "protocol": "vless",
                "settings": {
                    "vnext": [
                        {
                            "address": host,
                            "port": port,
                            "users": [
                                {"id": uuid, "encryption": "none", "flow": ""}
                            ],
                        }
                    ]
                },
                "streamSettings": {
                    "network": "ws",
                    "security": "tls",
                    "tlsSettings": {
                        "serverName": server_name or host,
                        "fingerprint": "chrome",
                    },
                    "wsSettings": {"path": path, "host": server_name or host},
                },
            }
        ],
    }


def curl_socks(url, socks_port, timeout=30, want_body=False):
    cmd = [
        "curl", "-s", "--max-time", str(timeout),
        "--socks5-hostname", f"127.0.0.1:{socks_port}",
        "-w", "\n%{http_code}", url,
    ]
    try:
        out = subprocess.run(cmd, capture_output=True, text=True, timeout=timeout + 10).stdout
    except subprocess.TimeoutExpired:
        return None, None
    if "\n" not in out:
        return None, out.strip() or None
    body, _, code = out.rpartition("\n")
    return code.strip(), (body if want_body else None)


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--host", required=True, help="公网域名")
    ap.add_argument("--uuid", required=True, help="VLESS UUID")
    ap.add_argument("--xray", required=True, help="xray 可执行文件路径")
    ap.add_argument("--path", default="/ws")
    ap.add_argument("--port", type=int, default=443)
    ap.add_argument("--socks-port", type=int, default=10899)
    ap.add_argument("--sni", default=None)
    args = ap.parse_args()

    if not os.path.isfile(args.xray):
        print(f"[FAIL] xray 不存在: {args.xray}")
        return 1

    tmpdir = tempfile.mkdtemp(prefix="verify_node_")
    cfg_path = os.path.join(tmpdir, "client.json")
    proc = None
    ok = False
    try:
        cfg = build_client(args.host, args.uuid, args.socks_port, args.path, args.port, args.sni)
        with open(cfg_path, "w") as f:
            json.dump(cfg, f, indent=2)

        xray_bin = args.xray
        if not os.access(xray_bin, os.X_OK):
            xray_bin = os.path.join(tmpdir, "xray")
            shutil.copy(args.xray, xray_bin)
            os.chmod(xray_bin, 0o755)

        proc = subprocess.Popen(
            [xray_bin, "run", "-c", cfg_path],
            stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
            start_new_session=True,
        )
        time.sleep(4)

        print("=== 1. 连通性 (generate_204) ===")
        code, _ = curl_socks(GENERATE_204, args.socks_port)
        print(f"generate_204: {code}")
        if code != "204":
            print("[FAIL] 未返回 204")
            return 1

        print("=== 2. 出口 IP ===")
        code, body = curl_socks(IP_ECHO, args.socks_port, want_body=True)
        ip = (body or "").strip()
        print(f"exit_ip: {ip or 'FAIL'}")
        if not ip or not ip[0].isdigit():
            print("[FAIL] 取不到出口 IP")
            return 1

        print("=== 3. 出口归属 ===")
        code, body = curl_socks(IP_DETAIL, args.socks_port, want_body=True)
        detail = (body or "").strip()
        print(detail or "N/A")

        print()
        print("[PASS] 验收通过")
        ok = True
        return 0
    finally:
        if proc and proc.poll() is None:
            proc.terminate()
            try:
                proc.wait(timeout=5)
            except subprocess.TimeoutExpired:
                proc.kill()
        shutil.rmtree(tmpdir, ignore_errors=True)
        if not ok:
            sys.stdout.flush()


if __name__ == "__main__":
    sys.exit(main())
```
