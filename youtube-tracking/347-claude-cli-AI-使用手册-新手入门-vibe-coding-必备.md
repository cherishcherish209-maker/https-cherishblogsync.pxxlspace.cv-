# claude cli ，AI 使用手册，新手入门 vibe coding 必备

- 原链接：https://www.youtube.com/watch?v=Q7sUJP3a8g8
- 时间：2026-12-18
- 分类：追踪视频·三少科技
- 板块：YouTuber 追踪

## 概括

三少科技用一个个人记账项目贯穿 15 章 Claude Code 新手教程：从安装登录、/ 与 @、图片粘贴、ESC 中断，到权限/计划模式、双击 ESC 回滚、git 存档、/resume 与 /branch、/compact 与用量、CLAUDE.md 规则记忆。进阶部分实作了月报 skill、双 sub-agent 核账、context7 MCP 查文档、禁止删除账单的 hook、frontend-design 插件、常驻用量进度条 mod，以及 /loop 定时检查和 claude -p 脚本调用，最终把账单文件夹变成能自动记账出月报的网页工具。

## 要点

- 基础操作：/ 列命令、@ 引用文件、! 进命令模式、Shift+Enter 换行、Alt+V 粘贴图片、/btw 旁问不打断主任务、ESC 中断并恢复输入
- 权限三模式 auto/manual/plan 用 Shift+Tab 切换，大需求先用 plan 模式；/permissions 可细设始终允许/每次询问/始终拒绝
- 回滚与会话：双击 ESC 回滚代码或代码+对话，但命令生成的文件回滚不了，需 git commit 做存档；/branch 只复制对话不复制文件，分支改动会影响同一文件夹
- 上下文与额度：/context 看占用、/compact 压缩历史、/usage 看 5 小时与周额度，可用 /model 换 Opus/Sonnet/Haiku 并调整思考强度
- CLAUDE.md 是每次打开都读的项目手册（/init 自动生成），新会话也能记住房租单列、深色跟随系统等规则；/memory 可查看项目与个人记忆
- 进阶实作：monthly-report skill 出月报、两个 sub-agent 并行复核数字、context7 MCP 查最新文档、hook 硬拦删除账单文件、插件市场装 frontend-design
- 自动化：mod 把 5 小时/周用量进度条常驻输入框上方，/loop 定时检查新账单自动重建页面出报告，claude -p 一问一答适合写进脚本

> 转写稿待补（空间内尚未补齐）。
