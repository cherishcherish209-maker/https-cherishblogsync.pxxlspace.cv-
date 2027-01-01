# A 13-Year Budget VPS Host Got Hacked: GreenCloud KVM Incident Explained

- 原链接：https://www.youtube.com/watch?v=WYWoxM6rzmY
- 时间：2026-12-30
- 分类：追踪视频·科技奶茶
- 板块：YouTuber 追踪

## 概括

廉价 VPS 商 GreenCloud 承认 2026 年 10 月 25 日部分 KVM 节点被入侵：攻击者通过其自研 Node.js 监控代理的漏洞，在虚拟机上运行未授权 QEMU 命令安装 SOCKS5 代理脚本。官方称 10 月 27 日已修复，代理重写、虚拟化层加固，独立审计确认计费与控制面板未受影响，12 月 23 日宣布剩余受影响机器已清理；但从未确认数据泄露。争议在于 12 月 19 日用户 Nebes 自查发现带密码的代理服务并称从未收到安全通知，厂商未群发通知成为社区最大不满。视频给出四项自查建议，并指出 10 月 25 日后创建或重建的机器不受影响。

## 要点

- 事件：10 月 25 日攻击者经监控代理漏洞运行未授权 QEMU 命令，安装 SOCKS5 代理脚本。
- 修复：10 月 27 日代理重写、虚拟化加固、限制 QEMU Guest Agent 命令功能；审计称计费与控制面板未受影响。
- 12 月 23 日宣布剩余受影响机器已清理；官方从未确认数据泄露，只确认入侵与清理。
- 争议：用户自查发现代理服务且未收到通知，厂商未群发通知是社区最大投诉。
- 自查四件事：查进程与端口未知代理、保留日志、轮换 SSH 密钥与全部凭据、备份后考虑重装。
- 10 月 25 日后创建或重建的机器不受影响。

## 全文转写稿

【来源：官方自动字幕（WYWoxM6rzmY.en-orig.json3），第1次尝试成功】
[00:00] [music] Your VPS is fine, but your host
[00:03] got hacked. It really happened. [music]
[00:06] Budget provider GreenCloud has admitted
[00:08] that on [music] October 25th. Some of
[00:12] its KVM nodes were breached
[00:15] big null. Officials say it's fixed and
[00:18] cleaned [music] up, but users are
[00:20] publicly asking why were we never
[00:22] notified. Today, the full story and a
[00:25] checklist of what you should do. [music]
[00:27] First, the official timeline.
[00:29] On October 25th, an attacker ran
[00:31] unauthorized QMU commands on some KVM
[00:34] virtual [music] machines
[00:36] installing sock 5 proxy scripts. The
[00:39] root cause greencloud's own node [music]
[00:44] J monitoring agent was compromised
[00:45] through e vulnerability by October 27th.
[00:49] [music] It was fixed. The agent
[00:50] rewritten hypervisor is hardened
[00:52] >> and an independent audit
[00:55] confirmed billing and the control panel
[00:57] were untouched. [music]
[00:59] On December 23rd, the provider announced
[01:01] the remaining affected [music]
[01:04] machines were cleaned.
[01:07] Key point, GreenCloud never confirmed
[01:09] any data breach, only the intrusion and
[01:11] the cleanup. Now, the provider
[01:14] GreenCloud was founded in October 2013.
[01:17] The domain registered the same month, 13
[01:19] years [music] in. Business around 30
[01:22] locations.
[01:23] A veteran of the budget market. [music]
[01:26] Its reputation is mixed. plenty of
[01:27] long-term fans,
[01:30] but complaints, [music] too. To be
[01:32] clear, it's not on our affiliate list,
[01:34] and this video has no promo links. We're
[01:35] just reporting the facts. [music]
[01:38] So, where's the controversy?
[01:41] On December 19th, a user named Nebus
[01:44] posted his own audit found a password
[01:46] protected proxy [music] service inside
[01:48] his VPS
[01:50] with evidence pointing to a QMU based
[01:52] intrusion, and he never got any security
[01:53] notice. A senior technician replied in
[01:57] the thread. They had received similar
[01:59] reports in late October, reviewed the
[02:01] nodes, updated, [music]
[02:03] kernels and restricted the QMU guest
[02:06] agents command feature. [music] No
[02:08] similar activity since but the provider
[02:11] never mass notified its customers. And
[02:14] that's the community's biggest
[02:15] complaint. [music] If you use their
[02:17] machines,
[02:18] four things. One, [music] check your
[02:21] processes and ports for unknown proxy
[02:23] services. Two, [music] keep your logs as
[02:27] evidence.
[02:29] Three, [music] rotate your SSH keys and
[02:32] all credentials.
[02:34] Four, back up your data, then consider a
[02:36] reinstall.
[02:38] [music]
[02:39] Machines created or rebuilt after
[02:40] October 25th are not affected. We'll
[02:44] keep watching this story. No promo links
[02:47] in this episode. Links are in the
[02:48] description.
[02:50] Subscribe to VPS deals daily and see you
[02:54] next time.

## 中文翻译稿

[00:00] 你的 VPS 没事，但你的主机商被黑了。这真的发生了。廉价服务商 GreenCloud 已承认，10 月 25 日其部分 KVM 节点被攻破。官方说已修复并清理，但用户公开质问：为什么我们从未收到通知？今天讲完整故事和你应该做的清单。
[00:27] 首先，官方时间线。10 月 25 日，攻击者在部分 KVM 虚拟机上运行未授权 QEMU 命令，安装 SOCKS5 代理脚本。根源是 GreenCloud 自研的 Node.js 监控代理通过漏洞被攻破。到 10 月 27 日已修复：代理重写、虚拟化层加固，独立审计确认计费与控制面板未受影响。
[00:59] 12 月 23 日，服务商宣布剩余受影响机器已清理。关键点：GreenCloud 从未确认任何数据泄露，只确认入侵与清理。
[01:11] 现在说服务商。GreenCloud 成立于 2013 年 10 月，域名同月注册，经营 13 年，约 30 个地点，是廉价市场的老兵。声誉褒贬不一：很多长期粉丝，但也有投诉。说明一下，它不在我们的联盟名单上，这支视频没有推广链接，我们只报道事实。
[01:38] 那么争议在哪？12 月 19 日，一位名叫 Nebes 的用户发帖称自己审计发现 VPS 内有带密码的代理服务，证据指向基于 QEMU 的入侵，而他从未收到任何安全通知。一名高级技术人员在帖中回复：他们 10 月下旬收到类似报告，审查了节点、更新内核并限制 QEMU Guest Agent 的命令功能，此后无类似活动。但服务商从未群发通知客户，那是社区最大的投诉。
[02:15] 如果你用他们的机器，四件事。一，检查进程与端口有无未知代理服务。二，保留日志作证据。三，轮换 SSH 密钥和全部凭据。四，备份数据，然后考虑重装。
[02:38] 10 月 25 日后创建或重建的机器不受影响。我们会继续关注这个故事。本期没有推广链接，链接在简介里。订阅 VPS deals daily，下次见。
