# 腾讯 Hy4.1 flash 开源！DeepSeek 性价比之王要换人？一期看懂

- 原链接：https://www.youtube.com/watch?v=LMjgir0PfHM
- 时间：2026-12-25
- 分类：追踪视频·三少科技
- 板块：YouTuber 追踪

## 概括

三少科技本期解读腾讯 Hy4.1 flash 开源，并抛出它是否会取代 DeepSeek、成为新的性价比之王这一问题。视频以“一期看懂”的形式展开，适合想快速了解这款模型及其竞争定位的读者；标题未给出具体参数或结论。

## 要点

- 主题：腾讯 Hy4.1 flash 开源
- 核心看点：它能否挑战 DeepSeek 的性价比之王地位
- 形式：一期看懂，面向希望快速入门的观众
- 信息提示：无简介，标题中未提供具体参数、价格或评测结论

## 全文转写稿

【来源：官方自动字幕（LMjgir0PfHM.en-orig.json3），第1次尝试成功】
[00:00] Look at this butterfly: it's made of
[00:01] 100,000 light particles that transform
[00:03] into DNA, jellyfish, dragons, and
[00:05] galaxies, before each particle flies
[00:06] back to its original spot to reform the
[00:08] butterfly. The author says this code was
[00:10] written by Tencent's newly open-sourced
[00:12] model, generated in a single prompt in 4
[00:13] minutes and 41 seconds, and ran without
[00:15] a single edit. And this island is just a
[00:17] single web file. Every rock and every
[00:20] leaf was built with code, taking about
[00:22] 25 minutes. Hello everyone, welcome to
[00:24] Shanshao Tech. On December 24th at noon
[00:26] Beijing time, Tencent Hunyuan released
[00:28] and open-sourced HY 4.1-Flash, an
[00:30] upgrade to last month's HY4-Flash. In
[00:32] this episode, we'll cover five things:
[00:33] What's been upgraded? How are the
[00:35] benchmarks? What have users created with
[00:37] it? Where is the controversy? And
[00:39] finally, how can the average person use
[00:40] it? First, the specs: total parameters
[00:42] are about 220 billion, with about 12
[00:43] billion active per token, a 1-million
[00:45] token context window, and vision
[00:46] capabilities. Tencent states it shares
[00:48] the same architecture as HY4-Flash; the
[00:50] change is in post-training,
[00:52] incorporating their "WorkBuddy" work
[00:53] environment into reinforcement learning
[00:55] . So, this upgrade focuses on three
[00:57] areas. First is office work: editing
[00:59] PPTs, writing documents, and processing
[01:00] spreadsheets, which the company claims
[01:02] is significantly better than HY4-Flash.
[01:03] Second is frontend development:
[01:05] generating web pages, SVGs, and 2D
[01:06] animations from a single prompt, which
[01:08] they say now surpasses their flagship
[01:09] HY4. Third is computer operation:
[01:11] achieving a 74.9%success rate on OSWorld
[01:13] 2.1, 6.8 percentage points higher than
[01:15] the previous generation. The company
[01:17] also says that in public beta testing
[01:18] with thousands of participants, it was
[01:20] 25%faster than the previous generation
[01:21] and used over 30%fewer tokens. However,
[01:23] these figures come from voluntary user
[01:25] feedback, not standardized testing. On
[01:27] the same day, the flagship HY4 was also
[01:28] quietly updated to reduce overthinking
[01:30] and save tokens, with prices remaining
[01:32] unchanged at 0.5 yuan per million input
[01:34] tokens, 2 yuan for output, and 0.02 yuan
[01:36] for cache hits. For comparison,
[01:37] DeepSeek-V 3's peak pricing is 2 yuan
[01:39] and 8 yuan, making Hunyuan only
[01:41] one-fourth the cost. Weights were
[01:43] uploaded to HuggingFace that same day;
[01:45] the full version is around 440 GB, while
[01:47] the compressed INT4 version is around
[01:49] 215 GB. VLLM and SGLang provided support
[01:52] on day one. SGLang official sources
[01:53] claim that running in parallel on four
[01:55] B300s can output over 6,000 tokens per
[01:57] second. Looking first at their internal
[01:59] office benchmarks, the WorkIndex score
[02:00] went from just over 50 in the previous
[02:02] generation to over 58 this time.
[02:03] DeepSeek-V 3 scores less than two points
[02:06] higher on the chart, but Hunyuan's cost
[02:08] per task is only about one-seventh of
[02:10] that. Note that this is Tencent's
[02:11] internal testing, and since the chart
[02:13] lacks specific figures, our assessment
[02:14] is an estimate based on the graph. The
[02:16] third-party Arena agent leaderboard has
[02:19] released preliminary scores: HY 4.1
[02:22] Flash at 1106, DeepSeek 1214 at 1154,
[02:25] and Kimi k 3.2 Flash at 1224. Its score
[02:28] is the lowest among these, but at only 6
[02:30] cents per task, it is also the cheapest
[02:32] . Kimi costs 33 cents. On the Three.js
[02:35] Evo leaderboard, which specializes in 3D
[02:36] web performance, it ranks second among
[02:38] open-source models, trailing only
[02:39] DeepSeek 1214's Max tier, yet it's about
[02:41] 11 times cheaper per scene. As for
[02:42] comprehensive leaderboards like
[02:44] Artificial Analysis, it doesn't have a
[02:45] score yet as of the time we made this
[02:47] video. To summarize in one sentence: the
[02:48] score is close to DeepSeek but doesn't
[02:50] surpass it; its biggest advantage is
[02:51] being cheap. Next, let’s look at
[02:53] user-created works, all published within
[02:55] 12 hours of the release, divided into
[02:56] four groups. Group one: 3D scenes. The
[02:59] island at the beginning features over 9
[03:01] million triangles per frame, according
[03:02] to the creator, yet it runs at 61 FPS on
[03:04] an old GTX 1650 graphics card. He
[03:06] checked it 27 times while building it,
[03:08] using an INT4 version he deployed
[03:09] himself by renting two GPUs. This one
[03:11] tasked it with creating a floating
[03:13] island, a windmill, a cottage, and a
[03:15] waterfall, with toggles for day, dusk,
[03:16] and night. Another user used the same
[03:18] prompt as the previous generation; HY
[03:19] 4.1 took 30 minutes, which the author
[03:21] complained was slow, but noted the
[03:22] details were in a completely different
[03:23] league. There’s also a voxel pagoda,
[03:25] cherry blossoms, a torii gate, and a
[03:26] waterfall made with OpenCode; the
[03:27] creator feels it's a significant
[03:29] improvement over the last generation.
[03:30] Group two: animations and mini-games.
[03:32] For the opening chestnut butterfly, the
[03:34] creator said it used 73,000 tokens in
[03:35] total, costing less than 20 cents at
[03:37] official prices. The lighting,
[03:38] transition speeds, and music in the
[03:40] final video were adjusted by the creator
[03:42] afterward. This Chinese blogger made a
[03:43] pixel-art style Paris rainy night, which
[03:45] the creator says could be used directly
[03:47] as a live wallpaper. Next is a 3D
[03:48] treasure chest with four tiers—common,
[03:50] rare, epic, and legendary—that switches
[03:52] back and forth as the chest rotates to
[03:53] show its sides. The highlight is this
[03:55] retro collage. There is a camera inside
[03:57] a pocket watch, a magnifying glass
[03:58] inside the lens, and mirrors further in
[04:00] —a nesting doll effect that finally
[04:01] returns to the first pocket watch. The
[04:03] creator says this segment used 12.4
[04:04] million tokens, but 11.92 million were
[04:06] cache hits; based on Hunyuan’s pricing,
[04:09] the model cost was only around 60 cents
[04:10] . The assets were generated separately
[04:12] using an image model, and the creator
[04:13] says the total cost, including that, was
[04:15] only a few dollars. Of course, there’s
[04:16] also the quintessential figure: riding a
[04:18] bike with a teapot, wearing a hat and a
[04:19] red scarf, with a fish in the basket.
[04:21] Group three: software that is actually
[04:23] usable. This user ran it locally on two
[04:25] DGXSpark machines, programmed it as an
[04:27] agent, and guided it to build a player
[04:29] for 1920s jazz records in 16 minutes. It
[04:31] passed all 23 tests, including seven
[04:34] hidden ones. The same author then had
[04:35] three models build the same restaurant
[04:37] reservation app. DeepSeek took 10
[04:39] minutes, HY 4.1 took 13 minutes, and
[04:41] MistralWoolflash took 29 minutes; all
[04:43] three passed all 28 tests. Another
[04:45] person gained early access to the API
[04:47] before the launch and used it to build
[04:49] 100 complete websites. Each one is a
[04:50] standalone offline web file that uses no
[04:52] external libraries. Tencent’s official
[04:54] account even specifically thanked this
[04:55] beta user on the day of the release. The
[04:57] fourth group ran it on their own
[04:58] personal computers. Someone stuffed it
[05:00] into a DGXSparkEngram with 128GB of RAM
[05:02] , leaving the large lookup table on the
[05:04] disk; it generated code at 40 tokens per
[05:06] second and found the needle in a 125
[05:08] k-token long context. Others ran the
[05:10] GGUF version on a Mac with 64GB of RAM (
[05:12] M4 Pro) at 17 tokens per second, while a
[05:15] 128GB M5 Max reached 70 tokens per
[05:17] second for coding. However, the 64GB
[05:19] machine used an IQ2 version, which is
[05:20] heavily compressed, so the quality is
[05:22] definitely compromised. The first point
[05:24] of criticism: the scores. Whether it's
[05:26] the official charts or the Arena, it
[05:28] hasn't outperformed DeepSeek V 4.1 Flash
[05:30] 1214. Hacker News users also pointed out
[05:32] that while the OSWorld score rose by 6.8
[05:34] points, it used a testing environment
[05:35] built by Tencent itself. Media tests
[05:37] have been mixed; for video generation,
[05:39] it finished in 3 minutes and 37 seconds
[05:40] compared to 22 minutes for the flagship
[05:42] HY4, though the visual details were
[05:44] simpler. Huxiu had it organize an Excel
[05:45] file, but it misclassified the channels
[05:47] for two orders, causing a discrepancy of
[05:49] about 16,900 yuan. Huxiu’s conclusion
[05:51] was that manual verification is still
[05:52] required. The official team also
[05:53] admitted that there is still room for
[05:54] improvement in workflows that require
[05:56] collaboration across multiple pieces of
[05:57] professional software. The second point
[05:58] of criticism is the open-source license
[06:00] . It uses Tencent’s own license,
[06:01] modified from Apache, but clearly states
[06:03] at the beginning that it is not the
[06:05] Apache license. Article 10 stipulates
[06:06] that companies providing model API
[06:08] services with annual revenue over $ 50
[06:10] million, or products with over 100
[06:11] million MAU, must seek separate
[06:13] licensing from Tencent; internal use is
[06:15] unaffected. The third is a small trap
[06:16] pointed out by users: the original HY4
[06:18] Flash interface on Tencent Cloud was
[06:20] reportedly updated to 4.1 starting at 2
[06:21] PM on the 24th, without changing the
[06:23] name. If you are running regression
[06:24] tests and the results suddenly don't
[06:26] match up, check the date first. If you
[06:27] want to try it, the easiest way is
[06:28] Tencent's Workbody, which is free for a
[06:30] limited time until January 31st next
[06:31] year. For coding tasks, you can now use
[06:33] OpenCoder for free as well. To connect
[06:34] via API, Tencent Cloud and OpenRouter
[06:36] have pricing, which is the 0.5 and 2
[06:38] yuan mentioned earlier. My advice: for
[06:39] frequent small tasks like building web
[06:40] pages, making animations, or editing
[06:42] PPTs, it’s very cost-effective; for
[06:43] tasks spanning multiple apps where one
[06:44] wrong step ruins everything, it's great
[06:46] . For long-term tasks, stick with manual
[06:48] oversight or use larger models.
[06:49] Additionally, officials say the Flash
[06:51] series will iterate every two to three
[06:52] weeks, so the next version may arrive
[06:54] soon. Back to the butterfly at the start
[06:55] : 100,000 light points, 4 minutes and 41
[06:57] seconds, and the model cost was less
[06:59] than 0.2 yuan. It’s not the most
[07:00] powerful, but in the race to be fast and
[07:02] cheap, Tencent has taken a big step
[07:04] forward this time. Would you let it
[07:05] replace DeepSeek? Let’s chat in the
[07:07] comments, see you next time.
