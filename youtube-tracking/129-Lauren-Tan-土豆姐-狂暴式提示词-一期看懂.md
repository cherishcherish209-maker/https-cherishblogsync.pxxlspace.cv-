# Lauren Tan 土豆姐「狂暴式提示词」，一期看懂

- 原链接：https://www.youtube.com/watch?v=9_D0o5KB_jU
- 时间：2026-12-15
- 分类：追踪视频·三少科技
- 板块：YouTuber 追踪

## 概括

SpaceX Grokbot 工程师 Lauren Tan（土豆姐）12 月 13 日的「狂暴式提示词」推文几天内 80 多万浏览、8000 收藏，三少科技逐字拆解：真正镇住 AI 的不是脾气，而是藏在凶话背后的三招——并行赛马选优、锁死验收标准逼它自虐测试、用行业术语精准下令。结尾还有反转：她与游戏主播 xQc 同台后承认「知识的诅咒」，外行不懂边界反而敢提大胆需求，最终结论是语气可以客气、标准必须绝对。

## 要点

- 源头是主播 xQc 直播用 Claude 做驾驶游戏时对 AI 吼了两分多钟，Lauren 转发称「提示词大师」获 1100 万浏览，次日借其原话写出狂暴式提示词；中文圈流传版多把核心干货改没了，原帖前半 7 条狠指令、后半 28 个专业术语
- 第一斧赛马：同时派一堆 agent 做 5 个版本留最好删其余——AI 生成带随机性，单版修修补补是在烂地基上打补丁；可套用到方案/标题/设计，但烧额度，小事别用
- 第二斧验收：放 10000 个 bot 进地图捣乱直到全过、刷 200 辆爆炸车调到稳 120 FPS、每个 bug 变永久测试、「别说能跑，跑给我看」——标准可机检，AI 无从偷懒
- 第三斧术语：diegetic UI、visual lure 等行业词是高密度知识压缩包，一句顶一段大白话；设计说留白/视觉流、短视频说 hook/jump cut 同理
- 反转与模板：xQc 说不懂代码反而好提需求，Lauren 承认太具体会限制模型发挥、自己也不写 spec 先迭代；简化模板=三版赛马+填行业指标+以最挑剔用户视角找茬并拿测试结果证明

## 全文转写稿

[00:00] Stop telling me it runs; I pay for tokens so you can figure out where the
[00:04] problem is. Before I really lose my temper, get everyone back to work. Don't
[00:08] get the wrong idea; this isn't some hot-headed boss yelling at employees in
[00:12] a work chat, but a prompt written for an AI.
[00:15] The person who wrote it is Lauren, an engineer working on Grokkbot at SpaceX.
[00:19] This tweet was posted on December 13th and hit over 800,000 views and 8,000
[00:24] saves in just a few days. Netizens in the Chinese-speaking world gave it a
[00:28] explosive name: "Rage Prompting." Many people's first reaction after reading it
[00:32] was that no wonder I'm bad at using AI; turns out I've been too polite to it.
[00:35] Today, let's get to the bottom of this: if you’re tougher and harsher with AI,
[00:40] does it actually become smarter? I went through Lauren's original post word by
[00:44] word, from the cursing to the industry jargon. To jump to the conclusion: this
[00:48] set of words is ridiculously fierce, but what really keeps the AI in check isn't
[00:52] the temper, but the three instructional logics hidden behind that aggression.
[00:56] And at the end of the story, there's a plot twist that even Lauren herself had
[01:00] to acknowledge. Hello everyone, I'm Shanshao Tech, and this is already our
[01:03] fourth episode talking about Lauren. If the "wishing" prompt from last time was
[01:07] about leverage, then today is about raw , heavy-duty firepower. Let’s get
[01:12] straight to it.
[01:14] Where did this "rage" style come from, anyway? It actually originated from a
[01:19] top-tier game streamer named xQc. A few days ago, he was using Claude on stream
[01:23] to create a driving game. The guy admitted he knows nothing about coding—
[01:27] he doesn't even know which key the brackets are on. He spent over two
[01:30] minutes shouting into his microphone, calling on all the AIs in the thread,
[01:34] demanding car designers, sports cars, pickups, and Jeeps, telling them to
[01:39] build it intensely. Finally, he dropped the line: "Before I really lose my
[01:43] temper, get everyone back to work." The chat started spamming that he was a "
[01:47] prompt terrorist." Lauren saw the clip, posted it to
[01:51] Twitter, and captioned it simply: "A master of prompting."
[01:55] That post alone exploded to over 11 million views. A day later, riding that
[02:00] wave of intensity, she wrote the prompt I started with. Even the final line, "
[02:04] Before I really lose my temper," was borrowed word-for-word from the streamer
[02:08] . However, I noticed that in the versions circulating in the Chinese
[02:12] community, some were changed into five or six polite, generic phrases, while
[02:15] the most core "meat" was lost. The original post by Potato Sister is
[02:18] actually very hardcore; the first half features seven sharp prompts, while the
[02:22] second half lists 28 pieces of professional jargon. If you filter out
[02:25] the venting and profanity, the real secret to skyrocketing AI performance is
[02:29] the "three-axe" strategy. Let's look at the first axe: don't patch
[02:33] up a bad foundation, just start an internal horse race. How did Potato
[02:37] Sister issue her first command? Deploy a bunch of agents to make five different
[02:41] versions of a game simultaneously, keep the best one, and delete the rest. Does
[02:44] that sound incredibly wasteful? But if you think about it, how do we usually
[02:49] use AI? Most people make one request, the AI gives one version, and if you
[02:52] aren't satisfied, you tell it to tweak this and that. You think you're
[02:56] optimizing, but you're actually just patching up the original, flawed
[03:00] foundation. Everyone ignores a basic rule: AI generation always involves luck
[03:04] , like a blind box. If you ask the same question five times, you might get five
[03:09] answers of varying quality. If you only let it make one version, it's like
[03:12] drawing one card. If you draw a bad one and try to fix it, it usually just gets
[03:16] worse. It's like hiring for a company: would you hire the first person you
[03:20] interview, or would you interview five people at once and pick the best one? It
[03:24] used to take five times longer for humans to create five versions, but now
[03:27] you can run them in parallel with AI. You spend a few more tokens, but turn a
[03:31] game of luck into a multiple-choice question. You can use this trick
[03:35] tomorrow at work. Whether writing plans , creating titles, or designing, just
[03:39] add: "Provide three versions in completely different directions, analyze
[03:43] the pros and cons of each, and tell me which one you recommend."
[03:48] Of course, this burns through your quota , so don't run a "horse race" for small
[03:53] things like correcting typos. Alright, after the horse race selects the best
[03:57] version, the AI comes back and says, " Boss, it's done." Done. This is when the
[04:01] most ruthless second axe comes in: never trust the AI blindly, lock in the
[04:05] acceptance criteria, and force it to beat itself up. The six commands that
[04:08] follow in Potato Sister's post are essentially doing the same thing:
[04:11] putting it through hell. Look at what it says about the work the AI submitted:
[04:15] release 10,000 bots into the map to cause chaos—glitching through walls,
[04:19] farming items, and crashing servers. It doesn't stop until all 10,000 passes.
[04:23] Spawn 200 explosive cars in the city center and keep tweaking until the frame
[04:27] rate holds steady at 120 FPS. Every fixed bug is turned into a permanent
[04:31] test, so the next wave of AI won't ever bring it back. Finally, connecting back
[04:35] to the opening line: don't just tell me it can run; run it and show me the
[04:39] results. Long-time viewers of our channel should find this familiar; it’s
[04:42] exactly the same foundation as talking with empirical evidence from our last
[04:45] episode. But have you noticed? The most powerful part of these instructions is
[04:49] that they give the AI zero room to slack off. When an average person checks work
[04:53] , they say, "Help me check carefully if there are any issues." With such
[04:57] wishy-washy words, the AI just replies, "Checked, no issues." You have nothing
[05:01] to say, whereas Potato-san demands a pass for all 10,000 cases, holding
[05:05] steady at 120 FPS. If it doesn't meet the standard, a machine run makes it
[05:08] clear, so the AI can't cut corners or slip by. So for those of us who don't
[05:11] make games, how do we copy this move? For example, when you have an AI write a
[05:15] registration page, once it submits, you throw this prompt at it: "From the
[05:19] perspective of the most critical, disruptive user, hit submit without
[05:22] filling anything out, paste 10,000 words at once, click the button 10 times in a
[05:26] row, try every way to break it, and fix any vulnerability you find." Stop saying
[05:30] "it should be fine." Once the tests run successfully, show me the evidence.
[05:34] Seeing this, you understand: what exactly makes "Berserker-style"
[05:37] prompting so ruthless? It's ruthless because of its airtight standards, not
[05:40] because of some aggressive tone. If the first two moves manage the
[05:45] process, then this third strike manages the precision. Give up plain language
[05:49] and learn to cast industry "spells." In the second half of the original post,
[05:52] Potato-san lists 28 pieces of professional jargon from the game design
[05:55] world in one go. The opening line is written with a bit of "chuunibyou"
[05:59] energy, terms you can shout at the AI. We don't need to memorize them all; I'll
[06:02] pick two interesting ones, and you'll immediately see their power. For example
[06:05] , a term called "diegetic UI," or narrative-integrated interface. What
[06:09] does that mean? It means the screen stays clean, with no health bars or
[06:12] buttons; information is embedded right into the game world. The classic example
[06:16] is Dead Space—to see how much health the protagonist has left, just look at the
[06:20] row of lights on their back and see how many are lit. Another example is a term
[06:23] from Disney called "visual lure," like the big castle in the center of
[06:27] Disneyland that you can see from far away. Visitors don't even need to look
[06:31] at signs; they naturally follow the castle to move forward. Think about it:
[06:34] why does Potato-san insist on shouting these technical terms? Suppose you don't
[06:38] know the term "diegetic UI." If you think the game screen is too cluttered,
[06:41] you can only complain to the AI in plain language. "Oh man, there's just too much
[06:45] stuff on the screen; it looks so messy. " Make it feel more immersive. The AI
[06:48] can only guess—are you asking to shrink the text, or hide the menu? But if you
[06:53] just say "make it a diegetic UI," the AI understands immediately. A precise
[06:57] technical term is like a high-density knowledge zip file, backed by decades of
[07:01] industry experience. Once you say it, the AI knows exactly the entire approach
[07:05] you're looking for. No wonder Potato Sister later joked that we should just
[07:09] rename prompts to "OP spells." In gaming terms, OP means ridiculously overpowered
[07:13] . In fact, different fields share the same logic; every industry has its own
[07:17] spells. In design, if you say "white space" or "visual flow," it’s much more
[07:20] effective than just saying "make it grand." For short-form videos, if you
[07:23] say "hook" or "jump cut," the AI instantly knows how to adjust the pacing
[07:27] . The more professional terms you have in your head, the better the AI will
[07:30] understand you. With that, the three-move strategy is
[07:34] covered, but the most exciting part of the story happened the next day. On
[07:38] December 14th, Potato Sister and another engineer, Tarik, actually joined xQc's
[07:43] livestream to build a game together. And so, a really interesting clash of
[07:47] perspectives occurred during the stream . When asked what one thing would help
[07:51] them do better, Potato Sister’s answer was: learn more terms, go read a
[07:54] dictionary. The logic is simple, it's just the third trick we mentioned—the
[07:57] more precise the words, the better the AI understands you. But here’s the twist
[08:01] : in the same stream, when asked if knowing how to code makes it easier, the
[08:05] streamer said something almost the opposite, "I think not knowing anything
[08:09] actually makes it easier; I love making wild demands because I have no idea what
[08:13] the AI can't do." Guess what Potato Sister thought? Later, she replied on
[08:16] Twitter that he made a great point. She admitted that engineers like them suffer
[08:20] from the curse of knowledge; sometimes, being too specific with prompts actually
[08:24] prevents the model from doing its own thing. My take is that when you know
[08:28] exactly what's difficult, you’re afraid to ask for something ambitious. That
[08:31] same day, someone suggested writing a detailed spec sheet before handing it to
[08:35] the AI, but she replied that she prefers not to use specs at all, iterating as
[08:39] she goes—the sooner you have something tangible to critique, the better. You
[08:43] see, this cross-disciplinary dialogue hits the nail on the head regarding how
[08:47] to use AI well. The outsider's advantage is boldness; they don't know the
[08:51] boundaries, so they dare to ask for the moon. The insider's advantage is
[08:54] precision; they know the right terminology and can strike the core with
[08:57] a single sentence. "Berserk-style" prompting essentially braids these two
[09:01] forces together: using the outsider's audacity to set goals, the insider's
[09:05] jargon to steer the direction, and finally, using cold machine logic to
[09:09] nail down the final review.
[09:13] I have condensed today's insights into a simplified "berserk prompt" template. No
[09:18] need to curse or yell; whether you're writing copy, proposals, or code
[09:22] tomorrow, just plug your needs into this formula. First, generate three versions
[09:26] with completely different approaches simultaneously, compare their pros and
[09:29] cons, and keep the best one. Second, refer to these professional standards
[09:33] during creation, and fill in two or three key metrics from your specific
[09:37] industry. Third, don't rush to submit once finished. Adopt the perspective of
[09:39] the most critical, destructive user to find flaws and plug every loophole.
[09:43] Don't tell me it "should be fine"—run the tests and prove it to me with actual
[09:47] results. Returning to the initial question: does being mean to AI actually
[09:51] work? In my view, AI has no self-esteem . If you scold it, it won't feel
[09:55] aggrieved, and it certainly won't work overtime just because it's afraid of
[09:58] your temper. People think being harsh works only because when humans are angry
[10:02] , they stop being polite and finally blurt out their most authentic and
[10:06] demanding standards. Remember these three things: ask for multiple versions
[10:09] , and use precise industry jargon to lock down your acceptance criteria. When
[10:13] dealing with AI, you can be perfectly polite in your tone, but your standards
[10:17] must be absolute. I’m Sanshao Tech. If this video gave you some inspiration,
[10:21] don't forget to hit the like button. See you next time.
