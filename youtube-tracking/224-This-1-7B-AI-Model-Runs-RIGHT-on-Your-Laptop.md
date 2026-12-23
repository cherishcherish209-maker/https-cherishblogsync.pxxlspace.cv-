# This 1.7B AI Model Runs RIGHT on Your Laptop! 😱

- 原链接：https://www.youtube.com/watch?v=bp_V-KmevJ8
- 时间：2026-12-21
- 分类：追踪视频·Julian Goldie SEO
- 板块：YouTuber 追踪

## 概括

视频介绍 1.7B 参数的本地小模型 MiniCoM2（基于 Liquid AI 的 LFM3 微调，文件仅 1GB 出头），可在普通笔记本甚至浏览器里本地运行、数据不出机。它有 low/high/max 三档思考模式，在基础款 MacBook Air 上约 99 tokens/秒；基准平均分 75.4 略高于基座 73.4 且用词更省，但并非全面胜出。作者强调它适合分类消息、写短回复、总结等重复小任务，不能替代大模型，且商用需留意 LFM Open License 条款。

## 要点

- MiniCoM2：1.7B 参数、文件约 1GB 出头，基于 Liquid AI 的 LFM3 微调，能做数学、写代码、答难题；另有约 594MB 的 Flash 版，测试分约 64.8 对完整版 75.4，体积与智力取舍
- 三档思考模式 low/high/max：low 最快适合简单问题，high 为默认平衡速度与智力，max 想得最深但仅略胜 high 且更费时——选合适的思考量比拉满更聪明
- 速度与隐私：无风扇基础款 MacBook Air 约 99 tokens/秒；有浏览器版免安装、用本机算力运行，问题和数据留在本地，是设计上私有而非靠承诺
- 基准（8 项平均）：MiniCoM2 75.4 对基座 LFM3 73.4；AIME 类数学 70.8 对 68.3、GPQA Diamond 66.7 对 62.6、HumanEval+ 95.2 对 92.9，但 MATH-500 以 95.8 落后基座 97.5
- 效率诚实注脚：答题 token 用量比基座少约 22%，但部分增益来自提示词写法，给基座同样提示也能得到相近结果，功劳不全在模型
- 适用与边界：适合新成员欢迎语、长聊天总结、问题分类等不外发私有数据的重复小活；小模型会自信地答错、替代不了大模型；LFM Open License 非完全开源，年收入高的企业商用前先读许可；上手可先试浏览器 demo 或下载 GGUF 版

## 全文转写稿

[00:00] This 1.7 billion AI model runs right on your laptop. That's the topic today. A tiny AI model running right on your own computer. No big cloud computer needed. Let me tell you what this thing is. It's called mini-co M2. It's small. Really small. Only 1.7 billion parameters. That's tiny compared to the huge AI models you hear about. But here's the thing. Small doesn't mean weak.
[00:30] A little model can think. It can reason. And it fits on your laptop in a file just over 1 gigabyte. 1 gigabyte. That's smaller than a lot of video games on your phone. And it's an AI model that can solve math problems, write code, and answer hard questions.
[00:49] Here we go. This kind of thing lived only in giant data centers. You needed huge computers, expensive setups. Now, a model like this can sit on a regular laptop and still do real thinking. Let's slow down and look at what makes this model special.
[01:06] Mini-co M2 is built on top of another model called LFM3, made by a company called LiquidAI. The team behind Mini-co M2 took that base model and fine tuned it. That means they trained it some more to make it sharper and more efficient.
[01:23] Here's the cool part. This model has three different thinking modes. Low, high, and max. Think of it like a dial on a stove. Low heat cooks fast, but simple. High heat gives you a better result, but takes a little longer.
[01:39] Max heat gives you the deepest result, but it costs more time and more effort. Low mode is the fastest. It uses less thinking power. Good for quick, simple questions. High mode is the default. It balances speed and smarts.
[01:55] This is the one most people would use every day. Max mode thinks the hardest. It's for tough problems, but it barely beats high mode in test scores while using more effort to get there. So bigger isn't always better. Sometimes the smart move is picking the right amount of thinking, not the most thinking. Now here's a number that matters.
[02:17] On a basic MacBook Air, this model ran at about 99 tokens per second. Tokens are just small chunks of words, so basically it spits out words fast. Almost instantly, like it's talking back to you in real time.
[02:33] And that number came from a regular fanless laptop. No noisy fan, no gaming computer, just a normal everyday laptop. All right, quick pause before I show you the next part, because this ties directly into something we're already teaching.
[02:49] We've built a full 30 day local AI roadmap inside the AI profit boardroom built specifically around small private models like this one.
[02:59] Day one, you set up the model and run your first prompt. Day two, you connect it to your actual client messages and start sorting them.
[03:08] Day three, you build your first automated reply draft. It keeps stacking from there. We run four coaching calls every single week. And members are already running this exact stack to handle leads and customer questions without sending anything to outside servers.
[03:25] Link in the description or go to AIProfitBorderM.com.
[03:30] Okay, let's keep going because there's more to this model worth knowing. Let's talk about the browser version. You don't even need to install anything fancy. You can open a web browser and try the model right there.
[03:43] It runs using your own computer's power, not some far away server. That means your questions and your data stay local. It's private by design, not because someone promised to keep it private.
[03:56] Then there's the flash version. This one is even smaller, only about 594 megabytes. That's less than some photo albums on your phone. But smaller comes with a trade-off. Flash scores lower on tests.
[04:10] Around 64.8 compared to 75.4 for the full model. So flash is faster and lighter, but it's not a sharp. It's a trade between size and smart.
[04:22] Now, let's talk benchmarks, but I'll keep it simple. Benchmarks are basically tests. Just like a school test, except the student is an AI model. Researchers gave MiniCoM2 a bunch of tests, like math problems and coding challenges.
[04:38] And compared it to its base model, LFM3. On average, across eight tests, MiniCoM2 scored 75.4. The base model scored 73.4. So the fine-tuned version did a little better overall.
[04:55] On a tricky math test called AIM, MiniCoM2 scored 70.8 versus 68.3 for the base model. On a science test called GPQA Diamond, it scored 66.7 compared to 62.6.
[05:12] On a coding test called HumanEvilePlus, it scored 95.2 versus 92.9 for the base model. But not every score went up. On a test called Math 500, the base model actually did better, scoring 97.5 compared to 95.8 for MiniCoM2.
[05:33] So it's not perfect across the board. It's better in some places and a little behind in others. Here's something interesting too. The researchers found that MiniCoM2 used about 22% fewer tokens to answer questions compared to the base model.
[05:49] Fewer tokens basically means fewer words used to think through the answer. That's more efficient. But there's an honest twist here. Some of that efficiency came from the way the prompt was written, not just from the model itself.
[06:03] When they gave the base model the same kind of prompt, it got similar results too. So the model deserves some credit, but not all of it. That's the kind of honest detail that matters if you're trying to really understand how these tools work.
[06:17] Instead of just believing the hype. Now let's talk about something real. What can you actually do with a model like this? Let's say you're growing an online community like the AI Profit Boardroom.
[06:29] You could use a local model like MiniCoM2 to draft short welcome messages for new members. Or to summarize long chat threads into short recaps. Or to sort through member questions and group them by topic so you know what people need help with the most.
[06:45] None of that requires sending private community data anywhere else. It all happens right on your computer. That's the quiet power of small AI models. They're not here to replace the giant AI systems. They're here to run quietly in the background doing small jobs, saving you time without needing a huge setup. Let's be fair here though. This is not a replacement for the big AI models you already use.
[07:12] A 1.7 billion parameter model is small. It can make mistakes. It can give you a wrong answer with full confidence. It won't handle every task a massive AI system can handle.
[07:25] And one more honest detail. This model is released under something called the LFM Open License. Not a fully open license.
[07:33] If you're using it for a business and that business makes a lot of money each year, there are license terms you need to check first.
[07:40] So before you build anything serious with it, go read the license carefully.
[07:45] Now where is this heading? A year ago running any kind of reasoning model locally on a laptop felt slow and clunky.
[07:54] Today, we've got a model doing almost 100 tokens a second on a basic laptop. No special hardware needed. If that curve keeps climbing, we're looking at a future where more and more AI tools
[08:07] quietly run on your own device instead of needing a cloud subscription for everything. That's a big shift. Less reliance on outside servers. More control over your own data. More tools that just work right there on your machine.
[08:23] So here's what I'd actually do if I were you. If you're curious about AI but you're not a coder, try the browser demo first. No installing anything.
[08:33] Just open it and ask it a real question tied to something in your business like drafting a short reply to a customer message.
[08:40] If you're comfortable downloading files, try the GGUF version on your laptop. Load it into a simple local AI app and test it with your own prompts.
[08:50] If you're a business owner, think about where you repeat the same small task over and over sorting messages, writing short replies, summarizing notes. That is exactly where a small local model like this can quietly save you time.
[09:06] And if you manage your team, this is worth understanding. Even if you're not the one typing the prompts. Small private AI tools are becoming part of daily business operations.
[09:17] It is worth knowing what is possible so you can guide your team toward using it well. So here's where I land on all of this.
[09:25] Mini-co M2 isn't trying to be the biggest AI model out there. It's not trying to beat the giant systems. It's showing us something different.
[09:34] That a small model running quietly on your own laptop can still think, reason and help you with real daily tasks.
[09:42] And the bigger lesson underneath all of this is simple. AI is not staying locked inside huge data centers anymore. It is slowly moving closer to you.
[09:52] On to your own device. Into your own hands. There's a window right now where most business owners haven't even figured out that tools like this exist. Let alone how to use them.
[10:03] That window is not going to stay open forever because once everyone catches on, the advantage disappears.
[10:10] Right now inside the AI profit boardroom, we're running daily tutorials showing exactly how to use local AI models like this one for real business tasks.
[10:21] Four coaching calls every week where you can bring your own setup and get live help. A prompt library built for tools like Mini-co M2 and a member map so you can connect with other business owners already running this stuff near you.
[10:36] Link in the description or go to AIProfitBorderM.com.
