# Ollama JARVIS That Runs FREE Forever!

- 原链接：https://www.youtube.com/watch?v=a5Sm6XRLaA4
- 时间：2026-12-26
- 分类：追踪视频·Julian Goldie SEO
- 板块：YouTuber 追踪

## 概括

Julian Goldie SEO 演示如何用 Ollama 在 Mac 上搭建可免费、100% 离线运行的 JARVIS 个人助理，无需账号和 API 密钥，数据不离开本机。视频包含基于个人笔记回答的现场演示、3D“第二大脑”、离线语音与工具调用，以及约 2 分钟的安装设置。

## 要点

- 隐私优先：强调零云端调用、零字节外发，私人笔记不上传服务器。
- 笔记问答：展示 JARVIS 从个人笔记中回答问题，并以 3D 星系形式呈现笔记，提问时相关笔记会亮起。
- 本地功能：包含 Kokoro 离线语音、将“记住这件事”保存到文件的记忆功能，以及定时器、笔记和打开应用等工具调用。
- 系统监控与选型：展示 CPU、内存和每秒 token 数，并说明不同 Mac 内存适合的本地模型。
- 快速上手：设置涉及 Ollama、3 个模型和 node server.js，并介绍添加笔记、训练 JARVIS 和使用语音的前 10 分钟流程。

## 全文转写稿

【来源：官方自动字幕（a5Sm6XRLaA4.en-orig.json3），第1次尝试成功】
[00:00] Jarvis that runs free forever and it's
[00:02] 100% offline. Where do your private
[00:05] notes go when you ask an AI about them?
[00:08] Somewhere you can't see. Now picture a
[00:10] Jarvis that lives only on your Mac.
[00:12] No Wi-Fi needed, no accounts, no one
[00:15] watching. So why is almost nobody
[00:18] building this? This is Jarvis Local
[00:21] Core, a personal assistant that runs
[00:23] completely offline on my Mac.
[00:25] It's available inside Agent OS and we're
[00:27] using it in this video. Stay to the end
[00:30] because I'll show you how to run it in
[00:31] about 2 minutes. Let's start with a live
[00:34] demo. I ask Jarvis where he's running.
[00:36] He says 100% offline on my Mac. Then I
[00:40] ask what my day looks like. He says, I
[00:42] wake at 6:00, gym at 7:00, deep work
[00:45] from 9:00 to 12:00 with no meetings,
[00:47] then I record videos and take a walk
[00:49] after lunch.
[00:50] He pulled that from my own notes. The
[00:53] dashboard has a glowing reactor in the
[00:55] middle, a 3D galaxy of my notes on the
[00:57] right, and every model on the left. Why
[01:00] build it like this?
[01:02] I wanted Jarvis from the films, but
[01:04] private. Client notes, business plans,
[01:07] my daily routine. None of that should go
[01:09] to a server. So it all runs on Ollama,
[01:12] which runs AI models on your own
[01:14] computer. My Mac is an M4 with 16
[01:18] gigabytes, a normal machine. The project
[01:21] is one server file and one web page. No
[01:24] accounts, no API keys, nothing to
[01:27] install from NPM.
[01:28] On the left is the neural core. It lists
[01:31] every model I've downloaded. Gemma 3 at
[01:35] 4 billion parameters, Qwen 2.5 at 7
[01:38] billion, and GPT OSS at 20 billion. Each
[01:42] card shows the size, whether the model
[01:44] can use tools, whether it can see
[01:46] images, and how much memory it fills.
[01:49] Blue bar, it fits comfortably. Orange,
[01:52] it takes most of your machine. I keep
[01:54] Jarvis on Qwen 2.5. It's quick, it can
[01:58] use tools, and it leaves free. In the
[02:01] middle is the reactor. Cyan when he's
[02:03] waiting, amber when he's thinking, red
[02:06] when he's listening. When he talks, the
[02:09] rings move with his voice. That voice is
[02:12] Kokoro, an open source voice that runs
[02:14] on your Mac, so it starts instantly. The
[02:17] spoken replies in my demos were voiced
[02:19] with Kokoro after recording. I ask how
[02:21] the system is holding up, and he says
[02:23] it's running efficiently. Telemetry
[02:26] shows CPU, memory, tokens per second,
[02:29] and how long the first word took.
[02:31] On my Mac, Quinn runs at about 20 to 30
[02:35] tokens a second. Now, my favorite part,
[02:38] the second brain, and I'll show you the
[02:40] moment one note out of all of them
[02:42] lights up.
[02:43] This galaxy on the right is my notes.
[02:46] Every dot is a markdown file. Each color
[02:49] is a folder. Jarvis turns every note
[02:52] into an embedding. Quick pause before I
[02:54] show you the next part. We've built a
[02:56] complete 30-day roadmap for Agent OS,
[02:59] and the full Agent OS zip file is inside
[03:02] the AI Profit boardroom, ready to
[03:04] install. Jarvis local core is available
[03:07] inside Agent OS, so what you just saw is
[03:10] something you can learn to run yourself.
[03:13] There are four coaching calls every
[03:14] week, so if you get stuck on this tool,
[03:17] you can bring your question to the call.
[03:19] You also get the second brain template
[03:21] with a short guide for each project.
[03:23] Link in the description or go to
[03:25] aiprofitboardroom.com.
[03:28] Now, my favorite part, which is a list
[03:30] of numbers that captures what the note
[03:32] means. He does that with a small local
[03:34] model called MXbai embed large, then
[03:37] plots the notes in 3D. Notes about
[03:40] similar things sit close together. You
[03:42] can drag the galaxy to spin it and hover
[03:45] over a dot to see the file.
[03:47] Now, watch what happens when I ask a
[03:49] question. I ask, what are my Q4 goals?
[03:53] He lists publishing three YouTube videos
[03:55] a day, growing the community, launching
[03:58] an AI assistant course, and moving
[04:00] routine AI work onto models. The Q4
[04:04] goals note lights up and a line shoots
[04:07] out to it from the center. I never told
[04:09] him which file to open. Next, memory.
[04:13] Tell Jarvis a fact, starting with the
[04:15] words remember that. He saves it to a
[04:17] file on your Mac. It joins the galaxy as
[04:19] a new red dot, so it's still there after
[04:22] a restart. But memory is only half of
[04:24] what makes this more than a chatbot.
[04:27] The other half is tools. On a model that
[04:30] supports tools like Qwen 2.5, Jarvis can
[04:34] do things as well as talk. A tool call
[04:37] just means he runs a small action
[04:38] instead of only writing text.
[04:40] He can set a timer, write a note, and
[04:43] open apps on your Mac. A timer shows up
[04:46] at the top and counts down. When it
[04:48] ends, he tells you out loud. A note
[04:50] becomes a new markdown file and a new
[04:52] dot in the galaxy.
[04:54] Say open calendar and calendar opens.
[04:57] Every tool call shows up in the
[04:59] transcript on the right in amber, the
[05:01] tool name, what it was given, and what
[05:03] came back. At the top, there's a privacy
[05:05] bar. It says offline. It counts every
[05:08] call to a local model. Cloud calls stay
[05:11] at zero and data sent stays at zero
[05:14] bytes.
[05:15] Now the big question. What Mac do you
[05:17] need? The model files tell you. In
[05:19] Ollama, Qwen 2.5 at 7 billion is 4.7
[05:24] gigabytes.
[05:25] Gemma 3 at 4 billion is 3.3. GPT OSS 20B
[05:30] is about 14. On my 16 gigabyte Mac, the
[05:34] 4 and 7 billion models feel smooth. The
[05:37] 20 billion model runs, but it fills most
[05:40] of the memory, which is why its bar is
[05:42] orange. More unified memory, which is
[05:45] the memory your Mac's chip shares, lets
[05:47] you load a bigger brain. Here's how to
[05:49] run it. First, install Ollama from
[05:53] ollama.com.
[05:54] Then pull three models in your terminal.
[05:57] Ollama pull Qwen 2.5:7b.
[06:01] Ollama pull Gemma 3:4b
[06:04] and Ollama pull MX by Embed large, which
[06:07] powers the second brain. Then go into
[06:09] the Jarvis folder and type
[06:11] nodeserver.js.
[06:13] Open your browser at localhost using the
[06:15] port the project gives you. You'll see
[06:18] the boot sequence, then the dashboard.
[06:20] And if you want it ready to go, Jarvis
[06:22] local core is inside Agent OS.
[06:25] Here's what I'd do in your first 10
[06:27] minutes. Open the brain folder and drop
[06:29] in a few notes. Your business, your
[06:31] goals, your clients, your content plan,
[06:34] your team, your weekly routine.
[06:37] Plain markdown files. They show up in
[06:39] the galaxy as soon as Jarvis starts.
[06:42] Then ask about your goals and watch the
[06:44] write note light up. Tell him three
[06:46] facts about how you work, starting each
[06:48] one with remember that.
[06:51] Now he knows you. To talk instead of
[06:53] type, hold the space bar or click the
[06:55] mic and let go when you're done. Two
[06:58] quick tips. One, pick your model by the
[07:01] cards. If you want timers, notes, and
[07:04] apps, choose a model that can use tools.
[07:06] Two, check the Amber tool calls in the
[07:09] transcript and the privacy bar at the
[07:11] top. That's how you see exactly what
[07:13] Jarvis did and that nothing left your
[07:15] Mac.
[07:16] So that's Jarvis local core, a local
[07:19] brain with Ollama, a local voice with
[07:22] Cocoro, and tools for timers, notes, and
[07:26] apps, all on your own Mac. You can use
[07:29] this tool inside Agent OS too. Right
[07:31] now, there's a window where most
[07:33] business owners haven't figured this out
[07:35] yet, and that window won't stay open
[07:37] forever. The way to get ahead is to
[07:40] learn the tool.
[07:41] Inside the AI Profit boardroom, you get
[07:43] daily tutorials so you learn a little
[07:45] each day. Four coaching calls every week
[07:48] where you can bring your questions about
[07:50] Agent OS, a prompt library so you start
[07:53] from working prompts instead of a blank
[07:55] page, and the member map so you can see
[07:58] who else is learning alongside you. The
[08:00] full Agent OS zip file is in there,
[08:02] ready to install with a complete 30-day
[08:05] roadmap. Link in the description or go
[08:07] to aiprofitboardroom.com
[08:10] and come join us.
