# 别买机场了！0元白嫖节点魔方！免费节点+老司机WARP全活不万人骑，4K码率冲到6万多秒杀付费VPN，永久免费无限流量永不失联｜Free VPN NodeCube

- 原链接：https://www.youtube.com/watch?v=TS2By5VEdS8
- 时间：2026-12-23
- 分类：追踪视频·科技共享
- 板块：YouTuber 追踪

## 概括

本期介绍可免费部署的节点魔方 NodeCube，将免费节点、老司机专区与 WARP 出口整合为个人专属订阅，并演示在 Cloudflare Workers 上复制代码、设置访问密钥后导入 Clash 使用。视频实测导入 49 个节点，称 YouTube 4K 码率冲到 6 万多，且 ChatGPT、Gemini、奈飞和 X 均可正常打开。

## 要点

- 视频宣称永久免费、无限流量，节点会自动测活并过滤死节点，提供 Clash、sing-box、Base64 三种订阅，手机和电脑均可使用
- 部署流程为三步：从博客复制代码、粘贴到 Cloudflare Workers 并添加访问密钥变量、复制订阅链接导入 Clash，无需购买服务器或写代码
- 提醒 workers.dev 域名在国内部分地区可能打不开，建议绑定自定义域名以保证订阅更新稳定，导入失败也多与未绑域名有关
- 部分节点测延迟无结果属于冗余，不同地区可用数量不同，建议按延迟排序选择最快的节点
- 安全提醒：访问密码应设复杂且订阅链接不要外传；出口为机房 IP，不要登录重要账号，免费节点更适合看视频、查资料

## 全文转写稿

【来源：官方人工字幕（TS2By5VEdS8.zh.json3），第1次尝试成功】
[00:00] 可以看到呢
[00:00] 节点有49个
[00:03] 我们测一下延迟
[00:05] 好可以看到节点就排序出来了
[00:07] 还有很多学霸最喜欢的6万多
[00:13] 基本呢就稳稳在6万左右
[00:15] 已经足够秒杀各种
[00:16] 付费和机场的VPN节点啦
[00:24] hello各位小伙伴
[00:25] 欢迎大家来到我的频道
[00:26] 我是爱吃辣条的小强
[00:28] 今天要来跟小伙伴全网首发这款
[00:31] 最新最强的节点魔方开源神器
[00:34] 一键呢可以获取免费节点
[00:36] 还有老司机WAP出口
[00:38] 纯小白呢不用服务器
[00:40] 手机电脑都能使用
[00:42] 永久免费
[00:43] 无限流量
[00:44] 科学上网
[00:44] 永不失联
[00:46] 免费的节点呢
[00:46] 到处都是啊但是呢
[00:48] 订阅出来的
[00:49] 谁都能使用
[00:50] 一般的节点啊
[00:51] 都是死的
[00:52] 导入clash的节点啊
[00:53] 全都是无法正常使用的
[00:55] 而节点魔方呢
[00:56] 就是来解决这3个问题的
[00:58] 本期的相关资源呢
[00:59] 都进了我博客这里啊
[01:00] 博客链接呢
[01:01] 我会放到视频下方的评论区和简介区
[01:04] 小伙伴打开就可以来到我博客了
[01:09] 好下面废话不多说
[01:10] 我们进入实操教程
[01:12] 首先啊我们直接来到这里
[01:15] 点击项目地址
[01:16] 点击查看
[01:18] 来到这个项目之后呢
[01:19] 小伙伴可以给这个项目点个心心
[01:21] 感谢小伙伴的支持
[01:23] 然后呢找到第一个文件打开它
[01:25] 在这里找到这个works打开它
[01:29] 直接点击两个正方形
[01:31] 复制我们的代码
[01:32] 然后呢登录我们的Cloudflare
[01:34] 没有的话呢
[01:35] 可以回到我们博客
[01:36] 在这里有它的官网
[01:37] 小马打开就可以来到官网了
[01:39] 直接点击登录
[01:43] 没有账号的话呢
[01:44] 它也是支持谷歌账号
[01:46] git账号进行这个登录的
[01:48] 小伙伴可以任选一个进行登录
[01:50] 然后呢我们直接点击计算
[01:52] 点击works和Pages
[01:56] 好我们点击创建应用
[01:58] 选择从hello world开始
[02:00] 好我们直接点击部署
[02:03] 然后呢我们再点击编辑代码
[02:05] 我们将原有的代码全部删除
[02:09] 粘贴上我们的代码
[02:11] 然后呢直接点击部署
[02:14] 好显示版本已保存
[02:15] 我们再点击名称返回
[02:19] 点击设置
[02:23] 找到第一个变量和密钥
[02:26] 点击添加
[02:27] 我们回到博客
[02:29] 添加这个变量名称
[02:34] 粘贴上去
[02:36] 好这个密钥呢
[02:37] 随便设置
[02:37] 就是等一下访问我们网站的密码
[02:40] 可以获取我们节点的订阅连接的
[02:42] 在这里为了演示方便
[02:43] 我就设置最简单的
[02:45] 小伙伴一定要设置比较复杂的
[02:47] 让人家知道的话呢
[02:48] 你的节点就可以被人家使用了
[02:50] 好我们接添加变量并部署
[02:55] 好添加成功
[02:56] 我们呢就可以直接使用官网给
[02:59] 我们分配的域名进行这个访问了
[03:01] 但是小伙伴要记住
[03:03] 官网给我们分配的域名呢
[03:04] 在国内部分地区是无法正常打开的
[03:07] 如果你有域名的话
[03:08] 一定要点击添加域名
[03:11] 输入你自己已有的域名
[03:13] 添加我们的自定义域名这样呢
[03:15] 有的时候你的订阅更新才可以成功
[03:18] 如果你没有域名的话
[03:20] 可以回到我们博客
[03:21] 在这里有这个最新永久
[03:23] 免费的域名注册教程
[03:24] 小伙伴去领取一个就可以了
[03:26] 好下面我们直接使用官网的
[03:30] 进行访问
[03:31] 好可以看到打开就是这个云间小站
[03:34] 证明呢我们是部署成功了
[03:36] 我们在后面加入一个斜杠
[03:39] 然后就是我们设置的密码
[03:42] 确认
[03:43] 好就来到我们的节点魔方这里啊
[03:46] 在这里的小伙伴可以根据自身使用的
[03:48] 代理工具进行复制你想要的订阅连接
[03:50] 在这里啊
[03:51] 推荐小伙伴使用抓取迷哄内核的
[03:54] 我们直接复制
[03:58] 然后呢再下载我们的代理工具
[04:00] 可以回到我们博客
[04:02] 在这里有这个代理客户端下载
[04:04] 我们直接点击前往
[04:06] 然后这里之后呢
[04:07] 小伙伴可以根据自身使用的系统
[04:09] 选择你想要的工具
[04:10] 比如说我们是Windows
[04:11] 选择Windows
[04:13] 在这里我们直接找到clutchui的
[04:16] 点击就可以下载了
[04:17] 我已经下载过了
[04:18] 就不进行这个下载了打开它
[04:21] 点击订阅
[04:22] 在这里粘贴上我们的订阅链接然后呢
[04:26] 点击导入
[04:27] 如果导入失败
[04:28] 记得一定要添加我们的
[04:29] 自定义名才可以导入成功
[04:32] 好可以看到就已经成功导入了
[04:34] 我们就选择当前的
[04:35] 然后点击代理
[04:37] 可以看到呢
[04:38] 节点有49个
[04:40] 我们测一下延迟
[04:44] 好部分节点呢
[04:45] 测试都是没有结果的
[04:48] 这个呢是作为冗余的啊
[04:50] 不同地区可使用的
[04:51] 节点数量是不一样的
[04:52] 我们点击延迟排序
[04:54] 好可以看到节点就排序出来了
[04:57] 还有很多小伙伴
[04:58] 最喜欢的老司机的部分
[05:01] 展开在这里可以看到大部分的呢
[05:03] 都是可以正常使用的
[05:05] 懂的都懂
[05:06] 好下面我们直接
[05:08] 默认选择节点
[05:10] 点击设置
[05:12] 开启系统代理
[05:22] 好下面我们来实测一下
[05:23] 我们呢直接打开我们的Youtube播放列表
[05:28] 找到我们的4K视频
[05:38] 好可以看到是可以正常播放的
[05:42] 默认就已经是4K了
[05:43] 看一下参数
[05:45] 可以跑到3万多KBS
[05:47] 我们稍微等待它缓冲之后
[05:49] 看一下能跑到多少 5万多
[05:55] 6万多
[05:58] 基本呢就稳稳在6万左右
[06:00] 已经足够秒杀各种
[06:02] 付费和机场的VPN节点了
[06:04] 好再看一下我们日常使用的
[06:07] 像chatgpt啊
[06:09] 流媒体奈飞啊等等
[06:10] 能否正常访问
[06:15] 好是可以正常访问的
[06:19] 看一下GMINET就可以正常打开了
[06:25] 我们再看我们的奈飞
[06:29] 好
[06:30] 我们的奈飞呢也都是可以正常打开的
[06:32] 最后呢来看一下x
[06:36] 好我们的x呢也都是可以正常打开的
[06:40] 最后呢我们再来看一下我们
[06:41] 当前的IP是哪里的
[06:48] 好我们开启中文
[06:57] 好可以看得到呢
[06:58] 当前的这个IP呢
[06:59] 是德国IP
[07:01] 用的呢是德国的CDN
[07:03] 我们可以点击多源清单
[07:06] 在这里可以看到我们当前的
[07:08] 服务器走过哪些国家的代理
[07:12] 连泰国都走过
[07:13] 我们可以切换看一下
[07:15] 我们切换为自动选择的这个
[07:18] 好再刷新一下
[07:22] 好直接显示是法国了
[07:24] 我们来看一下
[07:28] 也走过荷兰的
[07:30] 好另外其他没有检测出来
[07:32] 这个呢是广播IP
[07:34] 机房IP在这里小伙伴要注意了
[07:38] 毕竟呢是免费资源
[07:39] 使用免费的贴纸呢
[07:41] 千万不要输入和登录我们重要的账号
[07:44] 避免呢我们的相关密码账号泄露被盗
[07:48] 免费的贴纸呢
[07:49] 只能用来看看小视频
[07:50] 在这里呢
[07:51] 也给小伙伴准备了这个
[07:56] 老司机部分
[07:57] 懂的都懂
[07:57] 在这里我们就不过多说了
[07:59] 好了我们本期的教程呢
[08:00] 就简单给小伙伴实测和演示到这里
[08:03] 如果小伙伴遇到还有其他问题
[08:05] 或者有更好的建议呢
[08:06] 欢迎在视频下方进行这个留言
[08:08] 我看的话呢
[08:09] 也会一一进行这个回复的
[08:10] 另外啊我们频道也给小伙伴准备了
[08:13] 很多科学上网的相关教程
[08:15] 以及开源免费软件的分享
[08:17] 还有各种网赚的小技巧
[08:19] 小伙伴来到我们频道之后呢
[08:21] 可以进行搜索你想要的视频进行查看
[08:23] 好了我们下个视频再见拜拜
[00:00] Can you see it?
[00:00] There are 49 nodes.
[00:03] Let's measure the latency
[00:05] Okay, you can see the nodes and they are sorted out.
[00:07] There are many straight- A student's favorite 60,000 many
[00:13] Basically, it's steady around 60,000
[00:15] It's enough to kill all kinds of seckill.
[00:16] VPN nodes for paid and airports
[00:24] Hello guys
[00:25] Welcome to my channel
[00:26] I'm Xiaoqiang who loves spicy strips
[00:28] Today, I will launch this product on the whole network with my friends.
[00:31] The latest and strongest node Rubik's Cube open-source artifact
[00:34] You can get free nodes with one click.
[00:36] And the old driver WAP exit
[00:38] Pure Xiaobai does not need a server.
[00:40] Both mobile phones and computers can be used.
[00:42] Free forever
[00:43] Unlimited traffic
[00:44] Scientific Internet Access
[00:44] Never lose touch
[00:46] What about free nodes?
[00:46] It's everywhere, but what?
[00:48] Subscribed
[00:49] Anyone can use it
[00:50] A normal node.
[00:51] All dead
[00:52] Import the node of the clash.
[00:53] All of them cannot be used normally.
[00:55] What about the Rubik's Cube?
[00:56] It is to solve these three problems
[00:58] What about the relevant resources for this issue?
[00:59] It's all on my blog.
[01:00] What about the blog link?
[01:01] I will put it in the comment area and introduction area at the bottom of the video.
[01:04] If you open it, you can come to my blog.
[01:09] Okay, so without further ado.
[01:10] We enter the practical operation tutorial
[01:12] First of all, we come straight here.
[01:15] Click on the project address.
[01:16] Click to view
[01:18] After coming to this project
[01:19] The little friend can give this project a heart
[01:21] Thank you for your support.
[01:23] Then find the first file and open it
[01:25] Find this works here and open it
[01:29] Click directly on the two squares.
[01:31] Copy our code
[01:32] Then log in to our Cloudflare
[01:34] What if not?
[01:35] You can come back to our blog.
[01:36] Here is its official website
[01:37] Open the pony and you can come to the official website.
[01:39] Click to log in directly
[01:43] If you don't have an account number, what about it?
[01:44] It also supports Google accounts.
[01:46] The git account is used for this login.
[01:48] Friends can choose any one to log in.
[01:50] And then we just clicked calculate.
[01:52] Click on works and Pages
[01:56] Okay, let's click Create App.
[01:58] Choose to start with hello world
[02:00] Okay, let's click deploy directly.
[02:03] And then we click edit code.
[02:05] We deleted all the original code
[02:09] Paste our code.
[02:11] Then click Deploy directly.
[02:14] OK, the display version has been saved.
[02:15] We will click the name again to return.
[02:19] Click Settings
[02:23] Locate the first variable and key
[02:26] Click Add
[02:27] So back to blogging.
[02:29] Add this variable name
[02:34] Paste it on
[02:36] Okay, what about this key?
[02:37] Set it at will
[02:37] It's the password to access our website later.
[02:40] You can get the subscription connection of our node.
[02:42] Here for the convenience of demonstration
[02:43] I will set the simplest
[02:45] Friends must set up more complicated ones.
[02:47] Let people know
[02:48] Your node can be used by others
[02:50] Okay, let's add variables and deploy
[02:55] Ok, the addition was successful.
[02:56] We can directly use the official website to give
[02:59] The domain name we assigned was used for this visit
[03:01] But friends, remember
[03:03] What about the domain name assigned to us by the official website?
[03:04] It cannot be opened normally in some parts of the country.
[03:07] If you have a domain name
[03:08] Be sure to click Add Domain Name.
[03:11] Enter your own domain name
[03:13] Add our custom domain name like this
[03:15] Sometimes your subscription update can only be successful.
[03:18] If you don't have a domain name
[03:20] You can come back to our blog.
[03:21] Here is the latest permanent
[03:23] Free domain name registration tutorial
[03:24] Just get one, little friend.
[03:26] Okay, let's use the official website directly.
[03:30] Make a visit
[03:31] Okay, you can see that when you open it, it is this small cloud station.
[03:34] Prove that we have successfully deployed
[03:36] We put a slash after it.
[03:39] And then there's the password we set.
[03:42] confirm
[03:43] Okay, let's go to our node Rubik's Cube.
[03:46] The friends here can use it according to their own.
[03:48] Proxy tool to copy the subscription connection you want
[03:50] Here it is.
[03:51] Recommend small partners to use the grab fan coax kernel
[03:54] We copy directly
[03:58] Then download our proxy tool.
[04:00] You can come back to our blog.
[04:02] Here is the client side download
[04:04] We click directly to go.
[04:06] And here, and then?
[04:07] The small partner can use the system according to the system they use.
[04:09] Select the tool you want
[04:10] For example, we are Windows.
[04:11] Select Windows
[04:13] Here we find clutchui directly
[04:16] Click to download.
[04:17] I have downloaded it.
[04:18] I won't do this download, open it.
[04:21] Click to subscribe
[04:22] Paste our subscription link here and then what?
[04:26] Click Import
[04:27] If the import fails
[04:28] Remember to add ours.
[04:29] Custom name can be imported successfully.
[04:32] OK, you can see that it has been successfully imported.
[04:34] We choose the current one
[04:35] Then click Proxy
[04:37] Can you see it?
[04:38] There are 49 nodes.
[04:40] Let's measure the latency
[04:44] Okay, what about some nodes?
[04:45] Tests are inconclusive
[04:48] Is this redundant?
[04:50] Available in different regions
[04:51] The number of nodes is different.
[04:52] We click delayed sorting
[04:54] Okay, you can see the nodes and they are sorted out.
[04:57] There are many friends
[04:58] The favorite part of the old driver
[05:01] Expand it here and you can see most of them.
[05:03] It can be used normally.
[05:05] Understand
[05:06] Okay, let's go directly
[05:08] Default selection of nodes
[05:10] Click Settings
[05:12] Open system proxy
[05:22] Okay, so let's test it out.
[05:23] Let's go directly to our Youtube playlist
[05:28] Find our 4K video
[05:38] OK, you can see that it can be played normally.
[05:42] The default is already 4K.
[05:43] Take a look at the parameters
[05:45] Can run to 30,000 KBS
[05:47] We wait for it to buffer a little bit.
[05:49] See how much 50,000 can run
[05:55] 60,000 much
[05:58] Basically, it's steady around 60,000
[06:00] It's enough to kill all kinds of seckill.
[06:02] Paid and Airport VPN Nodes
[06:04] Let's take a look at what we use every day
[06:07] Like chatgpt
[06:09] Streaming Netflix and more.
[06:10] Can it be accessed normally?
[06:15] OK, it can be accessed normally.
[06:19] Take a look at GMINET and it can be opened normally.
[06:25] Let's look again at our Netflix
[06:29] OK
[06:30] Our Netflix can also be opened normally.
[06:32] Finally, let's take a look at x.
[06:36] Okay, our x can also be opened normally.
[06:40] And finally, take a look at us.
[06:41] Where is the current IP address?
[06:48] OK, let's turn on Chinese.
[06:57] Okay, you can see it.
[06:58] What about the current IP address?
[06:59] Is a German IP
[07:01] It's a German CDN.
[07:03] We can click on the multi-source list.
[07:06] Here you can see our current
[07:08] Which countries have the servers passed through?
[07:12] Even Thailand has been visited
[07:13] We can switch and take a look.
[07:15] We switch to the automatically selected one.
[07:18] OK, refresh it again.
[07:22] Okay, it directly shows that it is France.
[07:24] Let's take a look.
[07:28] I have also traveled through the Netherlands
[07:30] OK, the rest were not detected.
[07:32] This is the broadcast IP.
[07:34] The computer room IP is here, little friends should pay attention.
[07:38] After all, it's a free resource
[07:39] How about using free stickers?
[07:41] Do not enter and log in to our important accounts
[07:44] To avoid our relevant password accounts being leaked and stolen
[07:48] What about free stickers?
[07:49] It can only be used to watch small videos.
[07:50] Here it is.
[07:51] I also prepared this for my friends.
[07:56] Old driver part
[07:57] Understand
[07:57] We won't say much more here.
[07:59] Okay, what about our tutorial this issue?
[08:00] Just give the small partner the actual test and demonstration here.
[08:03] If the partner encounters other problems
[08:05] Or do you have a better suggestion?
[08:06] Welcome to leave this message below the video.
[08:08] What if I read it?
[08:09] I will also reply one by one.
[08:10] In addition, our channel has also prepared for friends.
[08:13] Many scientific online related tutorials
[08:15] And the sharing of open-source free software
[08:17] There are also various online earning tips.
[08:19] After the little friend came to our channel?
[08:21] You can search for the video you want to view.
[08:23] Okay, see you in the next video. Bye.
