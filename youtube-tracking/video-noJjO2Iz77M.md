# 3k Star!免费开源的指纹浏览器Moltskin.到底好不好用？完整实测

- 原链接：https://www.youtube.com/watch?v=noJjO2Iz77M
- 时间：2026-12-31
- 分类：追踪视频·三少科技
- 板块：YouTuber 追踪

## 概括

三少科技本期完整实测免费开源的指纹浏览器 Moltskin，标题提到该项目已获 3k Star，核心问题是它到底好不好用。简介未给出具体测试结论，只附上 GitHub 项目地址，适合对这类开源工具感兴趣、想先看实测再决定是否尝试的读者。

## 要点

- 实测对象：免费开源指纹浏览器 Moltskin
- 标题亮点：项目获 3k Star，视频追问其实际好用程度
- 内容形式：完整实测
- 简介附 GitHub 项目地址：https://github.com/yushui2022/Moltskin-Browser
- 简介未披露实测结论，需观看视频判断

## 全文转写稿

【转写开始 2027-01-01 09:54:26 CST｜转写成功 2027-01-01 09:58:25 CST】
【来源：官方字幕(transcript-api)（transcript-api），第1次尝试成功】
[00:00] Hello everyone, and welcome to Sanshao
[00:01] Technology. Today, I'll be testing a
[00:03] rapidly growing open-source anti-detect
[00:05] browser called MoreLogin. The 1.0
[00:07] official version has only been out for
[00:09] three weeks, but it gained over 2,000
[00:11] stars just this past week, reaching
[00:12] 3,000 in total. Honestly, I've seen free
[00:14] , open-source anti-detect browsers
[00:16] before, but getting this many stars is
[00:18] truly rare. If you manage multiple
[00:20] accounts—like work accounts, personal
[00:23] accounts, or client storefronts—you know
[00:25] how tiring it is to constantly log out
[00:27] and log back in every day. If you look
[00:29] for existing anti-detect browsers, some
[00:31] free versions only give you two windows
[00:33] , and you have to pay monthly for a
[00:35] third. If you're tired of these
[00:36] subscription traps, this project is
[00:38] worth a look; it's fully open-source and
[00:40] officially states it's permanently free
[00:42] with no in-app purchases. So, is it
[00:44] actually any good? Today, we'll install
[00:46] it, run a full test to see if accounts
[00:48] leak, and check if websites can still
[00:50] identify it as the same computer.
[00:52] Finally, we'll connect Claude to let the
[00:54] AI control the browser and do the work.
[00:57] Of course, I’ll also share any flaws or
[00:59] shortcomings I discover along the way.
[01:01] Before the test, let's take half a
[01:03] minute to understand why websites might
[01:05] still recognize you even after you clear
[01:07] cookies or use Incognito mode. Cookies
[01:09] are like a membership card from a
[01:11] website; clearing them is like throwing
[01:13] that card away. But websites can still
[01:15] see your "features"—your screen size, OS
[01:17] , installed fonts, time zone, and even
[01:19] the unique way your computer renders an
[01:21] image. Taken individually, everyone
[01:23] looks similar, but when combined, it's
[01:26] easy to pinpoint your specific computer
[01:28] . This is what we call a browser
[01:29] fingerprint. Instead of just talking,
[01:31] let's look at a test page that converts
[01:33] this information into a unique ID code,
[01:36] or hash value. I'll open it in standard
[01:38] Edge—remember this code—then clear all
[01:40] site data and re-test: it remains
[01:42] exactly the same. I'll switch to an
[01:43] Incognito window and test again—still
[01:45] the same—even if I create a brand-new
[01:47] user profile in Edge, nothing changes.
[01:48] I’ve tested it 15 times in total, and
[01:50] not a single character has changed. So,
[01:52] while a browser's built-in multi-user
[01:54] feature keeps your logins separate, your
[01:55] computer’s "identity" remains the same.
[01:57] If you only need to keep logins separate
[01:59] , that's enough, and you don't need to
[02:00] go through the trouble. Antidetect
[02:02] browsers go a step further by opening
[02:03] multiple independent windows on the same
[02:05] computer, each with separate login
[02:07] states and unique digital fingerprints.
[02:09] You can think of it as having several
[02:11] small, separate computers inside one
[02:12] physical machine. So, who is this for?
[02:15] First, those who genuinely manage
[02:16] multiple accounts, such as cross-border
[02:18] e-commerce sellers, content creators, or
[02:19] agencies managing clients 'social media
[02:21] . Second, front-end developers and
[02:23] testers who need to quickly check how a
[02:25] webpage displays when changing languages
[02:27] or time zones. Third, a trending use
[02:29] case: giving AI its own dedicated window
[02:31] to interact with the web so it doesn't
[02:33] mess up your primary browser. I should
[02:36] clarify that bulk registration and view
[02:37] farming are not permitted on these
[02:39] platforms. The project documentation
[02:40] explicitly states that it must be used
[02:42] legally and compliantly, so we will only
[02:43] discuss legitimate use cases today.
[02:45] Alright, let’s jump straight into the
[02:46] installation. Go to its GitHub page,
[02:48] click on the "releases" tab; you’ll find
[02:50] installers for Windows, macOS, and Linux
[02:53] . We are testing on Windows today, so
[02:54] we’ll just download the exe file. A
[02:56] security detail to keep in mind: the
[02:58] Windows installer currently lacks a
[03:00] digital signature, so never download it
[03:03] from third-party sites—only use the
[03:05] official GitHub repository. After
[03:07] downloading, verify the checksum against
[03:09] the one published officially before
[03:11] installing. We have already verified
[03:12] ours, and it matches perfectly. The
[03:14] installation process is straightforward
[03:16] ; just keep clicking "Next." We’re
[03:17] testing in a virtual machine, so the
[03:19] first launch was a bit slow, taking
[03:20] about 40 seconds. Once inside, the
[03:21] interface is in Chinese, and it’s ready
[03:23] to use immediately without needing to
[03:25] register an account. The list in the
[03:26] center displays all your browser windows
[03:28] . Let’s create two new windows right now
[03:30] to compare them. We’ll name the first
[03:32] one "demoA," set the system to Windows,
[03:34] select an Intel graphics card, and
[03:35] customize the language and time zone
[03:37] before saving. For the second one, "
[03:38] demoB," we’ll intentionally create a big
[03:40] difference by setting the system to
[03:42] macOS and the graphics card to an Apple
[03:43] M1 Pro. We’ll check later to see how
[03:45] convincing the spoofing is. Now, just
[03:47] treat A as your work account and B as
[03:48] your personal account. For our first
[03:50] test, we’ll look at the most common
[03:52] concern: do account sessions bleed into
[03:53] each other? With A on the left and B on
[03:55] the right, we open the same test website
[03:57] simultaneously. Neither is logged in at
[03:58] first; I’ll sign in on A, then switch to
[04:00] B and refresh repeatedly—it remains
[04:02] logged out, showing no session bleed
[04:04] between them. From now on, you can just
[04:06] keep your work and personal accounts
[04:07] side-by-side without having to switch
[04:09] back and forth. For the second test,
[04:11] let’s see if their digital identities
[04:12] are truly separated. Using the same test
[04:14] site, we’ll run A and B at the same time
[04:16] . You can see the identification codes
[04:18] for both sides are now different. Next,
[04:20] I closed the windows and reopened them,
[04:22] testing three times in a row, and each
[04:24] window's ID remained fixed to its own
[04:26] value. This is critical; if it
[04:27] randomized every time you opened it, it
[04:29] would look like the same account using a
[04:30] new computer every day, which is even
[04:32] more suspicious. Does this look like a
[04:34] sure bet so far? Not so fast; scroll
[04:36] down, and we hit our first pitfall. Look
[04:38] closely at the image and audio columns;
[04:40] A and B are actually identical. They are
[04:42] even exactly the same as that original,
[04:43] standard Edge browser. I looked into it
[04:45] and found this isn't a bug. In the
[04:47] window's fingerprint settings, there are
[04:48] two switches: one for canvas noise and
[04:50] one for audio noise. They are turned off
[04:52] by default. The developer's reasoning is
[04:54] that some detection sites specifically
[04:55] look for this noise, so turning it on
[04:57] might seem deliberate, leaving the
[04:59] choice to the user. To see the effect,
[05:00] we created two more windows and turned
[05:02] both switches on; testing again, the
[05:04] image and audio were now distinct. So,
[05:06] what exactly did it change? Putting the
[05:08] images rendered by both windows
[05:10] side-by-side, the naked eye can't see
[05:11] any difference. Only by highlighting the
[05:13] discrepancies in orange can you see it
[05:15] clearly. It just made very restrained,
[05:16] minor adjustments to a few hundred
[05:18] pixels at the edges of the text. So,
[05:19] after installing, remember to check
[05:21] these two switches in the settings;
[05:22] don't assume everything is perfect just
[05:24] because you created a new window. At
[05:26] this point, friends who know a bit of
[05:27] front-end might ask: can't I just write
[05:29] a script myself to change these
[05:30] parameters? We actually wrote a script
[05:32] to compare, using common methods to
[05:34] change the CPU core count from two to
[05:36] six, but as soon as the test page
[05:38] checked in the background thread, it was
[05:40] immediately exposed. It honestly
[05:42] answered "two cores." We prepared eight
[05:45] checks specifically to see if the
[05:46] various responses were consistent. This
[05:48] script only passed three. The most
[05:50] technical part of Mosk is that it
[05:52] directly modifies the Chromium C ++
[05:54] source code, effectively unifying the
[05:56] answers from the browser's roots. No
[05:58] matter how the webpage asks, it always
[06:00] gets the same consistent story. For the
[06:02] same eight checks, it passed seven; the
[06:04] remaining one relates to the graphics
[06:06] card, which couldn't be tested in our
[06:08] virtual machine, so it wasn't a pass or
[06:10] a fail. So, does it have no flaws at all
[06:12] ? Not quite; our testing caught two. The
[06:15] first one is on window B, which is
[06:16] pretending to be a Mac; since it claims
[06:18] to be macOS, we had the webpage look for
[06:21] fonts native to Apple systems, but it
[06:22] didn't find a single one. The reason is
[06:24] simple: it’s actually running on Windows
[06:26] , so it can’t just conjure up Apple
[06:28] fonts out of thin air. The second flaw
[06:30] is the graphics card. Window A claims to
[06:32] be using an Intel GPU, but when asked to
[06:34] render an image, the result is identical
[06:36] to software-only rendering without a GPU
[06:38] —it's like changing a name tag while the
[06:40] same person does all the actual work. Of
[06:43] course, this was tested in a virtual
[06:45] machine without a real GPU; results
[06:46] might differ on your own computer. From
[06:49] these two flaws, we get a practical tip
[06:50] : stick to the OS your computer is
[06:52] actually running when creating new
[06:54] windows. If you’re on Windows, choose
[06:56] Windows; if you’re on Mac, choose Mac.
[06:58] Don’t force a fake setup—the more you
[07:00] pretend, the easier it is to get caught
[07:02] . Also, a quick reminder: the browser
[07:04] manages windows, but not your network.
[07:07] If you open 10 windows, they all default
[07:09] to your home broadband. It supports
[07:11] individual proxies for each window, but
[07:13] you have to provide those yourself at an
[07:15] extra cost.
[07:16] Next, let's test a feature I really like
[07:19] : letting AI operate the browser
[07:21] directly. We integrated Coze and gave it
[07:23] a simple instruction: open the lab
[07:25] record in Window A, fill in the name and
[07:27] quantity, submit it, and tell me the
[07:30] result.
[07:31] Look at the left side—the AI opened the
[07:33] page, found the input fields, filled
[07:35] them in, and hit submit in under half a
[07:37] minute, while Window B on the right
[07:39] remained completely untouched. Just
[07:42] dedicate one window to the AI for its
[07:43] tasks so you don't have to hand over
[07:45] your primary browser. There was a small
[07:47] hiccup at first—it failed the first two
[07:49] times and wouldn't even open the page.
[07:51] After checking, I realized I had to
[07:53] authorize the actions of opening pages,
[07:54] filling forms, and clicking over in Coze
[07:56] . Once permissions were granted, the
[07:58] next three attempts all succeeded. Of
[08:00] course, I still wouldn't recommend
[08:02] letting AI handle sensitive accounts
[08:04] like online banking or payments. Finally
[08:06] , let's talk about what everyone cares
[08:08] about most: security. Is it safe to put
[08:10] your accounts into such a new tool? The
[08:12] developers state that all data is stored
[08:14] locally on your computer, with no cloud
[08:15] account registration required. We kept
[08:17] it idle and monitored it for 10 minutes
[08:19] , observing no outgoing requests to
[08:21] external URLs. However, objectively
[08:23] speaking, this only covers those 10
[08:25] minutes and doesn't prove it never
[08:26] connects to the network. Plus, the
[08:28] project is still new and lacks
[08:30] third-party security audits. To be safe
[08:32] , I recommend using a burner account
[08:34] first, and only moving your main account
[08:36] once you're comfortable. Back to the
[08:38] initial question: is this free,
[08:40] open-source fingerprint browser actually
[08:42] any good? If you need to manage multiple
[08:44] accounts separately or want a dedicated
[08:45] space for AI tasks, I think it's
[08:47] sufficient, and you won't have to pay
[08:48] monthly fees based on the number of
[08:49] windows. There are three things to
[08:51] remember when getting started: first,
[08:52] try to match the window's system
[08:53] settings to your actual computer; don't
[08:55] force it to mimic a different one.
[08:56] Second, decide for yourself whether to
[08:58] enable the noise injection for canvas
[09:00] and audio. Third, if you want separate
[09:02] network connections, you'll need to
[09:03] provide your own proxies. But if anyone
[09:05] tells you that installing this
[09:06] guarantees your accounts are safe,
[09:07] they're just pulling your leg. No
[09:09] browser can offer you a "get out of jail
[09:11] free" card. The tool only helps you
[09:12] isolate windows; whether your account
[09:14] stays stable ultimately depends on how
[09:15] you use it and whether you follow the
[09:17] rules. I’ve put the project's GitHub
[09:19] link in the video description. That’s
[09:21] all for this video. Thanks so much for
[09:23] watching. This is Sanshao Tech, see you
[09:25] next time.
