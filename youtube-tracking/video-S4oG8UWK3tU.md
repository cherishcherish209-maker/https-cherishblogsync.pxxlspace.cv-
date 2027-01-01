# New Perplexity Update Is WILD!

- 原链接：https://www.youtube.com/watch?v=S4oG8UWK3tU
- 时间：2026-12-30
- 分类：追踪视频·Julian Goldie SEO
- 板块：YouTuber 追踪

## 概括

视频介绍 Perplexity 新推出的 Code Mode：一个共享空间让多个 AI 模型同时处理同一项目，中途切换模型不丢失上下文，还可让不同模型互相审查代码、安全漏洞与 bug。证据是 Perplexity 两名工程师用数百个 AI 智能体、两个月重建核心系统 CobbleDB，抓取一批网页的耗时从 31.4 毫秒降到 5.6 毫秒，约下降 82%。视频还提到可混用前沿模型与开放权重模型、编码基准 60.2 分仅微胜 Copilot Fusion 的 60.1、该功能属于 Perplexity for Engineering（Pro/Max/Enterprise 可用），以及持久化智能体队友和多模型协作模式向非编码业务扩散的趋势。

## 要点

- CobbleDB 重建：2 名工程师、数百个智能体、两个月，耗时 31.4ms 降至 5.6ms，约降 82%。
- Code Mode 共享空间：多模型同项目协作，切换不丢上下文、无需重新解释。
- 交叉审查：一个写、一个查安全、一个查上线后才出现的 bug，上线前看三份意见。
- 不锁定自家模型，可混用前沿模型与开放权重模型，按任务选最合适的。
- 基准 Artificial Analysis Coding Agent Index 得 60.2，仅比 Copilot Fusion 60.1 高 0.1，作者称只能算一个数据点。
- 可用范围：Perplexity for Engineering，Pro/Max/Enterprise 计划，Mac 应用或命令行（Mac/Linux），可远程派任务并在浏览器、Slack、手机上查看。
- 持久化队友：智能体在长任务上持续工作，不因关标签页停止。
- 趋势判断：一个做、一个查、一个润色的多模型模式将扩散到写作、设计与业务自动化，人类最后审批。

## 全文转写稿

【来源：官方自动字幕（S4oG8UWK3tU.en-orig.json3），第1次尝试成功】
[00:00] New Perplexity update is wild, and once
[00:03] you see what it's actually doing, you'll
[00:05] understand why. Here's the proof. Two
[00:08] engineers at Perplexity used hundreds of
[00:11] AI agents over two months to rebuild a
[00:14] core piece of their own system.
[00:17] It's called CobbleDB. It's the part that
[00:20] pulls web pages up fast. Before, it took
[00:23] 31.4 milliseconds to grab a batch of
[00:26] pages.
[00:27] After, it took 5.6 milliseconds. That's
[00:31] about an 82% drop. Not a demo, not a
[00:35] slide in a pitch deck, their own
[00:37] production system running faster, built
[00:39] by AI agents working together.
[00:42] Let that sit for a second. Two people,
[00:45] hundreds of agents, two months, and the
[00:48] thing they shipped is faster than what
[00:50] came before it by a huge margin.
[00:53] A year ago, this wasn't how it worked.
[00:55] You picked one AI coding tool. You stuck
[00:58] with it for the whole project. If you
[01:01] wanted a second opinion, you had to open
[01:03] a different app, start a new chat, and
[01:06] explain your whole project all over
[01:08] again from scratch.
[01:10] That took time. That broke your flow.
[01:12] That's just how it was. Now, Perplexity
[01:15] is doing something different. They built
[01:17] one shared space where several AI models
[01:20] can work on the same project at the same
[01:22] time.
[01:23] They call it code mode. Think of it like
[01:26] a relay race, but every runner can see
[01:28] the entire race so far. One model builds
[01:31] something. You hand it off to another
[01:33] model.
[01:34] That second model already knows what
[01:36] happened. It doesn't ask you to explain
[01:38] it again. It just picks up where the
[01:40] last one left off. Here's why that
[01:43] matters.
[01:44] Say one AI model writes a new feature
[01:47] for you. Then you switch to a different
[01:49] model and ask it to fix a bug in that
[01:51] same feature. In the old way, you'd be
[01:54] starting over, re-explaining the whole
[01:56] project, re-uploading files,
[01:59] re-describing what you want. With code
[02:01] mode, you don't do any of that. The
[02:04] project stays open. The history stays
[02:06] there. You just switch who's working on
[02:09] it.
[02:09] Now, here's the part I think is the most
[02:11] interesting. You can have one AI model
[02:14] write the code and a completely
[02:16] different AI model check it. Not the
[02:19] same model checking its own work, a
[02:21] different one with a different way of
[02:23] thinking, looking for mistakes the first
[02:25] one might have missed.
[02:27] And you're not stuck at two. You can
[02:29] bring in a third model to look for a
[02:31] totally different kind of problem. One
[02:34] writes it. One checks it for security
[02:36] holes.
[02:37] One checks it for bugs that only show up
[02:40] once real people start using it. Picture
[02:42] three separate advisers looking over the
[02:45] same piece of work before it goes out
[02:47] the door. That's what this is. Instead
[02:49] of trusting one opinion, you get three,
[02:52] and you get [gasps] to see all three
[02:54] before anything goes live. Quick pause
[02:57] before I show you the rest of this,
[02:58] because this part matters.
[03:00] We built a full 30-day multi-model AI
[03:03] roadmap inside the AI Profit Boardroom.
[03:06] Day one is setting up a shared workspace
[03:09] like this for your own business tasks.
[03:11] Day two is handing your first draft to
[03:14] one AI and a review pass to a second.
[03:17] Day three is building your own
[03:19] three-step check system, just like what
[03:22] Perplexity just launched. We've got four
[03:24] coaching calls every week, and members
[03:26] are already running this exact stack for
[03:29] their own projects right now. Link in
[03:31] the description or go to
[03:33] aiprofitboardroom.com.
[03:35] And if you want the full breakdown of
[03:37] this multi-model setup, the exact
[03:39] prompts, and the step-by-step process
[03:41] for turning something like code mode
[03:43] into a real workflow, that's all inside
[03:46] the AI Success Lab. It's our free
[03:48] community. You'll get the notes from
[03:50] this exact video, plus over 100 other AI
[03:54] use cases broken down the same way.
[03:57] Links in the comments and description.
[03:59] Okay, back to the update. Let's [gasps]
[04:01] talk about the models themselves,
[04:03] because this matters more than people
[04:05] realize. Perplexity isn't locking you
[04:08] into their own AI model. They're letting
[04:10] you bring in frontier models, the big,
[04:13] well-known ones from major AI labs, and
[04:16] open-weight models, which are models
[04:18] anyone can access and build on top of.
[04:21] Different models are good at different
[04:22] things. One might be stronger at
[04:25] reasoning through a tricky problem.
[04:27] Another might be faster at writing clean
[04:29] code. Another might be better at
[04:31] catching mistakes.
[04:33] Instead of picking one and hoping it's
[04:35] good at everything, you pick the right
[04:37] one for each job. That's the real shift
[04:40] here. It's not about finding the one
[04:42] perfect AI model. It's about building a
[04:45] small team of them and letting each one
[04:47] do what it's actually best at. Now,
[04:49] let's talk numbers, because I want to be
[04:51] straight with you instead of hyping this
[04:53] up.
[04:54] Perplexity ran their setup through a
[04:56] coding benchmark called the Artificial
[04:59] Analysis Coding Agent Index. Their
[05:01] combination scored 60.2.
[05:04] GitHub's Copilot Fusion scored 60.1.
[05:08] That is a tiny difference, 1/10 of a
[05:11] point. I'm not going to sit here and
[05:13] tell you that number alone proves
[05:15] Perplexity is better. It barely edges it
[05:18] out on one test using one specific
[05:20] combination of models. If you swap out
[05:23] which models you're using, that score
[05:25] could move. I'd take that benchmark as
[05:27] one data point, not the headline.
[05:29] The real story is the workflow itself,
[05:32] not whether it wins by a sliver on one
[05:34] test. Here's where you can actually use
[05:37] this today. It's part of a bigger
[05:39] product called Perplexity for
[05:41] Engineering. It's available if you're on
[05:43] their Pro plan, their Max plan, or an
[05:45] Enterprise plan. You can use it through
[05:48] their Mac app or through their command
[05:50] line tool, which works on both Mac and
[05:52] Linux. And it's not just sitting on your
[05:54] laptop, either. You can hand a coding
[05:56] task over to Perplexity, pick which
[05:59] machine actually runs it, and then check
[06:01] on it from your web browser, from Slack,
[06:04] from your phone, whether that's iOS or
[06:06] Android. You start a task on your
[06:08] laptop, walk away, and check progress
[06:11] later from your pocket. That last part
[06:14] is bigger than it sounds. We're moving
[06:16] from one person sitting at one computer,
[06:19] babysitting one AI tool, towards
[06:22] something that keeps working while
[06:23] you're doing other things. Perplexity
[06:26] even has a name for this, persistent
[06:29] teammates.
[06:30] Agents that keep going on long tasks
[06:32] instead of stopping the second you close
[06:34] the tab. I get the skepticism here. I
[06:37] know some of you are thinking, this
[06:39] sounds like it's only for developers. I
[06:42] get that, but think about what's
[06:43] actually happening underneath. It's not
[06:46] really about code. It's about handing
[06:48] off a piece of work, getting a second
[06:50] and third opinion on it automatically,
[06:53] and getting the final result back faster
[06:55] than you could alone.
[06:57] That applies whether you're building
[06:58] software, writing a sales page, building
[07:01] a workflow for your business, or putting
[07:04] together a presentation. The tool
[07:06] happens to be for coding right now.
[07:08] The idea behind it is bigger than
[07:10] coding. So, where is this heading? A
[07:13] year ago, switching AI models mid-task
[07:17] wasn't really a thing.
[07:18] Models reviewing each other's work
[07:20] wasn't really a thing. Now, it's
[07:23] shipping inside a product people are
[07:25] already using at work. Give it another
[07:27] year, and I'd expect this kind of
[07:29] multi-model teamwork to show up outside
[07:32] of coding tools entirely.
[07:34] Writing tools, design tools, business
[07:37] automation tools. The pattern that
[07:39] Perplexity just proved out here, hand a
[07:42] task to one AI, let another one check
[07:45] it, let a third one polish it, that
[07:47] pattern is going to show up everywhere.
[07:50] If you're a developer, go try code mode
[07:52] this week. Start one task with one
[07:55] model, switch midway, and see how much
[07:57] context actually carries over.
[08:00] If you're not a developer, don't worry
[08:02] about the coding side of this at all.
[08:04] Just pay attention to the pattern. One
[08:06] AI does the work. second one checks it,
[08:10] a third one polishes it. That pattern is
[08:13] what you want to be using in your own
[08:15] business, whatever that business is.
[08:17] If you're someone who manages a team,
[08:20] start thinking about which repetitive
[08:22] reviews or check-ins in your business
[08:24] could be handled the exact same way. One
[08:27] AI drafts it, another reviews it, and a
[08:30] human only steps in at the end to
[08:32] approve it.
[08:33] And look, I'll be honest about the
[08:35] harder part, too. A lot of people are
[08:38] nervous watching AI take on more of the
[08:40] review process, not just the first
[08:42] draft. That's a real feeling, and I'm
[08:45] not going to pretend it isn't. But the
[08:47] tools aren't replacing the judgment
[08:49] part. They're replacing the slow,
[08:51] repetitive part. Someone still has to
[08:54] decide what gets approved and what gets
[08:56] sent back.
[08:57] That part hasn't changed. There's a
[09:00] window open right now where most
[09:02] business owners haven't even touched
[09:04] this kind of multi-modal setup yet, and
[09:06] that window is not going to stay open
[09:08] forever.
[09:09] Inside the AI Profit Boardroom, we've
[09:12] got daily tutorials walking you through
[09:14] tools like Perplexity's code mode the
[09:17] same week they drop. Four coaching calls
[09:19] every week to go deep on setups just
[09:22] like this one.
[09:23] A prompt library built for multi-modal
[09:25] workflows and a member map so you can
[09:28] connect with people near you already
[09:30] running this stuff. Link in the
[09:32] description or go to
[09:33] aiprofitboardroom.com.
[09:36] And if you want the full process, the
[09:37] SOPs, and over 100 AI use cases like
[09:41] this one, join the AI Success Lab. It's
[09:44] our free community. Links in the
[09:46] comments and description. You'll get all
[09:48] the video notes from this episode, plus
[09:51] access to our members who are already
[09:53] using AI to move faster in their own
[09:56] work every single day.

## 中文翻译稿

[00:00] Perplexity 的新更新太疯狂了，等你看到它实际在做什么，就会明白为什么。证据在这：Perplexity 的两名工程师用了数百个 AI 智能体，花了两个月重建了他们自己系统的一个核心部分。
[00:17] 它叫 CobbleDB，是负责快速拉取网页的那部分。以前抓取一批网页要 31.4 毫秒，之后只要 5.6 毫秒，下降了约 82%。这不是演示，也不是路演 PPT 里的一页，而是他们自己的生产系统跑得更快了，由 AI 智能体协作建成。
[00:42] 让这句话沉淀一下。两个人、数百个智能体、两个月，他们交付的东西比之前快了一大截。
[00:53] 一年前，工作方式不是这样的。你选一个 AI 编程工具，整个项目都用它。想要第二意见，就得打开另一个应用、开新对话，把整个项目从头再解释一遍。那费时间，也打断心流，过去就是这样。
[01:12] 现在 Perplexity 在做不同的事。他们建了一个共享空间，几个 AI 模型可以同时处理同一个项目。他们叫它 Code Mode。把它想成接力赛，但每个跑者都能看到整场比赛到目前为止的全过程。一个模型建好东西，你交给另一个模型，第二个模型已经知道发生了什么，不会让你再解释，它直接从上一个停下的地方接手。
[01:40] 这为什么重要？比如一个 AI 模型给你写了新功能，然后你切到另一个模型，让它修同一功能里的 bug。旧方式下你得从头开始，重新解释整个项目、重新上传文件、重新描述需求。用 Code Mode，这些都不用。项目保持打开，历史都在，你只是换了干活的人。
[02:09] 现在是我觉得最有意思的部分。你可以让一个 AI 模型写代码，让一个完全不同的 AI 模型检查它。不是同一模型检查自己的工作，而是另一个思维方式不同的模型，找第一个可能漏掉的错误。
[02:27] 而且不限于两个。你可以引入第三个模型，找完全不同类型的问题。一个写，一个查安全漏洞，一个查只有真人开始用后才出现的 bug。想象三位独立顾问在作品出门前审视同一份工作，这就是它。不再只信一个意见，你得到三个，而且在任何东西上线前都能看到全部三个。
[02:54] 在我展示其余内容前快速暂停一下，因为这部分重要。我们在 AI Profit Boardroom 里建了完整的 30 天多模型 AI 路线图。第一天为自己的业务任务搭建这样的共享工作区。第二天把初稿交给一个 AI，把审查交给第二个。第三天建立自己的三步检查系统，就像 Perplexity 刚推出的那样。我们每周有四次辅导通话，成员已经在为自己的项目运行这套确切的组合了。链接在简介里，或者去 aiprofitboardroom.com。
[03:35] 如果你想要这套多模型设置的完整拆解、确切的提示词，以及把 Code Mode 变成真正工作流的分步流程，那都在 AI Success Lab 里，是我们的免费社区。你会得到这支视频的笔记，外加 100 多个以同样方式拆解的 AI 用例。链接在评论和简介里。
[03:59] 好，回到更新。聊聊模型本身，因为这比人们意识到的更重要。Perplexity 不把你锁在自家 AI 模型里。他们让你引入前沿模型——各大 AI 实验室的知名大模型——以及开放权重模型，也就是任何人都能访问并在其上构建的模型。
[04:21] 不同模型擅长不同的事。一个可能更擅长推理棘手问题，另一个写干净代码更快，还有一个更擅长抓错误。与其选一个并希望它样样行，不如为每项工作选对的那个。这才是真正的转变。不是找那个完美的 AI 模型，而是组建一个小团队，让每个做它真正最擅长的。
[04:49] 现在聊数字，因为我想跟你直说，而不是炒作。Perplexity 让他们的组合跑了一个叫 Artificial Analysis Coding Agent Index 的编码基准。他们的组合得了 60.2 分。GitHub 的 Copilot Fusion 得了 60.1 分。差距很小，十分之一分。我不会坐在这告诉你光这个数字就证明 Perplexity 更好。它只是在一个测试、用一种特定模型组合时勉强胜出。如果你换掉用的模型，分数可能变动。我会把那个基准当一个数据点，而不是标题。
[05:29] 真正的故事是工作流本身，不是它是否在某个测试里以微弱优势获胜。这是你今天实际能用它的地方。它是更大的产品 Perplexity for Engineering 的一部分。如果你用的是 Pro、Max 或 Enterprise 计划就能用。你可以通过他们的 Mac 应用或命令行工具使用，后者在 Mac 和 Linux 上都能跑。
[05:53] 而且它不只是坐在你的笔记本上。你可以把编码任务交给 Perplexity，选择实际运行它的机器，然后从网页浏览器、Slack、手机上查看，无论 iOS 还是 Android。你在笔记本上开始任务，走开，之后从口袋里查进度。
[06:11] 最后那部分比听起来更大。我们正从一个人坐在一台电脑前盯着一个 AI 工具，转向在你做其他事时它持续工作的东西。Perplexity 甚至有个名字：持久化队友。智能体在长任务上持续推进，而不是你一关标签页就停。
[06:35] 我理解这种怀疑。我知道你们有些人在想，这听起来只是给开发者的。我懂，但想想底下实际发生的事。它其实不关乎代码，而是交接一份工作，自动获得第二、第三意见，并比你独自一人更快拿到最终结果。
[06:57] 无论你在建软件、写销售页、为业务建工作流，还是做演示文稿，都适用。这个工具现在恰好是给编码用的，它背后的想法比编码更大。
[07:10] 那么这走向何方？一年前，任务中途切换 AI 模型还不是真事。模型互相审查工作也不是真事。现在它已在人们工作中在用的产品里交付了。再给一年，我预计这种多模型协作会出现在编码工具之外。写作工具、设计工具、业务自动化工具。Perplexity 刚证明的模式——把任务交给一个 AI，让另一个检查，让第三个润色——这个模式将无处不在。
[07:50] 如果你是开发者，这周去试 Code Mode。用一个模型开始一项任务，中途切换，看看实际有多少上下文带过去。如果你不是开发者，完全不用担心编码那部分。只注意这个模式：一个 AI 干活，第二个检查，第三个润色。无论你做什么业务，这都是你想在自己业务里用的模式。
[08:17] 如果你管理团队，开始想想业务里哪些重复的审查或跟进可以用同样方式处理。一个 AI 起草，另一个审查，人只在最后介入批准。
[08:33] 说实话，也谈谈更难的部分。很多人看着 AI 接管更多审查过程、而不只是初稿，会紧张。那是真实感受，我不会假装不是。但工具不是在取代判断部分，它们取代的是缓慢、重复的部分。仍然得有人决定什么获批、什么退回。那部分没变。
[08:57] 现在有个窗口期，大多数企业主还没碰过这种多模态设置，而这个窗口不会永远开着。在 AI Profit Boardroom 里，我们有每日教程，在工具像 Perplexity 的 Code Mode 推出同一周就带你过一遍。每周四次辅导通话，深入这类设置。一个为多模态工作流建的提示词库，还有成员地图，让你联系附近已经在这样做的人。链接在简介里，或去 aiprofitboardroom.com。
[09:36] 如果你想要完整流程、SOP 和 100 多个这样的 AI 用例，加入 AI Success Lab，是我们的免费社区。链接在评论和简介里。你会得到本期全部视频笔记，外加接触每天已在用 AI 更快推进工作的成员。
