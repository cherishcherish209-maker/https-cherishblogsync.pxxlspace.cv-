# 比官方 WARP 更强！Usque 手机端实测：永久免费、免折腾、直连原生住宅 IP！

- 原链接：https://www.youtube.com/watch?v=RpWB59ao5H8
- 时间：2026-12-14
- 分类：追踪视频·多伦多不多了
- 板块：YouTuber 追踪

## 概括

应观众要求演示 Usque（Cloudflare WARP 的第三方客户端，GitHub 开源项目 USQUE-APP）在安卓手机上的用法：经 GitHub Releases 下载安装（安卓 8.0+，不懂架构选 universal 通用包），自动创建免费账号一键连接，出口自动落到哈萨克斯坦、可正常开 YouTube。视频重点讲链式代理：直连时国内 IP 纯净度差，需在 Proxy→Chain Proxy 里叠出口——可用免费 ProtonVPN（出口瑞士，非原生住宅 IP），或从 VPNGate 挑会话少、支持 UDP 的服务器下载带 IP 的 .ovpn 配置导入，出口切到日本原生住宅 IP，永久免费、慢了就多下几个配置换。

## 要点

- 安装路径：手机先装 GitHub（国际版走 Play 商店，国内机型浏览器搜 APKPure 下 XAPK 并用其安装器），登录后搜 USQUE-APP，选用户 2333 的仓库，进 Releases 下最新版 v0.4.0 的安卓包（需安卓 8.0+，不懂架构选最底下 universal 通用包）。
- 首次打开点 Continue→Authorize and Continue→允许→接受条款→create a free account 自动建免费账号，点 Connect 即连，演示出口自动为哈萨克斯坦，YouTube 可正常打开。
- 直连的坑：软件在国内能直连，但 IP 仍显示中国大陆、多人共享纯净度不高，所以要断开后进底部 Proxy→Chain Proxy 开启链式代理叠出口节点（支持 OpenVPN/V2Ray/HTTP/Socks5 等）。
- 免费出口一：选 ProtonVPN 游客模式过验证码自动建号，Apply Changes 后重连出口为瑞士，速度好、YouTube 广告地区随之变化，但这不是原生住宅 IP。
- 原生住宅 IP 做法：浏览器搜 VPNGate→VPN Server List，挑会话数少、在线时间短、支持 L2TP 且有 IP、支持 UDP 的服务器，下 OpenVPN configuration file 里带 IP 地址的 .ovpn（UDP 1194，不要 DDNS 版），回 Usque 链式代理选 OpenVPN 导入保存应用，关掉旧 VPN 重连，演示出口切到日本；慢就多下几个配置轮换，永久免费。

> 转写稿待补（空间内尚未补齐）。
