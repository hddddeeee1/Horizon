---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

{% raw %}
> 从 46 条内容中筛选出 13 条重要资讯。

---

**科技新闻**
1. [OpenSSH 10.7 发布：大量安全修复与密码学调整](#item-tech-news-1) ⭐️ 8.0/10
2. [Ansible Galaxy 官方仓库被曝遭入侵](#item-tech-news-2) ⭐️ 8.0/10
3. [Starlink 终端漏洞披露：SpaceX 当天修复并付赏金](#item-tech-news-3) ⭐️ 8.0/10
4. [Cacti 严重漏洞：特定 nginx 配置可免登录创建管理员](#item-tech-news-4) ⭐️ 8.0/10
5. [Agent Sprite Forge：代理技能生成 2D 游戏素材与浏览器游戏](#item-tech-news-5) ⭐️ 7.0/10
6. [Linux man-pages 因缺乏资金停止维护](#item-tech-news-6) ⭐️ 7.0/10
7. [中国发现针对 Windows AI 开发环境的挖矿窃密木马](#item-tech-news-7) ⭐️ 7.0/10
8. [中国首部人工智能法草案提请初审](#item-tech-news-8) ⭐️ 7.0/10
9. [宇树开源 Dex5-S 转笔与视觉遥操作技能](#item-tech-news-9) ⭐️ 7.0/10
10. [OpenAI：iPhone 可直接构建并预览 iOS 应用](#item-tech-news-10) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 首日支持 482B MAGI-2 音视频扩散模型](#item-tech-blog-1) ⭐️ 8.0/10
2. [vime v0.4.0：更高效可靠的 RL 训练](#item-tech-blog-2) ⭐️ 7.0/10

**财经新闻**
1. [2026 年市场回顾：AI 估值波动、石油冲击与美联储加息](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenSSH 10.7 发布：大量安全修复与密码学调整](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 已发布，项目称其包含“前所未有数量”的错误修复，其中部分具有安全影响；在 10.6 到 10.7 之间的约 2.5 个月里，提交的变更比 2025 年全年还多。该版本也是 OpenSSH 对经典密码学不确定性——尤其是有限域密码学和 256 位素域椭圆曲线密码学——的初步回应，但可见摘录未给出具体漏洞清单或所采用密码机制的完整方案。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** OpenSSH 10.6 是上一版本，10.7 在约 2.5 个月后发布。据 Phoronix 报道，OpenSSH 团队近期收到大量安全漏洞报告，其中许多是 AI 模型或借助 AI 完成的发现；大量修复和密码学方向调整正是在这一背景下进入该版本。

**「影响」** 依赖 OpenSSH 的服务器和运维团队应将其视为需优先评估的安全更新，因为公告明确指出部分修复具有安全影响；在全面部署前，应在测试环境验证现有认证与密钥配置。

**「社区讨论」** 评论中，一位用户对在该层移除压缩表示欢迎，认为这更符合关注点分离，并指出压缩后来被发现具有严重的密码学影响。另一些用户追问若转回 ECDSA 是否需重新关注 nonce 重用和虚拟机 RNG 配置，询问是否存在只保留现代加密与认证协议的精简 OpenSSH 方案，并提到 Ubuntu 24.04 的 post-quantum OpenSSH PPA（评论中列出的版本为 10.6p2）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.phoronix.com/news/OpenSSH-10.7-Released">OpenSSH 10 . 7 Released , More Frequent Releases ... - Phoronix</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#cryptography`, `#security`, `#open source`, `#release notes`

---

<a id="item-tech-news-2"></a>
### [Ansible Galaxy 官方仓库被曝遭入侵](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

一篇来自 Lava Security 的博文报告 Ansible 官方 Galaxy 仓库发生重大入侵，促使使用该仓库的团队重新审视供应链风险。Galaxy 是 Ansible 用户获取集合和角色的官方渠道，因此风险集中在已下载或即将拉取的集合上。现有材料未提供完整技术细节，用户被提醒核验已下载集合的完整性。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是 Ansible 官方分发集合和角色的仓库。Lava 在 12 月 26 日称，其发现攻击者利用一个零日漏洞入侵了 Galaxy 的生产基础设施；Hacker News 上的讨论则称入侵发生在 12 月 7 日，并要求检查此后下载的集合。

**「影响」** Lava 将该事件描述为面向全球组织的供应链风险，并提示应校验集合。按照评论中引用的要求，自 12 月 7 日起从 Galaxy 直接或通过镜像、缓存下载过集合的组织，需要检查其完整性。

**「社区讨论」** 在评论区，andreashaerter 表示其此前关于如何查看已安装集合、角色及其来源的评论已无法访问，因此把同一份核查内容交叉发布到 Ansible 论坛。其他评论者认为包管理器仓库当前风险最高，并有人建议将对外服务收回 VPN、缩小暴露面。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://news.ycombinator.com/item?id=51079983">Ansible Galaxy down over 24 hours, no ETA for recovery | Hacker News</a></li>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>

</ul>
</details>

**标签**: `#supply-chain security`, `#Ansible Galaxy`, `#open source security`, `#DevOps`

---

<a id="item-tech-news-3"></a>
### [Starlink 终端漏洞披露：SpaceX 当天修复并付赏金](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

在 40C3 大会上，安全研究人员公开了针对 Starlink 用户终端的漏洞研究，展示如何入侵该硬件。社区评论称，SpaceX 在收到报告当天完成修复并支付 10 万美元赏金，还邀请两名学生前往雷德蒙德协助加固其余软件栈；演讲录制已发布。

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**「背景」** 这项研究由维也纳工业大学的两名学生完成：他们从 Starlink 终端连接的本地网络入手，取得对卫星天线的控制，并在 2026 年 12 月 27 日举行的第 40 届混沌通信大会（40C3）上介绍细节。校方称，SpaceX 在一天内修复了漏洞，并邀请两人向工程师汇报发现。

**「社区讨论」** 有评论称赞 SpaceX 的响应速度，称其当天修复了 TFTP 守护进程、支付 10 万美元，并把两名学生请到雷德蒙德，用 PAC、MDWE 和 seccomp 加固其余软件栈。另有评论质疑为何向 SpaceX 而不是乌克兰方面披露，并有人指出视频约 34:30 处提到同日修复。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tuwien.at/en/tu-wien/news/news-articles/news/starlink-gehackt-studierende-der-tu-wien-uebernehmen-die-volle-kontrolle-ueber-die-satellitenantenne">Starlink hacked : TU Wien students take full control of the... | TU Wien</a></li>
<li><a href="https://interestingengineering.com/space/musks-starlink-hacked-by-students">Starlink security flaw lets students hijack its dish via local network</a></li>

</ul>
</details>

**标签**: `#security research`, `#Starlink`, `#satellite internet`, `#embedded systems`, `#responsible disclosure`

---

<a id="item-tech-news-4"></a>
### [Cacti 严重漏洞：特定 nginx 配置可免登录创建管理员](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti 被披露一个 CVSS 9.8 的严重漏洞：当 nginx 未先检查请求文件是否存在便将请求交给 PHP-FPM 时，攻击者无需登录即可创建永久管理员账户。公告列出的受影响版本为 1.2.0 至 1.2.31，目前尚无修复版本，概念验证代码已经公开，并以 GHSA-qpc4-4j9q-wc9g 跟踪、尚无 CVE 编号。研究人员在实验室复现了该问题，并称三种配置可阻止攻击；目前没有确认的攻击事件。

telegram · zaihuapd · 12月28日 13:57

**「背景」** Cacti 是一款基于 PHP 的网络监控工具，通常部署在 nginx 与 PHP-FPM 组成的 Web 运行环境中。此类部署中，nginx 如何判定请求对应的 PHP 文件是否存在，会直接影响 PHP-FPM 对脚本路径的处理。

**「影响与处置」** 由于目前没有修复版本，使用受影响配置的 Cacti 运维人员应限制对服务的访问，并为 PHP 位置添加文件是否存在检查或设置 cgi.fix\_pathinfo=0，同时审查现有管理员账户与 SNMP 字符串是否被异常改动。

**标签**: `#Cacti`, `#安全漏洞`, `#nginx`, `#PHP-FPM`, `#网络监控`

---

<a id="item-tech-news-5"></a>
### [Agent Sprite Forge：代理技能生成 2D 游戏素材与浏览器游戏](https://github.com/0x0funky/agent-sprite-forge) ⭐️ 7.0/10

0x0funky/agent-sprite-forge 登上 GitHub 每日趋势榜：这个 Python 仓库借助 AI 代理技能，把请求转换成 2D 游戏美术，包括角色、动作和地图；项目说明还称，它现在能生成可在浏览器中游玩的整款游戏。仓库当前有 11,247 个星标，单日新增 1,492 个。现有元数据主要说明项目定位和热度，但未提供实现细节、性能数据或成熟度信息。

github · 0x0funky · 12月29日 04:33

**「背景」** 这类 agent skill 是供编码代理执行特定任务的技能；该仓库面向 Claude Code、Codex、Grok 和 Antigravity。其说明称，可按提示词生成 2D 精灵图、地图、透明 PNG 帧和动画 GIF，并将能力扩展到浏览器可玩生成游戏。

**「影响」** 对 2D 游戏开发者而言，这个项目的实际关注点在于能否把角色、动作、地图和可玩浏览器游戏纳入代理生成流程；但现有材料未给出实现细节、限制或基准结果，采用前需要自行验证输出质量与兼容性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/0x0funky/agent-sprite-forge">GitHub - 0x0funky/agent-sprite-forge: Agent skills that turn ...</a></li>
<li><a href="https://gitforce.org/repo/0x0funky/agent-sprite-forge/">0x0funky/agent-sprite-forge — GitHub Explorer</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#generative AI`, `#game development`, `#Python`, `#open source`

---

<a id="item-tech-news-6"></a>
### [Linux man-pages 因缺乏资金停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

据报道，Linux man-pages 项目因缺乏资金支持而停止维护，相关声明见于 LWN 邮件列表。该项目为 Linux 用户、发行版维护者和开发者提供手册页，停止维护意味着这些用户将无法再依赖其持续更新。现有信息尚未说明是否有接替维护者，也未说明现有页面会如何处理。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** Linux man-pages 是一个长期存在的 Linux 手册页项目。据 HN 讨论，Michael Kerrisk 从 2004 年维护该项目至 2021 年，随后将维护权交出；社区评论还提到，继任者后来也停止了维护。

**「影响」** 依赖该项目提供最新手册页的发行版维护者和开发者，将需要自行维护补丁或另寻文档来源。

**「社区讨论」** HN 评论围绕 AI 能否接手文档工作展开：有评论者称技术写作岗位受 AI 冲击最重，并提到已有人以“AI 能写这个”回应这类工作流失。另有评论者分享用 Claude 批量生成文档的体验，称结果混杂有用信息、废话和过度解释，仍需大量人工指导。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51093501">Linux man - pages are no longer maintained due to lack of funding</a></li>

</ul>
</details>

**标签**: `#open source`, `#Linux`, `#documentation`, `#maintainer funding`, `#software engineering`

---

<a id="item-tech-news-7"></a>
### [中国发现针对 Windows AI 开发环境的挖矿窃密木马](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

中国国家计算机病毒应急处理中心等机构近日披露，境内发现针对 Windows 平台人工智能开发环境的木马病毒。该病毒伪装成 Windows 系统服务，通过延时休眠、反调试等手段规避检测，可长期驻留后台，运行 7 款挖矿程序、挖掘 30 余个币种，并窃取 Claude Code、Cursor IDE 等 AI 编程助手，Telegram、Discord 等即时通信软件，以及 18 款浏览器中保存的登录凭据。官方称这可能造成敏感信息泄露和经济损失。

telegram · zaihuapd · 12月28日 06:00

**「背景」** AI 编程助手和即时通信工具通常会把登录令牌或会话凭据保存在本机配置、应用数据或浏览器中，因此承载这些工具的开发机成为凭据窃取的高价值目标。以系统服务形式长期驻留的恶意程序，也比普通应用进程更难被开发者察觉。

**「影响」** 使用上述工具的 Windows 开发者面临已保存凭据被窃取并用于未授权访问的风险，同时本机 CPU 和 GPU 算力可能被持续占用。发现此类迹象时，应检查伪装成系统服务的异常进程，并轮换 Claude Code、Cursor、即时通信软件及相关浏览器中的登录凭据。

**标签**: `#AI安全`, `#恶意软件`, `#凭据窃取`, `#挖矿木马`, `#Windows`

---

<a id="item-tech-news-8"></a>
### [中国首部人工智能法草案提请初审](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 7.0/10

12 月 28 日，《中华人民共和国人工智能法（草案）》提请十四届全国人大常委会第二十六次会议初次审议。草案共 6 章 81 条，就人工智能发展、治理和国际合作作出规定，并为各行业应用发展预留制度空间。草案要求建立人工智能协调机制，构建覆盖全生命周期的安全风险防治体系，实行分级分类治理和动态适应监管，并对不履行安全义务、造成安全风险或严重后果的行为规定法律责任。目前草案仍处于初次审议阶段，尚未通过。

telegram · zaihuapd · 12月28日 08:18

**「背景」** 新华社将这部法律定位为我国人工智能领域的基础性、综合性立法，意味着规则需要覆盖发展、治理和国际合作等多个面向，而非只约束某一类产品或服务。草案把全生命周期安全风险防治与分级分类治理、动态适应监管并列，监管关注点因此不限于单一环节或单一风险类型，并需随技术、场景和风险变化调整。

**「影响」** 若草案最终通过，在中国开发或部署人工智能的企业需要建立覆盖全生命周期的安全风险管理，并按分级分类要求适配动态监管，不能只依赖单点安全审查；不履行安全义务并造成安全风险或严重后果的，还可能承担法律责任。由于草案尚在初次审议，具体分类标准、合规义务边界和生效时间仍待后续立法程序明确。

<details><summary>参考链接</summary>
<ul>
<li><a href="http://www3.xinhuanet.com/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html">人大常委会丨人工智能法草案提请全国人大常委会会议初次审议-新华网</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#China policy`, `#AI governance`, `#legislation`, `#technology policy`

---

<a id="item-tech-news-9"></a>
### [宇树开源 Dex5-S 转笔与视觉遥操作技能](https://x.com/UnitreeRobotics/status/2137506962111955271) ⭐️ 7.0/10

宇树 12 月 28 日宣布，已完全开源 Dex5-S 灵巧手的转笔和视觉遥操作两项技能，代码分别放在两个 GitHub 仓库中。演示显示，视觉遥操作通过摄像头捕捉手部骨架并实时映射到 22 自由度机器手，宇树称设备反馈延迟为 2 至 3 毫秒，方案还支持校准、暂停、录制和切换摄像头。公告未给出基准测试结果、硬件要求或开源许可证细节，2 至 3 毫秒的延迟目前也只是厂商演示中的说法。

telegram · zaihuapd · 12月28日 13:37

**「背景」** 据宇树 GitHub 页面，Dex5-S 的转笔技能采用基于 SuperMimic 世界模型的强化学习训练，视觉遥操作则列为单目视觉方案。另有报道介绍，转笔仓库面向 22 关节的右手，训练任务是在手指间转动一支 250 毫米长的笔。这些仓库说明补充了公告未展开的技术路线，但不构成对 2 至 3 毫秒延迟的独立验证。

**「影响」** 希望复现这两项技能的开发者现在有公开代码可查，但公告没有说明所需硬件、运行环境或开源许可证，实际部署前需要核对两个仓库的具体要求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/unitreerobotics">Unitree Robotics · GitHub</a></li>
<li><a href="https://www.robotlar.org/en/news/unitree-dex5-s-insansi-robot-eli-kalem-cevirme">Unitree Dex 5 - S Humanoid Robot Hand Pen Spinning Code</a></li>

</ul>
</details>

**标签**: `#robotics`, `#open-source`, `#dexterous manipulation`, `#teleoperation`, `#Unitree`

---

<a id="item-tech-news-10"></a>
### [OpenAI：iPhone 可直接构建并预览 iOS 应用](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 7.0/10

OpenAI Developers 在 12 月 28 日的社交帖中称，用户现在可以通过 Codex Cloud 在 iPhone 上构建并预览 iOS 应用，无需配置 Xcode。用户在桌面端或移动端描述想做的应用后，可在对话旁看到实时预览并随时迭代。演示中，输入“给 iOS 游戏加上后空翻”后，模型修改了 Tricks.swift，并新增可在半空中点按的 Flip 按钮。该消息来自官方开发者账号的演示，完整可用范围与独立验证情况尚未披露。

telegram · zaihuapd · 12月29日 02:35

**「背景」** iOS 应用通常需要 Xcode 工具链来构建和预览，而该工具链围绕 macOS 设计；9to5Mac 也把此次功能概括为无需 Mac 预览 iPhone 应用（tool-2-1）。Codex Cloud 则让用户以对话方式描述应用并请求修改，由云端生成代码和可交互预览（tool-2-2）。

**「影响」** 对没有 Mac 的开发者或产品原型设计者，直接后果是可在 iPhone 上修改 Swift 代码并即时查看交互效果，不必先搭好本地 Xcode。不过，公告只覆盖构建和预览；现有 iOS CI 流程仍需要 macOS 构建机（tool-3-3），签名、归档和 App Store 提交流程能否在 Codex Cloud 内完成并未说明。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/">Codex Cloud lets you preview iPhone apps without a Mac</a></li>
<li><a href="https://www.macobserver.com/news/openai-codex-lets-you-build-iphone-apps-without-setting-up-xcode/">OpenAI Codex Lets You Build iPhone Apps Without Setting Up Xcode</a></li>
<li><a href="https://expo.dev/blog/best-ci-cd-for-mobile-apps">Best CI/CD for mobile apps in 2026: a practical comparison</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#Codex Cloud`, `#iOS开发`, `#AI编程代理`, `#移动应用开发`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 首日支持 482B MAGI-2 音视频扩散模型](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** MAGI-2 是 Sand.ai 的 482.26B 参数扩散 Transformer，可在同一序列中联合去噪视频和立体声音频。其 36 个 MoE 层包含 463.86B 路由专家参数，BF16 下路由权重达 864 GiB，且每个 token 经 16 个路由头激活 128 个专家，使全量常驻显存和跨卡搬运专家权重都不可行；同时 720p 十秒片段的视频序列长达 226,800 个 token，稠密注意力开销同样突出。

**「方案」** vLLM-Omni 将专家按路由头切分并配合 8 路 Ulysses：每个 worker 持有 2 个路由头的全部 512 个专家，在专家选择前做 all-to-all 把序列送到对应 worker，归约后再传回，因此每 token 每头每方向只传输一个 512 维向量，而不搬运专家权重。FlashInfer 按专家聚合 token 行并批量执行矩阵乘；在 B300 上把路由专家从 BF16 换成 MXFP8 或 NVFP4 后，峰值显存从 173.42 GiB 降至 114.73 和 89.41 GiB，NVFP4 降幅达 48.4%，而 16 步生成时间仅从 113.36 秒变为 111.58 秒。作者明确提醒每种配置只计时一次，因此不认为这 1.78 秒是稳定加速；NVFP4 的 RGB 平均绝对误差为 7.23（0–255），MXFP8 为 2.37，且未评估音频或口型质量。专家量化后注意力成为主要瓶颈：Sol-Attn 用块摘要跳过部分视频块，但含音频、文本或参考 token 的块保持双向稠密，在 93,795 token 的合成测试中于 RTX PRO 6000 取得 3.55 倍加速。作者还比较了 B200 上 8 层与 22 层常驻：后者每步权重流量减少 43.6%，但单次 40 层前向仅省 16.9 毫秒，初始拷贝却多出 608.7 毫秒，尚不足以判断整请求谁更快。

**「启示」** 超大 MoE 扩散模型的实用化，关键在于把专家权重留在本地并将通信压缩到激活向量级别；用可控的输出误差换取路由专家量化，再配合对音频、文本和参考输入保持稠密的稀疏注意力，是有限显存下可行的工程路径。

**标签**: `#MoE diffusion`, `#expert parallelism`, `#quantization`, `#inference optimization`, `#GPU offloading`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0：更高效可靠的 RL 训练](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 强化学习训练需要不断在策略更新与 rollout 生成之间同步权重；随着模型和集群规模扩大，请求调度、权重传输以及训练与推理之间的一致性逐渐成为端到端瓶颈。vime v0.4.0 试图通过分布式异步执行、增量权重同步和可靠性工具，在多种加速器上缓解这些问题。

**「方案」** 作者将完全异步 rollout 扩展到多节点：Ray 节点并行调度、打分和过滤请求，全局调度器从已完成样本组组装训练批次，并借助 PipelineRL 在权重同步时暂停解码、保留请求状态和 KV 缓存。其 GRPO 基准显示，在 2×16 NPU 上运行 Qwen3.5-35B-A3B 时，单步 rollout 时间从 451.65 秒降至 383.24 秒（−15.15%），端到端吞吐提升 19.22%。权重更新接入 vLLM 原生 Weight Transfer 框架，由 HTTP API 协调暂停、恢复和版本跟踪；稀疏增量同步让 Megatron worker 按位比较本地权重分片，仅传输变化值及其索引。作者报告在 Qwen3-30B-A3B 上，平均负载从 56.87 GiB 降至 0.38 GiB，同步时间从 31.63 秒降至 12.58 秒，并称结果与完整检查点一致；不过当前仍使用未打包传输。在线投机解码则让 DSpark 和 EAGLE3 草稿模型随策略在线训练并直接发布到运行中的引擎，DSpark 将 rollout 提速 2.02 倍、完整训练步提速 1.21 倍。可靠性方面加入 Weight Checker、Trace Replay、请求级中止与恢复和检查点回滚，同时新增 Ascend NPU 原生支持并改进 ROCm。

**「启示」** 这些作者报告的基准表明，把调度、权重同步、在线草稿模型和一致性诊断作为一个训练闭环来优化，比单独加速某一环节更能缩短端到端 RL 训练时间。其更广泛的意义在于，通过统一加速器接口和可恢复的执行机制，让同一套 RL 训练工作流跨硬件平台运行。

**标签**: `#RL training`, `#weight synchronization`, `#speculative decoding`, `#distributed systems`, `#vLLM`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [2026 年市场回顾：AI 估值波动、石油冲击与美联储加息](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 7.0/10

CNBC 年度回顾显示，2026 年华尔街经历了 AI 估值波动、伊朗战争引发的石油冲击和美联储转向加息；标普 500 指数从 3 月低点上涨逾 20%，于 10 月 6 日创下 7818.93 点的纪录收盘高位，但 11 月转入回调。

rss · CNBC Finance · 12月28日 17:31

**「背景」** 2026 年 2 月 28 日美国和以色列对伊朗发动空袭后，伊朗基本封锁了霍尔木兹海峡这一全球能源贸易咽喉，导致油轮改道并推高能源价格。

**「影响」** 据 CNBC，航运中断推高美国汽油价格：汽油价格从 2 月底的每加仑 2.98 美元升至 3 月底的 3.98 美元，圣诞节前回落至 3.35 美元，仍比一年前高 50 美分，直接影响美国家庭的出行和燃料支出。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2026_Strait_of_Hormuz_crisis">2026 Strait of Hormuz crisis - Wikipedia</a></li>

</ul>
</details>

**标签**: `#US equities`, `#Federal Reserve`, `#AI capex`, `#Oil supply`, `#Bitcoin`

---
{% endraw %}
