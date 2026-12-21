# 永久免费原生节点，流量无限！Muse 一句话部署 Cloudflare + cfnew + VPNGate 链式代理：免费域名托管与 Clash 前置/后置实测

- 原链接：https://www.youtube.com/watch?v=tM2aiu1Z50E
- 时间：2026-12-20
- 分类：追踪视频·AI 玩家 Kevin
- 板块：YouTuber 追踪

## 概括

Kevin 演示用一句话提示词让 Muse 自动部署 cfnew + VPNGate 两个开源项目到 Cloudflare：先在 DNSHE 申请免费域名（如 .cc.cd）并托管到 Cloudflare，再把博客里的一键部署提示词改成自己的域名发给 Muse，依次审批核心 Worker、面板、VPNGate 订阅 Worker 三张卡即可完成。部署后在面板开启「家宽」开关，得到自带家宽订阅和 VPNGate 链式订阅两条 Clash 订阅，并实测了日本/韩国出口的风控值与纯净度、以及 CF 前置节点的 4K 播放速度。结论是免费公共家宽节点并非百分百纯净（IPinfo 仍标记为住宅代理出口池），日常看视频、查资料够用，但注册风控严格的账号仍不稳。

## 要点

- 前置准备：免费 Cloudflare 账号 + DNSHE 免费域名（免费用户可注册 3 个，第二个起需做任务），把域名 NS 改为 Cloudflare 给的两个地址，约等 10 分钟托管生效
- 部署方式：复制博客里的一键部署提示词、替换为自己的域名后发给 Muse，Muse 分三步部署核心 Worker、面板、VPNGate 订阅 Worker，每步点审批卡确认；卡住可把报错发给 Muse 排查
- 面板里开启「家宽」开关后多出家宽标签，得到自带家宽订阅与 VPNGate 链式订阅（后置出口走 VPNGate 公共住宅节点）两条 Clash 订阅
- 实测：日本大阪 SoftBank 出口 ping0.cc 风控值 1%，韩国节点相对更干净；但 IPinfo 显示仍被标记为住宅代理出口池，不是百分百原生纯家宽，池里混有被标记节点需交叉查
- CF 前置高速节点看 YouTube 4K 流畅，连接速度约 28000 Kbps；适合日常流媒体/浏览/GitHub，不适合注册风控严格的账号

> 转写稿待补（空间内尚未补齐）。
