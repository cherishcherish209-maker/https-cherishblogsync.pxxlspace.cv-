# GPT-6.3 给独享 VPS 搭稳定节点：免费接入 URnetwork 每天 30GB 去中心化动态住宅 IP，节点自由切换

- 原链接：https://www.youtube.com/watch?v=ks3ur3Kmzvc
- 时间：2026-12-15
- 分类：节点/代理/IP
- 板块：YouTube 收集

## 概括

作者演示用 Codex（视频中称 GPT-6.3）按博客里的部署提示词，在一台 Vultr 日本 VPS 上自动搭好带域名与 HTTPS 的节点和管理后台，并把免费的 URnetwork 动态住宅 IP 作为后置代理出口接入，可在面板里按国家切换并同步到 Clash 订阅。实测也暴露了免费共享池的不稳定：选泰国节点却测出高风控的德国 IP，作者建议优先选节点较多的美国地区，不满意就重新切换。

频道：AI 玩家 Kevin（@aiplayerkevin）

收集日期：2026-12-15

## 要点

- 前置准备：演示在 Vultr 开 Shared CPU 日本机房 VPS，6 美元/月、按小时计费，系统选 Ubuntu，已有 VPS 可跳过；另需提前准备一个用 Cloudflare 托管的域名或子域名。
- 部署方式：把博客部署提示词、VPS 公网 IP 与账密、域名一起交给 Codex，确认 Cloudflare 授权后自动部署，整套流程约 20 分钟；交付清单是加密 HTML，内含 Clash 订阅地址和三个管理后台入口，作者认为这比 Antigravity、Muse 直接在聊天框输出明文账密更保护隐私。
- 三个后台分工：1Panel 是 VPS 可视化总控，通过反向代理加自动 HTTPS 证书访问各面板、不直接暴露端口和 VPS IP，应用商店可一键装 OpenClaw、Hermes Agent、WordPress、Ollama、n8n 等；3x-ui 管理自动生成的入站节点，可复制链接或扫码分享；第三个是作者整理的 URnetwork 接入面板，联动 3x-ui 与内置代理线路。
- URnetwork 接入步骤：在 URnetwork 官网账户设置里创建 API 密钥，填入面板的「管理凭证」验证，之后即可选择国家或地区并「切换并同步」，再把 Clash Verge 订阅导入，在 VPS 原生出口与 URnetwork 动态住宅 IP 节点之间切换。
- 实测避坑：后台选泰国、ping0.cc 却测出德国 IP 且风控值很高，作者归因于免费社区共享节点池会混入其他国家的广播 IP 或中转 IP；建议优先选在线节点多、相对干净的美国地区，测出来不满意就回后台重新切一次。

> 全文转写稿在 YouTuber 追踪空间内（收集 id 23），本站只同步概括与要点。
