# 无限流量、一键翻墙！非官方 WARP 客户端：MASQUE 协议，还能链式代理拿住宅IP

- 原链接：https://www.youtube.com/watch?v=mNkUm3WNy5Y
- 时间：2026-12-08
- 分类：追踪视频·一路向前
- 板块：YouTuber 追踪

## 概括

本期视频介绍非官方 Cloudflare WARP 客户端 Usque（基于 Rust MASQUE 引擎，全平台通用），演示了三种用法：一键连接 WARP 免费上网；通过 Proton VPN 做链式代理切换出口；以及用 VPNGate 的 OpenVPN 配置拿到风控值仅 2% 的韩国住宅 IP。视频还演示了 3.6 版新增的端点订阅功能，可以批量导入 WARP 端点并测速切换。看点在于链式代理拿纯净住宅 IP 的完整实操，以及不同出口 IP 的风控值对比。

## 要点

- Usque 是非官方 Cloudflare WARP 客户端，基于 Rust MASQUE 引擎，支持 Windows、macOS、Linux、Android 和 Android TV；注意要下载 3.6 版才能使用端点订阅功能
- 最简单的用法：创建免费 WARP 账号后一键连接，走 Cloudflare WARP 流量即可免费上网
- 链式代理可叠加 Proton VPN（建议登录账号，免费节点包括日本、加拿大、美国、法国、新加坡等），但出口是风控值 82% 的机房/广播 IP，不适合注册账号、TikTok 跨境电商等场景
- 想拿干净住宅 IP：从 VPNGate 挑选会话数少、带 UDP 配置文件的节点（演示选用韩国节点），将 OpenVPN 配置文件导入软件后，出口变为风控值 2% 的家庭宽带 IP，ChatGPT 等均可正常使用，但速度通常较慢
- 3.6 版新增端点订阅：从 WARP MASQUE 导航站复制端点 IP 订阅地址，在软件配置中添加后可测试延迟、快速切换节点（如韩国节点）