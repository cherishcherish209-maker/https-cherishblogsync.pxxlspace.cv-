# Amazon Ergo: The Open Model That Took Aim at Meta's Lane | Learn Muse Special

- 原链接：https://www.youtube.com/watch?v=HRiws_RKoJc
- 时间：收集于 2026-12-22 · 发布于 2026-12-03
- 分类：Muse/自动化
- 板块：YouTube 收集

## 概括

视频介绍 Amazon 在 re:Invent 发布的前沿开放权重模型 Ergo：已上线 Bedrock、集成 Kiro，完整权重可在 Hugging Face 免费下载，许可允许商业使用。它面向编码和长程智能体任务，并配套 Trainium 3 SR 推理系统与 AWS Greenlight 治理工具；视频特别提醒性能与基准数字目前主要来自 Amazon 自报，尚待独立验证。

频道：Learn Muse（@learn_muse）

## 要点

- 定位：写代码和运行多步骤智能体；开放权重意味着可下载、本地运行、调整并构建产品，这条赛道此前由 Meta Llama 开创。
- 规格（Amazon 公布）：总参数1.1万亿的混合专家模型、每段文本约激活550亿参数；100万 token 上下文、单次输出最高12.8万 token。
- Bedrock 上称输出超过400 token/秒，价格为输入1美元/百万 token、输出3美元/百万 token。
- Trainium 3 SR 的 Turbo 模式称最高2200 token/秒，限量预览且未公布价格；策略被概括为“送模型、卖速度”。
- 基准成绩如 Deep SWE 74.2 等均为 Amazon 发布或自测，视频强调开放权重的好处是独立测试者可以亲自复核。

## 全文转写稿

[music] [bell] >> Yesterday in Las Vegas, Amazon did something it has never done. At its reinvent conference, the company released a frontier AI model called Ergo. And instead of keeping it locked behind its own doors, Amazon gave the model itself away. Ergo is built for the heavy end of AI work, writing code and running agents, the kind of AI that carries out long multi-step jobs on its own, like building a working feature from a design document or checking a stack of documents against a policy.

As of yesterday, it is live on Amazon's Bedrock platform. It is built into Kiro, Amazon's developer workspace, and this is the part that matters, its full weights are sitting on hugging face, free for anyone to download. This channel covers Muse, and Ergo is not a Muse story on its face. It becomes one in about 30 seconds because the lane Amazon just drove into is the lane Meta built.

Quick vocabulary because this term does real work. Most frontier models are rented. You send your words to a company's computers, the model answers, and the model itself never leaves their building. An open weight model is handed over.

The weights are the model's trained insides, the numbers that make it behave the way it does. And when a company publishes them, you can download the model, run it on your own hardware, adjust it for your own work, and even build a product on it. Ergo's license allows exactly that, commercial use included under Amazon's acceptable use policy. Meta pioneered this lane at scale with Llama, years of releases that let anyone build on a serious model without renting it.

Amazon's own chip chief said the quiet part out loud to Reuters this week. In words, there is a miss in the market. No American company with Amazon's reputation providing an open weight model, so Amazon decided to plug that hole. Read that sentence again with Meta in the room.

The open lane just got a second American giant and it announced itself by saying the lane looked empty. Ergo is a very large model with a frugal habit. It holds 1.1 trillion parameters in total, but it is built as a mixture of experts, so only about 55 billion of them wake up for any given piece of text. Think of a library with a trillion books where only the shelves your question needs light up.

That design is how it stays fast. On Bedrock, Amazon says Ergo produces over 400 output tokens per second, roughly 20 pages a minute at a price of $1 per million input tokens and $3 per million output tokens, a fraction of what comparable closed models charge. Its context window runs to a million tokens, so an agent can hold a whole project in mind at once and a single answer can run to 128,000 tokens. Every figure in this section is Amazon's own published specification, stated here as exactly that.

What the model is has been published. How well it truly performs is the next section and it comes with a label. Amazon did not just release a model. It released the machine the model wants to live on.

Trainium 3 SR is a new inference system that pairs Amazon's Trainium 3 processor with memory chips that hold the whole model in fast built-in storage, so the system stops waiting on slower memory while it writes. In its turbo mode, Ergo reaches up to 2,200 output tokens per second, more than five times the standard rate. One respected trade paper summed up the whole strategy in a single line. Give away the model and sell the speed.

Turbo is in limited preview today. Its pricing is not announced and Amazon says capacity grows over the coming months with the next chip, Trainium 4, slated for the second half of 2027 at about 10 times the compute. Announced the same day and worth a line for anyone who lets agents do real work, AWS Greenlight, a service in preview that turns your policies into rules an agent is mechanically not allowed to cross. The model got the headlines.

The guard rail may be the part that ages best. Now the claims with their labels on. Amazon reports that Ergo ranks first among American open weight models on all seven coding benchmarks it published and first or second among open weight models anywhere. On Deep SWE, a public coding benchmark, Ergo scored 74.2, second behind Kimi K 3.1 Pro at 77.9.

On Amazon's own engineering evaluation, Ergo finished its tasks in about 14 minutes at a $1.41 each against Kimi's 22 minutes at a $1.58. And in the keynote, Amazon's Peter DeSantis said plainly that Ergo beats the previous generation of closed models from OpenAI and Anthropic and trails their newest ones. Here is the discipline this show keeps. Every one of those numbers is Amazon grading Amazon's homework.

They may hold up. Independent testers are downloading the weights right now and because the model is open, they actually can check, which is the strongest thing about this release. A closed model's scoreboard is a promise. An open model's scoreboard is an invitation to verify and the verdicts will land over the next few weeks.

So what does an Amazon model mean for a Muse viewer? Three things. First, the open lane is now a race between giants and races push prices down and speeds up for everyone, including people who never touch AWS. Second, the center of gravity in AI is moving from models that answer to agents that work.

And every major player, Meta included, is now building for that world. Amazon shipping a governance tool beside its model is the tell. Third, if you have ever wanted to run a serious model on hardware you control, the menu just got a frontier option with a free license. Your homework, pick one job you currently send to a rented model, something routine and low risk, and ask one question about it.

Could an open model on my own machine do this well enough? Do not migrate anything today. Just learn which of your jobs have that option now because as of yesterday, the answer changed. The checked quote from the last lesson applies to models, too.

Read the lines, know what you are actually paying for, and now you know one of the prices is zero.
