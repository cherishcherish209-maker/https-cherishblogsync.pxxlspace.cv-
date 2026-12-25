# 9 WILD Things I Built With Claude! 🤯

- 原链接：https://www.youtube.com/watch?v=WMzd0eU7Wxg
- 时间：2026-12-21
- 分类：追踪视频·Julian Goldie SEO
- 板块：YouTuber 追踪

## 概括

作者倒数展示与自建仪表盘 Agent OS 相连的 9 个构建：从 Google AI Studio 生成预约工具、Hallmark 设计技能、Obsidian 笔记记忆、Nemotron 与 Gemma 4 本地模型、Claude 技能，到 Ollama、Agent OS 本身和第一名的 Hermes Agent。核心思路是每件工具只做一件事——Hermes 是工人、本地模型是大脑、Obsidian 是记忆、Agent OS 是仪表盘，Claude 等是专家——并给出新手先装三件套的下午上手路径。

## 要点

- Agent OS 是建在 Hermes 之上的仪表盘：工作区画廊以实时卡片展示每个构建，看板（待办/进行中/完成）显示哪个 Agent 在做什么及产出
- 9-7 名：Google AI Studio Build 模式一句话生成理疗诊所预约工具；Together AI 开源设计技能 Hallmark 用主题加 AI 味检查清单做出三种风格落地页；Obsidian 纯文本笔记作 Agent 共享记忆，改一处处处生效
- 6-4 名：NVIDIA Nemotron 3 Super 经 Ollama 作第二大脑与 Gemma 并排答题挑优；Claude 技能是教 Claude 按你的方式做一件事的指令文件夹，作者的客户 onboarding 技能一行命令生成欢迎邮件、清单和首周计划；Ollama 本地跑模型、数据不出机，大模型可同命令切云端
- 3-1 名：Agent OS 本身解决多 Agent 跟踪难题；Gemma 4 开源 Apache 2.0、140+ 语言、小版本可听音频，作者用 E4B 建了含关键词分组、博客、审计、meta/schema 的 SEO 实验室；Hermes Agent 开源、24 小时本地运行、可插任意模型、带记忆与技能沉淀、内置定时任务，可从 Telegram/Discord/Slack/WhatsApp 触达，Jarvis 是其语音层
- 新手三步：装 Ollama 拉 Gemma 4→装 Hermes 指向 Gemma→建 Obsidian 库写一页业务笔记，一个下午搭起懂你业务的私有 AI 工人

## 全文转写稿

[00:00] 9Wild, Things I Built with Claude What if one dashboard could run your whole AI team?
[00:07] Not a mock-up, a real one. It's called Agent OS. And today, I'm showing you 9 builds
[00:12] that all connect to it. Most people have never seen a setup like this. Ready to see what
[00:17] you've been missing? Quick look at Agent OS first. It's a dashboard I built on top of
[00:22] Hermes, an AI agent that runs on my own computer. It has a workspace gallery with a live card
[00:28] for each build, and a can-band board that shows which agent is doing what. Every tool in this
[00:34] video can be used inside Agent OS, and I'm using each one here. Claude is one of those tools,
[00:41] and I'll show you exactly which build it powers. Stay to the end, because I'll show you the three
[00:46] things to set up first. So let's count down from 9 to 1. 9. Google AI Studio, it has a build mode.
[00:55] You describe an app, and it writes the whole thing. My prompt asked for a booking tool for a
[01:00] physioclinic. Pick a service, pick a time slot, enter your details and see a confirmation. It runs
[01:08] right in the browser. That booking tool shows up as a live card in Agent OS. Number 8. Hallmark.
[01:15] It's an open-source design skill from Together AI. Pages made by AI often look the same
[01:21] with the same purple gradient and the same cards. Hallmark brings design themes, plus a checklist
[01:28] of the tells that make a page look AI-made. With it, I got one landing page in three looks.
[01:35] Warm editorial, clean Swiss grid, and soft and calm. All three sit in the Agent OS gallery,
[01:42] and you can use Hallmark inside Agent OS 2. Number 7. Obsidian. It's a notes app, and your notes
[01:49] are plain text files in a folder on your computer. My agents can read the same folder I write in.
[01:56] My brand voice, my processes, and my client notes all live there. Change one note, and every agent
[02:03] follows the new version the next time it runs. Obsidian works with Agent OS, and it's part of
[02:09] this setup. Number 6. Neumatron. It's Nvidia's family of open models. I run Neumatron 3 Super
[02:17] through Olama as a second brain. I built a side-by-side answer page that shows Neumatron and Gemma
[02:23] answering the same question next to each other, and I pick the best answer or mix them. That page
[02:30] is a live card in Agent OS 2. Number 5. Claude. This is where Claude comes in. Claude has skills.
[02:39] A skill is a folder of instructions that teaches Claude one job your way every time. Mine is a client
[02:46] onboarding skill, and I run it in Claude code. I type one line, on-board Harbour Physio. It writes
[02:53] the welcome email, builds the onboarding checklist, and drafts the first week's plan. Anyone on the
[03:00] team can run it, even if they've never written a prompt. Quick pause before I show you the next part.
[03:05] If you want to learn Agent OS properly, the full Agent OS zip file is inside the AI profit
[03:12] boardroom ready to install. We've built a complete 30-day road map to go with it, so you know what
[03:18] to set up first and what to learn next. You also get four coaching calls every week, where you can
[03:24] ask me anything about Agent OS and the tools around it. If you get stuck, you can message me.
[03:30] There are short guides for each build, plus the skills and prompts I use every day. Link in the description or go to AIProfitBorderM.com. Number 4, Olama. It runs AI models on your own computer.
[03:44] You install it, pull a model, and start chatting. On my screen, Claude calls Read0 and data
[03:52] sent reads zero bytes. Gemma, Nematron, and Jarvis all run through it. And when a model is too big
[03:59] for my Mac, Olama can run it in the cloud with the same command. Number 3, Agent OS itself.
[04:06] And now you can see what's behind it. When you run a lot of AI, the hard part is keeping track.
[04:12] So I built Agent OS on Hermes using its dashboard and can-band board. Screen 1 is the workspace
[04:20] gallery, with every build from this video as a live card. Screen 2 is the can-band board,
[04:26] to do, doing, done. Hermes picks up a task, moves it to doing, finishes it, and drops it in done.
[04:34] Each card shows which agent has it, and what it produced. Number 2, Gemma 4. It's Google's
[04:41] Open Model family. It comes in several sizes, from small ones for laptops, up to bigger ones for
[04:47] workstations. It's free to download, and it's open source under Apache 2.0. It supports over 140
[04:56] languages, and the small versions can take audio input too. I run the E4B version through Olama,
[05:02] so everything stays on my computer. From that one model, I built a full SEO lab with four tools.
[05:09] Keywords, groups, search terms by what the searcher wants, blogs write to full post with headings,
[05:16] a summary, and questions at the end. The audit scores the title, the headings, the content,
[05:22] and the internal links, then gives a fixed list. And the last tool makes meta descriptions,
[05:28] schema, and title ideas in one click each. Here's a real run. I ordered to the clinic page.
[05:35] The title was too long, there was no main heading, and there were no internal links.
[05:41] The lab handed me a fixed version, all on my own Mac. You can use Gemma inside Agent OS too.
[05:48] And number one, Hermes agent, the worker behind Jarvis. Hermes is an open source AI agent from
[05:55] News Research. It runs on your own computer 24 hours a day, and it can use any model you plug in,
[06:02] including Gemma. It can also run its work in Docker or over SSH. It has memory. It searches its own
[06:10] past conversations and builds a picture of you over time. It learns. When it solves a new kind of
[06:16] task, it can save the steps as a skill, and skills follow an open format so their portable files
[06:23] other agents can read. It works on a schedule with a built-in scheduler, so you can give it jobs
[06:29] like a morning report. And you can reach it from Telegram, Discord, Slack, WhatsApp, or right on
[06:36] your computer. Jarvis is the voice on top. I talk, Hermes does the job, and it tells me the result
[06:43] out loud. You install Hermes with one command from the new research GitHub,
[06:48] pick a model, and it's running. It's also the engine behind Agent OS, and you can use it inside
[06:54] Agent OS as your worker. Each piece does one job, and Agent OS keeps them all in one place, so you
[07:02] can see what's been built, and what your agents are working on. And because Hermes is open source,
[07:07] you can see how it all works. So here's the whole countdown in one line. Hermes is the worker.
[07:14] Gemma, Nematron, and Olama are the brains. Obsidian is the memory. Agent OS is the dashboard,
[07:22] and Claude, Hallmark, and AI Studio are the specialists. If you're starting today, start with
[07:28] three things. Install Olama and pull Gemma 4. Install Hermes and point it at Gemma. Then make
[07:35] an Obsidian Vault with one note about your business. That's a private AI worker that knows your
[07:41] business, set up in an afternoon. Here's the thing. There's a window right now where most business
[07:48] owners haven't figured this out yet, and that window won't stay open forever, so the smart move
[07:54] is to get ahead on learning these tools. Inside the AI Profit Boardroom, the full Agent OS zip file
[08:01] is ready to install with a complete 30-day roadmap to go with it. New tutorials land every day.
[08:08] Four coaching calls run every week, so you can ask questions live. There's a prompt library,
[08:14] plus the member map to help you find your way around. All of it is built to help you learn
[08:18] Agent OS faster and build better processes. Link in the description or go to AIPROFITBORDROOM.com.
