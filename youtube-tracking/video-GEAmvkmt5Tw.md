# 阿里 Qwen-Image-3.5 发布，100 次改图不变样？一样看懂

- 原链接：https://www.youtube.com/watch?v=GEAmvkmt5Tw
- 时间：2026-12-31
- 分类：追踪视频·三少科技
- 板块：YouTuber 追踪

## 概括

三少科技介绍阿里新发布的 Qwen-Image-3.5，重点关注连续改图后画面能否保持不变。标题以“100次改图不变样？”为核心看点，适合想快速了解这一模型改图表现的读者点开确认。

## 要点

- 主题是阿里 Qwen-Image-3.5 的发布与介绍
- 核心疑问是连续改图时画面能否保持不变，标题提出“100次改图不变样？”
- 视频定位为帮助观众快速看懂这一新发布，简介未提供更多参数或结论

## 全文转写稿

【转写开始 2027-01-01 07:21:51 CST｜转写成功 2027-01-01 07:25:47 CST】
【来源：官方字幕(transcript-api)（transcript-api），第1次尝试成功】
[00:00] Take a look at these two images on
[00:01] screen. They use the same model, the
[00:03] same prompts, and both were edited 16
[00:05] times in a row. Look at the one on the
[00:06] left; it’s still clean after the edits.
[00:08] Then look at the right—the walls are
[00:10] distorted, the colors are bleeding, and
[00:11] it’s basically a mess. Where is the
[00:13] problem? It actually comes down to one
[00:15] switch. And the most frustrating part is
[00:17] that this switch is turned off by
[00:19] default. This is Qwen-Image 3.5, the
[00:21] image model Alibaba just released on
[00:23] December 30th. The official demo is
[00:24] incredibly impressive. They changed the
[00:26] Mona Lisa's outfit 500 times, yet her
[00:28] smile and hands remain perfectly
[00:30] consistent. According to the official
[00:31] claims, even after over 100 rounds of
[00:33] edits, as long as you don't ask it to
[00:34] change a specific area, it will hold it
[00:36] steady. Seeing this, I bet you’re just
[00:38] like me, full of questions. If we use it
[00:40] ourselves, can it really handle that
[00:41] many edits? If we just flip that switch
[00:43] , will the image really stop falling
[00:45] apart? Compared to the current
[00:47] NanoBanana 3 or GPT, which one should we
[00:49] actually use? Hello everyone, and
[00:51] welcome to Shan Shao Tech. The images
[00:53] and data in today’s video come from
[00:54] official demos, third-party reviews, and
[00:56] user tests. I’ve labeled all sources on
[00:58] screen, so let’s get straight to the
[01:00] results. Before we talk about the tests
[01:02] , let’s spend half a minute on why using
[01:04] AI to edit images used to ruin them over
[01:06] time. Because for most models on the
[01:08] market, their so-called "editing" is
[01:09] actually just redrawing the entire image
[01:11] from scratch. You might only ask it to
[01:13] change an outfit, but it ends up
[01:15] repainting the face, the background, and
[01:17] all the text on the image too. After one
[01:19] or two edits, it’s hard to tell, but
[01:21] once you hit three or five, the face
[01:23] changes and the text becomes blurry.
[01:24] It’s just like making photocopies of
[01:26] photocopies; the more times you print it
[01:28] , the messier it gets. Alibaba’s new
[01:30] Qwen-Image 3.5 is specifically designed
[01:32] to cure this exact problem. In the
[01:34] official launch video, they write an
[01:36] address on a piece of cardboard, adding
[01:38] one character at a time up to 65 times,
[01:40] and the initial characters still look
[01:42] exactly the same. Netizens have also
[01:43] tested it: they merged a person with a
[01:45] teahouse, then edited it three times—
[01:47] adding snow, changing the character into
[01:49] a red cheongsam, and finally adding an
[01:50] oil-paper umbrella. After three rounds
[01:52] of edits, the four characters "Wan Qing
[01:53] Teahouse" on the sign in the background
[01:55] remained perfectly intact. Plus, it can
[01:57] reference up to 10 images at once. Take
[01:58] this game character for example: helmet
[02:00] , shield, cloak, owl—nine items in total
[02:02] —and it equipped them all at once, only
[02:04] adding a tiny bit of an extra horn. The
[02:06] control is truly impressive. If it’s
[02:08] that powerful, what’s up with that
[02:10] broken image at the beginning? Back to
[02:11] that test: the ones conducting it were a
[02:13] platform specializing in AI tools for
[02:15] gaming. They took an image of a
[02:17] blacksmith shop and one of a ranger,
[02:18] modifying each 16 times in a row,
[02:20] explicitly stating in the prompts every
[02:21] single time: do not change anything else
[02:23] . And the result? With that switch
[02:25] turned off, the color deviation in the
[02:27] areas that weren't supposed to change
[02:28] hit 37. To give you some context, zero
[02:30] means no change at all, and 255 means
[02:32] it’s completely different. In fact, by
[02:34] the eighth modification, the noise and
[02:36] weird colors in the image were already
[02:38] obvious; they ran it again, and it still
[02:40] fell apart. But as soon as you flip that
[02:42] switch, the effect changes immediately.
[02:44] In the two areas specifically measured,
[02:46] the wine rack and the lion head, color
[02:48] deviation dropped to zero. As for the
[02:50] ranger’s face, 98.95%of the pixels were
[02:52] identical to the original image. This
[02:54] switch is called "consistentedit" in the
[02:56] API, and the official documentation
[02:57] states quite clearly that it's off by
[02:59] default. Honestly, I really don't
[03:00] understand what Alibaba’s product
[03:02] managers were thinking—why leave such a
[03:04] core, essential feature turned off by
[03:05] default? What’s even more annoying is
[03:07] that if you use a third-party platform,
[03:09] the name might be different; some call
[03:11] it "preciseedit," while others just turn
[03:12] it on for you in the background by
[03:14] default. So, if you’ve tried this model
[03:16] before and thought it was just "meh,"
[03:17] don't jump to conclusions—go back and
[03:19] check if that switch was actually turned
[03:21] on. Of course, I have to pour some cold
[03:23] water on this: flipping the switch
[03:24] doesn't mean everything is perfect. In
[03:26] that same test, after turning the switch
[03:28] on, they asked it to change the shop
[03:29] sign at the entrance to a carpet. The
[03:31] sign changed, but the wooden steps at
[03:32] the door disappeared along with it. When
[03:34] asked to change the character's brooch
[03:36] to silver, the belt buckle also turned
[03:38] silver. To put it simply, it can lock
[03:39] the specific areas you measure, but
[03:41] judging by these cases, it still tends
[03:43] to accidentally affect areas that are
[03:45] too close or have similar textures. Also
[03:47] , one thing must be clear: the so-called
[03:49] 100 or 500 consecutive rounds of
[03:50] modification are currently just official
[03:52] demos. The most we've been able to find
[03:54] from third-party tests is 25 rounds.
[03:56] When the company shows off its muscles,
[03:57] we should just take it with a grain of
[03:58] salt. When it comes to actual project
[04:00] work, don't count on using it for
[04:02] hundreds of consecutive edits. Let's pit
[04:04] it against its peers and see where it
[04:06] really stands. First, look at the
[04:08] human-rated Arena leaderboard. In
[04:09] single-image editing, it scored 1481
[04:11] points, tying for third—118 points
[04:14] higher than its own 2.1 version. However
[04:16] , it just hit the board, so the vote
[04:17] count is low, and the score may still
[04:19] change later. Also, note that this score
[04:21] doesn't tell you how it performs with
[04:22] successive edits. What if you edit it 20
[04:24] times in a row? An AI platform actually
[04:26] ran a comparison, taking the same
[04:27] magazine cover and changing the model's
[04:29] outfit 20 times consecutively. After
[04:31] running it, NanoBanana 3 ended up with
[04:33] skin full of color noise. The model's
[04:35] originally hazel eye turned directly
[04:37] into a reddish-brown.
[04:38] As for Queen, the freckles, skin tone,
[04:40] and original eye color were all
[04:42] preserved.
[04:43] Looking at the face alone, it's
[04:45] impressive, but it has plenty of issues
[04:47] .
[04:50] The original blue background slowly
[04:50] turned gray, a small white flower from a
[04:51] previous outfit inexplicably stayed in
[04:51] the background, and the smallest line of
[04:52] English text misspelled "winter" as "
[04:52] weimer."
[04:55] More importantly, its performance is
[04:57] inconsistent and somewhat relies on luck
[04:59] . Running the same 20 edits twice, the
[05:01] deviation was 10.5 the first time and
[05:03] jumped to 27.3 the second time. For
[05:05] comparison, NanoBanana 3 was 9.6, and
[05:08] the most stable was GPTImage 2.6, with a
[05:10] deviation of only 5.5. Next, let's look
[05:12] at text rendering, which is prone to
[05:14] failure. The test scenario was a night
[05:16] market street with signs in 10 different
[05:18] languages. Queen got seven right, but
[05:20] missed Korean, Arabic, and Hindi. The
[05:22] other two services got all 10 signs
[05:24] correct. The good news is that for our
[05:25] most used languages, Chinese and English
[05:27] , it didn't make mistakes this time. If
[05:29] its stability and multilingual
[05:30] capabilities can't beat the competition
[05:31] , why should we consider it? The reason
[05:33] is simple: it’s cheap and generates
[05:35] images quickly. Generating a 1K image
[05:37] costs only 1.2 cents per API call, while
[05:39] NanoBanana 3 costs 3.4 cents, and GPT
[05:41] High-Res costs 5.3 cents—nearly three to
[05:44] four times as much. Drawing a new image
[05:46] from scratch takes it just over 20
[05:48] seconds, while GPT takes over 45 seconds
[05:50] . However, the difference isn't as
[05:51] significant when it comes to image
[05:52] editing. Changing an outfit takes it 37
[05:54] seconds, GPT takes 46 seconds, and
[05:56] NanoBanana 3 is actually the fastest at
[05:58] 28 seconds.
[06:00] In my view, if you work in e-commerce,
[06:02] gaming, or art—areas that require
[06:04] massive output and repeated fine-tuning
[06:06] —this translates to real money saved.
[06:08] But before you really decide to use it,
[06:10] there are three pitfalls you need to be
[06:11] aware of. The first trap: the actual
[06:13] cost of editing images is higher than
[06:15] the listed price. Looking at the
[06:16] international pricing, 1K images are
[06:17] eight cents each; seems cheap, right?
[06:19] But when you edit an image, you have to
[06:21] upload the original, and the system
[06:22] charges another five cents. So, the
[06:23] actual cost per edit is thirteen cents.
[06:26] You get ten credits upon signing up, but
[06:27] since uploading the original counts too
[06:29] , you'll actually run out after five
[06:30] edits. They’ve certainly done their math
[06:32] well. The second trap: it still can't
[06:34] handle small text. A designer shared a
[06:36] comparison of a web design, and the
[06:38] small text was basically a blurry mess.
[06:40] The most absurd part is that it even
[06:42] printed color codes directly onto the
[06:44] navigation bar. So, for those hoping it
[06:46] can generate precise layouts, don't hold
[06:48] your breath just yet. The third trap,
[06:49] and the one most asked about in the
[06:51] official comments section. It’s not
[06:53] open-source. We checked the official
[06:55] post, and out of 111 replies, a full 55
[06:58] were asking when the model weights would
[07:00] be released. The previous 2.1 version
[07:02] could be run locally, but this 3.5
[07:04] version currently only has a cloud API.
[07:06] This has definitely disappointed many
[07:08] users who were looking forward to free
[07:09] local processing. If, after hearing this
[07:11] , you still think it’s worth a try for
[07:13] continuous editing, keep these four
[07:15] steps in mind. Step one: Go to settings
[07:18] and turn on the "consistentedit" switch
[07:20] . Step two: Back up your original images
[07:22] ; save a new copy after every edit,
[07:24] don't overwrite. Step three: Don't be
[07:26] lazy with prompts; explicitly list every
[07:28] single element in the image that
[07:29] shouldn't change. A platform once tested
[07:31] it by asking to change only the cap and
[07:33] gold thread to black, explicitly keeping
[07:35] the bottle, text, lighting, and
[07:36] background as is, but they missed the
[07:38] small leaf, which ended up turning black
[07:40] too. Step four: Zoom in to check the
[07:42] image every few rounds. Once you notice
[07:44] the image getting blurry or breaking,
[07:46] immediately revert to the last good
[07:47] version; don't keep editing a corrupted
[07:49] file. Also, a quick reminder: if you
[07:51] need a transparent background, save it
[07:52] for the very last step, because that
[07:54] feature and the "consistentedit" switch
[07:56] cannot be turned on at the same time.
[07:57] Finally, my own take: no tool is
[07:59] perfectly flawless; it all depends on
[08:01] your use case and budget. If you
[08:03] frequently need to edit portraits or
[08:05] swap product images and want to save
[08:07] money, Kunimage 3.5 is currently a very
[08:09] cost-effective and practical tool. But
[08:11] if your image contains several foreign
[08:12] languages, or the requirements are
[08:14] extremely strict where not a single
[08:15] detail can be wrong, don't hesitate—
[08:16] using GPT first will save you a lot of
[08:18] trouble. Back to those two images at the
[08:20] beginning: one was ready for delivery,
[08:21] while the other had to be scrapped and
[08:23] redone. The difference between them was
[08:25] actually just that one switch that's off
[08:26] by default. So next time you find a new
[08:28] model hard to use, don't be so quick to
[08:30] complain; try exploring the settings,
[08:32] and you might just solve the problem.
[08:34] When you're using AI to edit images,
[08:36] what's the one thing you're most afraid
[08:38] of it messing with? Feel free to share
[08:39] in the comments, and I'll see you in the
[08:41] next one.
