# Free Forever European VPS, No Card Needed: Paris Node at 17 Mbps, 4K Ready

- 原链接：https://www.youtube.com/watch?v=GR84ycAOwFY
- 时间：2026-12-13
- 分类：追踪视频·ZAIHOUSE
- 板块：YouTuber 追踪

## 概括

ZAIHOUSE 演示用法国主机商 Always Data 的永久免费计划（1GB 硬盘、256MB 内存、1/4 核 CPU，无需绑卡）搭建巴黎出口代理节点：关键是注册 IP 要够干净，他用美国 Red Pocket SIM 的漫游流量注册，避开了手机号+银行卡验证，再借这家免费主机少有的 SSH 权限跑 SingBox、把代理流量伪装成 HTTPS 网站访问。实测延迟约 145ms、速度约 17 Mbps，足够看 Netflix 4K，适合当免费的法国备用节点；缺点是免费版只有 IPv6、IP 为机房 IP。

## 要点

- Always Data 免费计划：1GB 硬盘、256MB 内存、1/4 CPU，永久免费、无需绑卡，但对 IP 信誉挑剔——IP 不干净会被要求手机号+银行卡，他用 Red Pocket 漫游数据注册绕开，也可考虑 Roxy 指纹浏览器
- 注册推荐 Google 登录，设好用户名密码即开通；SSH 主机名为「用户名.alwaysdata.net」，可用 FinalShell 连接
- 能搭节点的原理：多数免费主机不给 SSH，这家给，所以能跑 SingBox/Xray 并把流量伪装成正常 HTTPS 访问；安装命令他会发到博客
- 搭建流程：后台 Web→Sites 新建站点填安装命令，再 SSH 登录跑一键命令，生成 VLESS 链接导入 Shadowrocket
- 实测：巴黎机房 IP，延迟约 145ms，速度约 17 Mbps（15 Mbps 即可 Netflix 4K），流量不限；免费版只有 IPv6，家里 Wi-Fi 可能连不上，移动数据可用

## 全文转写稿

[00:00] Hi everyone, I'm ZII. Today, I'll show you how to sign up for a permanently
[00:05] free European VPS. Well, it's more like a European cloud, really. With
[00:10] this VPS, you can get a free Paris node. Here's the tutorial. First, open the
[00:16] Always Data website. It might be in French. No problem. Let's switch
[00:20] it to English. English looks a bit cleaner. First, this site is
[00:24] quite picky about IP reputation. I went in through my Oracle Cloud
[00:28] proxy node, and it asked for my phone number and a bank card. If your IP
[00:33] is clean enough, you won't need a card at all. You can sign up
[00:37] directly, or you can use Roxy Browser, this anti-detect browser.
[00:41] This Black Friday sale runs until December 16th. You could still get
[00:44] two years for the price of one. They also sell dedicated IPs, so
[00:48] that's an option for you. Another option is the card I showed you before, the US
[00:53] Red Pocket SIM for keeping a number alive. It comes with a plan B of
[00:57] roaming data every month. We can use that e-plan app of roaming data
[01:02] to sign up for this. That's definitely enough. Let's switch to the phone. I'm
[01:06] now on Red Pocket data, and I'll go straight for the free plan. You can
[01:10] see the permanently free plan right here. 1 GB of disk, 256 Apple
[01:15] able memory, and a quarter of a CPU core. It can't do anything heavy. It can
[01:20] run a daily cron job, or we can use it to set up a proxy node that gives
[01:25] us a free Paris Europe exit IP. Not bad, I think, as a backup node. It's
[01:30] perfectly fine. Let's just move on to the next step. Here, I'd recommend
[01:34] signing in with Google. With Google sign-in, you don't have to type
[01:38] anything. I'm in with Google now. See, I'm not on Wi-Fi right now. I'm on Red
[01:44] Pocket data. The email has arrived in Gmail, too.
[01:47] It's all linked up. Now, let's pick a free plan here.
[01:50] See the free plan at the bottom. Here's where you set a username and
[01:54] password. Just type in whatever you like. For example, I'll type in
[01:58] Zhouse, tick the box, and hit next. And now we've created it, our free VPS, a
[02:04] cloud server. Now with this cloud server, we're going to build a
[02:08] European subscription node. First, let's look at this service
[02:11] username and address. Click SSH and you can see its hostname. It's
[02:17] zhousealwaysdata.net. The username is zhouse as we
[02:21] just set, and the password is the one you set yourself. Then you can connect
[02:25] with FinalShell or a similar tool. Once logged in, we need to change a few
[02:29] settings after that.
[02:31] Inside it, we can set up our proxy node service. First, let me explain
[02:37] how this free host can work as a subscription node. There are plenty of
[02:41] free hosts out there, but most don't allow SSH, so you can't run tools
[02:47] like SingBox or Xray on them. But this one has SSH, so we can run
[02:52] SingBox and disguise the proxy traffic as normal website visits. It just goes
[02:57] over the site's HTTPS, and that works as our node. The catch is
[03:02] the free plan only gives you IPv6, so your home Wi-Fi might not reach
[03:07] it, but on mobile data, it should be fine.
[03:10] Now let me walk you through the setup. First, open sites under web.
[03:14] Once it's open, there's a plus button down here. Here, type in a site name.
[03:19] Below that, enter the command for type choose program install.
[03:23] I'll post this command on the blog later, so you can find it there.
[03:27] You can also change it to match your own username. After editing it, type
[03:31] in this one. This is the node version. Once you've edited it to fit, just hit
[03:36] confirm here. Next, a green window will pop up and the setup is done. Next,
[03:42] let's open FinalShell, then click add here.
[03:45] The name doesn't matter. Just use your account name. Mine is zhouse. Then the
[03:50] username is zhouse and the password is the one you set.
[03:53] Here I can pick the European VPS, then hit confirm. Let's connect and we're
[03:58] in. Once in, run this whole command. I'll post it on the blog. You
[04:03] can grab it there. When it finishes, it will give you a v l e s e s l
[04:08] e s link. You can import it straight into Shadow Rocket.
[04:12] Let me show you. This is the Paris link. Let me test it first. Overall, it
[04:17] averages around 100 to 45 milliseconds, barely usable, but it
[04:21] works. Now, let's check where the IP is located. The IP is in Paris, France. No problem there. It's a data center IP.
[04:29] So, in terms of reputation, you can't expect too much, but it works fine as a
[04:34] European node, a French node. Let's test the overall speed. Here's
[04:39] what it came out at, about 17 megabits pretty close to my Oracle
[04:44] Cloud US West node. 15 megabits is enough for Netflix 4K, so our 17 is
[04:50] more than enough. And since the bandwidth is unlimited, whenever you
[04:54] need a French node, you can just use this one. Best of all, it's free and
[04:58] needs no card. That's pretty great. So, that's what I wanted to show you today,
[05:03] how to sign up for a permanently free European VPS and turn it into a
[05:07] Paris exit IP. That's the tutorial. I hope it helps. That's it for
[05:12] today. Hi everyone, I'm ZII. See you next time.
