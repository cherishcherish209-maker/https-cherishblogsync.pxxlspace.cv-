# 潜伏 26 年 Linux 高危漏洞公开：CVE-2026-136270 几秒免密提权 root #Shorts

- 原链接：https://www.youtube.com/watch?v=1-4jeptPRHg
- 时间：2026-12-31
- 分类：追踪视频·我爱研究.ILovestudy
- 板块：YouTuber 追踪

## 概括

这条 Shorts 介绍潜伏 26 年的 glibc 高危本地提权漏洞 CVE-2026-136270（CVSS 3.1 评分 7.8），称默认 Ubuntu 上普通低权限账号几秒内即可免密获取 root 权限。视频梳理漏洞原理、受影响与不受影响范围，并给出各发行版修复命令，适合 Linux 用户和运维人员快速排查。

## 要点

- 漏洞原理：环境变量 OUTPUT_CHARSET 未在安全执行模式（AT_SECURE）中被过滤，可传入 su、sudo、passwd、umount 等 setuid 程序；强制报错信息转为 UTF-7 编码后引发越界读写，Wakefield 安全研究团队借助 AI Agent 挖掘并验证了完整利用链。
- 受影响范围：glibc ≥ 2.32（或含 2020 回溯补丁）且安装语言包的系统，包括 Ubuntu Desktop 20.04–26.04、Debian 11–13、RHEL 8/9、Fedora 45、Amazon Linux 2023、openSUSE Leap 15.6、Arch Linux，以及带语言包的 VPS、云服务器、NAS、WSL2；Ubuntu 20.04 LTS 及更老版本官方页面仍标为 Vulnerable。
- 不受影响：使用 musl 而非 glibc 的系统（如 Alpine Linux、多数 OpenWrt 软路由固件），以及未装语言包的极简云镜像与多数标准 Docker 容器镜像。
- 修复方法：Ubuntu/Debian 执行 sudo apt update && sudo apt upgrade，RHEL/Fedora 执行 sudo dnf update glibc，Arch 执行 sudo pacman -Syu；更新后重启依赖 glibc 的服务或整机，并排查多用户 VPS/服务器的异常低权限账号。
- 完整技术细节已于 2026 年 12 月 29–30 日公开，官方通告为 GLIBC-SA-2026-0033；配套博客提供深度拆解、各发行版修复版本对照表与可复制的排查/升级命令。

## 全文转写稿

【转写开始 2027-01-01 09:10:24 CST｜转写成功 2027-01-01 09:12:10 CST】
【来源：官方人工字幕（1-4jeptPRHg.zh-Hans.json3），第1次尝试成功】
[00:00] 紧急警报！潜伏 26 年 Linux 高危漏洞公开
[00:05] CVE-2026-136270，CVSS 高危 7.8 分
[00:09] 默认 Ubuntu 普通账号几秒免密提权 root！
[00:14] Wakefield 团队借 AI Agent 挖出完整利用链
[00:19] OUTPUT_CHARSET 未在 AT_SECURE 中过滤
[00:24] 直接传入 su / sudo / passwd 等提权程序
[00:28] 强转 UTF-7 破坏结束符，越界读写直取 root
[00:34] glibc ≥ 2.32（或含回溯补丁）且装语言包中招
[00:40] Ubuntu / Debian / RHEL / Fedora / Arch / VPS 中招
[00:46] 注意：Ubuntu 20.04 LTS 及更老版本仍未修复
[00:51] musl 系统不受影响：Alpine / 多数 OpenWrt
[00:56] 无语言包的极简云镜像与标准 Docker 同样安全
[01:01] 上游 12 月 8 日已补丁，主流发行版已推送
[01:06] Ubuntu / Debian：sudo apt update && upgrade
[01:11] RHEL / Fedora 用 dnf，Arch 用 pacman -Syu
[01:17] 更新后重启服务或整机，排查 VPS 异常账号
[01:24] 核自 NVD / GNU / 各发行版，完整表见配套博客
[01:31] 关注我爱研究 ILovestudy，评论区报个平安！
