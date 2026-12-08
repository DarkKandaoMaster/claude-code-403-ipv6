---
name: claude-code-403-ipv6
description: 排查并修复 Windows 上 Claude Code / Claude 桌面端的 HTTP 403 网络拦截：开着 Clash TUN、出口 IP 明明在美国，却报 "Request blocked before it reached Anthropic's API (HTTP 403)"、"the reply came from a network proxy, not Anthropic"、"couldn't load your organization's settings"、登录被 revoked。凡是 Claude Code 或 Claude App 报 403 / 不支持地区 / 网络被拦，而同一网络下 Mac 或另一个窗口正常时，都应使用本技能。
---

# Windows 上 Claude Code 报 403：IPv6 绕过了 Clash TUN

## 结论（2026-12-08 在用户的 Windows 本机实测）

Windows 的 WLAN 网卡从路由器拿到了 IPv6 DNS（链路本地地址 `fe80::…`），Clash Verge（mihomo）的 TUN 配的是 `ipv6: false`，不接管 IPv6。结果：

1. 系统通过路由器的 IPv6 DNS 拿到 `api.anthropic.com` 的真实 AAAA（`2607:6bc0::10`），而不是 Clash 的 fake-ip。
2. 程序优先用 IPv6 直连，流量走运营商的国内 IPv6 出去，不经过 Clash。
3. Anthropic 按出口判断为不支持地区，返回 403，且没有 `request-id`（请求没到 API）。

所以：`ipinfo.io` 查到的美国出口是 IPv4 的，骗人；同一网络下的 Mac 正常（它的 Clash 让 `curl -6` 也落到 fake-ip `::ffff:198.18.x.x`）；`claude auth login` 重登没用。

## 诊断（Git Bash，约 10 秒）

```bash
u=https://api.anthropic.com/api/claude_code/settings
for f in -4 -6; do curl $f -s -m 8 -o /dev/null -w "$f %{http_code} %{remote_ip}\n" --noproxy '*' $u; done
curl -s -m 8 -o /dev/null -w "via-proxy %{http_code}\n" -x http://127.0.0.1:7897 $u
```

无凭据请求下，`401` = 已到达 Anthropic（正常）；`403` = 被拦。本机实测：`-4` 401（198.18.x fake-ip）、`-6` 403（真实 v6 地址）、走 7897 是 401，即为本问题。

再确认来源：

```powershell
Get-DnsClientServerAddress | ? {$_.ServerAddresses} | ft InterfaceAlias,AddressFamily,ServerAddresses
Resolve-DnsName api.anthropic.com -Type AAAA   # 拿到真实 2607:… 即中招
```

Clash Verge 配置在 `%APPDATA%\io.github.clash-verge-rev.clash-verge-rev\clash-verge.yaml`，看顶层 `ipv6:` 和 `tun:` 段。

## 修复

**已采用（用户确认有效）**：让 Claude Code 显式走 Clash 的混合端口。在 `~/.claude/settings.json` 的 `env` 里合并：

```json
"HTTPS_PROXY": "http://127.0.0.1:7897",
"HTTP_PROXY": "http://127.0.0.1:7897",
"NO_PROXY": "localhost,127.0.0.1"
```

只对新开的会话生效。端口以 Clash Verge 设置里的混合端口为准。临时只想登录一次，可以在 PowerShell 里 `$env:HTTPS_PROXY='http://127.0.0.1:7897'` 再 `claude auth login`。代价是 Clash 关掉时 Claude Code 会连不上。

**根治（改系统设置，先问用户，可能要管理员权限）**，任选其一：

- 让系统优先 IPv4（可逆、影响小）：`netsh interface ipv6 set prefixpolicy ::ffff:0:0/96 60 4`。还原：`netsh interface ipv6 set prefixpolicy ::ffff:0:0/96 35 4`。
- 关掉 WLAN 网卡的 IPv6：`Disable-NetAdapterBinding -Name WLAN -ComponentID ms_tcpip6`（还原用 `Enable-`）。
- 在 Clash Verge 里打开 IPv6，让 TUN 接管 v6；改完要用上面的诊断命令复测 `-6`，确认变成 401。

改完都用诊断命令复测，`-6` 和默认路径都应是 401。

## 注意

- 不要把账号邮箱、订阅链接、令牌写进本技能或任何报告。
- 其它程序（git、pip、浏览器）也可能被同样的 IPv6 直连影响；遇到"代理开着却像直连"的问题，先查 IPv6。
- 代理客户端本身的订阅、节点、DNS 故障见同仓库的 `vps-proxy-setup` 技能。
