# DeepSeek V4.1 Flash 1214 ，最新案例盘点

- 原链接：https://www.youtube.com/watch?v=AaWDSf30T5g
- 时间：2026-12-15
- 分类：追踪视频·三少科技
- 板块：YouTuber 追踪

## 概括

DeepSeek V4.1 Flash 1214 发布一天后，三少科技翻了 X 上近 400 条中英日韩帖子，挑出约 30 个真实实测分成六组盘点：单提示词跑数小时做 Blender/Three.js 场景、水墨龙争议、与 Opus/Astra/Neon 同题对比、修 bug 与电脑操控等正经干活、本地部署，以及翻车吐槽。总体评价是便宜（大任务常约 1 美元）、慢（单任务常几十分钟），与最强闭源模型仍有差距，但一个开源 Flash 能被拿来和 Opus、Astra 正面对比本身就说明问题。

## 要点

- 发布 9 小时打破 OpenRouter 新模型首日用量纪录，12 小时跑了 2 万亿 token，Arena 网页开发榜登顶开源模型
- 单提示词长跑惊人：Blender 东京站一镜到底跑 3 小时/1.47 亿 token 无干预；Three.js 岛屿昼夜亮灯、海浪海鸥声自加，蒸汽朋克浮岛约 1 亿 token 仅 0.94 美元
- 水墨龙被嘲「龙的心电图」，但复测者指出对比不公平：Astra 在 Codex 里截图迭代 12 分钟，DeepSeek 只发一次请求、2 分钟出图且看不见自己画了什么
- 同题对比价格差悬殊：Three.js 帆船 DeepSeek 1.50 美元 vs Opus 5.5 的 16 美元；105 个真实 bug 修好 49 个花 3.25 美元，与 GPT-6.2、Fable 5.2 并列（后者 61 美元），Astra 修 64.7 个最强但要 27 美元
- 翻车集中在慢和审美：茶壶骑车想了 1 小时 37 分没画出腿、黑猫捞月缺倒影；本地部署原版 515GB、1-bit 压缩仍 250GB，家用门槛很高

## 全文转写稿

[00:00] One person used a single prompt to have him shoot a one-take video of Tokyo
[00:03] Station in Blender. One person asked him to generate an island, and at night,
[00:07] every light on the island turns on. Someone had him and an OPPO Find X5
[00:10] photograph the same ship; the bill was 10 times different. Someone else asked
[00:13] him to draw a dragon, only to be roasted for drawing an EKG of a dragon. And
[00:16] there was a teapot; he spent an hour and a half thinking, and couldn't even draw
[00:19] the legs. These were all created by netizens using the DeepSeek V4 API Flash
[00:23] 1214. It’s only been a day since its release—what have netizens been using
[00:27] him for? Let’s look at two numbers first . OpenRouter says he broke the first-day
[00:30] usage record for a new model within nine hours of launch. He ran 2 trillion
[00:34] tokens in 12 hours. On the Arena web development leaderboard, he became the
[00:38] number one open-source model. Hello everyone, I’m Sha Shao Tech. He was just
[00:41] released yesterday, and we already covered his benchmarks. This episode
[00:44] focuses solely on what the netizens did . I scrolled through nearly 400 posts on
[00:48] X, in Chinese, English, Japanese, and Korean. I selected about 30 real-world
[00:52] tests, divided into six groups. Group one: running for hours from a single
[00:55] prompt. This post in the English community has 58,000 views. A 60-second
[00:59] one-take video. Walking from the rainy streets of Tokyo into Tokyo Station, the
[01:03] Shinkansen pulling in, then passing through an empty car—all rendered in
[01:07] Blender. The author said he only provided a very short prompt, and
[01:10] everything else was done automatically in DeepSeek’s official harness. It ran
[01:14] for three hours, 147 million tokens, and he never intervened once. The sound was
[01:18] also coded by him; the station announcement used speech synthesis,
[01:21] let's take a listen. >> し ま す。The 2214 Akari 29 to Shin-Osaka is
[01:26] now arriving at platform 1. >> The same author asked him to generate an
[01:31] island using Three.js. His requirements were just these: build an island, make
[01:34] it lively, have day and night, and make the water look good. Even he said it was
[01:38] as vague as it could possibly get. Two hours later, the island had a lighthouse
[01:42] , a beach, a bar, and a sailboat. When night falls, all the lights on the
[01:46] island light up. He didn't ask for the sound of waves or seagulls; he added
[01:49] them himself. This steampunk-style floating kingdom ran on the highest
[01:53] reasoning setting for one hour and five minutes, using about 100 million tokens
[01:57] . The API bill was 0.94 USD. This island paradise, with its roller coaster,
[02:02] Ferris wheel, and carousel, cost 0.41 USD. This is a standard test for a
[02:06] Japanese netizen, the castle test, with 49,000 views. The author said the color
[02:10] palette was especially beautiful, not at all like something an open-source model
[02:13] would do. This Japanese user provided just nine reference images and a story:
[02:16] a small steam locomotive collects carriages left on both sides of a track
[02:20] , transforms into a robot to defeat a giant monster blocking the way, and
[02:23] finally turns into a golden engine driving toward the dawn. The modeling,
[02:26] soundtrack, and sound effects were all code-generated, costing $ 1.14.
[02:39] On the Chinese side, someone created a 15-second short film of Eastern
[02:42] mythology, "Nine Heavens Spirit," using an agent team that ran for 2 hours and
[02:46] 18 minutes, costing about 33 yuan. Interestingly, the two agents
[02:49] responsible for the output scored it 4.8 and 4.0 out of 10; they were ruthless
[02:54] even when grading their own work. The second group: a controversy sparked by
[02:58] an ink-wash dragon. This was the most widely circulated comparison in the
[03:01] Chinese-speaking community the night it was released. With the same prompt to
[03:04] create an ink-wash dragon animation, the top is 1214, and the bottom is GPT-6.3
[03:08] Astra. This video was posted by at least three accounts, garnering nearly 900,000
[03:12] views in total. Some people said it was too disappointing. Others joked that one
[03:16] drew a dragon, while the other drew a dragon’s ECG. However, one user ran the
[03:20] same prompt again on their own. They said it didn't come out as an ECG; it
[03:24] was indeed a dragon, just with a body as thin as an eel. But they felt these two
[03:28] shouldn't be compared this way. Astra wrote the code in Codex, took its own
[03:32] screenshots to review, and iterated for 12 minutes. DeepSeek sent only one
[03:36] request and finished in just over two minutes; it couldn't see what it had
[03:39] drawn at all. The next morning, another user re-tested the ink dragon, this time
[03:44] against GPT-6.1 Terra. They suggested that last night’s version might not have
[03:47] been the full-power model. Today’s version completely outperformed Terra in
[03:50] terms of front-end execution. The third group: the same task, pitting Opus
[03:53] against Astra. Using the same prompt, both were asked to build a sailboat with
[03:57] Three.js, both set to the highest reasoning tier. The top is DeepSeek,
[04:01] which ran for 1 hour and 19 minutes at a cost of $ 1.50. The bottom is Opus 5.5,
[04:05] which ran for 1 hour and 35 minutes at a cost of $ 16. The author noted that with
[04:09] such similar results, the price gap is hard to ignore. This author’s standard
[04:13] test case: a frog riding a bicycle. The top is DeepSeek, the bottom is Astra.
[04:17] This DeepSeek run cost about $ 0.33. This one features all three: top is
[04:22] DeepSeek, middle is Gemini (Neon), and bottom is GPT-6.3 Astra. The author said
[04:27] it isn't as detailed as Astra, but it’s not much worse than Neon. It ran for 130
[04:31] iterations and only cost 1.88 yuan. This one is a black hole simulation, tested
[04:35] against Gemini's Neon. DeepSeek took 3 minutes and 25 seconds, costing $ 0.08.
[04:39] Neon took 5 minutes and 27 seconds, costing $ 0.77. However, note that the
[04:43] reasoning levels used by both were different. Blender suggested rendering a
[04:46] road bike, DeepSeek on the left and Astra on the right. The creator felt the
[04:49] text on the DeepSeek bike frame was clearer and the shadows more natural. Of
[04:53] course, it didn't win every round. One user had all three build a goldfish maid
[04:57] character in Blender based on the same reference image. Astra took 21 minutes,
[05:01] DeepSeek took 47 minutes, and Claude Fable 5.2 took nearly 48 minutes. The
[05:05] creator's takeaway was that for modeling , GPT is the best—fast and
[05:09] cost-effective. On this one, it ran for over an hour and consumed 72 million
[05:12] tokens. The creator was honest, admitting its aesthetics were indeed
[05:15] inferior to Astra's. But given the same prompt, it beat Fable 5.2, and that's
[05:18] enough. The fourth set: getting down to business. This post has 170,000 views.
[05:23] The creator inserted 105 real bugs into two codebases and had the models find
[05:27] and fix them. 1214, at its highest level , fixed 49 of them for $ 3.25. That ties
[05:32] it with GPT 6.2 and Claude Fable 5.2. Yet, Fable 5.2 cost $ 61. Opus 5.5 only
[05:39] fixed 41.7 bugs and cost $ 58. The strongest remains GPT 6.3 Astra, with
[05:45] 64.7 fixed, but it cost $ 27. The creator said it’s the best open-source
[05:49] model he’s ever tested. Another user ran their own test set; out of 25 questions
[05:53] , 1214 outperformed the old version on 16, using fewer tokens. A Japanese user
[05:57] tested it and noted that tool usage had significantly fewer errors. The entire
[06:01] test only cost 20 yen. In this update, the official focus is on computer
[06:05] operation. One user had it directly operate CAD on their computer to draw a
[06:09] part; it required no special skills and took only 50 seconds to model. An
[06:12] architectural designer turned the entire job over to it. Researching, modeling,
[06:16] writing plugins, staging, rendering, copywriting, and video editing. He said
[06:20] he acted purely as the client making requests the whole time. Halfway through
[06:23] , he took a shower; when he returned half an hour later, the model and
[06:26] renders were done. By the next morning, the final animation was finished too.
[06:29] The fifth group: running it at home. The weights for the 1214 model are open
[06:33] source. By the next day, someone had already made a compressed version. Anlas
[06:36] says the original is 515GB, and after compressing to one bit, it’s down to
[06:39] 250GB. It can run with 64GB of combined RAM and VRAM. However, one Japanese user
[06:43] was excited to download it, but after seeing it needed to borrow 100GB from
[06:47] their SSD as virtual memory, they quietly closed the window. He calls this
[06:50] "running"? It's one step away from crashing. Someone actually got it
[06:54] running at home. This Korean developer used an RTX 5090 and 256GB of RAM to
[06:58] create his own refined version. One drawing took 3 hours and 22 minutes,
[07:02] producing an entire voxel-style fortress city. This Japanese user ran the
[07:06] official original weights on four DGX Spark compatible machines. He had it use
[07:10] Remotion to create an introductory animation for the 121 lab. It was
[07:14] produced in one take, with no revisions , taking about 26 minutes. Even the
[07:17] sound effects were made by him. He said the old 1017 version couldn't produce
[07:21] something like this. Group six: failures and complaints. The most frequent
[07:25] complaint is that it's slow. On the night of the release, netizens noted
[07:27] that while it outputs many tokens, it's very slow. In the screenshot, he had
[07:30] been running it for 19 minutes and was still checking why the boat was taking
[07:33] on water. It spent an hour and 37 minutes thinking about this teapot
[07:36] riding a bicycle. The seaside, sunset, and the fish in the basket were all
[07:39] generated. But the creator said, at least give me the legs. This prompt was
[07:43] about a black cat reaching out to scoop the moon from the water. On the left,
[07:46] DeepSeek was set to the highest level, and the moon in the water was shattered
[07:49] . But there was simply no reflection of the cat in the water. The Extra model on
[07:52] the right got both the cat and the reflection. Someone else tried it on the
[07:56] web version, and this teapot came out. His caption was: "Is this it?" He was
[07:59] also asking if he was doing it wrong, and if anyone had tried the API. For the
[08:03] same teapot prompt, this user found that DeepSeek took 35 minutes, while Extra
[08:07] took only 6 minutes. Even so, he still gave DeepSeek 100 points. After seeing
[08:11] all this, netizens 'evaluation of 1214 boils down to three words. First, it's
[08:15] cheap. For a big task running for one or two hours, the bill is often around one
[08:18] dollar. Second, it's slow. It takes a long time to think, with a single task
[08:22] often taking dozens of minutes. Third, there is still a gap compared to the
[08:25] strongest closed-source models. This point is also noted in DeepSeek's own
[08:28] announcement. But the fact that an open-source model called "Flash" can be
[08:32] compared head-to-head with Oprs and Astra by so many people speaks for
[08:35] itself. The main feature of this update is controlling the computer, but
[08:39] real-world tests from users are still scarce, so we created five prompts to
[08:42] pit it against Codex. Those videos are in the works and will be released soon.
[08:45] Which case do you think is the most stunning? Feel free to chat about it in
[08:48] the comments section. I am Sanshao Technology, see you in the next one.
