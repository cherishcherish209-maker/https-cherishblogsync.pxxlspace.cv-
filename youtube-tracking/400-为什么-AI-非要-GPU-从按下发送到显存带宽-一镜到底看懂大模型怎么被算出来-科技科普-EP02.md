# 为什么 AI 非要 GPU？从按下发送到显存带宽，一镜到底看懂大模型怎么被算出来｜科技科普 EP02

- 原链接：https://www.youtube.com/watch?v=9KggYvbHPdY
- 时间：2026-12-23
- 分类：追踪视频·我爱研究.ILovestudy
- 板块：YouTuber 追踪

## 概括

本期科技科普用4K宏观到微观的一镜到底动画，追踪一句话从按下「发送」、经路由器和跨洋线路抵达数据中心，再钻进服务器主板与GPU的完整旅程，讲清CPU与GPU如何分工、文字如何变成Token和数字矩阵，以及显存、带宽与KV Cache如何逐字生成答案。适合想直观理解大模型为何依赖GPU的观众，结尾还给出本地跑AI或云上租GPU要看的3个硬指标，并附H100、RTX 5090与RTX 4090的官方公开规格对照。

## 要点

- 一句话的旅程：设备→路由器→骨干网/跨洋线路→数据中心→机房→机柜→4U服务器→主板→GPU，最后答案回到屏幕，途中涉及HTTPS与数据包传输。
- CPU像几位擅长调度和复杂判断的专家，GPU像成千上万名流水线工人，擅长同时进行大量简单重复的矩阵运算。
- 文字先被切成Token乐高块并编号，再变成数字矩阵；显存容量像仓库大小决定模型能否装下，显存带宽像传送带宽度决定搬运速度，KV Cache则像草稿备忘录，避免每生成一字都从头重读。
- 选GPU看3个硬指标：显存容量、显存带宽、精度与量化；简介估算70亿参数模型FP16光权重约需14GB显存、INT4约需3.5GB，还需另留KV缓存等空间。
- 官方规格对照：H100为80GB显存、3.35 TB/s带宽，RTX 5090为32GB GDDR7、1792 GB/s，RTX 4090为24GB GDDR6X、1008 GB/s。

## 全文转写稿

【来源：官方人工字幕（9KggYvbHPdY.en.json3），第1次尝试成功】
[00:02] Hello everyone, welcome to the ILovestudy
[00:04] channel. In this tech science episode,
[00:07] let's see how a GPU actually runs
[00:09] an AI large language model.
[00:13] A GPU is the computing chip inside a graphics
[00:16] card; a large language model is the "brain"
[00:20] behind AI like ChatGPT, which has read
[00:21] huge amounts of text and learned to respond.
[00:24] We use AI every day.
[00:26] We open an AI page in a computer browser,
[00:30] or an AI app on our phone, type a question,
[00:32] press send, and the answer appears one word at a time.
[00:35] But before the first word appears,
[00:38] where did your message actually go?
[00:40] Today, we'll follow this message on a journey
[00:42] from large to small: from your screen,
[00:46] across the network and the Earth, into
[00:49] a data center, and all the way inside a GPU chip.
[00:52] At the end, we'll come back to your computer
[00:54] and see which key specs matter when running
[00:57] AI locally or renting cloud GPUs.
[00:59] After you press send, the browser
[01:01] first organizes your message into
[01:04] data and encrypts it with HTTPS.
[01:06] HTTPS is like putting the message into
[01:09] an envelope and locking it with a click.
[01:12] It's like the difference between a regular letter
[01:14] and a locked registered letter: the contents of
[01:16] a regular letter may be seen along the way, while
[01:18] nobody can see what's inside a locked registered letter.
[01:20] As for the HTTPS certificate behind this
[01:23] lock, how it verifies a website's identity
[01:25] and prevents fake sites from pretending
[01:27] to be real ones, we'll dedicate a future episode to it.
[01:31] Next, the message is
[01:34] split into small packets.
[01:35] It's like splitting a large shipment into several
[01:38] numbered small parcels and sending them separately;
[01:40] at the other end they are put back together in order.
[01:43] These packets pass through your home Wi-Fi and
[01:46] router and enter your internet provider's network.
[01:48] The router is like the parcel station at the
[01:51] entrance of a neighborhood: everything your
[01:54] home devices send or receive passes through it first.
[01:56] Let's pull back to the Earth. Where
[01:59] you are is City A; the data center
[02:01] behind the AI may be in another city
[02:04] or even another country, which we call City B.
[02:06] Most long-distance
[02:08] data travels through
[02:12] underground and
[02:14] undersea optical
[02:17] fiber.
[02:20] Optical fiber is a very thin strand of glass,
[02:23] and data races through it as light signals,
[02:24] like a dedicated tunnel for light. The long-distance
[02:26] backbone network formed by these fibers is
[02:27] called the backbone, like the main highways
[02:29] connecting cities, while your home broadband
[02:30] is just the small road before joining the highway.
[02:33] Along the way, the packets are forwarded
[02:36] through network nodes, with one goal: reach
[02:37] the servers that actually run this AI model.
[02:41] As for how data finds the other side's address
[02:44] on the internet, and how undersea cables cross
[02:46] the oceans, we'll also cover that in a separate future episode.
[02:49] The camera moves toward a low-key
[02:53] but very large building: a data center.
[02:55] A data center is like a huge "computer
[02:56] warehouse building" dedicated to storing
[02:58] and running large numbers of computers;
[03:00] the cloud we talk about lives in buildings like this.
[03:04] We enter the server room. Rows of server racks
[03:08] line both sides, and the cold aisle in the middle
[03:09] is like a corridor that blows cool air toward the racks.
[03:12] Inside the rack, layer upon layer, are the
[03:15] servers: computers designed to run for long periods.
[03:18] We stop at a GPU server built for
[03:20] AI computing; these servers can
[03:22] hold multiple GPU accelerator cards.
[03:25] Open the chassis and the motherboard appears. The
[03:28] CPU, or central processing unit, is the "chief manager"
[03:29] of the whole computer; the GPU, or graphics processing
[03:32] unit, is the chip we usually call the graphics card chip.
[03:36] Memory is like the desk where the CPU
[03:37] temporarily puts things: the bigger the
[03:40] desk, the more material can be spread out at once.
[03:44] So the question is: which one does
[03:46] the computing, the CPU or the GPU?
[03:50] Let's start with the CPU. A CPU has few
[03:51] cores, but each core is powerful and good
[03:54] at complex decisions and ordering, like
[03:56] a few experienced experts who can handle
[03:58] all kinds of difficult problems, but there aren't many of them.
[04:02] In the server, it receives requests,
[04:05] runs the system and programs, schedules
[04:08] tasks, and hands the computation to the GPU.
[04:10] Now the GPU. A GPU has thousands
[04:12] of relatively simple compute cores,
[04:16] often called CUDA cores, like ordinary
[04:18] workers on an assembly line: each
[04:20] can do fairly simple things.
[04:23] The ones specialized for matrix math
[04:26] are called Tensor Cores, like a forklift
[04:29] team that moves whole boxes at once,
[04:32] handling a whole block of numbers in one go.
[04:35] A matrix is a large set of numbers arranged in
[04:38] rows and columns, like a spreadsheet filled with numbers.
[04:41] Matrix multiplication means pairing up two tables
[04:42] of numbers by rows and columns, multiplying and
[04:45] adding. It's like calculating a bill from a recipe:
[04:49] the amount of each ingredient times its price, all added up.
[04:53] And the core computation of AI large language
[04:55] models is exactly massive matrix multiplication.
[04:58] So the CPU directs and schedules, while the
[05:00] GPU actually completes these parallel calculations.
[05:04] But can the GPU directly understand the text you
[05:08] typed? The answer is no. A GPU only understands numbers.
[05:12] So the first step is to
[05:13] split the sentence into
[05:16] small pieces called tokens.
[05:17] AI doesn't read a sentence the
[05:18] way our eyes do, taking in the
[05:22] whole sentence at a glance.
[05:24] It first chops your text into
[05:26] bite-sized little pieces, like
[05:29] Lego bricks, or fragments of words.
[05:30] The step that does the chopping
[05:33] is called the tokenizer, which you
[05:34] can picture as a word-slicing machine.
[05:38] A token might be a Chinese character,
[05:40] an English word, or just part of a word.
[05:44] Then each block looks up its own
[05:47] ID number in a huge dictionary,
[05:49] like stamping a number onto each brick.
[05:53] For example, "为什么 AI 需要 GPU" (Why does
[05:56] AI need GPUs?) may be cut into four blocks:
[06:00] 为什么, AI, 需要, GPU, which become [1042,
[06:02] 88, 391, 2077] after being stamped with IDs.
[06:06] These IDs are only illustrative; different models split
[06:08] and number text differently, but the idea is the same:
[06:11] first cut text into tokens, then turn each token into an ID.
[06:14] Next, these numbered blocks fly into the GPU and are
[06:18] handed to the large crowd of compute cores working in parallel.
[06:21] In the second step, each
[06:25] ID is turned into a long
[06:28] list of numbers called a vector.
[06:29] This step is called embedding. Embedding is
[06:30] like attaching a set of "meaning coordinates"
[06:34] to each block and placing it on a huge map
[06:36] of meanings. Words with similar meanings sit
[06:38] closer together; for example, "cat" and "dog"
[06:41] are near each other, while "cat" and "car" are far apart.
[06:44] At this point, a sentence has become a big block
[06:47] of numbers, a matrix, and the GPU can start computing.
[06:50] If you enjoy this way of going inside the machine
[06:53] to understand how things work, please like and subscribe,
[06:55] and tell us in the comments what you'd like explained next.
[07:00] Now let's
[07:04] go inside
[07:06] the GPU.
[07:11] The ring around the chip is video memory, also called
[07:13] VRAM: the GPU's own memory, like a warehouse right
[07:16] beside the GPU. AI accelerator cards in data centers
[07:18] often use HBM high-bandwidth memory, while gaming
[07:19] graphics cards in our computers often use GDDR memory,
[07:22] like two different kinds of warehouse that both store data.
[07:25] The large number of parameters a model learns
[07:28] during training are called weights, like all
[07:29] the experience and rules stored in the AI's
[07:32] brain, and they usually sit in VRAM while the model runs.
[07:34] For every step, weights are moved from VRAM into
[07:38] the compute cores and written back afterwards.
[07:42] How wide and fast this "highway" is, is the memory bandwidth.
[07:45] Simply put: VRAM capacity is how big the warehouse
[07:48] is, which decides how much can be stored; memory
[07:50] bandwidth is how wide the conveyor from warehouse
[07:54] to workshop is, which decides how fast things move.
[07:57] A large model generates an answer in roughly two phases.
[08:00] The first is called prefill, like reading
[08:03] through an entire exam paper in one go.
[08:06] The model reads in all the tokens of your
[08:08] whole question at once and computes them
[08:10] in parallel, which mainly tests compute power.
[08:13] Meanwhile, the model stores some intermediate
[08:14] results it has already computed in VRAM. This
[08:17] is called the KV cache, like a scratch memo
[08:20] pad at the corner of your desk when writing a long article.
[08:24] With it, later steps only need a glance
[08:25] at the memo, instead of rereading everything
[08:27] from the start for every new word.
[08:30] The second phase is called decode,
[08:33] like writing an answer one word at a time.
[08:36] The answer is generated one token at a
[08:40] time, which is fed back into the input
[08:43] to generate the next, like a conveyor belt
[08:45] where the GPU "prints" only one token block per round.
[08:47] Here's the key point: for every token generated,
[08:50] the model basically has to read a large
[08:52] amount of weights from VRAM, so at this
[08:54] stage the compute cores are often waiting for data.
[08:58] What really limits speed is often
[09:01] not compute power, but memory bandwidth.
[09:03] Then there's
[09:06] VRAM capacity.
[09:13] VRAM has to hold the model weights and also
[09:14] the KV cache; if it doesn't fit, speed drops
[09:16] noticeably, or it may even fail with an error.
[09:17] So to judge whether a GPU can run a large model
[09:19] and how fast, don't just look at the advertised
[09:21] compute power; VRAM capacity and memory bandwidth
[09:22] matter just as much, on local computers and cloud servers alike.
[09:26] Now, the tokens the model generated
[09:29] one by one are first turned back into
[09:31] text fragments, like Lego bricks on
[09:33] a conveyor belt snapping together in
[09:35] order, reassembling into an answer we
[09:38] can read, which the server then repackages and encrypts.
[09:41] Then it returns along the same route:
[09:43] leaving the server and the server room,
[09:44] traveling from City B across the network
[09:47] back to City A, and finally back to your
[09:49] screen, where the answer appears one word at a time.
[09:53] After this journey, back to the question
[09:54] most people care about: what should you
[09:56] look at when running AI models locally
[10:00] or renting GPUs in the cloud? Remember three key specs.
[10:03] First, VRAM capacity, which decides
[10:05] whether the model fits; without enough
[10:07] VRAM, even high compute power is hard to use.
[10:11] Second, memory bandwidth, usually measured
[10:14] in GB/s: the higher the bandwidth, the faster
[10:17] weights move and the faster tokens are generated.
[10:19] Third, precision
[10:23] and quantization.
[10:31] Quantization is like compressing a lossless
[10:32] original image into a clear small image
[10:33] that looks about the same but takes up
[10:35] much less space. Roughly, each parameter
[10:36] takes about 2 bytes in FP16, about 1
[10:39] byte in FP8, and about half a byte in
[10:41] INT4. For example, a 7-billion-parameter
[10:44] model needs about 14GB of VRAM for weights
[10:45] alone in FP16, but only about 3.5GB in
[10:48] INT4, plus room for the KV cache and other overhead.
[10:51] Lower bit counts mean smaller size and faster transfer,
[10:54] but may lose some quality, like an image compressed
[10:58] too much that looks a bit blurry when enlarged. As
[11:02] for how quantization compresses models while preserving
[11:03] quality, we'll also cover that in a separate future episode.
[11:08] Here are a few official published specs
[11:12] for reference. The NVIDIA H100, common
[11:16] in data centers, has 80GB of memory
[11:20] and 3.35 TB/s of bandwidth; the GeForce
[11:25] RTX 4090, common in PCs, has 24GB and
[11:30] 1008 GB/s; the RTX 5090 has 32GB and 1792 GB/s.
[11:33] If you'd like to start with a server in
[11:36] the cloud, watch our AWS self-hosted node
[11:39] Episode 1; if you'd like to build an independent
[11:41] lab environment with virtual machines
[11:43] on your Windows PC, watch Hyper-V Episode 1.
[11:46] Today we saw how the GPU, this super factory,
[11:48] cuts text into tokens and computes them block
[11:49] by block. But you may want to ask: computing
[11:52] fast is one thing, but how does AI actually "understand" logic?
[11:54] How does it know
[11:57] the order of events?
[11:59] How does it know that 1
[12:02] plus 1 equals 2, instead
[12:04] of just memorizing the answer?
[12:05] Can it tell which is bigger,
[12:08] software version 1.5 or 1.22?
[12:11] And who is older, someone
[12:14] born in 1984 or in 1985?
[12:15] These look simple, but they test
[12:17] the real thinking and core of AI.
[12:21] In the next tech science episode, we'll
[12:22] go straight into the "thinking" of
[12:25] large models and use animation to explain
[12:28] how AI thinks and becomes intelligent.
[12:31] Remember to subscribe and like so you don't miss it!
[12:34] Thanks for watching.
[12:40] Please subscribe, like, share, and turn on the
[12:41] notification bell. We've put the full GPU spec
[12:43] comparison and quantization estimate notes in
[12:46] the video description and blog article for easy reference.
[12:48] Next Wednesday's tech science episode
[12:51] will continue from this one, going into
[12:53] the "thinking" of large models to see
[12:56] how AI actually thinks and becomes intelligent.
[12:58] You can also find more past tutorials
[12:59] in the channel playlists.
[13:01] See you next time.
