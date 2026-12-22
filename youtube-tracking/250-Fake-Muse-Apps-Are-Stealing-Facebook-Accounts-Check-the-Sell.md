# Fake Muse Apps Are Stealing Facebook Accounts. Check the Seller | Learn Muse Special

- 原链接：https://www.youtube.com/watch?v=AK9_AvxJ1fc
- 时间：2026-12-19
- 分类：追踪视频·Learn Muse
- 板块：YouTuber 追踪

## 概括

视频援引 12 月 17 日发布的一项独立安全调查（研究者 Hussein Salai，Meta 未发公告），揭露一批冒充 Muse 的假 App：它们以无害 AI 工具面貌通过苹果审核，装机后由服务器远程切换成 Facebook 登录界面，用户在假 App 的浏览器窗口里登录真 Facebook，会话 cookie 与令牌随即被窃，密码和双因素都救不了。视频拆解了这套远程开关机制，并给出三项自查（卖家名、广告标签、卖家货架）和中招后的处置顺序。

## 要点

- 假 App 集群：12 月 15 日上架的 Muse Agent-Advertisers 等 4 个假 App 在报告发布时仍在线，另有 2 个同日被苹果下架；它们盗用 Muse 真 logo、由个人卖家账号发布，还买下 Ads Manager、Facebook 等搜索词的顶部广告位。
- 作案机制：App 启动后连接租用服务器拉取签名配置，内含整套 Facebook 登录套件但默认关闭以过审；过审后运营者改一个服务器值，数秒内推送到已装手机，无需更新或复审，后台还是可出租的现成服务。
- 偷的是会话不是密码：在假 App 窗口登录真 Facebook 后，运营者直接读走保持登录的 cookie/令牌，可接管主页、广告账户及经账户中心关联的 Instagram、WhatsApp；只改密码可能让被盗会话继续有效。
- 历史漏洞未堵：同手法 11 月底已有 19 个假 Meta Ads Manager App，苹果 12 月 2 日全部下架并确认其中 9 个用了隐藏功能；研究者 2025 年 7 月就向苹果报告过，被以无法识别安全问题关闭。
- 三项自查与处置：真 Meta 应用卖家必为 Meta Platforms, Inc.，顶部带广告标签的是买来的位置，新卖家只挂一个 App 即是伪装；中招后先删 App、在可信设备改密码、在“登录位置”里登出所有会话，再巡查主页、广告账户与关联账号。

> 转写稿待补（空间内尚未补齐）。
