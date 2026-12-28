# NEW GLM-5.4 Is INSANE! (Open Weights) 🤯

- 原链接：https://www.youtube.com/watch?v=Lmr_Amw2Cqg
- 时间：2026-12-27
- 分类：追踪视频·Julian Goldie SEO
- 板块：YouTuber 追踪

## 概括

Julian Goldie SEO 介绍已开放权重的 GLM-5.4，其特点是让自身部分网络运行两次，在不增加参数的情况下进行更深入的思考。视频将拆解这一循环机制、基准表现与代码、3D、游戏、截图等用例，并讨论获取方式和硬件需求。看点之外，简介也提醒其思考时间较长，使用前需权衡 Low、High 或 Max 的选择。

## 要点

- GLM-5.4 已开放权重，采用 Loop Transformer，让部分网络运行两次以加强思考且不增加参数
- 视频审视其能否匹敌 2–3 万亿级模型这一大胆说法；简介称其基准表现有大跃升，但并非第一
- 应用场景覆盖代码、3D、游戏和截图
- 获取与硬件部分特别提到 780 GB 这一现实门槛
- 代价是思考时间较长，视频最后讨论 Low、High、Max 三种选择

## 全文转写稿

【来源：官方自动字幕（Lmr_Amw2Cqg.en-orig.json3），第1次尝试成功】
[00:00] New GLM 5.4 is insane. Open weights.
[00:04] Ever read a line twice and suddenly get
[00:06] it? What if an AI did that on purpose?
[00:09] One just did, and now you can download
[00:11] its brain. So why should you care? Today
[00:14] it's GLM 5.4 from a company called Z.AI.
[00:19] I'll show you the strange trick inside
[00:21] it, what you can do with it, and the
[00:23] catch you need to hear before you get
[00:24] too excited.
[00:26] Stick around for that catch. It could
[00:27] save you a very long wait. Let's start
[00:30] with the news. GLM 5.4 is now open
[00:33] weights. So what does that mean? When an
[00:35] AI learns, everything it learns gets
[00:38] stored as a giant pile of numbers. Those
[00:41] numbers are called weights. You can
[00:43] think of them as the brain of the model.
[00:45] With a lot of AI tools, the model stays
[00:47] on the company's computers. With open
[00:49] weights, you can take a copy and build
[00:51] on it. Z.AI first showed GLM 5.4 in
[00:55] November, but you couldn't download it.
[00:58] Now you can from Hugging Face, a huge
[01:00] library for AI models. And this is not a
[01:03] little side project. It has about 754
[01:06] billion parameters. Parameters are the
[01:09] tiny dials inside the model that got
[01:11] tuned while it learned. It can also hold
[01:14] up to 1 million tokens at once. Tokens
[01:16] are small chunks of words, so you can
[01:19] hand it a huge pile of material in one
[01:21] go, like a big set of documents or a
[01:23] large code project.
[01:25] It can read text, it can look at images,
[01:27] it can even take in video. Then it
[01:30] answers you in text. The model before
[01:33] it, GLM 5.3, could only read text. So
[01:37] this one can actually see. Okay, the
[01:40] trick. Most AI models work like a tall
[01:43] stack of floors. Your words go in at the
[01:45] bottom. They pass through each floor one
[01:47] time.
[01:48] Then the answer comes out the top. GLM
[01:51] 5.4 does something different. It sends
[01:54] your words through part of the building
[01:56] twice. It has 78 layers. The 28 in the
[01:59] middle run two times, so your words get
[02:02] 106 layer passes using only 78 layers.
[02:06] More thinking with no new dials added.
[02:09] That's why it's called a loop
[02:10] transformer. Loop means it goes around
[02:13] again. But wait, if it just does the
[02:15] same thing twice, won't it say the same
[02:18] thing twice?
[02:19] This is the smart bit. The two rounds
[02:21] have different jobs. The model has
[02:23] little gates inside. A gate decides how
[02:26] much each round is allowed to change. On
[02:28] the first round, the model builds up the
[02:30] big picture and it writes its notes
[02:32] lightly. On the second round, the gates
[02:34] open up more and it writes in full. Z.ai
[02:38] also reuses much of the first round's
[02:40] memory, so the second trip is lighter.
[02:42] Z.ai tried looping on a much smaller
[02:45] model first and it scored higher. Just
[02:47] remember, that was their own test. For
[02:49] the big model, z.ai makes a bold claim.
[02:53] They say GLM 5.4 is about as smart as
[02:56] models with 2 to 3 trillion parameters.
[02:59] That's up to around four times its size.
[03:02] Quick pause before I show you the next
[03:04] part. We've got a 30-day road map inside
[03:06] the AI Profit boardroom to help you
[03:08] learn AI tools like this step by step.
[03:11] It's built to take you from your first
[03:13] try to using AI in your real daily work,
[03:16] so you're not guessing what to learn
[03:18] next.
[03:18] We also run four coaching calls every
[03:20] week. So if you get stuck on GLM 5.4,
[03:24] maybe on setting it up or writing a
[03:26] clear prompt or picking a thinking
[03:28] level, you can bring that question to a
[03:30] call and get help with it. Link in the
[03:32] description or go to
[03:34] aiprofitboardroom.com.
[03:36] And if you want to start with our free
[03:37] community, join the AI Success Lab.
[03:40] You'll find the full process, the SOPs,
[03:42] and over 100 AI use cases there. Links
[03:45] are in the comments and description.
[03:48] You'll also get the video notes from
[03:49] this episode, so you don't have to pause
[03:51] and scribble down things like open
[03:53] weights or loop transformer while you
[03:55] watch. It's free to join and it's a
[03:57] place to learn how to use AI in your
[03:59] everyday work alongside other people who
[04:01] are learning
[04:02] Now, back to GLM 5.4. A testing group
[04:06] called Artificial Analysis runs its own
[04:08] checks separate from Z.ai. On their main
[04:11] score, GLM 5.3 got 32.
[04:15] GLM 5.4 got 42. That's a real jump from
[04:19] one version to the next, but 42 puts it
[04:22] just below the middle of the group they
[04:24] compare it with. It is not sitting at
[04:26] the very top.
[04:27] Another independent tester called AI
[04:29] Code King ran it on their own test. It
[04:32] came seventh out of 19 models, and it
[04:35] was the best open weight model on that
[04:37] list. So, it's a strong step up.
[04:39] But treat that size claim as Z.ai's
[04:42] claim for now. So, what is it actually
[04:44] for? Z.ai built it for coding and for
[04:47] something they call generalized coding.
[04:49] That just [gasps] means using code to
[04:51] make things that aren't normal software.
[04:53] Think 3D models, think mechanical
[04:56] designs, think games and visual effects.
[04:59] You describe the thing, the model writes
[05:01] code, and the code builds it. And
[05:03] because it can see, you could share a
[05:05] screenshot of an error and ask what went
[05:07] wrong, or show it a sketch of an app and
[05:09] ask for a first version. Whatever it
[05:11] makes, check it. A confident answer can
[05:14] still be wrong. Now, how do you get it?
[05:17] The easy way is to skip the download.
[05:19] You can use GLM 5.4 through Z.ai's own
[05:23] chat. There's also their coding plan and
[05:26] an API, which is a way to plug the model
[05:28] into your own tools. The other way is to
[05:31] run it yourself. And this is where I
[05:32] need to be really straight with you. The
[05:34] download is about 780 gigabytes. To run
[05:38] it, you need powerful data center chips.
[05:40] Your laptop will not do it. A gaming
[05:43] computer won't either.
[05:44] If your tech team has that hardware,
[05:46] Z.ai lists four tools for serving it, SG
[05:50] Lang, VLLM, Token Speed, and
[05:53] Transformers. And read the license.
[05:55] There's an extra rule for very large
[05:57] companies that sell access to models.
[05:59] Okay, remember that catch I promised?
[06:01] It's the waiting. This model always
[06:04] thinks before it answers. You can't
[06:06] switch the thinking off. You can set it
[06:08] to low, high, or max, and max is the
[06:11] default. Z.ai
[06:13] says themselves that it can get stuck
[06:15] thinking in very long loops.
[06:17] That AI code king test showed it too. At
[06:20] max, the whole test took GLM 5.4 431
[06:25] minutes. Gemini 4 Neon did it in 109.
[06:29] That's about four times as long. So
[06:31] here's what I do. Start on low for small
[06:34] jobs like fixing a sentence or
[06:36] explaining an error. Move up to high
[06:38] when the job has a few steps.
[06:40] Save max for the hard problems where
[06:42] you're happy to wait. Break big jobs
[06:44] into small ones. Ask for a plan first
[06:47] and read it and test it on your own
[06:50] work. Give it a task you do every week,
[06:52] then compare it with your usual model.
[06:54] That will tell you more than any score.
[06:57] And before you go, there's a window
[06:58] right now where most business owners
[07:00] haven't figured this out yet, and that
[07:02] window won't stay open forever. So use
[07:05] it to learn. Inside the AI Profit
[07:07] boardroom, daily tutorials help you keep
[07:09] up with updates like this one. Four
[07:11] weekly coaching calls let you ask about
[07:13] your own setup.
[07:15] The prompt library gives you starting
[07:16] prompts to copy and adjust so you're not
[07:19] staring at a blank box. And the member
[07:21] map shows you where other members are so
[07:23] you can find people to learn alongside.
[07:25] Link in the description or go to
[07:27] aiprofitboardroom.com.
[07:29] If you want the full process, the SOPs,
[07:32] and over 100 AI use cases like this one,
[07:35] join the AI Success Lab. It's our free
[07:37] community. Links in the comments and
[07:39] description. You'll get all the video
[07:41] notes from this episode so you can go
[07:43] back over open weights, the loop, and
[07:46] the thinking levels without rewinding.
[07:48] It's a place to learn how to use AI in
[07:50] your everyday work alongside other
[07:52] people who are learning too. It's free
[07:54] to join, so grab the notes, try one idea
[07:57] this week, and I'll see you inside.
