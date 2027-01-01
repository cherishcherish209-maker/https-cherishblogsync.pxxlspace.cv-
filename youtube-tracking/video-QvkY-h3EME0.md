# NEW Hermes Agent 1.1.2 Is INSANE! 🤯

- 原链接：https://www.youtube.com/watch?v=QvkY-h3EME0
- 时间：2027-01-01
- 分类：追踪视频·Julian Goldie SEO
- 板块：YouTuber 追踪

## 概括

Julian Goldie SEO 介绍 Hermes Agent 1.1.2，重点演示 checkpoints 功能，解决 AI 只做小修改却重写整个文件的问题，可将文件恢复到早期版本。视频还说明使用前需先开启的开关、该功能的限制，以及如何让不同电脑上的 agents 连接并共享同一个聊天。

## 要点

- 版本历史：只恢复单个文件到早期版本，撤销 AI 的整体重写
- 使用前需先启用 checkpoints，并了解哪些内容无法恢复
- 终端操作：介绍 checkpoints 与 rollback 的使用
- 跨电脑连接 agents，让它们共享同一个 group chat
- Memory 环节强调在保存前先审查变更；结尾建议更新后亲自测试一次恢复

## 全文转写稿

【转写开始 2027-01-01 08:50:00 CST｜转写成功 2027-01-01 08:53:17 CST】
【来源：官方自动字幕（QvkY-h3EME0.en-orig.json3），第1次尝试成功】
[00:00] New Hermes agent 1.1.2 is insane. Did
[00:03] your AI just make your work worse? You
[00:06] asked for one small fix. It rewrote the
[00:08] whole thing. So, is the good version
[00:10] gone? Maybe not, but there's one switch
[00:13] you need to find first. Hermes agent
[00:15] 1.1.2 just dropped, and it has a way to
[00:18] go back in time on a single file. I'm
[00:20] going to show you where that switch is
[00:22] and the limits you need to know before
[00:24] you trust it. And later on, there's a
[00:26] new trick that lets your agents on
[00:27] different computers talk in the same
[00:29] chat with no setup. First, the quick
[00:32] background. Hermes agent is an open
[00:35] source AI agent from Nous Research. An
[00:37] agent is an AI that can actually do
[00:39] things. It can read your files, change
[00:42] them, run commands, and remember what
[00:44] you told it. You can use it in a
[00:45] terminal or in the desktop app. That's
[00:48] really handy. It's also a little scary
[00:50] because an AI that can change your files
[00:52] can also change them in a way you don't
[00:54] like. This is where version history
[00:56] comes in. In Hermes desktop, you can now
[00:59] open a file and see its saved versions.
[01:01] You pick one by the time it was saved.
[01:03] You can look at it. You can compare it
[01:05] with the file you have right now. And if
[01:07] the old one is better, you bring it
[01:09] back.
[01:09] Only that file gets restored. Your chat
[01:12] stays as it is. Your other files stay as
[01:14] they are. The Hermes docs give a nice
[01:16] example. Say you edited a proposal and a
[01:19] spreadsheet together. You can bring back
[01:21] the earlier proposal and still keep the
[01:23] new spreadsheet. You can open this
[01:25] history from the file itself. You can
[01:27] also open it from the changed files card
[01:29] in your chat. So when Hermes tells you
[01:31] what it changed, the way back is right
[01:33] there.
[01:34] The history also belongs to your project
[01:36] folder, not just to one chat. So if you
[01:38] open a new chat in the same project, the
[01:40] saved versions don't vanish with the old
[01:42] conversation. That matters when you come
[01:44] back to the same files day after day.
[01:47] Now, here's the switch. In the desktop
[01:49] app, go to settings, then safety, then
[01:52] checkpoints. Turn it on. A checkpoint is
[01:55] just a saved snapshot of your files
[01:57] taken before Hermes changes them. It's
[01:59] off when start. And this part really
[02:01] matters. Turning it on will not bring
[02:03] back changes that already happened. So
[02:05] don't wait until something breaks. Go
[02:07] and switch it on before your next task.
[02:09] Quick pause before I show you the next
[02:11] part. If you want to learn Hermes step
[02:13] by step, come and join the AI Profit
[02:15] boardroom. We've got a 30-day Hermes
[02:17] roadmap that takes you from your first
[02:19] setup to everyday workflows. There are
[02:21] four coaching calls every week. So if
[02:23] you're stuck on a setting like
[02:25] checkpoints or anything else in Hermes,
[02:27] you can bring it to a call and ask. Link
[02:29] in the description or go to
[02:30] aiprofitboardroom.com.
[02:32] And if you'd rather start with our free
[02:34] community, that's the AI Success Lab.
[02:37] It's a place to learn how to use AI for
[02:39] real work next to other people who are
[02:41] learning too. You'll find the video
[02:43] notes from this episode in there so you
[02:44] can follow the checkpoint steps at your
[02:46] own speed instead of pausing and
[02:48] rewinding. It's a simple way to get
[02:50] started. The links are in the comments
[02:52] and the description. Okay, back to
[02:54] Hermes. Before you relax, you need to
[02:56] know what checkpoints don't do. Hermes
[02:59] doesn't save a new version after every
[03:01] tiny edit. It takes at most one snapshot
[03:03] per folder each time it takes a turn. So
[03:06] if it makes five edits to your file in
[03:08] one go, you can't step through all five.
[03:11] You go back to how things were before.
[03:13] There are size limits, too. By default,
[03:15] files over 10 megabytes get skipped and
[03:17] you keep up to 20 checkpoints for each
[03:19] project. And if you leave a project
[03:21] alone for a week, Hermes can clear out
[03:23] its old history.
[03:24] There's also no history for a file
[03:26] that's been deleted or for files inside
[03:28] a sandbox, which is a walled off space
[03:30] where an agent works. Your whole home
[03:33] folder is never snapshotted either. So
[03:35] keep your work in a proper project
[03:37] folder. One more thing. The time you see
[03:39] is when Hermes saved the snapshot. It's
[03:42] not always the last time you edited the
[03:43] file, so compare before you restore.
[03:46] Think of this as a safety net. It's not
[03:48] a full backup. Keep your normal backups.
[03:51] And if you use Hermes in the terminal,
[03:53] you've got this too. Start your session
[03:55] with the checkpoints flag, then use the
[03:57] rollback command to see your snapshots.
[03:59] You can preview what changed and you can
[04:01] restore just one
[04:03] The release also makes approval cards
[04:05] clearer. When Hermes wants to write to a
[04:07] file that's protected, the card now
[04:09] draws the change so you can see what
[04:11] you're saying yes to.
[04:13] Now let's talk about that group chat.
[04:14] You may have Hermes on your laptop and
[04:16] another one on a second computer. Now
[04:19] you can put agents from your saved
[04:20] machines into one group chat. The docs
[04:23] say there's nothing to set up for it. No
[04:25] key, no address, no tunnel. You open a
[04:28] new group chat, pick your agents and
[04:30] create it. Each agent still does its
[04:32] work on its own machine. Only text gets
[04:35] sent to agents on other computers.
[04:37] One machine runs the chat and keeps the
[04:39] record, and Hermes picks which one for
[04:41] you. If one computer is asleep, the
[04:43] others keep talking and that one answers
[04:45] when it comes back. There's one known
[04:48] bug. In the browser version, if you open
[04:50] a chat from another machine in its own
[04:52] window, it also connects back to the
[04:54] first Hermes. The chat still works and a
[04:57] fix is planned for the next release.
[04:59] Next up, SSH machines. SSH is a safe way
[05:03] to control another computer from yours.
[05:05] You can give each saved machine a short
[05:07] description of what it's for.
[05:09] Then for the machines you've allowed,
[05:10] Hermes can use that to choose where to
[05:12] run a job. You might label one for
[05:14] builds and another for tests. Now for
[05:17] memory, because this one fixes an
[05:19] annoying problem.
[05:20] [gasps] Say you change something Hermes
[05:22] has saved about you or your project, but
[05:24] you've already got a chat open. With
[05:26] this update, your next message carries a
[05:28] short note to the model about what
[05:30] changed, so the open chat can catch up
[05:33] and you don't need to start over.
[05:35] One exception. Chats running on the
[05:37] Codex app server only pick it up in a
[05:39] new session. You can also check memory
[05:41] changes before they stick. There's now
[05:43] one window in the desktop app that shows
[05:45] the changes waiting for you. You read
[05:47] them, then you approve or reject them.
[05:49] To use it, you need memory write
[05:51] approval turned on because it's off by
[05:53] default. I'd turn that on. A wrong
[05:55] memory can follow you into lots of
[05:57] chats. It's much easier to stop it at
[05:59] the door. There's also a smaller change
[06:01] you'll notice right away. When you open
[06:03] the desktop app, it can show your last
[06:05] chat straight away, even while Hermes is
[06:07] still starting up. You can read where
[06:09] you left off. Sending just waits until
[06:12] it's ready. Then there's the backup
[06:14] model. If you use a News plan and hit
[06:16] its usage limit, Hermes normally stops
[06:18] that turn and lets you choose what to
[06:20] do. Now you can opt in to have it switch
[06:22] to a backup model you've set up. Once
[06:24] your plan resets, it goes back to your
[06:26] main one.
[06:27] This is off unless you turn it on, so
[06:29] nothing swaps without your say. The
[06:31] release notes also mention speed
[06:32] improvements for long chats, for
[06:34] switching between chats, and for busy
[06:36] gateways. So how do you get it? Run
[06:39] Hermes update in your terminal or use
[06:41] the updater inside the desktop app. If
[06:43] you got it from the Microsoft Store,
[06:45] update it there. If you run it in
[06:47] Docker, pull the new image and recreate
[06:49] the container. Then do this. Turn on
[06:52] checkpoints. Pick a test file you don't
[06:54] care about. Ask Hermes to rewrite it.
[06:56] Open version history, compare the two,
[06:59] and restore the old one. Do it once now
[07:01] while nothing's on the line. Then you'll
[07:03] know exactly what to do on the day it
[07:05] counts. There's a window right now where
[07:07] most business owners haven't figured
[07:09] this out yet, and that window won't stay
[07:11] open forever.
[07:12] Inside the AI Profit Boardroom, daily
[07:15] tutorials help you keep learning tools
[07:17] like Hermes. Four weekly coaching calls
[07:20] let you ask your questions. The prompt
[07:22] library gives you starting points for
[07:23] your own tasks, and the member map helps
[07:26] you find other members near you. Link in
[07:28] the description or go to
[07:30] aiprofitboardroom.com.
[07:32] If you want the full process, the SOPs,
[07:35] and over 100 AI use cases like this one,
[07:38] join the AI Success Lab. It's our free
[07:41] community. Links in the comments and
[07:43] description. You'll get all the video
[07:45] notes from this episode plus access to
[07:47] 96.1
[07:49] thousand members. The notes help you go
[07:51] back over version history, group chats,
[07:54] and memory whenever you like. Joining is
[07:56] free, so come in and start learning with
[07:58] us.
