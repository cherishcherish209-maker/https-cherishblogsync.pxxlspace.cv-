# 飞牛 NAS 全自动追剧一键安装包｜NasTools 停更后的替代方案：Sonarr + Radarr + Prowlarr + qBittorrent

- 原链接：https://www.youtube.com/watch?v=6xWBWPrknYk
- 时间：2026-12-15
- 分类：追踪视频·一万AI分享
- 板块：YouTuber 追踪

## 概括

一万AI分享把整套自动追剧做成飞牛 NAS 一键安装包，替代停更三年多的 NasTools：Sonarr 管剧集、Radarr 管电影、Prowlarr 管索引找资源、qBittorrent 负责下载，下载完自动改名入库，全程不用敲命令。安装向导统一四软件账号密码、支持新装或复用已有 qBittorrent，并预先处理端口冲突检测和硬链接同目录两个常见坑；播放端推荐 VidHub，SMB 直挂 NAS 文件夹即可生成海报墙，支持 4K HDR 与苹果设备 iCloud 同步进度。自动搜索默认只走 Internet Archive 公有领域影片，预置公开索引仅手动搜索时使用。（语音识别转写，未逐字校对，英文专名多有误识）

## 要点

- 分工：Sonarr 管剧集、Radarr 管电影、Prowlarr 找资源、qBittorrent 下载，自动改名入库；最磨人的 API Key 互填和路径对齐由安装包代劳
- 安装前需飞牛系统 1.2.1200+ 并先初始化 Docker（国内开镜像加速）；应用中心手动安装，未签名提示点继续即可
- 四软件共用一套用户名密码；qBittorrent 可新装（默认做种到分享率1.0停）或复用已有，复用会当场验证连通性
- 防坑：安装前扫描端口冲突并推荐空闲端口；下载与片库放同一目录走硬链接，不多占空间不耽误做种
- 播放端 VidHub 用 SMB 挂 media 文件夹自动刮海报墙，支持 4K HDR、iCloud 同步进度；自动搜索默认仅公有领域影片

> 转写稿待补（空间内尚未补齐）。
