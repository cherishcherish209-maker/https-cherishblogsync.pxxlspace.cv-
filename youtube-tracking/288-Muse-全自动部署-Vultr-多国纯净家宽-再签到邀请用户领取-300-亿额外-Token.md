# Muse 全自动部署 Vultr 多国纯净家宽，再签到邀请用户领取 300 亿额外 Token

- 原链接：https://www.youtube.com/watch?v=SxRM-tONuG4
- 时间：2026-12-08
- 分类：追踪视频·AI 玩家 Kevin
- 板块：YouTuber 追踪

## 概括

本期用 Meta 的 AI 编程助手 Muse 全自动部署 Vultr 新加坡 VPS，搭建个人独享的多国纯净家宽节点：从创建 VPS、检测 IP 是否被封，到授权 Muse 出站 SSH、自动安装 1Panel、3x-ui 和 AimiliVPN 三大后台，再到 Clash Verge 订阅导入与 ping0 实测，全程只需和 Muse 聊天就能完成。最后还演示了通过 TG 机器人领取 Muse 额外 Token 额度，作者称自己的 300 亿 Token 就是这样领到的，通过邀请链接进入可直接领 30 亿。

## 要点

- 建 VPS 先测 IP：选 Vultr 新加坡 Shared CPU 套餐（6 美元/月，按小时计费），拿到 IPv4 后先到 ITDOG 等网站测国内能否访问，被封就直接销毁换机，别等部署完才发现连不上。
- 交给 Muse 全自动部署：把 VPS 公网 IP、SSH root 账号密码和 Cloudflare 根域名填进博客指令模板，先在 Muse 设置里打开「直接网络协议」下的「出站 SSH」，发送「帮我部署项目」即可；中途需在浏览器完成 Cloudflare 设备授权验证码。
- 验收三大后台：1Panel、3x-ui（三条入站与节点配置）及可自由切换各国 IP 的 AimiliVPN 后台（检测到 97 个节点，65 个可用，默认连日本住宅节点，延迟 99 毫秒）。
- 订阅报错秒修：Clash Verge 导入订阅报错是因为节点名里的图标被写成转义字符，把截图发给 Muse 后它在服务端换成真正的表情图标，重新导入即成功；ping0 实测新加坡机房 IP 风控值 28%，切 VPNGate 分组后韩国首尔家宽风控值仅 2%。
- 领 300 亿 Token：通过 TG 机器人领取，作者的 300 亿额度即由此获得；经邀请链接进入可直接领 30 亿 Muse Token，需在 Muse 邀请页复制 6 位邀请码发给机器人；机器人内的赠送账号服务疑似已停止。