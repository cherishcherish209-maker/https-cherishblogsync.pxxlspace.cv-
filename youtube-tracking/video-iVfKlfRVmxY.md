# 免费 AWS 光帆，一键搭建节点服务 + 实测 | 科技评测第 2 期

- 原链接：https://www.youtube.com/watch?v=iVfKlfRVmxY
- 时间：2026-12-30
- 分类：追踪视频·我爱研究.ILovestudy
- 板块：YouTuber 追踪

## 概括

每月5美元512MB AWS Lightsail能否跑快稳节点，实测下载430Mbps，4细节。科技评测第2期新手俄勒冈实例全程。准备200美元免费额度账号、Cloudflare免费域名或无域名单节点。核心5美元双栈Ubuntu静态IP，系统终端密钥SSH，九合一脚本部署6种Xray协议，GitHub下载中文v2rayN三项实测，删实例静态IP DNS防扣费，链接命令简介博客。登录AWS简体中文搜Lightsail创建实例，全区东京伦敦新加坡俄勒冈，选美西俄勒冈us-west-2，Linux OS Only Ubuntu24.04兼容，默认双栈IPv4 IPv6，5美元512MB 2vCPU20GB SSD1TB流量，200额度全覆盖零自付，命名创建等运行，网络附加静态IP命名创建，默认防火墙22/80，脚本前加HTTPS443保存，随机节点端口装后加。Cloudflare域名DNS，无免费域名看ggff.net教程，加A记录aws3子域粘静态IP，关橙云代理灰云仅DNS，代理破坏Reality保存即生效。开源九合一GitHub仓库一行bash命令简介博客复制，无需第三方SSH浏览器易故障系统终端干净，下载默认.pem密钥，PowerShell/macOS/Linux含ssh，GUI Termius Tabby另讲，ssh -i密钥 ubuntu@静态IP，Ubuntu欢迎确认，sudo -i root clear，粘一行安装中文交互菜单输域名，无域名回车单节点，核心Xray6协议或sing-box11选Xray，后续对比。443开DNS生效签3个月免费TLS，脚本装Xray-core开BBR，记3随机TCP订阅/XHTTP/Vision端口，部署6协议+BBR演示删机。回Lightsail防火墙加3 TCP，sing-box Hysteria2/TUIC加UDP，确认443与随机端口。v2rayN GitHub Releases Assets下载对应包解压简体中文，高级路由后讲，域名TLS粘HTTPS订阅，6节点订阅无域名Ctrl+V单链，更新订阅6节点秒出，选VLESS Reality Vision，系统代理真实延迟305ms一次通。测试出口IP原生AWS俄勒冈双栈欺诈分1/100，Fast.com下载430上传660，未加载62ms加载67ms，ChatGPT简体中文零拦截。评分速度延迟、IP AI、成本5美元1TB额度零付新手。注意灰云、443先开随机端口、订阅/单链、删实例静态IP仍按小时计费。清理删实例确认，网络删未附加静态IP释放防闲置，Cloudflare删aws3 A记录。链接命令简介博客评论下题。

## 要点

- AWS200额度俄勒冈5美元双栈Ubuntu
- 静态IP脚本前开443
- Cloudflare灰云A记录勿代理
- 系统终端SSH九合一Xray6协议TLS BBR
- 装后加随机TCP/UDP端口
- v2rayN订阅或单链305ms
- 430/660Mbps欺诈分1 ChatGPT通
- 删实例静态IP DNS防扣费

## 全文转写稿

【来源：官方人工字幕（iVfKlfRVmxY.en.json3），第1次尝试成功】
[00:02] A $5/mo, 512MB RAM AWS Lightsail server —
[00:08] can it really run a fast, stable node service?
[00:12] Watch this live speed test climb to 430 Mbps.
[00:18] Hold on — there are 4 key details to watch along the way.
[00:24] Welcome to ILovestudy — Tech Reviews Ep.2.
[00:29] This beginner-friendly guide uses one Oregon instance end-to-end.
[00:37] Prep 1: an AWS account with $200 free credits.
[00:42] Check the card for Tech News Ep.1 to claim your $200 credits.
[00:50] Prep 2: a free domain on Cloudflare (or single node links without one).
[00:59] Core setup: launch $5/mo dual-stack Ubuntu and attach a static IP.
[01:08] No 3rd-party SSH app needed — use your OS built-in terminal with the key,
[01:17] then run the 9-in-1 script to deploy 6 Xray protocols.
[01:22] Finally, download Chinese v2rayN from GitHub and run 3 live tests,
[01:29] plus full cleanup of instance, static IP, and DNS to prevent charges.
[01:36] All links and commands are in the description and blog. Let's dive in!
[01:47] Step 1: Sign in to the AWS Console (set to Simplified Chinese).
[01:53] Search 'Lightsail' at the top or click it under Recently Visited.
[02:02] Click the orange 'Create instance' button at the top right.
[02:06] On the Create Instance page, global AWS accounts support Tokyo, London, Singapore, Oregon & more.
[02:20] Choose region: US West (Oregon, us-west-2).
[02:28] Select Linux/Unix platform and switch blueprint to 'OS Only'.
[02:35] Select Ubuntu 24.04 LTS for the best kernel and script compatibility.
[02:43] Keep the default Dual-stack networking (both IPv4 and IPv6).
[02:52] Pick the $5/mo plan: 512MB RAM, 2 vCPUs, 20GB SSD, 1TB transfer.
[03:01] With the $200 free credits from Ep.1, this plan is fully covered ($0 out-of-pocket).
[03:09] Name the instance Demo-Lightsail-V8 and click Create instance.
[03:16] Wait ~30s until status is Running, then open the instance.
[03:22] Open the Networking tab and click 'Attach static IP'.
[03:32] Name the static IP Demo-Lightsail-V8-IP and click Create and attach.
[03:39] Dedicated static IP: 44.229.102.170 (used consistently throughout).
[03:50] Scroll down to IPv4 Firewall — only ports 22 and 80 are open by default.
[03:57] Click Add rule to open HTTPS port 443 before running the script.
[04:08] Save and confirm HTTPS TCP 443; we will add random node ports after install.
[04:19] Port 443 is open — next let's bind our domain on Cloudflare.
[04:26] Step 2: Open your free domain's DNS page in Cloudflare.
[04:33] No free domain yet? Watch our previous $0 ggff.net Cloudflare tutorial.
[04:41] Click the blue 'Add record' button.
[04:48] Type A, enter aws3 for aws3.ilovestudycn.ggff.net.
[05:00] Paste the static IP 44.229.102.170 into the IPv4 address field.
[05:07] Note 1: turn off the orange proxy cloud and switch to grey DNS only!
[05:17] Proxying breaks Reality. Click Save with DNS only — live immediately.
[05:27] Step 3: Our open-source 9-in-1 script is hosted on GitHub (ilovestudy-node-9).
[05:37] Scroll down for the one-line bash command (copy from description/blog).
[05:44] Beginner question: do you need a 3rd-party SSH app?
[05:51] Not at all! Browser SSH can glitch — your OS terminal is cleaner.
[06:00] Click 'Download default key' to save the .pem key file locally.
[06:07] Open your OS built-in terminal (PowerShell / macOS / Linux all include ssh).
[06:18] If you prefer GUI SSH tools like Termius or Tabby, we'll cover them separately.
[06:27] Type: ssh -i key_path ubuntu@44.229.102.170 and press Enter.
[06:39] Ubuntu 24.04 welcome banner confirms we're in!
[06:45] Run 'sudo -i' for root, then 'clear' to keep commands in the top half.
[06:56] Paste the one-line install command — clean Chinese interactive menu.
[07:03] Enter domain aws3.ilovestudycn.ggff.net and press Enter.
[07:13] No domain? Just press Enter to skip and use single node links.
[07:20] Choose core: 1) Xray (6 protocols) or 2) sing-box (11 protocols).
[07:30] We pick 1 (Xray); we'll do a deep Xray vs sing-box comparison in Tech Explained.
[07:42] With port 443 open and DNS live, a genuine 3-month free TLS cert is issued!
[07:54] With TLS ready, the script installs Xray-core (6 protocols) and enables BBR.
[08:02] Note the 3 random TCP ports: sub 18443, XHTTP 11450, Vision 28936.
[08:15] Deploy complete: 6 Xray protocols + BBR ready (demo server deleted at outro).
[08:29] Step 4 (Note 2): return to Lightsail Networking → IPv4 firewall.
[08:38] Add TCP 18443, 11450, 28936 (also open UDP if using sing-box Hysteria2/TUIC).
[08:57] Green confirmation: 443, 18443, 11450, and 28936 are all live!
[09:08] Open the official v2rayN Releases page on GitHub (link in description/blog).
[09:17] Scroll to Assets and download the matching package (e.g. windows-64.zip).
[09:25] Unzip and launch v2rayN (Simplified Chinese UI); advanced routing coming soon.
[09:37] With a domain & TLS cert, paste the HTTPS subscription URL in Subscription Settings.
[09:50] Note 3: use subscription URL for all 6 nodes with a domain, or Ctrl+V a single link without.
[10:04] Click Update subscription — all 6 protocol nodes populate in seconds!
[10:12] Select VLESS Reality Vision (44.229.102.170:28936) as the active server.
[10:24] Enable system proxy and run real-delay test: 305 ms green — live on the first try!
[10:34] Step 5 Test 1: ilovestudyip.com confirms exit IP 44.229.102.170.
[10:49] Native AWS Oregon dual-stack IP with a fraud score of just 1/100.
[11:00] Test 2: Live bandwidth on Fast.com climbing smoothly and locking in,
[11:08] Download speed locks in at 430 Mbps!
[11:12] Details: 62 ms unloaded, 67 ms loaded, and 660 Mbps upload!
[11:24] Test 3: ChatGPT opens cleanly in Simplified Chinese with zero blocks.
[11:33] Scorecard 1 (Speed & Latency): 430 down / 660 Mbps up, 62/67 ms, 305 ms true ping.
[11:47] Scorecard 2 (IP & AI): 44.229.102.170 native dual-stack, fraud score 1, ChatGPT instant.
[12:01] Scorecard 3 (Cost): $5/mo + 1TB ($0 with $200 credits) — ideal for beginners!
[12:12] Note 1: turn off Cloudflare proxy and use grey DNS-only.
[12:22] Note 2: open 443 before install, then add random TCP ports (and UDP for Hysteria2/TUIC).
[12:37] Note 3: use HTTPS subscription for 6 nodes with a domain, or paste a single link without.
[12:49] Note 4: deleting an instance leaves its static IP billed hourly — let's clean up now.
[12:59] Step 6 Cleanup 1: click Delete and confirm destroying Demo-Lightsail-V8.
[13:10] Cleanup 2: open Networking and locate the unattached Demo-Lightsail-V8-IP.
[13:20] Click Delete to release 44.229.102.170 and prevent any idle charges.
[13:29] Cleanup 3: remove the test aws3 A record in Cloudflare to leave everything spotless.
[13:40] All links & commands are in the description and blog — comment your next topic!
[13:50] Thanks for watching — subscribe, like & share. See you next time, bye-bye!
