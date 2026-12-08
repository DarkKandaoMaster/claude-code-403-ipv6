# claude-code-403-ipv6 技能：用户须知

这份文档写给使用者本人看。技能本身的说明见 `claude-code-403-ipv6/SKILL.md`。

## 它解决什么

Windows 上开着 Clash TUN，Claude Code / Claude App 却报 403（"Request blocked before it reached Anthropic's API"、"couldn't load your organization's settings"、新登录被 revoked），而 Mac 正常。

原因：路由器给 Windows 发了 IPv6 DNS，Clash 不接管 IPv6，`api.anthropic.com` 走国内 IPv6 直连被拦。

## 当前做法

`~/.claude/settings.json` 的 `env` 里已经加了 `HTTPS_PROXY` / `HTTP_PROXY` = `http://127.0.0.1:7897`（2026-12-08，已确认有效）。Clash 关掉时 Claude Code 会连不上，开回来即可。

想根治，可以让系统优先 IPv4 或关掉 WLAN 的 IPv6，命令在 SKILL.md 里。
