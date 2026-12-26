# Codex CLI Just Got INSANELY Powerful!

- 原链接：https://www.youtube.com/watch?v=Z2Nt8iKZ1Mk
- 时间：2026-12-25
- 分类：追踪视频·Julian Goldie SEO
- 板块：YouTuber 追踪

## 概括

Julian Goldie SEO 介绍 OpenAI Codex CLI v0.178.0 更新，重点是新增的 /goal 与 /persistent 模式，让编程代理能更长时间自主工作。视频还涵盖 tab steering、/status 与更完善的 JSON 报告等变化，并将这次更新概括为 Codex 从基础助手转向更少盯守、更多引导的自主工作者。

## 要点

- 版本为 Codex CLI v0.178.0，视频设有介绍 GPT 6.3 Astra 模型的章节
- 新增 /goal 与 /persistent 命令，旨在让编程代理长时间自主运行
- 讲解 tab steering 及其实际用例，以及 /status 命令和用量警告
- 介绍 Codex Exec JSON、详细日志，以及权限、清理和可靠性修复
- 核心观点是减少对代理的盯守，转为更多引导

## 全文转写稿

【来源：官方自动字幕（Z2Nt8iKZ1Mk.en-orig.json3），第1次尝试成功】
[00:00] Cursor CLI just got insanely powerful.
[00:03] That's not clickbait. OpenAI quietly
[00:06] pushed out version 0.178.0,
[00:10] and it changes how this tool actually
[00:12] works.
[00:13] Here's the thing. Up until now, Cursor
[00:15] was like a helper you had to talk to
[00:17] every few minutes. You gave it a small
[00:20] job, it did the job, then it stopped and
[00:22] waited for you again.
[00:24] This update breaks that pattern
[00:26] completely. Let me explain what Cursor
[00:28] even is, quick, for anyone who's never
[00:31] touched it. Cursor is OpenAI's coding
[00:34] agent.
[00:35] You type what you want built right in
[00:37] your terminal, and it writes the code,
[00:39] runs it, and fixes mistakes. Think of it
[00:42] like having a worker sitting at your
[00:43] computer who actually listens.
[00:46] Now, the first change. New chats in
[00:49] Cursor now default to a new model called
[00:51] GPT-6.3
[00:54] Astra. If your account doesn't already
[00:56] have a model picked, this is the one
[00:58] you'll get. And there's a neat little
[01:00] feature alongside it called Try in this
[01:02] thread. That lets you test a different
[01:05] model for just one conversation without
[01:07] touching your normal settings, so you
[01:09] can experiment without messing anything
[01:11] up.
[01:12] Simple, but useful. Now, here's where it
[01:15] actually gets interesting. Two new
[01:17] commands just landed. They're called
[01:19] slash goal and slash persistent.
[01:22] Think about it like this. Before, Cursor
[01:25] was like an employee who needed a new
[01:27] instruction every five minutes. Now,
[01:30] with slash goal, you can give it one big
[01:33] objective, and it works toward that
[01:35] objective the whole time.
[01:37] Not one task, one mission. And slash
[01:40] persistent takes it further. It lets
[01:42] Cursor keep working on something
[01:44] complicated for a long stretch instead
[01:47] of treating every single message like a
[01:49] brand new tiny request.
[01:51] OpenAI themselves said persistent tasks
[01:54] can run for over a day in the right
[01:57] situation. That's not every single task,
[02:00] but it shows you the direction this is
[02:01] heading. Here's a simple way anyone
[02:04] could use this. Say you run a business
[02:06] and you want a tool that tracks your
[02:08] leads. Instead of asking for one tiny
[02:11] piece at a time, you give Codex one
[02:13] goal.
[02:14] Build me a lead tracker with customer
[02:16] names, their status, and a way to search
[02:19] them. Then you let it work. And while
[02:21] it's working, there's a feature called
[02:23] tab steering.
[02:25] This lets you jump in and redirect it
[02:27] mid-task, even while it's quiet in the
[02:29] background. So if halfway through you
[02:32] decide, actually, make the mobile
[02:34] version better, you just tell it.
[02:37] You don't have to start over. You guide
[02:39] it like you'd guide a person halfway
[02:41] through a job. All right, quick pause
[02:43] here before I show you the next part,
[02:45] because this next feature ties straight
[02:47] into something we teach inside the AI
[02:49] Profit boardroom.
[02:51] We've actually built a 30-day Codex
[02:53] roadmap for members. Day one is setting
[02:56] up your first goal and getting
[02:58] persistent mode running safely. Day two
[03:01] is learning to steer a task mid-run
[03:04] without breaking it.
[03:05] Day three is connecting Codex to a real
[03:08] project, like a lead tracker or an
[03:10] internal tool. We run four coaching
[03:13] calls every week where members bring
[03:15] their actual Codex setups and get help
[03:18] live. And a lot of them are already
[03:20] running this exact stack for their own
[03:22] businesses. Link in the description or
[03:24] go to aiprofitboardroom.com.
[03:27] Okay, let's keep going because there's
[03:29] more here.
[03:30] Next up is something small but genuinely
[03:33] helpful. The slash status command now
[03:36] shows your monthly usage if you're on a
[03:38] supported plan. It also gives you two
[03:41] warnings.
[03:42] One shows up when you're getting close
[03:43] to your limit. The second shows up when
[03:46] you're really close. Think of it like a
[03:48] fuel gauge. You're not driving blind
[03:50] anymore. You know exactly where you
[03:52] stand before you run out.
[03:55] Why does this matter for anyone using AI
[03:57] tools day to day? Because the biggest
[04:00] fear people have with automation is
[04:02] losing control of it. This fixes part of
[04:05] that. You can see your usage building up
[04:07] in real time instead of finding out
[04:10] later. Now, here's a bigger one. The
[04:12] command codex exec JSON just became way
[04:16] more useful. Let me explain it simply.
[04:19] This command lets codex run tasks
[04:21] automatically without you sitting there
[04:24] watching it. The update means it now
[04:26] reports way more detail about what's
[04:28] actually happening while it works. It
[04:30] shows when a tool gets used. It shows
[04:33] when the system checks in for approval.
[04:35] It shows when a smaller helper task runs
[04:37] inside the bigger one, and it separates
[04:40] warnings from real errors so you're not
[04:42] confused about what's actually broken.
[04:45] Think of it like a security camera for
[04:47] your automation. Before, you just saw
[04:50] the final result. Now, you can see the
[04:52] whole trail step by step of what
[04:55] happened to get there. Outside of the
[04:57] big six, there's a batch of quieter
[05:00] fixes that actually matter a lot if you
[05:02] use this daily. Permissions now carry
[05:04] over properly when you switch, resume,
[05:07] or fork a conversation, so you're not
[05:09] accidentally giving access you didn't
[05:11] mean to give.
[05:12] If a task is running and your
[05:14] permissions can't be confirmed in time,
[05:16] Codex now holds the request instead of
[05:19] guessing. Resuming or forking a task now
[05:22] keeps your model and settings exactly as
[05:25] they were.
[05:26] And on the cleanup side, local processes
[05:28] shut down properly now instead of
[05:30] lingering in the background. None of
[05:32] these make headlines. All of them make
[05:35] the tool more reliable. Step back from
[05:37] all of it for a second, and here's the
[05:39] real story. Codex isn't just answering
[05:42] questions anymore. It's holding a goal.
[05:45] It's working through it. It's letting
[05:47] you guide it mid-task. It's reporting
[05:49] what it did, and it's warning you before
[05:52] you run into a limit. A year ago, most
[05:55] of these tools could handle a single
[05:58] small task before needing you again. Now
[06:00] we're looking at a tool that can carry a
[06:02] full objective and keep moving on its
[06:05] with you checking in and adjusting
[06:07] instead of micromanaging every step. And
[06:10] look, I get the skepticism. Some of you
[06:13] are thinking, this sounds great in
[06:15] theory, but it'll still mess things up
[06:17] halfway through.
[06:18] That's fair. No automation tool is
[06:21] flawless, and you should still check its
[06:23] work. But the direction here is clear.
[06:25] Less babysitting, more guiding. So, what
[06:29] should you actually do with this?
[06:31] If you're a business owner, start small.
[06:34] Pick one repetitive task in your
[06:36] business, something simple like
[06:38] organizing leads or building a basic
[06:40] tracker, and try giving Codex one clear
[06:43] goal instead of 10 small instructions.
[06:46] If you manage a team, look at where your
[06:48] people are stuck doing the same manual
[06:50] steps over and over, and ask whether a
[06:53] goal-based tool like this could carry
[06:55] part of that load.
[06:57] And if you're just getting into AI tools
[06:59] in general, don't try to learn
[07:01] everything at once. Pick one feature
[07:03] from this update, like goal mode, and
[07:06] just practice with that single thing
[07:08] this week.
[07:09] Here's the human part of this, because I
[07:11] think it matters more than the tech.
[07:13] Tools that can hold a goal and keep
[07:15] working without you are going to change
[07:18] how teams are built.
[07:20] Some roles will shift. Some tasks will
[07:22] disappear completely. And that's
[07:25] uncomfortable to say out loud, but the
[07:27] businesses and the people who learn to
[07:29] guide these tools early are the ones
[07:32] who'll be steering the change instead of
[07:34] reacting to it after it's already
[07:36] happened. There's a window right now
[07:38] where most business owners haven't
[07:40] figured any of this out yet. They don't
[07:42] know goal mode exists. They don't know
[07:44] Codex can run unattended and still take
[07:47] direction. That window won't stay open
[07:50] forever because tools like this get more
[07:52] mainstream every month. Inside the AI
[07:55] Profit Boardroom, we're covering exactly
[07:58] how to use this update to automate real
[08:00] work with daily tutorials the moment
[08:03] something like this drops, four live
[08:05] coaching calls every week, a prompt
[08:08] library built for tools like Codex, and
[08:10] a member map so you can connect with
[08:12] others already using it near you. Link
[08:15] in the description or go to
[08:17] aiprofitboardroom.com.
