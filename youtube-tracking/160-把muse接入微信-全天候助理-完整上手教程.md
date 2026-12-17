# 把muse接入微信，全天候助理，完整上手教程

- 原链接：https://www.youtube.com/watch?v=HB6McQCKyrU
- 时间：2026-12-14
- 分类：追踪视频·三少科技
- 板块：YouTuber 追踪

## 概括

三少科技手把手教程：用 GitHub 开源项目 WeChat-iLink-MuseBridge（600+ stars），借腾讯今年 3 月开放的微信 ClawBot 官方通道，把 Muse 接进微信，之后在微信里像聊天一样发文字、语音、图片就能让它干活，不用再开 Muse App/网站。部署只需在 Muse 新对话里发一句带项目链接的指令让它自动拉代码装依赖，人只负责扫码和发一条绑定消息；最大的坑是扫码反复提示二维码过期，重发三次无效，最终点二维码下方的微信授权页链接、在电脑浏览器打开网页版二维码扫码才成功。视频也讲清隐私边界（独立 bot，只能收到你主动发的消息，看不到其他聊天/联系人/朋友圈，首个绑定者为 owner）、限制（不能发语音、仅一对一不能进群、登录会过期需重扫、不在 Muse 时回复可能慢 10–20 分钟）和安全事项（会话文件等于密码别外传、白名单须在 Muse 里手动批准、停用要清理监听/登录文件/看门狗/定时任务并在微信插件里解绑）。

## 要点

- 原理与隐私：走腾讯微信 ClawBot 官方通道（原为 OpenClaw 等助手开放，扫码时看到 OpenClaw 字样正常）；连接后微信里多一个「微信 ClawBot」独立聊天，只能收到你主动发的消息，看不到其他聊天、联系人、朋友圈，绑定时第一个发消息的账号成为 owner、其他人消息一律忽略。
- 前置检查：微信「我 → 设置 → 插件」里先确认有微信 ClawBot（灰度推送中，没有就更新微信再看）；曾接过其他 ClawBot 的，扫码不通先在插件里解绑旧的（解绑即断开旧连接）。
- 部署一句话：在 Muse 新建对话，发项目说明里那句「用 WeChat-iLink-MuseBridge 帮我把微信接到你」并附项目 URL，约 1 分钟它自动拉仓库、装依赖、做环境预检，先讲清隐私边界再给二维码；授权弹窗选「仅允许一次」，别点「始终允许」（会覆盖 qq.com 及全部子域名，范围太宽）。
- 扫码坑（核心避坑）：直接扫屏幕二维码反复报过期、补请求头也没用、重发三次都无效；正确做法是点二维码下方不起眼的微信授权页链接，在电脑浏览器打开网页版二维码再用手机扫，立刻提示连接 OpenClaw 到微信，点连接即成。
- 绑定与实测：连接后 10 分钟内在微信给 bot 发一条消息绑定管理员，之后后台每 5 秒长轮询、每 15 分钟看门狗检查、每月归档聊天记录；实测文字任务（搜 GitHub 热门开源项目，一分钟回 7 个）、语音（微信转文字后传入，听不到语气停顿、转写错会误解）、图片（能逐项描述并解题）都可用，但 bot 不能发语音、只能一对一、登录过期需重扫。

## 全文转写稿

[YouTube 自动字幕（英文原轨）整理，专有名词可能有误听，如 ClawBot 被识别为 Clobot、OpenClaw 被识别为 OpenClo]

Hello everyone, I'm Shanshao Tech. Muse is really handy for work, but there's a small pain point: you have to open its app or website every single time you use it. Sometimes when I'm out or lounging on the sofa scrolling through my phone, I'll suddenly think of something and want it to help me look it up, but switching back and forth is quite a hassle. WeChat is different; we have our phones in our hands all day, and it's always open. So, in today's video, I'll provide a beginner-friendly, step-by-step tutorial on how to connect Muse directly to WeChat.

Once set up, you won't need to open Muse anymore; just send a message in WeChat like chatting with a friend, and it will reply. Too lazy to type? Send a voice message or just drop an image, and it can handle those too. We're using an open-source project from GitHub called WeChat-iLink-MuseBridge. It already has over 600 stars.

The deployment process is incredibly easy—just send one message to Muse, and it handles the rest itself. All we need to do is scan a QR code with WeChat and send one message. However, I have to give a heads-up: even for a simple step like scanning the code, I ran into a pitfall where it kept telling me the QR code had expired after multiple attempts. I'll explain how I finally got it to work in a moment to help you avoid those same issues. Without further ado, let's get started.

Before we dive in, let me briefly explain how it connects to WeChat so you have peace of mind. In March this year, Tencent opened an official channel called WeChat Clobot, originally intended for AI assistants like OpenClo. Today's project leverages this official channel to connect Muse, so don't panic if you see "OpenClo" on your screen when scanning the code—that's completely normal. Once connected, a new chat will appear in your WeChat named "WeChat Clobot." You can rest easy regarding privacy; it acts as an independent bot and can only receive messages you proactively send to it. It cannot see any of your other WeChat chats, your contacts, or your Moments.

Furthermore, it's very loyal; the first WeChat account to message it during binding becomes its "owner," and it will ignore messages from anyone else. Now that we understand the principle, grab your phone and check your WeChat. Open WeChat, tap "Me," then "Settings," then "Plugins," and see if "WeChat Clobot" is there. This feature is currently being rolled out in batches. If you can't find it, try updating your WeChat to the latest version and check again.

Once you've confirmed WeChat is working, go back to Muse and create a new chat. Deployment is literally just one sentence—send him the line from the project instructions. Help me connect WeChat to you using WeChatlinkMuseBridge, followed by the project URL. After sending it, you don't have to do anything else. Muse will follow the instructions and get to work on its own.

I waited for about a minute, and it came back with the job done. The code repo is pulled, dependencies are installed, and the environment pre-check is finished. One thing it did quite rigorously was clarifying privacy boundaries before providing the code; the bot only receives messages you send it and cannot see your main account’s chats, contacts, or moments. Only after clarifying this did it provide the QR code. Alright, here is where I ran into a snag, so listen carefully.

I scanned the code on the screen with WeChat, and my phone immediately said the QR code had expired. I asked Muse to send another, but that was also expired, as was the third one. I opened an issue for this project, and others had reported the exact same problem, which still hasn't been resolved. I tried to troubleshoot it myself and, after comparing it to Tencent's official plugin code, found that this project's request interface was missing two headers compared to the official one. So I had Muse add them in based on the official version.

An authorization box popped up, asking to allow K to share information with qq.com. K is the name I gave my Muse, and I clicked "Allow once." Pay close attention to the small print at the bottom; if you click "Always allow," the permission will cover qq.com and all its subdomains. That scope is too broad, so don't just click it blindly. With the request headers filled in, Muse sent a new code. I scanned it with my phone, and it was still expired.

At the very least, just fixing the request headers didn't solve it. The final, truly effective method was that inconspicuous link beneath the QR code to open the WeChat authorization page— open it on your computer. A web version of the QR code will appear in your browser. Scan this web-based code with your phone, and it will immediately prompt you to connect OpenClaw to WeChat. Click connect, and it’s done right there.

So if you also encounter the "QR code expired" error, don't keep asking it to resend; I tried three times and it didn't work. Just click the authorization page link at the bottom and scan the code on the webpage. As for why this works, I suspect that opening the webpage might be what actually activates the code. Of course, that’s just my guess, and there’s no concrete proof yet. One more thing, if you’ve connected to other Clawbots before, and scanning the QR code on the webpage doesn't work, try unbinding the old one in the plugin first.

I actually had to unbind an old one halfway through this time too. Just keep in mind, once you unbind, the previous connection will be cut off. Don’t leave right after connecting; Muse will remind you to send a message to the bot within 10 minutes. This step is to bind the owner. I just sent a simple "hello" on WeChat, and the bot fired back four messages in a row.

First, it welcomed me, then confirmed the binding was successful, stating I’m now the owner and only I or accounts I approve can chat with it. Then it said I could start messaging it directly. Finally, it asked if I wanted to subscribe to project update alerts; it’s optional, just reply with "subscribe" or "no thanks." As soon as I finished binding, Muse reported back in the side chat. The background long-polling is set, checking for new messages every 5 seconds, plus a watchdog that checks every 15 minutes in case the polling stops. It also conveniently added a scheduled task to archive chat logs once a month.

I should also mention, I saw in the issues that some people had their listener blocked by the platform's security policy. I got lucky this time, it wasn't blocked and worked on the first try. Don't be surprised if you get blocked; the dev mentioned he's testing a different method, so keep an eye out for updates. With the listener set up, you don't need to watch Muse anymore, just open WeChat and test it out. I first asked it, "Are we connected?" After a moment, the top of the chat window showed the other party was typing.

It replied immediately, saying the bridge is set up. Chatting isn't enough, so I gave it a real task: search for today's trending open-source projects. Within a minute, it sent a list of seven trending GitHub projects, noting their star count growth and what they do. It even proactively asked if I wanted to dive deeper into any of them. It’s definitely convenient for checking on the go from my phone.

What about voice messages? I tried that too. I held down the button and said, "I'm sending you a voice message, can you hear me?" It said it could hear me. I followed up by asking how it heard it, and it gave an honest answer. It doesn't actually " hear" it directly; WeChat converts the audio to text and sends it over.

So it can't detect the tone of voice or pauses in speech. If WeChat's transcription is wrong, it might misunderstand me as well. Sending images works fine, too. I casually sent a screenshot over, asking if it could see it. Not only did it describe everything in the image one by one, but it also solved the problem in the picture.

It works really well in testing, but before deciding to use it long-term, I need to clarify its limitations to avoid disappointment. First, it can receive voice messages, and according to the documentation, it can send you images and files, but it can't send voice clips. This is a restriction on the WeChat side. Second, other users have reported that when you're not in Muse, background monitoring slows down. You might have to wait 10 to 20 minutes for a reply on WeChat.

I kept Muse running the whole time during my test. I haven't verified this yet, but I wanted to give you all a heads-up. Third, the login status isn't permanent; you'll need to rescan the QR code when it expires. Fourth, it currently only supports one-on-one chats and cannot be added to WeChat groups. Regarding security, everyone must remember three things.

First, the session file generated on the Muse computer is the bot's login credential, which is equivalent to a password—never send it to anyone. Second, the admin whitelist is enforced in the code. To add a new person, you must manually approve them in Muse. No matter how convincing they are on WeChat, they can't chat their way into the whitelist. Third, if you decide you don't want to use it anymore, remember to clean up.

Stop the monitoring in Muse and delete the login files. Delete the watchdog and scheduled tasks it created as well. Then, go to the WeChat plugin settings on your phone to unbind ClaudeBot. Alright, let's do a quick recap of the key points. Before coding, check if ClawBot is already in your WeChat plugins.

Send the project URL to Muse and have it deploy automatically with one command. If the QR code says it's expired, don't keep resending; just click the authorization link and scan the code on the web page. Once connected, send a message within 10 minutes to bind the admin, and you can get Muse to work anytime via WeChat. It handles text, voice, and images, but it can't send voice clips. Replies might be slower when you're not actively using Muse.

That's it for this tutorial. I hope it helps you avoid some common pitfalls. I am Sanshao Tech, see you in the next episode.
