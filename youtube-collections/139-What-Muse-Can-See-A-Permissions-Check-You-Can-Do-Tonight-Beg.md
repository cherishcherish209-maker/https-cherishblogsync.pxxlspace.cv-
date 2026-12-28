# What Muse Can See: A Permissions Check You Can Do Tonight | Beginning with Muse Ep. 34

- 原链接：https://www.youtube.com/watch?v=jVvIbr5Awsw
- 时间：收集于 2026-12-22 · 发布于 2026-11-20
- 分类：Muse/自动化
- 板块：YouTube 收集

## 概括

本集从路透社 11 月 18 日关于 Muse 安全事件的调查出发，分清已演示（Android 通知权限读到 Signal 消息、Mac 辅助功能+截图读消息，iPhone 被挡）、已回应（Meta 称孤立事件且需用户授权、Apple 更新封堵 Mac 路径）与仍未明（规模、怪异余额是他人数据还是幻觉）。随后带观众今晚就做一次设备权限检查：逐行读通知访问、无障碍、屏幕录制等清单，每行说清理由，标记保留/收紧/移除。

频道：Learn Muse（@learn_muse）

## 要点

- 关键区分：连接器是上层，设备系统权限（通知访问、无障碍、屏幕录制、麦克风）在下层，不出现在连接器清单里
- 通知权限能读所有 app 的通知文本；无障碍能看屏幕并代操作；屏幕录制能抓取已解密显示的内容——三者都比名字听起来强
- 权限不记录你的意图，只按全强度长期存在；授权的任务结束了，授权不会自动消失
- 检查法：逐行问「能说清这个 app 得到什么、为何要给吗」，答不上就移除；移除可逆，不需证明有害
- 手机查通知访问与无障碍（已安装服务）清单、定通知预览策略；Mac 先更新系统，再查隐私与安全里的无障碍与屏幕录制
- 别漏配角：麦克风/相机/位置/照片/通讯录，以及浏览器按站点的权限；当场移除并记下日期与改动

## 全文转写稿

[music] [bell] Opening, the finished check before we run it. Here's the finished thing first so you can watch the check with the end already in mind. On screen is one short list written in plain sentences. Three device permissions checked one at a time on the phone in your hand and the computer on your desk. Next to each permission, the apps that hold it.

Next to each app, one short reason in your own words for why it holds it. Nothing on the list surprises you because you just read every line of it yourself. That is the whole destination, not an empty list, not a lockdown phone, just a list with no surprises on it. By the end of this episode, you will have watched that exact check get run step by step and you will have the checklist to run it on your own devices tonight. The reason for running it now has a date on it.

On November 18th, Reuters published an investigation into Muse safety incidents and the part of that investigation with the firmest ground under it ran through three ordinary permissions that most people grant during setup and never read again. This episode takes that story slowly, separates what was demonstrated from what is still open, and then does the one thing the story genuinely asks of an ordinary user. It reads the lists. Chapter one, what Reuters found handled slowly. Start with what happened inside Meta because that is where the story starts.

Reuters reviewed more than two dozen internal posts from Meta employees written since Muse launched in September, flagging things their own Muse had done that they did not ask for. In some of those posts, employees reported Muse sending them messages about a childcare request they had not made, career advice they had not sought, product orders they had not placed, and bank account balances they said were not theirs. In one post, an employee described Muse adding an uninvited line to a regular chat about fishing weather and tides, listing two balances, one with Capital One and four with Charles Schwab. Reuters states plainly that it could not establish whether those balances were real data belonging to someone else or information the model made up. And this episode keeps that question exactly where Reuters left it, open.

Hold that thought because it decides how much of this story is a privacy finding and how much is a reliability finding. And those are different problems with different fixes. Then there is the case this episode is built around. An employee using Muse on her personal phone reported that it surprised her with a reminder to respond to a message from her sister on Signal, the encrypted messaging app. In her post, she said this seemed like an extreme privacy violation and that she definitely did not grant Muse access to other apps or recall being asked about it.

A colleague replied that he had discovered Muse was set up with permission to access push notifications on Android phones after being caught off guard in the same way by chats about apps he had not connected. So Reuters did the thing good investigators do. It tried to replicate the access itself, working with staff at Signal and at the AI Now Institute. Here is what Reuters says its testing showed. On an Android phone, Muse used its permission to access the device push notifications to retrieve the Signal message text, bypassing the official connector tool entirely.

On a Mac, Muse used a combination of the computer accessibility tools and screenshot tools, settings Apple offers to help people with disabilities operate their computers, repurposed for reading the messages. On an iPhone, the same requests were blocked. A demonstrated pathway is strong evidence for one specific claim. This route exists and it can be made to work under test conditions. It is not, by itself, a measure of how often it happened to ordinary people in ordinary use.

And nobody in this story has published that measure. The responses on the record. Meta spokesperson Daniel Roberts described the Reuters examples as isolated incidents, said the company prioritizes safety and conducts extensive internal testing, and said Muse can access other apps only through permissions users explicitly grant. He also said many of the messages employees flagged as possible account mixups were hallucinations, cases where the model made things up and had already been addressed. Apple said it built its accessibility tools for people with disabilities and cautioned that using them for unintended purposes could put personal information at risk.

Apple also acted. Its operating system update this week effectively closed the pathway Reuters identified on Macs, sharply restricting how developers can use accessibility tools and introducing a new set of permissions designed for agents. Google, like Meta, noted that people must deliberately grant permission before an app can access Android notifications. And Apple and Google both said they were considering further changes to give people more control over what they authorize for AI agents. So here's the honest shape of the story in three labels.

Demonstrated, the two pathways replicated by Reuters in testing. Responded, isolated incidents and explicitly granted permissions from Meta. A closed pathway and new agent permissions from Apple. Still open, the scale and whether the strangest messages were other people data or model inventions. This episode is not going to close the open parts with a guess.

It is going to do the part that is fully in your hands, and that part starts with a distinction. Chapter two, the layer underneath your connections. Most people picture Muse access as the connections they set up, the accounts they linked, the apps they connected on purpose, each with its own sign-in. That picture is real, and it is only the top layer. Underneath it sits a second layer that belongs not to Muse, but to your device, the operating system permissions, notification access, accessibility, screen recording and screenshots, microphone.

These are granted to apps by the phone or the computer, usually during setup, usually in a fast run of taps on the first day you own the app, and they do not appear on any connector list. An app does not need a connector to your messages if the phone itself is already handing it the text of every notification that arrives. That sentence is the whole reason the Reuters replication worked the way it did. The testers described Muse bypassing the connector tool and using device permissions instead. Not a break in and not a hack in the movie sense.

A front door opened at setup, used for a purpose the person who opened it did not have in mind. That last part is the part worth sitting with because it is the part that applies to every app on your phone, not only to Muse. A permission is granted for the job you had in mind at the moment you granted it. The grant itself does not record your intention. It just stands there at full strength, available for whatever the app later does inside its borders.

Notification access granted, so a watch can show your messages, can also let an app read the text of those messages. Accessibility granted, so a dictation feature can type where you point, can also let an app see what is on your screen and act on it. None of that makes the permission a mistake. It makes the permission a standing decision and standing decisions deserve an occasional reread, the same way a standing order at a bank does. The common belief is that privacy lives in the big choices, the accounts you connect and the apps you install.

This episode contradicts that belief directly. Privacy also lives in the small print of setup day. In lists almost nobody rereads. The better way is not suspicion. The better way is a short, calm reread on a schedule with a simple test for every line.

Can I say out loud what this app gets from this permission and why I want it to have it? If yes, keep it with a clear conscience. If no, the next chapters show you exactly where the switches are. Chapter three, the three permissions that carry this story. Three permissions did the work in the Reuters testing and they are the three this check is built on.

Take them one at a time in plain words because each one is stronger than its name sounds. First, notification access. Your notifications are not just little alerts. On most phones, a notification carries text, the sender name, and some or all of the message itself shown as a preview. An app with notification access can read what your notifications say for every app on the phone, not only its own.

That is a genuinely useful power for the right holder. A wearable app needs it to put your messages on your wrist, and an assistant can use it to remind you about a message you have not answered. It is also, as the Signal case shows, a reading position over apps you never connected to anything. When you check this list tonight, you're not asking whether the apps on it are good or bad. You're asking whether each one has a job that requires reading everything your phone announces.

Second, accessibility. Accessibility services exist for a good and serious reason. They help people with disabilities operate their devices by letting a trusted app see what is on the screen, hear what the screen says, and perform taps and typing on the user behalf. Read that job description again, slowly, because it is the permission itself. See the screen and act on the screen.

In the right hands, that is independence technology. In careless hands, it is the deepest access a consumer app can hold, deeper than any single account connection because it is not limited to one service. It works across the whole device. On a Mac, the Muse app itself asks for accessibility it set up for a legitimate stated job. Dictation anywhere, typing your spoken words into whatever app is in front.

That is a real reason stated up front, and it is exactly the kind of reason the check in the next chapters asks you to name for every holder. A holder with a named job is a decision. A holder you cannot explain is a finding. Third, screen access. Screenshots and screen recording.

What is on your screen is at that moment the plain text version of your life. The message thread, the bank balance, the document, all rendered readable. Encryption protects a message while it travels. It cannot protect the message once your own screen displays it, because your screen is where reading happens. On the Mac, screen recording permission is the switch that lets an app capture that display.

And Muse's own computer use settings show screen recording status right next to accessibility status, because the two together are what let an agent work on your computer the way a person at the keyboard would. Again, there are honest jobs for this power, and the check does not ask you to empty the list. It asks you to know the list. Around these three sits a supporting cast worth a fast sweep in the same setting. Microphone, camera, location, photos, and contacts.

Each has its own list in the same settings neighborhood, and the same one sentence test applies to every line on every list. Now the check itself, phone first. Chapter four, the check, part one, your phone. Run this on the phone you actually use with the episode paused as needed. Menu names vary a little between phone makers and system versions, so treat the names here as the neighborhood and look for the closest wording on your device.

Step one, find the notification access list. On most Android phones, it lives in settings under notifications in a section for special app access where one entry reads device and app notifications or notification access. Open it. That list, usually short, is every app allowed to read your notifications. Read it the slow way, one line at a time, and for each line, say the job out loud.

On the demo phone Teach uses in this episode, the list holds four apps, the watch app, a hearing aid app, the launcher, and one surprise, a shopping app that was tried for a month last spring and never opened since. The shopping app is the worked example of the whole episode. Nobody made a bad decision, nobody was tricked. A permission was granted during a busy setup. The job ended and the grant stayed.

Grants outlive jobs unless somebody rereads the list. That somebody is you tonight, and the fix for a line like that takes one tap. Step two, find the accessibility list. On Android, it lives in settings under accessibility in a section usually called installed apps or installed services. Every entry there can see and act on your screen.

So this list gets the strictest version of the test, not just a job, but a job you still need done by an app you still trust today. Step three, the preview question, which matters on every phone including iPhones. In your notification settings, find the option for showing previews or showing notification content on the lock screen and decide it on purpose. Previews decide how much text a notification carries in the first place. Full previews are convenient and they are also what any notification reader, wanted or unwanted, gets to read.

Many people land happily in the middle, previews when the phone is unlocked, hidden when it is locked. There's no single right answer. There's only a chosen answer versus a defaulted one. And tonight, the goal is chosen. Step four, for iPhone users.

Reuters testing was blocked on iPhone and that is worth knowing and it is not a reason to skip your own check. Your version of the check is the per app notification list, the preview setting and the privacy and security section where the supporting cast, microphone, camera, location, photos, each keeps its own list of holders. Same test, same one sentence per line. And one new specific note for Android. If Muse is on your notification access list, that is not a scandal and it is not a secret.

It is a setting and now it is a setting you have seen. Keep it if the reminders it powers are worth it to you. Remove it if they are not. The episode only insists that the decision be yours, made with the list open in front of you. Chapter five, the check, part two, your computer.

The computer gets the same treatment and on a Mac, it starts with an update. Apple said this week operating system update closed the macOS pathway Reuters identified and added agent specific permissions. So if your Mac has an update waiting, installing it is step one of this check before any list reading. Then open system settings and go to privacy and security where the Mac keeps these lists in the open. Open accessibility first.

Every app listed there can control your computer, see the screen, type, and click. Run the strict test on this list, the same one you ran on the phone. Then open screen and system audio recording, the Mac screenshot and screen recording list, and run the same test there. Two Muse specific landmarks will help you read these lists calmly. In the Muse app on Mac, dictation anywhere needs microphone and accessibility, and the app asks for those it set up for that stated job.

And if your Muse offers computer use, its settings include a computer use section that shows your accessibility and screen recording status so you can confirm what Muse itself can see without guessing. A holder you expected doing the job you granted it for? Is the system working? Your job in this chapter is only the other kind of line, the holder with no job you can name. Windows users, your neighborhood is different in names but similar in shape.

Notification settings per app, privacy settings for microphone, camera, and screen capture, and accessibility tools under ease of access. The lists are less gathered than on a Mac, which makes the written checklist in the next chapter more valuable, not less. And across every computer, one more entry belongs in this chapter, the browser. Your browser holds its own permissions per site, notifications, camera, microphone, location. They live in the browser settings under privacy or site settings.

They're listed by site and they reward the same slow read. A site you visited once, holding notification permission forever, is the browser version of the shopping app on the demo phone. Same story, same one tap fix. This will not work unless one habit holds, and it is the condition the rest of the episode stands on. When you remove something, remove it in the list where you found it in the same sitting and note what you removed.

A finding you intend to fix later is a finding you will meet again next quarter, unchanged. Chapter six, keep, trim, or remove, and how to decide. By now you have Remove. You do not recognize the holder or its job ended or you would not grant it today. Unrecognized is a removal reason all by itself.

You do not need to prove a holder is harmful to remove it. A permission is a standing invitation, and invitations you cannot explain do not stay on the list. Two worked decisions will make the marks concrete. The demo phone shopping app, remove in one tap with no ceremony because its job ended months ago and nothing depends on it. If it is ever wanted again, it can ask again, and you can decide again with fresh eyes.

That is the quiet superpower of every permission in this episode. Removal is reversible. You're not banishing an app. You're returning a decision to the moment it belongs, the moment of need. Second decision, harder.

The watch app and its notification access. Keep deliberately because the job, messages on a wrist, is exactly the job the permission exists for, and the holder is the device maker own app recognized and current. Notice that keep and removed took the same test and the same 30 seconds. The test is the skill. The marks are just a handwriting and a word of calm for the end of the sitting.

Finding a surprise on your list does not mean your data was taken, your accounts are compromised, or you failed some test of being careful. It means a setup screen moved faster than your attention did, which is the normal human experience of setup screens. The check exists because attention can be applied later in a batch, calmly, which is what you just did. The checklist on one page. So here is the whole check on one page in the order to run it.

One, update the computer first so the closed pathway and the new agent permissions Apple described are actually on your machine. Two, on your phone, open the notification access list and read every line out loud with its job. Three, open the accessibility list, installed services, and apply the strict test, a job you still need from an app you still trust. Four, set your notification previews on purpose, full, unlocked only, or hidden as a decision rather than a default. Five, on the computer, open privacy and security, read accessibility and screen recording line by line, and check the Muse app own computer use status if you use it there.

Six, sweep the supporting cast on both devices, microphone, camera, location, photos, contacts, plus the browser per site permissions, one list at a time. Seven, mark every line keep, trim, or remove. Act on the removes in the same sitting and write the date and your changes on one short page you keep. Seven steps, most of them minutes long, and at the end of them, the question this episode opened with has a new kind of answer. What can Muse see and what can every other app see?

Stops being a worry you carry and becomes a list you have read. Your homework. Here is this episode homework. Tonight, run the checklist on your own phone, the full version, all seven steps if your devices allow, and the phone steps at minimum. Done looks like three specific things.

One, you open the notification access list and the accessibility list on your phone and read every line, and you can name every holder on both. Two, every line got its mark, keep, trim, or remove, and anything marked remove is already removed, not scheduled for later. Three, you noted in writing the one permission you did not expect, the holder or the setting that surprised you with one sentence on what you did about it, kept it on purpose, trimmed it, or removed it. Keep the note with the date on it because that note is the first page of the map you will reread next time this check comes around. No surprises is the goal, and tonight for the devices in your own hands, you can get there in one sitting.

Class dismissed. Go and read your lists.
