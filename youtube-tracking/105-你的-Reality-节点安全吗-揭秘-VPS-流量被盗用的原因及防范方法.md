# 你的 Reality 节点安全吗？揭秘 VPS 流量被盗用的原因及防范方法

- 原链接：https://www.youtube.com/watch?v=rJ28I9sAXyc
- 时间：2026-12-15
- 分类：追踪视频·爱分享的marco
- 板块：YouTuber 追踪

## 概括

从一位博主搬瓦工流量被偷跑 190G 的案例出发，解释 Reality 回落机制为何会让 VPS 流量被盗用：鉴权失败的连接会被转发到伪装目标 Target，若 Target 是套了 CDN 的域名，VPS 就变成通往该 CDN 的免费中继甚至中转加速服务器，攻击者还能靠 FOFA、Hunter 等测绘平台扫描发现节点的 IP 和端口。视频现场复现了把套 Cloudflare 的美国 VLESS 节点地址改成日本 Reality 节点 IP 后仍可正常访问，并给出防范办法：Target 不要选套 CDN 的域名，用 DNS 解析出的 IP 数量来判断。

## 要点

- 原理：Reality 鉴权成功并通过 VLESS 用户验证才正常代理；鉴权失败则把连接回落转发到 Target 伪装网站，未通过鉴权的人也能经你的 VPS 与目标服务器通信
- Target 指向共享 CDN 时风险最大：CDN 同一 IP 承载多个网站且按 TLS SNI 区分，回落转发原始 TCP 可访问同 CDN 的其他资源，VPS 变成免费中继/反代，CN2 GIA 等优化线路更会被当作中转加速
- 节点会被扫描发现：FOFA、Hunter 等网络空间测绘平台持续扫描公网 IP、开放端口和 TLS 证书，换随机端口只是增加发现成本，不能彻底避免
- 现场复现：日本 Reality 节点的 Target 设为套 Cloudflare 的 Speedtest，把套 Cloudflare 的美国 VLESS+WS+TLS 节点地址改成日本节点 IP 后，出口仍是美国且可正常访问 YouTube
- 防范：搭建时仔细检查 Target 域名，不要选套了 CDN 的；看 DNS 解析记录，解析出多个 IP 说明套了 CDN、只有一个 IP 说明没套，也可把域名发给 ChatGPT、Gemini 等 AI 帮忙判断

> 全文转写稿在 YouTuber 追踪空间内，本站只同步概括与要点。
