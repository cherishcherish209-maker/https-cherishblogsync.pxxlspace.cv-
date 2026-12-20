# 太全了！24 国公益免费 WireGuard 节点全汇总：台/港/日/美/英任选，无限原生 IP 解 AI/Telegram 实测！支持v2rayn/clash/小火煎/#WireGuard

- 原链接：https://www.youtube.com/watch?v=aELbpqOEUNk
- 时间：2026-12-19
- 分类：追踪视频·小何爱分享
- 板块：YouTuber 追踪

## 概括

视频实测多款免费公益 IPv6 隧道/WireGuard 节点，重点演示台湾节点（纯净度约4%）和英/波/美节点在电脑 V2RayN、Clash、WireGuard 与手机 V2RayNG、Karing、Telegram 上的配置打通。核心技巧是替换为博客提供的10个 NAT64 DNS 解决 IPv4 网站（如 X）打不开，并用离线工具把 WireGuard 配置转成 Clash YAML。

## 要点

- 台湾隧道每人可建5个（台北/彰化），月流量100GB；扫二维码即可导入 V2RayN，台湾 IPv6 纯净度约4%，Gemini/ChatGPT/Grok/TikTok 可用
- X 等 IPv4 网站打不开是因自带 DNS 不支持 IPv4，须换博客提供的10个 NAT64 DNS 之一（删掉 DNS= 前缀只留 IPv6 地址），逐个试出适合自己运营商的；IPv4 出口国随 DNS 变、风险高但不影响 IPv6 纯净度
- WireGuard 官方客户端导入前配置文件名须改短（如123）；Clash 不认 WireGuard 格式，需先改好 DNS 再用离线网页一键转 YAML 后导入 FlClash/Clash
- Telegram 走本地 SOCKS5 代理：Clash 端口7890、V2RayN 端口10808，填127.0.0.1即可连接
- 手机端：V2RayNG 须开启 IPv6 并在 VPN DNS 填 NAT64 地址；Karing 须开启 IPv6、DNS 分流并添加 udp://[DNS] 格式的代理流量服务器；另一款英/波/美隧道不限流量、每人3条，导入后需删 MTU 以下被注释行并换 DNS 才能用

> 转写稿待补（空间内尚未补齐）。
