# Perplexity Just Got a MASSIVE Coding Upgrade!

- 原链接：https://www.youtube.com/watch?v=b0G5eHswoBo
- 时间：2026-12-31
- 分类：追踪视频·Julian Goldie SEO
- 板块：YouTuber 追踪

## 概括

本视频介绍 Perplexity for Engineering 的编程升级，核心是让一个 AI 模型写代码、另一个模型在提交 PR 前负责审查。视频还会讨论如何按风险匹配模型、代码运行位置与隐私问题，并给出从修复一个 bug 入手的五步 AI 编程工作流。

## 要点

- Perplexity for Engineering 主打多个模型共用一个 harness，可分工完成编码与代码审查。
- 审查环节被放在提交 PR 之前，视频也强调应根据任务风险选择模型。
- 内容涉及代码实际运行的位置，提醒使用者检查隐私问题。
- 建议的第一个实践任务是修复一个 bug，最后汇总为五步 AI 编程工作流。
- DeepSeek V4.1 Flash 与 Amazon Ergo 1.0 在付费计划中作为 lead models 时，至 2027 年 1 月 31 日前不收取 usage charge，视频会说明相关注意事项。

## 全文转写稿

【转写开始 2027-01-01 10:36:19 CST｜转写成功 2027-01-01 10:42:13 CST】
【来源：官方自动字幕（b0G5eHswoBo.en-orig.json3），第1次尝试成功】
[00:00] Perplexity just got a massive coding
[00:02] upgrade. Who checks your AI's homework?
[00:04] It writes the code. Then it tells you
[00:07] the code is great. That's a bit like
[00:09] marking your own test. Perplexity just
[00:11] showed another way, and you might be
[00:13] missing it.
[00:14] Today, I'm going to show you how to use
[00:16] more than one AI model on the same
[00:18] coding job. I'll show you where the work
[00:20] actually runs. And near the end, there's
[00:23] a limited window on two models that
[00:25] you'll want to know about.
[00:26] Perplexity, the AI search company,
[00:29] launched Perplexity for Engineering on
[00:31] December 17th. It's a coding agent. A
[00:34] coding agent is AI that doesn't just
[00:36] chat about code. You give it a job. It
[00:39] reads your project, makes changes, and
[00:41] tests them. Now, their developer team is
[00:43] pushing one big idea. Run frontier
[00:46] models and open-weight models in one
[00:48] coding harness.
[00:49] Let me break that down. A frontier model
[00:52] is one of the newest, strongest AI
[00:54] models. An open-weight model is one
[00:56] where the company shares the model files
[00:59] so other people can run it too.
[01:01] And a harness is the workspace around
[01:03] the model. It holds the tools, the
[01:05] files, and the instructions. Perplexity
[01:08] says you can use models from Anthropic,
[01:10] OpenAI, Google, and xAI, plus
[01:13] open-weight ones. And you can switch
[01:15] between them from one message to the
[01:17] next. Why does that matter? The history
[01:19] stays with the task. So when a new model
[01:22] comes out, you can bring it into a job
[01:24] that's already going.
[01:25] Perplexity says two models can work as a
[01:28] pair. One writes the code, a different
[01:30] one reviews it. And their team says you
[01:32] can have several models check the diff
[01:34] before you open a PR.
[01:36] A diff is just a list of what changed.
[01:38] Red lines got removed, green lines got
[01:41] added. A PR, or pull request, is you
[01:44] saying, here are my changes, please
[01:46] check them before they go in.
[01:48] So before your team ever sees it, other
[01:50] models can take a look. One model might
[01:52] miss something that another one spots.
[01:54] It doesn't mean the code is perfect. You
[01:56] still need to read it and test it.
[01:59] You can also use one to plan, one to
[02:01] build, and one to review. Here's how I
[02:04] think about it. Ask yourself, what
[02:06] happens if this goes wrong? If the
[02:08] answer is not much, keep it light.
[02:11] If it touches logins, customer data, or
[02:13] your live website, bring in a stronger
[02:16] model and a reviewer. Now, where does
[02:18] all this actually run? You can start
[02:20] from the Mac app or from the command
[02:22] line, which is the text window
[02:24] developers type into.
[02:25] At launch, the command line tool worked
[02:28] on Mac and Linux. Then there's something
[02:30] called connected devices. This lets you
[02:33] link other machines. That could be your
[02:35] laptop, a bigger workstation, or a
[02:37] remote server. So a small test can run
[02:39] on your laptop. A heavy job can run on a
[02:42] stronger machine. The tools run on the
[02:44] machines you connect, while the task and
[02:46] its memory live in Perplexity's cloud.
[02:49] That last bit matters. If your code is
[02:52] private or belongs to a client, check
[02:54] your rules before you connect anything.
[02:56] Because the task lives in the cloud, you
[02:58] can close your laptop and it can keep
[03:00] going, as long as the machine it needs
[03:02] is still available. You can follow along
[03:04] from the web, Slack, or your phone. You
[03:06] can get a notification when it finishes
[03:09] or needs an answer from you. Quick pause
[03:11] before I show you the next part. If you
[03:12] want to get better at coding with AI,
[03:14] come and join the AI Profit Boardroom.
[03:17] We've got a 30-day roadmap so you know
[03:19] what to learn and in what order. It's
[03:21] there to help you build your AI skills
[03:23] one step at a time, instead of jumping
[03:26] between random videos.
[03:27] There are four coaching calls every
[03:29] week. So if you get stuck picking a
[03:31] model, setting up a task, or reading
[03:34] what the AI changed, you can bring that
[03:36] question to a call. You just learned how
[03:38] one harness can hold many models. The
[03:41] next step is practicing it. Link in the
[03:43] description or go to
[03:44] aiprofitboardroom.com.
[03:47] And if you'd like to start with
[03:48] something free, join the AI Success Lab.
[03:51] It's our free community for people who
[03:53] are learning to use AI in their daily
[03:55] work. You'll find the video notes there,
[03:57] so you don't have to scribble down words
[03:59] like harness and open weight while I
[04:01] talk. You can read them at your own
[04:03] speed, then try one idea at a time. It's
[04:05] a simple way to keep learning after this
[04:07] video ends. You don't need to be a
[04:09] developer to look around and get
[04:11] curious. The links are in the comments
[04:13] and description. Okay, back to the
[04:15] homework problem. It can also read the
[04:17] instruction files you may already have
[04:19] in your project called agents.md
[04:22] or claude.md.
[04:23] Those are simple text files where you
[04:25] write your rules, things like always run
[04:28] the tests or don't touch this folder.
[04:30] And if you're coming from Claude code or
[04:32] Codex, there's an import option. It can
[04:35] bring over your chats, your skills, and
[04:37] your remote MCP servers. MCP is a
[04:40] standard way to plug outside tools into
[04:43] an AI. It connects to tools like GitHub,
[04:46] Linear, Slack, Datadog, Sentry, and
[04:49] Vercel, too.
[04:50] So, what could you ask it to do?
[04:52] Perplexity's own page shows jobs like
[04:54] fixing a date bug and adding a test so
[04:56] it doesn't come back, or adding a file
[04:59] preview to a dashboard.
[05:00] These are small, clear jobs with an
[05:03] obvious finish line. That's where I'd
[05:05] start. Don't ask it to rebuild your
[05:07] whole app on day one. Pick one bug, say
[05:10] what's broken, say what fix looks like,
[05:12] ask for a test. Then have a second model
[05:15] review the diff before you accept
[05:16] anything. There's also a feature called
[05:19] teammates. These are agents that stick
[05:21] around and handle ongoing jobs.
[05:23] Perplexity has ready-made ones for
[05:25] things like reviewing code, watching for
[05:27] errors in your live app, and summing up
[05:29] what needs your attention.
[05:31] They can report back and draft pull
[05:33] requests, but merges and deploys wait
[05:36] for a person to approve. Just know that
[05:38] these ready-made teammates are on the
[05:40] Max and Enterprise plans. Now, here's
[05:42] that limited window I mentioned.
[05:44] Perplexity says you can code with
[05:46] DeepSeek V4.1 Flash and Amazon Urgo 1.0
[05:50] with no usage charge until January 31st,
[05:54] 2027.
[05:55] This is for people on the Pro, Max, and
[05:57] Enterprise plans, so you do need a paid
[06:00] plan. But Amazon Urgo may not be on
[06:02] Enterprise plans. It works in the Mac
[06:04] app, the Windows app, and the command
[06:06] line tool. You pick the model from the
[06:08] model menu or type slash model in the
[06:11] command line. There's one catch. The
[06:13] deal only covers the model when it's the
[06:15] orchestrator. That means it's the lead
[06:18] model running the job. If it hands part
[06:20] of the work to a different model, like
[06:22] Claude or GPT, that part still counts
[06:25] against your usage.
[06:26] So if you have one of those plans, this
[06:28] is a nice time to practice. Try the same
[06:31] small task with one of these models as
[06:32] the lead. Look at the diff. See what it
[06:35] got right and what you had to fix.
[06:37] Here's your simple plan. First, pick one
[06:40] small job. Second, write down what done
[06:43] looks like. Third, let one model build
[06:46] it. Fourth, let another model check it.
[06:49] And fifth, read the changes yourself.
[06:52] The AI can help you move faster, but
[06:54] you're still in charge. Right now,
[06:56] there's a window where most business
[06:58] owners haven't figured this out yet, and
[07:00] that window won't stay open forever. So
[07:02] get ahead on learning the tool inside
[07:04] the AI Profit Boardroom. Our daily
[07:07] tutorials walk you through AI tools and
[07:09] workflows so you keep up as things
[07:11] change. Four coaching calls every
[07:14] give you a place to ask about your own
[07:15] setup when something isn't clicking. The
[07:18] prompt library gives you starting points
[07:20] so you're not staring at an empty box
[07:22] before your first coding task. And the
[07:24] member map helps you see where other
[07:26] members are so you can find people to
[07:28] learn alongside. Link in the description
[07:30] or go to aiprofitboardroom.com.
[07:33] If you want the full process, the SOPs,
[07:35] and over 100 AI use cases like this one,
[07:38] join the AI Success Lab. It's our free
[07:41] community. Links in the
[07:43] comments and description. You'll get all
[07:45] notes from this episode plus access to
[07:47] the community. The notes give you
[07:49] today's big ideas in one place.
[07:51] Switching models, getting a second one
[07:54] to review your code, and keeping
[07:55] yourself as the final check. So you can
[07:58] come back to them when you sit down to
[07:59] try it. You can learn at your own pace.
[08:02] Come and join us, and I'll see you in
[08:03] there.
