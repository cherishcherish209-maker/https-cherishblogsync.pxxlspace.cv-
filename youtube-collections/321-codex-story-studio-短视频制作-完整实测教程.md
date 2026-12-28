# codex + story-studio，短视频制作，完整实测教程

- 原链接：https://www.youtube.com/watch?v=8go6DVaaa9I
- 时间：收集于 2026-12-19 · 发布于 2026-12-19
- 分类：AI模型/工具
- 板块：YouTube 收集

## 概括

三少科技完整实测开源工具 StoryStudio 与 Codex 配合制作历史类短视频的全流程：从选题、钩子、800字脚本、MiniMax配音，到批量生成20张分镜图并导出带运镜的剪映草稿，做出一条3分55秒的苏轼故事视频。看点在于把赚钱案例、实际耗时与单条成本（远低于传言的15元）都算清楚，并提醒生图慢、配音需自备、开源协议禁商用转售等坑。

频道：三少科技（@san-shao）

## 要点

- StoryStudio主打历史/人物故事：对话即可查史料、写故事、批量生20张分镜并生成带推拉运镜的剪映草稿，目标受众为视频号35-55岁人群，变现靠挂书（佣金30%-50%）、保健品、创作者分成和私域高客单转化
- 安装零代码：把GitHub仓库链接发给ChatGPT桌面版Codex克隆到skills目录并做环境检查，不到4分钟完成，85项测试通过（仅跳过2项Windows专属），Mac可用；新skill需新开对话才生效
- 实测选题选了除夕苏轼寄诗弟弟，先生成三种钩子（情感反转/催泪细节/反常识悬念）并附史料核查，再写800字脚本，用MiniMax网页版“tenderCEO”音色配音得到3分55秒音频
- 流水线瓶颈是生图：20张9:16分镜加1张3:4封面耗时半个多小时，人物一致性不错；之后可网页预览分镜同步效果，导出的剪映草稿在Mac版剪映Pro 5.9可直接打开，再用自动字幕收尾导出1080p
- 成本核算：全程不到1.5小时，脚本、字幕对齐、生图和草稿都走ChatGPT订阅额度，仅配音约1元，单条远低于15元；但选题文案仍需人工打磨，且工具为CC BY-NC-SA 4.0并禁止商业转售，想变现须先看清协议

## 全文转写稿

Hi everyone, I’m Shan Shao Technology. A new open-source AI tool is trending on X. Just by chatting with it, the AI can research history, write stories, batch-generate 20 storyboard images, and even create a CapCut draft with camera movements. This tool is called StoryStudio. The creator claims they made over 4,000 in sales in one day on WeChat Video using this automated pipeline. That post has already reached 1.46 million views.

Soon after, another creator named Island shared their results. They use this tool mainly to retell "Dream of the Red Chamber." Their profile says, explaining "Dream of the Red Chamber" in simple, grounded wisdom. Starting from November 17th, they went from zero to 28,000 followers on TikTok in just one month. Check out their pinned video, "Ten Beauties of Red Chamber Part 1," with over 1.7 million views. The 35-video collection on "Dream of the Red Chamber" has exceeded 4 million views. They say their daily revenue from TikTok traffic is now a stable 100 or so.

Sounds tempting, right? Don't get carried away just yet. Someone in the comments poured cold water on it, saying one video costs at least 15 to make—it’s a money pit. On one hand, 4,000 in sales; on the other, a 15 cost per video. Is this tool actually any good? Does it really cost that much to run one video?

Today, instead of just listening to them, we’ll run it ourselves from scratch. Before we start, take a few seconds to look at the finished clip we made with it. It’s 3 minutes and 55 seconds long, with exactly 20 shots. The younger brother walked away, while the older one kept looking back. Across the mound, Su Shi could only see his brother’s black hat. The quality looks decent, right?

Let’s be clear: growing an account and monetizing it takes weeks of posting to verify. We can’t guarantee results, so this video is in two parts. First, we’ll share the money-making strategies they’ve summarized. Then, we’ll go straight to the practical execution. We’ll run the entire process using the ChatGPT desktop version. Finally, we’ll calculate the time and money costs clearly.

Let’s look at how they make money with these types of videos. This tool targets history and biographical stories. According to the project, the audience for this content on WeChat Video is aged 35 to 55. In their own words, a high-net-worth, high-trust demographic. There are four main paths to monetization. The most common is linking books under the video.

Commissions usually range from 30% to 50%. The second is selling health supplements. And collecting creator revenue shares from WeChat Video. Or guide users to private domains for high-ticket conversions. Ala, who focuses on Douyin. He unlocked all three traffic monetization channels in the first week.

He posts about once every two days. He also mentioned that Chinese New Year is coming, and holiday traffic is huge. However, this project also gave beginners a wake-up call. Tools only help you do the dirty work. You still need to polish the copy yourself. Don't expect just anything generated to go viral.

Now that we get the gist, let’s test it out. Open the ChatGPT desktop app and switch to Codex. First, we created a new project. Named it "Historical Short Videos." Enabled full access for everything below. Maxed out the model settings. GPT-6.3 Astra has extremely high reasoning power.

How do you install this toolkit on your computer? You don’t have to type a single line of code. Just send it the command from the tutorial along with the GitHub repo link. Tell it to clone it into the skills directory. And do an environment check while you're at it. Codex first scanned the existing skills on the machine.

Confirming no duplicates, it began auto-installing dependencies. In under four minutes, it delivered a health check report. FFmpeg for media, Whisper for speech-to-text, script generation, business image tools, and the draft directory—all checked off. Passed all 85 tests included in the repository. Only skipped two Windows-specific ones. That’s right, we’re on a Mac, and it runs just fine.

It reminded me that Doubao dubbing requires an API key. No worries, we won't be using Doubao in this episode. We'll switch to the web version of MiniMax later. One small detail to keep in mind. The newly installed skill needs a fresh chat session to work. Let’s start a new conversation.

Let’s test its sense for viral content first. Recommend five historical stories suitable for Chinese New Year. Explain in one sentence why each might go viral. In two minutes and 37 seconds, a list of topics appeared. The angles are actually quite clever. Little New Year: Lu Xun's family reunion.

New Year's Eve: Su Shi's tribute to his brother. New Year's Day: Wen Zhengming on annoying group greetings. Third day of New Year: Heshen’s last Spring Festival. Lantern Festival: Li Qingzhao. Each entry includes a source link. Convenient for verification.

It recommended Heshen the most. But we want to make a story about not being able to go home for the holiday. So we chose the second one. Unable to go home, Su Shi sent three poems to his brother. With the topic set, don't rush into writing the whole script yet. Short videos are all about the golden first three seconds.

Following the tutorial’s advice, we’ll have it generate three different hook styles. Claude provided three versions. Emotional reversal, tear-jerking detail, and counter-intuitive suspense. It highlighted the key draw for each version. It even included a fact-checking record. Citing the Complete Works of Dongpo and Su Zhe's Luancheng Collection as sources.

It recommended the first version. But I fell in love with the second version at first sight. Because it had the strongest visual imagery. The younger brother walks away, while the older one keeps looking back. Across the hill, Su Shi can only see his brother's black hat. Doesn't that feel cinematic all of a sudden?

With the intro set, I asked it to write a full 800-word script. That would make for about four minutes of audio. This led to a little mishap. The draft was actually already finished. But an error popped up on the interface at the end. Claiming the content might violate usage policies.

I followed up with a question. Turns out the file was saved all along. It copied the full text to my clipboard in 16 seconds. With the script in hand, the next step is voiceover. The original tutorial suggested using Doubao. Which requires applying for an API key from Volcano Engine.

We'll take a different path. Preparing the voiceover file ourselves to provide to it. Which is something the tool already supports. Open the web version of MiniMax. Paste in the text. I chose the "tenderCEO" voice.

It's deep and magnetic. Great for immersive, standalone storytelling. Click generate, then download. I got a 3-minute 55-second MP3 file. Now let's see what this pipeline can really do. Back in Codex, I gave it direct instructions.

The audio is in the downloads folder; add it to the project. Use cowlay to align the timeline. Split it into about 20 shots. Use a consistent thick-paint historical comic style. Generate 9:16 vertical images. Plus one 3:4 cover image.

Midway through, it asked a question. Should it create extra start and end frames for a video intro? We won't make it that complex; just the images and cover. The voice alignment ran locally. 48 lines of subtitles were synced up quickly. The real bottleneck was image generation.

20 storyboard images plus one cover. Took over half an hour in total. Now that it's done, let's inspect the results. To be honest, it looks better than I expected. The character's appearance is consistent throughout. At shot 19, it cuts to a modern person on a phone call.

Suddenly creating a sense of distance. The final shot returns to ancient times. The younger brother pulls his collar tight against the cold wind. The cover also has a viral vibe. With golden characters reading. "Su Shi lends the New Year to his brother." Even better.

It also generated a web-based storyboard preview page. As the audio plays, the visuals and subtitles sync up. No need to go into Jianying. I can review the entire video right away. Everything looks good, so I'll have it export a Jianying draft. 9:16 vertical screen, cut according to the timeline.

Add a slow zoom-in or zoom-out to every image. Don't add subtitles yet. At 1:59, the draft is ready. It also conveniently opened CapCut on the computer. The original author mentioned it. It hadn't been verified for the Mac version of CapCut.

We have CapCut Pro 5.9 for Mac installed here. Testing shows it opens the draft directly. Look at the timeline; the 20 images and the full voiceover are perfectly aligned. Let’s play it. Every image is slowly zooming in and out. It saves the manual labor of keyframing.

The final touches are simple. Click on CapCut’s built-in auto-captioning. It's done in about half a minute. The default font size is a bit small. We'll set it to 15 and add a border style. But machine recognition is bound to have minor errors.

For example, misidentifying similar-sounding words. Remember to check it from start to finish before posting. Finally, export in 1080p, which takes only a few seconds. Alright, the workflow works; let's go back to that comment from the beginning. Does making a video like this really cost 15 yuan? Let’s do some real math.

First, look at the time. From installing the tools to exporting the final video, it took less than an hour and a half. Over half an hour of that was just waiting for it to generate images. Now, look at the costs. Writing the script, syncing subtitles, and drawing 21 images. Generating the CapCut draft used the included codecs.

We didn't link any extra paid API keys. It consumed the quota included with the ChatGPT subscription. The only extra cost was for the voiceover. This one used the web version of MiniMax. At 3:55, it deducted about 1,800 points. Based on official pricing, that's at most about one yuan.

It could be even cheaper if we used Gemini's TTS. It has a free tier. However, it uses Google’s quota, not ChatGPT’s. So, with a bit of workflow optimization, the cost per video should be under 15 yuan. Maybe just a few yuan. But while you save money, you can't save time.

You still have to research and refine the topics and copy bit by bit. Finally, here are my thoughts after testing it. The best part of this tool is that it handles all the tedious work: finding assets, writing scripts, syncing timelines, and adding motion. You just have to drive it forward one step at a time, like having a conversation. The Mac version works. But there are three pitfalls you should know before starting.

First, image generation is slow. You have to wait about half an hour for 20 images. Make sure to budget enough time before starting. Second, you need to handle the voiceover yourself. Either generate it via the web version like we did and import it. Or set up your own Doubao API key.

Third, pay attention to the open-source license. It uses the CC BY-NC-SA 4.0 license. The original author even added a clause prohibiting commercial resale. If you want to use it to make money directly, be sure to read the rules first. At the end of the day, tools just help lower the barrier for you. Can you gain 28,000 followers in a month like Alan did?

Ultimately, it still comes down to your eye for topics and your persistence. The creator of this toolset is Xiamu. I’ve put the open-source repository link in the description. That’s all for this episode. If you found it useful, don't forget to hit the like button. I am Sanshao Tech, see you in the next one.
