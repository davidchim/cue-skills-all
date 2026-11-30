---
name: cf-edge-node
description: 当用户提到优选 IP、CF 节点、Cloudflare 测速、订阅更新、代理掉线或变慢时使用本 skill。
---
# Cloudflare 优选节点

- 当用户提到优选 IP、CF 节点、Cloudflare 测速、订阅更新、代理掉线或变慢时使用本 skill。

- 本 skill 只用公开免费资源。不碰用户的任何真实账号，不索取密码或 Token，不把用户的私有 UUID 发到任何公开地方。

- 测速必须在用户自己的网络上跑（手机或电脑）。Rio 这台机器的网络和用户不在同一个运营商，测出来的延迟没有参考意义。

## 诊断与准备

- 先问清三件事：用户用哪家运营商（电信、联通、移动），用哪个客户端（v2rayN、Karing、FlClash、Shadowrocket 等），症状是连不上、掉线还是慢。

- 用户没说运营商时按三网通用流程走，在测速阶段再按结果分组。

- 优选域名清单见 [preferred-domains.md](references/preferred-domains.md)。地址栏填优选 IP 时，SNI 填优选域名。

## 获取候选 IP

- 首选订阅源直接拿现成节点。清单与可用状态见 [subscription-sources.md](references/subscription-sources.md)。

- 需要自己测时，用社区 IP 段做候选池。三网 IP 段与常用端口见 [carrier-ip-ranges.md](references/carrier-ip-ranges.md)。

- 提醒用户：免费公共订阅高峰期会挤爆当天的免费额度。长期用建议把 CloudflareIP 项目自部署到 Cloudflare Pages，做法见 subscription-sources.md。

## 测速与筛选

- 让用户在本机运行 [scripts/test-latency.py](scripts/test-latency.py)。用法：`python3 test-latency.py -f ips.txt -p 443,8443,2053`，输出按平均延迟排序。

- 每个 IP 至少测 3 次取平均。丢包高、或单次超时超过 2 秒的直接淘汰。

- 每个运营商至少保留 3 个可用 IP，分别记下延迟最低的和最稳定的（抖动小的）。

- 进阶用户可用 CloudflareSpeedTest 图形工具全段扫描，见 carrier-ip-ranges.md。

## 生成节点与订阅

- 按 [templates/vless-node-template.txt](templates/vless-node-template.txt) 生成 VLESS 节点。地址填优选 IP，SNI 填优选域名，UUID 用用户自己的，端口从 443、8443、2053、2083、2096 里选。

- 把同一运营商的 3 到 5 个节点拼成一份订阅文本（每行一个链接），保存为文件发给用户导入。

- 节点备注写清运营商和端口，例如 `CF-电信-443`，方便用户在客户端里分组。

## 客户端导入

- 各客户端的订阅导入步骤见 [client-setup.md](references/client-setup.md)。

- 导入后建一个 url-test 类型的自动选择组，把同运营商节点放进去，检测间隔设 300 秒，掉线自动切换。

- 让用户实测：打开测速、刷视频、待机 10 分钟，确认不掉线再收工。

## 掉线与慢速排查

- 按 [troubleshooting.md](references/troubleshooting.md) 的顺序排查：先换端口，再换优选域名做 SNI，再开 TLS fragment，最后换自建订阅。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Cloudflare IP Ranges](https://www.cloudflare.com/ips/) for the official IPv4 and IPv6 ranges to build scan lists from. Carry nothing into a browser task. The ranges are also copied in references/carrier-ip-ranges.md.

- [CloudflareSpeedTest releases](https://github.com/XIU2/CloudflareSpeedTest) for the community speed test tool when the user wants a full range scan on their own PC. Verify the release page shows a recent version before recommending a download.

## Alternatives for better results

- 如果优选 IP 长期不稳定，建议用户把自有域名接入 Cloudflare 后用自己的域名做 SNI，比公共优选域名更稳。

- 如果用户有面板（如 x-ui），可在 VPS 端按运营商分组做分流，而不只依赖客户端的 url-test。


---

## Inlined file: `README.md`

```markdown
# Cloudflare 优选节点 skill

给 chim 用的 Cloudflare 边缘节点（优选 IP）工具 skill：找延迟最低的 CF IP、生成 VLESS 节点和订阅、排查掉线变慢。

## 文件结构

- `SKILL.md`：主流程（诊断、获取候选 IP、测速、生成节点、导入、排查）
- `skill.yaml`：skill 描述信息
- `references/preferred-domains.md`：优选域名清单（用户 2026-10-06 验证过）
- `references/subscription-sources.md`：公共订阅源清单与可用状态
- `references/carrier-ip-ranges.md`：Cloudflare 官方 IP 段与常用端口
- `references/client-setup.md`：各客户端订阅导入步骤
- `references/troubleshooting.md`：掉线与慢速排查清单
- `templates/vless-node-template.txt`：VLESS 节点链接模板
- `scripts/test-latency.py`：本机 IP 延迟测试脚本（Python3，无依赖）

## 使用方式

在对话里提到优选 IP、CF 节点、订阅、掉线等关键词时，Muse 会自动按 `SKILL.md` 的流程走。

## 重要约束

- 测速脚本必须在用户本机运行，Rio 的机器测出来的延迟无意义。
- 只用公开免费资源，不碰用户真实账号，不收集密码 Token。
- 订阅源状态会变（免费源高峰期可能被限流），用之前先看 `subscription-sources.md` 里的状态备注，必要时重新实测。
```


---

## Inlined file: `references/carrier-ip-ranges.md`

```markdown
# Cloudflare IP 段与端口

以下为 Cloudflare 官方公布的 IPv4 段（来源 https://www.cloudflare.com/ips/），适合做本机测速的候选池。IPv6 段官方也有公布，手机流量下一般用 IPv4 即可。

## 官方 IPv4 段

- 173.245.48.0/20
- 103.21.244.0/22
- 103.22.200.0/22
- 103.31.4.0/22
- 141.101.64.0/18
- 108.162.192.0/18
- 190.93.240.0/20
- 188.114.96.0/20
- 197.234.240.0/22
- 198.41.128.0/17
- 162.158.0.0/15
- 104.16.0.0/13
- 104.24.0.0/14
- 172.64.0.0/13
- 131.0.72.0/22

## 常用端口

Cloudflare 支持的 HTTPS 端口，按国内运营商实测可用度排序：443、8443、2053、2083、2096、2087、8080。

443 被干扰时优先试 8443 和 2053。

## 测速工具

- 本 skill 自带的 `scripts/test-latency.py`：轻量 TCP 握手测速，适合快速筛一批候选 IP。
- CloudflareSpeedTest（XIU2/CloudflareSpeedTest，GitHub 有 release）：图形化工具，可全段扫描并输出最优 IP，适合在电脑上一次性大批量测。
- 原理说明：Cloudflare 是 Anycast，同一个 IP 在不同运营商、不同地区走的入口不同，所以必须在用户自己的网络上测，别人的测速结果照搬没用。
```


---

## Inlined file: `references/client-setup.md`

```markdown
# 客户端订阅导入步骤

## v2rayN（Windows）

1. 打开订阅设置（菜单栏 订阅 → 订阅设置，或按 Ctrl+O）。
2. 点添加，粘贴订阅链接，备注随便写，确定。
3. 回到主界面按 Ctrl+U（或右键 → 更新订阅）拉取节点。
4. 右键节点 → 测试服务器延迟，选延迟低的用。

## Karing（Android / iOS）

1. 右上角添加 → 从链接导入（订阅）。
2. 粘贴订阅链接，保存后下拉刷新更新。
3. 建议开自动更新，每天一次。

## FlClash（全平台）

1. 配置 → 从 URL 导入，粘贴订阅链接。
2. 导入后在代理页做延迟测试，选自动选择。

## Shadowrocket（iOS）

1. 首页右上角 + → 类型选 Subscribe，粘贴 URL，保存。
2. 下拉首页刷新订阅，节点会出现在列表里。

## 通用建议

- 同一份订阅里按备注里的运营商分组使用，不要电信的节点拿去给移动用。
- 建一个 url-test 自动选择策略组，把同运营商的节点放进去，检测间隔 300 秒，测速 URL 用 `http://www.gstatic.com/generate_204`。
- 订阅里的公共 UUID 仅供测试，正式用把 UUID 换成自己的。
```


---

## Inlined file: `references/preferred-domains.md`

```markdown
# 优选域名清单

优选域名用在节点的 SNI / Host 位置，地址栏填优选 IP。以下由用户 2026-10-06 验证可用。

## 三网通用

- `cloudflare.seeck.cn`：三网通用，首选

## 按运营商

- 电信：`ctcc.cloudflare.seeck.cn`
- 移动：`cmcc.cloudflare.seeck.cn`
- 联通：`cucc.cloudflare.seeck.cn`

## 备用

- `cf.090227.xyz`
- `cf.877774.xyz`

## 自动更新的域名列表

- 完整版：`https://raw.githubusercontent.com/LancelotRar/best-cf-domains/main/best-cf-domain.txt`
- 精简版：`https://raw.githubusercontent.com/LancelotRar/best-cf-domains/main/best-cf-domain-lite.txt`

## 使用建议

- 先用三网通用的 `cloudflare.seeck.cn`，连不上或慢再换对应运营商的域名。
- 长期最稳的方案是把自己的域名接入 Cloudflare，用自己的域名做 SNI，不依赖公共优选域名。
```


---

## Inlined file: `references/subscription-sources.md`

```markdown
# 公共订阅源清单

直接拿现成优选 IP 节点的订阅链接，导入客户端即用。状态为 Rio 2026-10-17 实测。

## gslege / CloudflareIP（推荐）

- 原始 VLESS 文本（2026-10-17 实测 HTTP 200，有内容）：
  `https://raw.githubusercontent.com/gslege/CloudflareIP/refs/heads/main/Vless.txt`
- 以下四个 2026-10-17 实测返回 HTTP 429（被限流，非永久失效，换个时间或网络再试）：
  - `https://free.cndyw.ggff.net/sub`
  - `https://misaka.cndyw.ggff.net/sub`
  - `https://suba.cndyw.ggff.net/suba?sub`
  - `https://subb.cndyw.ggff.net/subb?sub`

## cmliu 系订阅域名

- `Cm.Soso.Edu.Kg`
- `Sub.Cmliussss.Net`
- `Owo.O00o.Ooo`
- 按国家分流的 ProxyIP：`ProxyIP.{国家代码}.CMLiussss.Net`（如 `ProxyIP.SG.CMLiussss.Net`）

## 注意事项

- 免费公共订阅高峰期会挤爆当天的 Cloudflare 免费额度，表现为突然全慢或全挂，不是 IP 本身的问题。
- 长期用建议自部署：把 `gslege/CloudflareIP` 项目部署到自己的 Cloudflare Pages，得到专属订阅链接，做法是 Fork 仓库后在 Cloudflare 后台连 Pages 自动部署，全免费。
- 订阅里的 UUID 是公共的，仅适合测试和临时用。正式节点务必换成用户自己的 UUID。
```


---

## Inlined file: `references/troubleshooting.md`

```markdown
# 掉线与慢速排查清单

按顺序往下试，每步验证 5 分钟，好了就停。

1. 换端口。443 不通或慢，依次试 8443、2053、2083、2096。
2. 换优选域名做 SNI。三网通用连不上就换对应运营商的域名（电信 ctcc、移动 cmcc、联通 cucc）。
3. 开 TLS fragment（客户端一般叫 uTLS 指纹或 fragment）。把指纹设为 chrome 或 random，能缓解间歇性掉线。
4. 检查是不是高峰期。晚上 8 点到 12 点公共订阅变慢多半是免费额度被挤爆，换自建订阅或等低峰验证。
5. 换一批 IP。用 test-latency.py 重新测，淘汰延迟抖动大的。
6. 换自建订阅。按 subscription-sources.md 把 CloudflareIP 部署到自己的 Pages，彻底摆脱公共额度问题。
7. 终极方案：把自己的域名接入 Cloudflare，用自有域名做 SNI，稳定性上一个台阶。

## 快速判断

- 全部节点同时挂：多半是订阅源或额度问题，不是 IP 问题。
- 只有某几个慢：IP 问题，换 IP。
- 能连但频繁断：先开 fragment，再换端口。
```


---

## Inlined file: `scripts/test-latency.py`

```python
#!/usr/bin/env python3
"""TCP connect latency tester for Cloudflare preferred-IP candidates.

Run this on YOUR OWN network (PC, or phone via Termux). Latency measured
from any other network is meaningless for picking your preferred IP.

Usage:
    python3 test-latency.py -f ips.txt -p 443,8443,2053
    python3 test-latency.py 104.16.132.229 172.64.32.1 -p 443 -n 5

ips.txt: one IP per line. Blank lines and lines starting with # are ignored.
"""
import argparse
import socket
import statistics
import sys
import time
from concurrent.futures import ThreadPoolExecutor


def tcp_ok(ip, port, timeout):
    try:
        s = socket.create_connection((ip, port), timeout=timeout)
        s.close()
        return True
    except OSError:
        return False


def probe(ip, port, timeout):
    start = time.monotonic()
    ok = tcp_ok(ip, port, timeout)
    ms = (time.monotonic() - start) * 1000
    return ms if ok else None


def test_ip(ip, ports, rounds, timeout):
    results = {}
    for port in ports:
        samples = []
        for _ in range(rounds):
            ms = probe(ip, port, timeout)
            if ms is not None:
                samples.append(ms)
        results[port] = samples
    return ip, results


def main():
    ap = argparse.ArgumentParser(description="Rank Cloudflare IP candidates by TCP latency.")
    ap.add_argument("ips", nargs="*", help="IP addresses to test")
    ap.add_argument("-f", "--file", help="file with one IP per line")
    ap.add_argument("-p", "--ports", default="443,8443,2053",
                    help="comma-separated ports (default: 443,8443,2053)")
    ap.add_argument("-n", "--rounds", type=int, default=3,
                    help="probes per ip:port (default: 3)")
    ap.add_argument("-t", "--timeout", type=float, default=2.0,
                    help="per-probe timeout in seconds (default: 2.0)")
    args = ap.parse_args()

    ips = list(args.ips)
    if args.file:
        try:
            with open(args.file, encoding="utf-8") as fh:
                for line in fh:
                    line = line.strip()
                    if line and not line.startswith("#"):
                        ips.append(line)
        except OSError as e:
            print("cannot read %s: %s" % (args.file, e), file=sys.stderr)
            return 1
    # dedupe, keep order
    ips = list(dict.fromkeys(ips))
    if not ips:
        print("no IPs given. Pass IPs on the command line or with -f ips.txt.", file=sys.stderr)
        return 1

    ports = []
    for part in args.ports.split(","):
        part = part.strip()
        if part.isdigit():
            ports.append(int(part))
    if not ports:
        print("no valid ports.", file=sys.stderr)
        return 1

    print("testing %d ip(s) x %d port(s) x %d round(s) ..." % (len(ips), len(ports), args.rounds))
    rows = []
    with ThreadPoolExecutor(max_workers=32) as pool:
        futures = [pool.submit(test_ip, ip, ports, args.rounds, args.timeout) for ip in ips]
        for fut in futures:
            ip, results = fut.result()
            best = None
            for port, samples in results.items():
                if samples:
                    avg = statistics.mean(samples)
                    if best is None or avg < best[1]:
                        best = (port, avg, min(samples), max(samples), len(samples))
            if best:
                rows.append((ip,) + best)

    rows.sort(key=lambda r: r[2])
    if not rows:
        print("no reachable ip:port combinations. Check your network and try other ports.")
        return 0

    print("")
    print("%-4s %-18s %-6s %-8s %-8s %-8s %s" % ("rank", "ip", "port", "avg_ms", "min_ms", "max_ms", "ok/total"))
    for i, (ip, port, avg, mn, mx, ok) in enumerate(rows, 1):
        print("%-4d %-18s %-6d %-8.1f %-8.1f %-8.1f %d/%d" % (
            i, ip, port, avg, mn, mx, ok, args.rounds))
    return 0


if __name__ == "__main__":
    sys.exit(main())
```


---

## Inlined file: `skill.yaml`

```yaml
name: "cf_edge_node"
title: "Cloudflare 优选节点"
description: "为用户找到延迟最低的 Cloudflare 边缘节点 IP（优选 IP），生成代理客户端可用的节点和订阅配置，并排查掉线与慢速问题。"
category: "Work and knowledge"
include_in_prompt: true
```


---

## Inlined file: `templates/vless-node-template.txt`

```
# VLESS 节点模板（优选 IP 用法）
#
# 地址填优选 IP，SNI 填优选域名，UUID 必须换成用户自己的。
# 端口从 443、8443、2053、2083、2096 里选，443 不行先试 8443。
# 备注格式：CF-运营商-端口，例如 CF-电信-443。

# --- TCP + TLS（最常用）---
vless://{UUID}@{IP}:{PORT}?encryption=none&security=tls&sni={优选域名}&fp=chrome&type=tcp#{备注}

# --- WebSocket + TLS（备用，适合端口被干扰时）---
vless://{UUID}@{IP}:{PORT}?encryption=none&security=tls&sni={优选域名}&fp=chrome&type=ws&path=%2F{路径}&host={优选域名}#{备注}

# --- 填写示例（示例 IP，请替换为实测结果）---
# vless://b0b0b0b0-0000-4000-8000-000000000000@104.16.132.229:443?encryption=none&security=tls&sni=cloudflare.seeck.cn&fp=chrome&type=tcp#CF-电信-443
```
