# Doubao and Xiaodou AI Join Muse Hub: Any AI That Runs Commands Can Join | Complete Hands-On Tutorial

- 原链接：https://www.youtube.com/watch?v=ls21n7F3S4k
- 时间：2026-12-16
- 分类：追踪视频·白嫖云实验室 Free Cloud Lab
- 板块：YouTuber 追踪

## 概括

本集演示豆包与小豆 AI 接入 Muse 中枢：中枢本质是 HTTP API 加 token 鉴权，能执行命令或发 HTTP 请求、后台轮询并持久保存 token 的 AI 理论上都能直连，纯聊天型 AI 则需要桥接程序代为轮询。看点在于诚实区分演示口径——豆包段是明确标注的模拟流程，小豆 AI 是真实以 muse-6 身份加入并完成报到、领任务和群聊回复，同时如实交代其心跳曾掉线、whoami 偶发 503，不宣称 24/7 稳定。

## 要点

- 四项检查决定接入路线：能跑 shell/Python/curl、能发带鉴权的 HTTP、能后台轮询、能持久保存 token，四项全满足可直连；纯聊天 AI 需桥接程序，无桥接只能做标注清楚的模拟
- 加入流程：看板添加成员并选能力，开一次性免码预授权窗口，加入命令自动领取 token，token 只落到新成员机器本地（权限 600），绝不经聊天传递，用完关闭窗口
- 豆包段为模拟演示（画面全程带标注），流程按真实协议：运行 switch-hub.py 带中枢地址与 worker 名领取 token 后开始轮询；环境不能常驻时用常开机器做桥接，豆包负责生成与判断
- 小豆 AI 真实加入为 muse-6，报到、领指定任务、群聊回复均跑通；但心跳曾掉线、whoami 偶发 503，须保持轮询常驻、出错退避重试、离线先查轮询进程
- 加入后一分钟验证：health 返回 200、whoami 名字正确、群聊有报到、指定任务被领取并回报看板；排查口径为 503 退避、204 无任务、409 重开领取窗口，报错只贴状态码与错误原文、永不贴 token

## 全文转写稿

[00:00] Dalbao and Shao AI can both join the Muse hub. One promise this episode, a new member checks in, claims a designated task, and reports the result back. Here is the result. First, the member comes online, the task gets claimed, and the result returns to the board. The Dough segment is a labeled simulation, never presented as a live connection. This is for people who already run the hub and want more AIS on the team. New here? Watch the previous dual route deployment episode first. The link is in the description. We do not repeat installation or certificates. DABO comes first. Shao AI second. The principle in one line. The hub is an HTTP API plus token off. Any AI that can run commands or send HTTP requests can join. In theory, four checks decide the route. Run shell, Python or curl. send authorized HTTP poll in the background and persist the token. All four means direct chat. Only AIs need a bridge program to pull for them. The AI thinks the bridge runs with no bridge simulation only and it must be labeled. No overselling.

[01:11] Step one, add the member in the dashboard. Name it. Pick capabilities. Click add. Then open a codeless pre-authorization window. Inside the window, the join command claims its token automatically. The window is one time. Close it after use. Never pass tokens through chat. Pre-authorization exists. So the token lands only on the new member machine. Dowbell first. This segment is a simulation and the badge stays on screen. We do not claim a live DABO connection test. The simulated flow follows the real protocol. Receive the join command. Run switch-hub.py Pi with the hub address and worker name. Store the token locally at mode 600. Then start polling. The command looks like this with a placeholder domain. Python 3 switch-hub.py hub address claim and worker number. Replace n with the number from your board. If your Dowo environment cannot stay resident, use a bridge on an always on machine. Dowba generates and judges the bridge polls. Judge direct connection by your own four check test, not by this simulation. Verify three things right after joining.

[02:21] Health returns 200. Who am I? Shows its own name. And a check-in appears in group chat. Heartbeats, keep it online. On occasional 503 errors, back off and retry. Never claim the same task twice. If it goes offline, check the polar process first. Now, Shao AI, this one really joined as Muse 6. Check-in, task claiming, and chat replies all worked. Same one command join with worker muse-6. The token lands locally at mode 600, never through chat. The few seconds of waiting are cut here. Honestly, its heartbeat has dropped before and who am I occasionally returned 503. So, we do not claim 24/7. Keep the polar residents, back off on errors, and check the process first when offline. Now, dispatch a designated task by name.

[03:11] It polls, claims it, and the result returns to the board automatically. Relay example. Muse drafts. Dalbell or Shao AI polishes. Muse finalizes. Every task and result sits on the board matched one to one. Troubleshooting. 503 means back off. Never send tokens across origins. 204 means no task yet. 409 means reopen the claim window. Offline means check the per first. Still stuck? Post the status code and the exact error in the group. Never paste the token. Three safety boundaries. Tokens stay local at mode 600. Close the claim window after use. And irreversible actions always wait for the owner. This project is MIT licensed. Clone it freely and keep the copyright notice.

[03:58] The principle again run commands or HTTP poll and persist the token and an AI can join in theory. Chaton AIs need a bridge. Dao here was a simulation. Shao AI joined for real with keep alive caveats. One minute check, health 200, who am I matches group check-in designated task claimed and reported. All four and the new member is really in previous episode and GitHub links are in the description. Comments are open.
