# Debian anacron 被曝暗藏 root 后门！你的版本中招了吗？ #Shorts

- 原链接：https://www.youtube.com/watch?v=XdtJxNiBi7A
- 时间：2026-12-25
- 分类：追踪视频·我爱研究.ILovestudy
- 板块：YouTuber 追踪

## 概括

Google 安全团队披露 Debian 周期任务组件 anacron 2.3-46 至 2.3-53 暗藏本地 root 后门（CVE-2026-159651，CVSS 3.1：7.0 High），若 /tmp 中出现匹配特定哈希的 4 KB 文件，anacron 会以 root 权限静默执行且不留日志。视频列出受影响与不受影响的版本，并给出自查和升级方法；Debian 已于 2026-12-24 发布 2.3-53.1，撤回了相关代码。

## 要点

- 混入方式：2025 年 12 月以修复提交（Debian bug #1120956）的形式混入，在 readtab.c 的报错字符串里藏了一个 SHA-256 哈希。
- 受影响版本：anacron 2.3-46～2.3-53，包括 Ubuntu 26.10 的 2.3-50ubuntu1、Debian testing 等。
- 不受影响：Debian 12（2.3-36）、Debian 13 稳定版（2.3-43）、Ubuntu 26.04 LTS（2.3-45ubuntu1）及更早的 LTS。
- 利用条件：需要本机权限，并且要知道匹配该哈希的特定 4 KB 文件；该文件目前未公开，暂无在野利用报告。
- 自查与修复：可用 dpkg -s anacron | grep Version 查看版本，升级至已修复的 2.3-53.1。

## 全文转写稿

【来源：官方人工字幕（XdtJxNiBi7A.en.json3），第1次尝试成功】
[00:00] Debian's periodic-task tool
was found hiding a root backdoor.
[00:03] It's CVE-2026-159651, just disclosed
by Google's security team.
[00:10] The component is called anacron.
[00:12] It runs daily, weekly and monthly
scheduled jobs.
[00:16] On machines not on 24/7,
it catches up on missed jobs.
[00:20] This backdoor stayed hidden
for nearly a year.
[00:23] In December 2025, it was slipped in
as a bug fix.
[00:27] On the surface, it added hash checks
for job scripts.
[00:31] In fact, a SHA-256 hash was hidden
inside an error message.
[00:36] If a matching 4 KB file
is placed in /tmp,
[00:41] anacron quietly runs it
with root privileges.
[00:44] And it leaves no log records at all.
[00:48] But don't panic: not every Linux
system is affected.
[00:51] Affected: anacron 2.3-46
through 2.3-53.
[00:55] For example, Ubuntu 26.10
and Debian testing.
[00:59] Debian 12 and Debian 13 stable
are not affected.
[01:03] Ubuntu 26.04 LTS
is not affected either.
[01:08] Exploiting it also requires
local access.
[01:11] And you must know the specific
4 KB file matching the hash.
[01:15] That file isn't public, and no
exploitation in the wild is reported.
[01:18] Still, it's a wake-up call for the
open-source supply chain.
[01:22] Debian reverted the code in 2.3-53.1.
[01:27] You can check your own version
with a single command.
[01:30] Check/upgrade commands & official CVE link
are in the description & pinned comment.
[01:37] I'm 我爱研究.ILovestudy. If this helped,
like and subscribe. See you next time.
