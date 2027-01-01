# 没有 Mac 也能做苹果 App？Codex 云端新功能实测

- 原链接：https://www.youtube.com/watch?v=7UGdlDvvrJU
- 时间：2026-12-31
- 分类：追踪视频·三少科技
- 板块：YouTuber 追踪

## 概括

三少科技这期视频聚焦一个问题：没有 Mac，能否借助 Codex 的云端新功能来做苹果 App。视频以实测形式展开这一尝试，简介未透露具体过程与结论，是否可行需看正片验证。

## 要点

- 核心议题：没有 Mac 时开发苹果 App 的可能性
- 工具焦点：Codex 的云端新功能
- 内容形式：标题标注为实测
- 信息提示：简介未给出具体步骤、效果或结论细节

## 全文转写稿

【转写开始 2027-01-01 06:45:03 CST｜转写成功 2027-01-01 06:47:45 CST】
【来源：官方字幕(transcript-api)（transcript-api），第1次尝试成功】
[00:00] Hello everyone, welcome to Shansha Tech
[00:03] , and join us to master AI programming.
[00:06] Recently, OpenAI added a pretty
[00:08] interesting feature to Codex.
[00:12] You can just use plain language to
[00:13] describe the app you want, and it will
[00:15] build an Apple app for you, plus you can
[00:17] click to preview it right next to the
[00:19] chat window and edit as you go.
[00:23] The official statement specifically
[00:25] mentions that no Xcode configuration is
[00:27] required, meaning even if your main
[00:29] machine is Windows and you don't own a
[00:31] single Mac, you could even build an
[00:33] Apple app directly from your phone.
[00:38] Friends familiar with the Apple
[00:40] ecosystem know that in the past, if you
[00:42] wanted to write iOS software, the entry
[00:44] barrier was rigid: you needed at least
[00:47] one Mac, then install dozens of
[00:48] gigabytes of Xcode, and then grind
[00:50] through Swift, Apple's dedicated
[00:52] programming language.
[00:56] So, many people gave up as soon as they
[00:58] saw the hardware requirement. Now OpenAI
[01:00] tells us that we just need to provide
[01:02] the requirements, and all coding and
[01:04] previews are handled in the cloud. It
[01:06] sounds great, but my first reaction was
[01:08] to ask three questions.
[01:10] For instance, does it really provision a
[01:13] Mac in the cloud for every single user?
[01:16] Because it seems that's what netizens
[01:17] are saying online. Second, if there's no
[01:19] Mac, can what is produced actually be
[01:22] installed on my Apple phone?
[01:24] Third, besides the membership fee, do I
[01:26] need to pay that extra $ 99 annual Apple
[01:29] Developer fee to install it on my phone
[01:31] ?
[01:33] So, I went through comment sections both
[01:35] at home and abroad and found that these
[01:37] are basically the concerns everyone has
[01:39] , and the answers are all over the place
[01:41] .
[01:43] Therefore, in this video, I will walk
[01:44] through the actual process and clear up
[01:46] the principles and limitations behind it
[01:48] for everyone.
[01:51] Let's talk about the barrier to entry
[01:53] first: this feature is integrated into
[01:55] ChatGPT's Codex, and currently, it only
[01:58] supports Plus, Pro, and Business paid
[02:00] subscriptions; the free version is not
[02:02] available for now.
[02:05] I will be using my own Plus account for
[02:07] this demo, and there are no platform
[02:09] restrictions.
[02:10] According to the official statement, on
[02:12] Windows, you can just open a browser and
[02:14] access the Copilot web interface, and it
[02:16] works on mobile devices as well. To make
[02:18] it easier for everyone to see the
[02:19] interface clearly today, I will
[02:21] demonstrate it directly on my computer.
[02:24] One thing to note is that this preview
[02:26] feature is currently only for Apple and
[02:28] iPad apps and does not yet support
[02:30] Android.
[02:32] First, let's create a new chat; pay
[02:33] attention to the area above the input
[02:35] box.
[02:38] I currently have "Local" selected, which
[02:39] is incorrect because it uses my own
[02:41] computer.
[02:44] So, let's click here and switch it to "
[02:46] Cloud."
[02:47] You can just leave the environment set
[02:49] to the default.
[02:51] Some people say you need to link your
[02:52] GitHub account, but I’ve tested it, and
[02:54] it runs just fine without it.
[02:57] Next, just provide the prompt to Copilot
[02:59] , and that’s it.
[03:02] For this video, I’m planning to make a
[03:05] handy tool for home use: a Fridge
[03:06] Manager.
[03:08] The need is simple: I buy groceries, put
[03:10] them in the fridge, and forget about
[03:12] them until they’ve already gone bad.
[03:15] So, my prompt is straightforward,
[03:16] focusing on just a few core points.
[03:19] Create a Chinese Apple app for personal
[03:21] use called "Fridge Manager" to track
[03:23] ingredient names, quantities, and
[03:25] expiration dates.
[03:26] Items nearing expiration should appear
[03:28] at the top, with options to add or
[03:30] delete entries.
[03:32] Start with a few common food examples,
[03:34] but there’s one crucial sentence you
[03:36] should add when you try this yourself.
[03:39] Once it's done, show me a live,
[03:41] interactive preview.
[03:43] By making that clear, it will open a
[03:45] preview in the sidebar on the right once
[03:47] it finishes building.
[03:49] Alright, the prompt is written, so let’s
[03:51] send it off.
[03:53] The first version took about 10 minutes
[03:55] because it runs in the cloud, so you
[03:56] don’t need to stare at the screen; even
[03:58] if you close your laptop, the task won’t
[04:00] stop.
[04:03] After ten minutes or so, the interface
[04:05] appeared: the chat on the left and the
[04:07] interactive app on the right.
[04:09] As you can see, the pre-loaded milk
[04:11] expires today and is at the top, while
[04:13] the strawberries are second.
[04:16] I tried manually adding tofu expiring
[04:18] tomorrow, clicked save, and the list
[04:20] immediately reordered itself, placing it
[04:23] third, right after the strawberries.
[04:27] The logic works perfectly, so if there’s
[04:29] anything you don’t like, you can just
[04:31] continue the chat to modify the
[04:32] requirements.
[04:34] For example, if the expiration alerts
[04:36] aren't clear enough, I can ask it to
[04:38] highlight items expiring within three
[04:40] days in red and add a "What to eat
[04:42] tonight" button.
[04:44] The second round was much faster,
[04:45] finished in under five minutes.
[04:48] Tap the new button, and it suggests a
[04:50] creamy broccoli soup based on the milk
[04:52] and broccoli about to expire, including
[04:54] the recipe—and you can just tap to swap
[04:56] if you don't like it.
[04:59] For instance, I tapped it, and it
[05:00] immediately switched to this stir-fried
[05:02] milk dish.
[05:04] However, there is a detail here; I later
[05:06] looked at the source code, and these
[05:08] recipes were pre-written into the app by
[05:10] Codex.
[05:11] Tapping the button just matches the
[05:13] ingredients, rather than asking the AI
[05:15] every single time. One benefit is that
[05:17] it can still provide recommendations
[05:19] offline without extra costs. So, up to
[05:21] this point, I haven't had to write a
[05:23] single line of code, and it helped me
[05:24] build an app. Then the question arises:
[05:27] is the cloud-based preview actually
[05:29] running on a real Mac?
[05:31] Honestly, I initially thought OpenAI had
[05:33] the deep pockets to set up a massive
[05:35] farm of Macs, but it turns out that’s
[05:36] not the case.
[05:37] Some developers dug into its runtime
[05:39] environment files and found that it’s
[05:41] actually a Linux virtual machine
[05:43] underneath.
[05:46] An OpenAI employee who worked on Codex
[05:48] explained why on X: for one, there
[05:50] aren't enough resources to give every
[05:52] user their own iOS simulator, and for
[05:54] another, they said Apple has strange
[05:57] terms regarding the use of macOS in the
[05:59] cloud.
[06:03] So, OpenAI took a clever workaround: it
[06:06] writes actual native Apple code for you
[06:08] , but during the preview, it compiles
[06:10] that code into a browser-compatible
[06:12] format so you can interact with it on
[06:14] the web.
[06:18] Simply put, the cloud preview is like a
[06:20] model home you visit; you can test the
[06:22] layout, flow, and interactions on-site,
[06:24] but it’s not a real device environment.
[06:28] For example, the box of tofu I manually
[06:30] added earlier disappears as soon as I
[06:32] hit "reload" at the bottom, reverting
[06:34] back to the original eight ingredients.
[06:38] Take the camera, for example. When I
[06:40] asked if it could take pictures of the
[06:41] ingredients directly, it told me quite
[06:43] plainly that the camera isn't accessible
[06:45] in the preview and would require a real
[06:47] Apple device to function.
[06:48] Another issue is that it can't handle
[06:51] overly complex projects. For instance, a
[06:53] developer ran 15 build tests on it to
[06:55] specifically check various Apple system
[06:58] functions, and nine of them failed.
[07:00] So, I think using it to build
[07:02] lightweight tools like accounting,
[07:04] check-in, or to-do list apps is
[07:06] perfectly fine, but expecting it to
[07:08] handle complex applications or large
[07:10] games is currently unrealistic. If you
[07:12] really want to do that, I still
[07:14] recommend getting your hands on a Mac.
[07:16] Once you understand the principles, the
[07:18] question I get asked most in the
[07:19] comments is: once you've finished
[07:21] building it, how do you install it on
[07:22] your iPhone?
[07:24] CodeX generates a private link for you.
[07:27] If you log into the same account on your
[07:29] phone and open it, you can start using
[07:30] it.
[07:32] But don't be misled—it's still just a
[07:34] webpage in your browser; it hasn't
[07:35] actually been installed on your phone.
[07:39] Moreover, this link is bound to your
[07:41] account, so if you send it to a friend,
[07:43] they won't be able to open it.
[07:45] If you absolutely must install a native
[07:47] app on your phone, then sorry, you can't
[07:49] get around the final step: you still
[07:51] need a Mac.
[07:53] If you don't have one, you can borrow
[07:55] one from a friend, or even rent one from
[07:57] a cloud platform.
[08:00] You need to have CodeX bundle the
[08:02] complete Xcode project, download it,
[08:04] open it on that Mac using Xcode, connect
[08:06] your iPhone, and then sign and install
[08:09] it.
[08:11] If it's just for personal use, you can
[08:13] sign it with a free, standard Apple ID
[08:15] without paying any money.
[08:18] The only drawback is that the free
[08:19] signature is only valid for seven days.
[08:22] Once it expires, the app won't open, so
[08:24] you have to reinstall it.
[08:27] If you don't want to go through the
[08:29] hassle every week, or if you want to
[08:31] publish it on the Apple App Store for
[08:32] others to use, then you'll have to pay
[08:34] Apple the $ 99 annual developer fee, and
[08:36] if you're publishing, you'll also have
[08:38] to pass Apple's review process.
[08:41] So, if I don't have a Mac on hand, can't
[08:44] borrow one, and don't want to pay the $
[08:46] 99, am I completely out of luck? I threw
[08:49] this question directly to Claude, and it
[08:51] listed four paths for me.
[08:54] The one I recommend most is to turn it
[08:56] into a web app, or what is commonly
[08:57] known as a PWA, and then add it to the
[08:59] iPhone home screen.
[09:01] Following its lead, I had it create
[09:03] another version; the interface remains
[09:05] the same, it works offline, data is
[09:07] stored locally on the phone, and it's
[09:09] still there after closing and reopening
[09:11] .
[09:12] It was finished in about eight minutes.
[09:14] The previous native preview version
[09:15] would lose all data as soon as you
[09:17] refreshed it. This time, I tested it
[09:19] again by entering "chive and soft tofu,
[09:21] " saved it, and refreshed the page; the
[09:23] data was still there.
[09:25] What's more, it's interesting that after
[09:27] switching to this web version, it
[09:29] conveniently added a camera button for
[09:31] me, a feature that wasn't in the native
[09:33] version earlier.
[09:34] Once done, it bundles the entire web
[09:36] file for you.
[09:39] You just need to find a platform that
[09:40] hosts static websites, upload it, and
[09:42] you're good to go—like GitHub Pages,
[09:44] which we covered in a previous episode,
[09:46] where you can get a public URL.
[09:49] Note that it must start with "https."
[09:52] Open this link in the default Apple
[09:54] browser, tap the share button, and
[09:56] select "Add to Home Screen."
[09:58] You'll then have a standalone icon on your
[10:00] desktop, and tapping it feels just
[10:02] like using an app.
[10:04] With this, the Mac and the $ 99 annual
[10:07] fee are all saved. However, I must be
[10:09] objective here: for this web version,
[10:11] I've only tested saving data in a
[10:13] computer browser. I haven't put it
[10:15] online yet, nor have I tested the camera
[10:17] function or offline usage on an iPhone.
[10:19] As for the native version, I only
[10:21] downloaded the project and didn't
[10:23] install it onto an actual phone. So, if
[10:25] you all want to try these two routes,
[10:27] remember to test them out on your own
[10:28] phones. Next, I’ll show you roughly how
[10:30] much of my quota was consumed after all
[10:32] this trouble.
[10:34] From start to finish, I only sent about
[10:36] six prompts to get both the native iOS
[10:39] version and the web version created.
[10:41] Before I started, my quota was full, and
[10:44] after I finished, I checked: in five
[10:46] hours, I used about 31%of the total
[10:48] limit, and this specific task only
[10:50] consumed 5%.
[10:52] So, if you already have a Plus
[10:53] subscription, the quota is definitely
[10:55] sufficient for building these kinds of
[10:57] small tools.
[10:58] Now, returning to the three initial
[11:00] questions, the conclusion is now quite
[11:01] clear.
[11:03] First, this cloud-based environment
[11:05] isn't a Mac, but even without a Mac, you
[11:07] can indeed write iOS code and test it
[11:09] within the preview.
[11:12] Second, if you really want to install a
[11:14] native app onto a phone, you'll still
[11:16] need to borrow a Mac for that final step
[11:18] .
[11:19] Otherwise, you could just build it as a
[11:20] web app and run it directly on your
[11:22] screen.
[11:23] Third, besides the membership fee, you
[11:25] don't need to pay Apple for personal use
[11:27] , but you will need to pay that $ 99 USD
[11:29] if you want to publish it.
[11:32] So, my personal take is that, at this
[11:33] stage, it’s definitely not suitable to
[11:36] rely on this to build a commercial-grade
[11:38] app to make money.
[11:40] But if you have some niche needs in your
[11:42] daily life or work, and you've searched
[11:44] the App Store only to find everything is
[11:46] either ad-filled or subscription-based,
[11:48] it’s much better to spend ten minutes
[11:50] building one yourself.
[11:53] Seeing your own idea running on your
[11:55] phone is a really great experience.
[11:58] Alright, that wraps up this video. Thank
[12:00] you all so much for watching. If you
[12:02] enjoyed this video, please remember to
[12:04] like and subscribe. See you next time.
