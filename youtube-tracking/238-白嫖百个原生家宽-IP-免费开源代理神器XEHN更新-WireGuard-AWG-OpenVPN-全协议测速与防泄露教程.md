# 白嫖百个原生家宽 IP！免费开源代理神器XEHN更新：WireGuard/AWG/OpenVPN 全协议测速与防泄露教程#家宽节点 #住宅IP #OpenVPN #WireGuard #开源工具

- 原链接：https://www.youtube.com/watch?v=Gy7rcx_ob-Q
- 时间：2026-12-10
- 分类：追踪视频·小何爱分享
- 板块：YouTuber 追踪

## 概括

小何爱分享更新免费开源代理客户端 XEHN，演示如何白嫖上百个原生家宽 IP：先用多家检测工具核查 IP 纯净度与欺诈值避坑，再逐一实测 WireGuard、AWG、MASQUE、赛风与 OpenVPN 等协议的速度与 DNS 防泄露表现，并讲解 TUN 模式、Clash 订阅导入及“绕过大陆”分流规则。实测显示 WireGuard 下行近 500Mbps、上行跑满千兆，AWG 略慢，MASQUE H3 仅十几兆；本次更新重点修复了分流规则失效、TUN 模式下的 DNS 泄露与 OpenVPN 节点断连问题，OpenVPN 可用节点从 90 多个增至 100 多个。

## 要点

- 家宽 IP 不能只看归属地：要结合纯净度与欺诈值多站交叉核查，视频演示的免费节点来自 VPN Gate
- 本次更新重点修复：分流规则真正生效、TUN 模式下多协议 DNS 泄露、TUN 退出后残留进程导致电脑卡顿、OpenVPN 节点从 90 多个增至 100 多个且修复一分钟内断连重连问题
- 单层协议测速：WireGuard 下行近 500Mbps、上行跑满千兆；AWG 下行约 300Mbps；MASQUE H3 仅十几兆，不建议选
- 赛风出口（新加坡）与 OpenVPN 出口（美国、日本）实测均无 DNS 泄露；TUN 模式下日本 OpenVPN 节点下行 100 多兆
- 订阅模式支持 Clash 订阅导入，但同节点速度明显慢于 Warp 模式；“绕过大陆”分流规则在 OpenVPN 与赛风出口下均验证生效；UP 主展示了自制 UI 客户端，下期预告支持 iOS 的 Cloudflare 部署家宽节点项目