# Meta’s NEW Muse Glimmer 1.5 Is WILD! (Open Weights) 🤯

- 原链接：https://www.youtube.com/watch?v=WZCR9vbjqew
- 时间：2026-12-22
- 分类：追踪视频·Julian Goldie SEO
- 板块：YouTuber 追踪

## 概括

Julian Goldie SEO 介绍 Meta 的开源权重模型 Muse Glimmer 1.5，称其在规模不变的情况下，DeepSWE 编程测试分数从 4.4 跃升至 74.1。视频将拆解这一变化、它在 Meta 自家测试中的大幅提升与仍然落后的地方，并说明本地运行所需的硬件和安装前要注意的问题，适合想判断是否值得本地部署的读者。

## 要点

- 同等规模下，DeepSWE 编程测试分数从 4.4 提升至 74.1
- 介绍 Meta 自家基准测试中的大幅进步，同时做现实检验，指出 Muse Glimmer 1.5 仍然落后的方面
- 本地运行硬件选择：INT4 与 NVFP4 哪种更适合你的机器
- 提醒 1M 上下文背后的内存陷阱，并演示用 Muse Inference 本地运行
- 安装前需检查的 Windows 注意事项，以及让 Agent 执行操作前应确认的安全事项

## 全文转写稿

【字幕来源：YouTube 自动字幕（en-orig）】
Meta's new Muse Glimmer 1.5 is wild, and it's open weights. What kind of update takes a test score from 4 to 74? Not a bigger model, it's the exact same size.So what did Meta change? And why can it run at your desk? I'll show you what it is, what computer you need, and where it loses. Plus, a Windows catch that's easy to miss. Meta just released Muse Glimmer 1.5.It's an AI model you can download and run on your own machine. You'll hear people call it open weights. The weights are the trained brain of the model.

It's released under Apache 2.0, so you can use it, change it, and build with it, including for work if you follow the license terms. The size is 30 billion parameters, which are like little dials set during training. That's small enough to fit on one good graphics card or a well-equipped Mac. And this is built to be an agent. A chatbot answers you, an agent does the job. It can plan steps,use tools, write code, check the results, and try again. It can also see.

You can give it text, pictures, and video. So you could hand it a screen recording of a bug along with your code and ask it to work on both together. It can't handle audio though. Now, here's the surprising part. Meta says this is the same size and design as the first Muse Glimmer. What changed is the training. Meta says it now does things that used to need models with hundreds of billions of parameters. Okay, the scores. These come from Meta's own report with thinking set to its highest level. The first test is called DeepSWE. It checks if an AI can do real software engineering jobs from start to finish. The first Muse Glimmer scored 4.4. Muse Glimmer 1.5 scored 74.1. The next one is Terminal Bench. That's

about getting work done by typing commands into a computer. It went from 0.5 to 34.9. Then there's OS World, which tests whether an AI can use computer the way you do. That went from 1.9 to 32.1.There's also the Artificial Analysis Intelligence Index. It's a mix of many tests from an outside group. In Meta's chart, the old model scored six. The new one scored 34. Those are giant jumps, but 34.9 means it still misses a lot of the hard tasks. It's not magic. Meta also compared it with other open models of a similar size, and it comes out ahead on most of the agent encoding tests. On DeepSWE, the next best in that group scored 63. And here's where it loses. A model called Inkling 2 Mini does better on a test about pointing to

the right spot on a screen. And one of the Quen models does better on a test about knowing facts. Its training knowledge also stops at February 2026,so give it anything newer yourself. Quick pause before I show you the next part. If you want to get good at tools like this, check out the AI Profit Boardroom. We've got a 30-day roadmap that gives you a clear path to follow,so you're not guessing what to learn next. It builds your skills step by step. There are four coaching calls every

week. So if your local model won't load, your agent gets stuck, or you don't know which setup fits your computer, you can bring that question and get help. You just saw what an agent is. Here's where you practice. Link in the description or go to aiprofitboardroom.com. Meta also says it uses fewer tool calls like opening a file or running a command, but one report found it writes more per task than the first version did.Meta showed a demo where an agent called Pi ran fully offline on a MacBook Pro with an M5 Max chip and 64 gigabytes of memory. It built an interactive playground that shows how a neural network works. That's Meta's demo, not mine. Now, your computer. Meta made two smaller versions of the model. They take

less room and you lose a tiny bit of quality.One is called INT4. That's the one for Apple older Nvidia cards, AMD cards, Intel cards, and regular processors. The other is called NVF P4. That's for newer Nvidia cards like the RTX 50 series.Meta says the quality drop averages about 2% for INT4 and about 1.3% for NVFP4. Next is memory. This model can handle a context of 1 million tokens. Context is how much it can hold in its head at once. Tokens are small chunks of words. Meta says a computer with 32 gigabytes of memory can hold that full million when you use a setting that shrinks the model's short-term memory. With a 24 gigabyte graphics card, you get about half, around 512,000. You can reach the full million if you

move the part that reads images over to your main processor.Here's the trap. The model files aren't the only thing using memory. Meta says the software needs roughly another 2.5 to 3.5 gigabytes while it runs. So leave some space and start with a smaller context. What about speed? Meta also released a helper called a DFlash 2 drafter. It's a small model that guesses the next words ahead of time and the main model checks them. That makes replies come out faster. With that helper on an RTX 5090, Meta measured around 260 tokens per second on a short prompt. On an M5 Max Mac, it was around 56. Now, let's get it running. Meta released a free tool called Muse Inference. Inference just means running the model

to get answers. It starts a small server on your own computer.Then the AI apps you already use can connect to it as long as they let you point them at a local server. The setup is short. You make a clean Python environment. You install Muse Inference. You tell it to pull Glimmer 1.5, which downloads the model. Then you tell it to serve, which switches it on. Meta's GitHub page has the exact commands, so copy them from there.Now, the Windows catch I mentioned. Meta's announcement says Mac or PC, but the Muse inference page lists Macs with Apple chips on macOS 26.2 or newer, and Linux with a supported Nvidia or AMD card. Windows isn't on that list. You also need Python 3.11 or newer. So, if you're on Windows, look at another

route. The model also works with llama.cpp,a popular free tool for running models locally. There are community versions in a format called GGUF. One set comes from a group called Atomic Chat on Hugging Face. To be clear, that's not an official Meta upload.Their page lists apps like LM Studio, Ollama, and Jan. One four-bit file there is about 17 gigabytes to download. If you want it to read images, you need an extra file of nearly four gigabytes. They haven't tested video or very long context. Then give it one small job, like explaining a chunk of code. Check the work yourself. That matters because of safety. An agent can still make mistakes. Meta says to have a person confirm any action that can't be undone,

like deleting files or sending something out. Start it in a test folder and keep a backup. So, here's the big picture. A model on your own machine just got far better at real tasks. It still needs you to check it. Learning to use it is a skill you can build today.There's a window right now where most business owners haven't figured this out yet, and that window won't stay open forever. Get ahead on learning it inside the AI Profit Boardroom. You get daily tutorials so you can keep up as tools like Muse glimmer change. You get four coaching calls every week where you can ask about your setup. You get a prompt library so you have a starting point for your agent instead of a blank box. And you get the member map so you can

find other members and learn alongside them. Link in the description or go to aiprofitboardroom.com.
