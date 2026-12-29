---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

{% raw %}
> 从 46 条内容中筛选出 14 条重要资讯。

---

**科技新闻**
1. [Ansible Galaxy 官方注册中心被曝遭重大入侵](#item-tech-news-1) ⭐️ 8.0/10
2. [Linux man-pages 因缺乏资金停止维护](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenSSH 10.7 发布：密集安全修复并调整密码学方向](#item-tech-news-3) ⭐️ 8.0/10
4. [40C3：Starlink 用户终端漏洞及快速修复](#item-tech-news-4) ⭐️ 8.0/10
5. [中国首部人工智能法草案提请人大初次审议](#item-tech-news-5) ⭐️ 8.0/10
6. [Cacti 严重漏洞：特定 nginx 配置可免登录建管理员](#item-tech-news-6) ⭐️ 8.0/10
7. [Umber-Finch-check：检测 Claude Desktop 隐藏设备检查](#item-tech-news-7) ⭐️ 7.0/10
8. [DeepSeek 工程师随笔引发开放模型与翻译讨论](#item-tech-news-8) ⭐️ 7.0/10
9. [宇树开源 Dex5-S 转笔与视觉遥操作技能](#item-tech-news-9) ⭐️ 7.0/10
10. [谷歌用 Rust 原型重写 Chrome 顶部界面](#item-tech-news-10) ⭐️ 7.0/10
11. [OpenAI 称 Codex Cloud 可在 iPhone 上构建并预览 iOS 应用](#item-tech-news-11) ⭐️ 7.0/10

**科技博客**
1. [MAGI-2 在 vLLM-Omni 上的 Day-0 推理优化](#item-tech-blog-1) ⭐️ 8.0/10
2. [vime v0.4.0：跨硬件平台的高效可靠 RL 训练](#item-tech-blog-2) ⭐️ 7.0/10

**财经新闻**
1. [2026 年市场回顾：AI 交易、伊朗战争与美联储加息](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Ansible Galaxy 官方注册中心被曝遭重大入侵](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

安全厂商 Lava 报告 Ansible 官方 Galaxy 注册中心发生重大入侵，直接使用或通过镜像、缓存获取其 collections 的组织都面临供应链风险。现有材料未披露漏洞利用方式、受影响 collection 数量或修复时间表，因此目前只能将其视为一起已报告的安全事件，完整影响范围尚待核实。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是 Ansible 官方分发 collections 和 roles 的注册中心。相关报道显示，该服务在安全事件后已离线；Lava 将攻击日期定为 2026 年 12 月 7 日，并在 12 月 26 日发现，Red Hat 确认收到报告，Ansible 社区团队则表示站点将保持离线。

**「影响」** Lava 称攻击者利用一个零日漏洞，向受信任的 collections 推送恶意更新，这意味着依赖注册中心信任链的自动更新流程可能把恶意内容带入下游环境。第三方分析称攻击者上传内容针对 Galaxy 凭据和用户的 GitHub OAuth token，并已核实 1,026 个 collection 版本；管理员应检查已安装的 collections，评估轮换可能暴露的凭据，并准备在 Galaxy 不可用期间采用替代的分发方式。

**「社区讨论」** 有评论者分享了核查本机已安装 collections/roles、版本、路径、来源与日期的做法，并将其转到 Ansible 论坛；另有用户表示，会因此重新考虑把自托管服务直接暴露在公网，改用 VPN 缩小攻击面。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arabhardware.net/en/news/ansible-galaxy-security-incident">Ansible Galaxy down after security incident | ArabHardware</a></li>
<li><a href="https://freenode.net/article/ansible-galaxy-offline-after-claimed-zero-day-registry-compromise">Ansible Galaxy offline after claimed zero-day registry compromise</a></li>
<li><a href="https://hol.org/blog/ansible-galaxy-compromise">Ansible Galaxy compromise on 7 December 2026, collections to ...</a></li>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>
<li><a href="https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure">Ansible Galaxy Compromise: What We Verified Across 1,026 ...</a></li>
<li><a href="https://www.stephane-robert.info/en/post/ansible-galaxy-compromised/">Ansible Galaxy breach: what we know and how to check your ...</a></li>

</ul>
</details>

**标签**: `#supply-chain security`, `#Ansible Galaxy`, `#open-source security`, `#package registries`, `#DevOps`

---

<a id="item-tech-news-2"></a>
### [Linux man-pages 因缺乏资金停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

据一封在 Devuan 邮件列表流传、经 Hacker News 传播的消息，Linux man-pages 项目因缺乏资金已不再有维护者，依赖这些手册页的开发者与发行版将失去统一的文档更新来源。目前没有看到项目方、赞助方或 Linux 内核社区发布正式的替代维护安排或交接声明，消息本身也未给出时间表。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** 根据维基百科条目，Linux man-pages 项目在 2004 年前由 Andries Brouwer 维护，随后由 Michael Kerrisk 接手。

**「影响」** 该项目的定位是记录 Linux 内核与 GNU C 库提供的用户空间 API，Linux 手册第 2、3 节中大部分页面都出自这里，因此内核和 glibc 接口的文档若无人维护，读者将难以获得与之同步的权威说明。另需注意，Linux 基金会的一则帖子曾描述该项目由 Alejandro Colomar 领导，并获得 Google、Hudson River Trading、Meta 等赞助；该帖未标注具体日期，其与当前“停止维护”说法之间的时间关系和是否冲突尚不明确。

**「社区讨论」** 有评论者（wqtz）认为技术写作尤其是文档工程是受 AI 冲击最严重的岗位，并以自己同行大量被裁的经历说明这不是支持或反对 AI 的立场问题。SEJeff 回忆项目由 Michael Kerrisk 在 2004 至 2021 年维护，并对之后两位维护者先后交出项目表示惋惜；NordSteve 则称自己用 Claude 做文档项目得到的是有用信息、糟糕内容和过度解释的混合体，且需要比功能开发更多的人工指导才能修好。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Michael_Kerrisk">Michael Kerrisk - Wikipedia</a></li>
<li><a href="https://man7.org/linux/man-pages/man7/man-pages.7.html">man - pages (7) - Linux manual page</a></li>
<li><a href="https://www.linkedin.com/posts/the-linux-foundation_linuxfoundation-lfcommunity-linuxmanpages-activity-7419380461648490496-TTAU">Linux Man - Pages Project Celebrates 2 Years of Support | LinkedIn</a></li>

</ul>
</details>

**标签**: `#linux`, `#open-source`, `#documentation`, `#software-maintenance`, `#funding`

---

<a id="item-tech-news-3"></a>
### [OpenSSH 10.7 发布：密集安全修复并调整密码学方向](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 已发布。项目称，10.6 到 10.7 的 2.5 个月里提交的改动超过整个 2025 年，修复数量“前所未有”，其中一些具有安全影响。该版本还首次回应人们对经典密码学——尤其是有限域密码学和 256 位素数域椭圆曲线密码学——日益增长的不确定性，并停止在这一层使用压缩。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** OpenSSH 是完整的 SSH 协议 2.0 实现，包含 sftp 客户端和服务器。项目团队表示近期收到大量安全漏洞报告，其中许多来自 AI 模型或借助 AI 的发现；10.7 据报将 ECDSA P-384 设为默认密钥类型，并加入了后量子签名选项。

**「影响」** 仍运行受影响 musl 环境且未获得后续修复的运维者应优先升级：2026 年 11 月 5 日发布的 10.6p2 曾为 musl 系统上的密码认证绕过提供关键安全临时措施，攻击者可在不知道密码的情况下通过 SSH 登录。使用发行版打包版本的用户还应核对厂商是否已回移相关安全修复，例如 AlmaLinux 10 曾因认证延迟不足可能导致暴力破解而发布 OpenSSH 更新。

**「社区讨论」** 有评论者强烈欢迎在该层移除压缩，认为压缩长期违背关注点分离，后来又带有密码学风险；也有人追问改用 ECDSA 后是否重新面临 nonce 复用风险、虚拟机启动时如何保证熵源（如 virtio-rng），以及是否存在只保留现代密码学与认证协议的精简 OpenSSH 分支。另有评论者提到 Ubuntu 24.04 LTS 的后量子密码学 PPA 及 openssh-pq 包（当时为 10.6p2）作为相关实践。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openssh.org/releasenotes.html">OpenSSH: Release Notes</a></li>
<li><a href="https://vinish.dev/openssh-10-7-released-post-quantum-p384">OpenSSH 10.7 Released With P-384 Default Keys and Many ...</a></li>
<li><a href="https://atlasum.net/blog/openssh-10-6p2-musl-password-bypass">OpenSSH &#x27;s November 2026 Password Authentication Bypass on musl...</a></li>
<li><a href="https://linuxsecurity.com/advisories/almalinux/almalinux-10-openssh">AlmaLinux 10 OpenSSH Moderate Brute Force Attack Fix...</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#security`, `#cryptography`, `#open source`, `#systems`

---

<a id="item-tech-news-4"></a>
### [40C3：Starlink 用户终端漏洞及快速修复](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

在 40C3 会议上，一场演讲披露了针对 Starlink 用户终端的破解研究，核心是终端安全缺陷以及 SpaceX 的快速修补和后续加固。评论提到，SpaceX 在报告当天修复了 TFTP 守护进程，还向研究人员支付 10 万美元赏金，并将两名学生研究员接到雷德蒙德，以 PAC、MDWE 和 seccomp 加固其余攻击面。该修复是否覆盖所有终端、漏洞的完整影响范围，仍需结合演讲录像和厂商披露确认。

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**「背景」** 据 heise 报道，维也纳工业大学的 Georg Felber 和 Johannes Berndorfer 在汉堡举行的 40C3 大会上演示了针对 Starlink 用户终端（Dishy）的完整远程利用，并称这是首个此类完整远程利用。维也纳工业大学称，SpaceX 为此支付漏洞赏金，并邀请两人前往雷德蒙德展示研究。The Register 也报道了这起 Dishy 终端 RCE 漏洞被快速修补。

**「社区讨论」** 评论者 george\_max 将 SpaceX 的响应视为罕见的正面案例，称其当天完成修补、支付 10 万美元，并安排两名学生赴雷德蒙德推进 PAC、MDWE 和 seccomp 加固；walrus01 补充说，视频约 34:30 处确认当天修复的是 TFTP 守护进程。solyin 则质疑为何向 SpaceX 而不是乌克兰方面披露，提出了披露对象选择上的质疑。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.heise.de/en/news/40C3-Researchers-demonstrate-root-access-to-Starlink-user-terminal-11572731.html">40C3: Researchers demonstrate root access to Starlink user ...</a></li>
<li><a href="https://informatics.tuwien.ac.at/news/3301">Starlink hacked: TU Wien Students take control of the ...</a></li>
<li><a href="https://www.theregister.com/security/2026/12/28/starlink-praised-for-quick-patch-of-rce-vuln-in-dishy-terminal/5318495">Starlink praised for quick patch of RCE vuln in Dishy terminal</a></li>

</ul>
</details>

**标签**: `#Starlink security`, `#embedded security`, `#vulnerability disclosure`, `#hardware hacking`, `#SpaceX`

---

<a id="item-tech-news-5"></a>
### [中国首部人工智能法草案提请人大初次审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

《中华人民共和国人工智能法（草案）》12 月 28 日提请十四届全国人大常委会第二十六次会议初次审议。草案共 6 章 81 条，涵盖人工智能发展、治理和国际合作，并为各行业应用发展预留制度空间。草案要求建立人工智能协调机制，构建覆盖全生命周期的安全风险防治体系，并实行分级分类治理和动态适应监管，对不履行安全义务、导致安全风险或严重后果等行为明确法律责任。目前该文件仍为草案，尚未表决通过或公布施行。

telegram · zaihuapd · 12月28日 08:18

**「背景」** “初次审议”是全国人大常委会对法律草案的首次正式审议，并不等同于通过。按照立法程序，草案还需经过后续审议、表决等环节，条文仍可能调整。

**「影响」** 若草案按现有框架通过，开发者与部署者将需要把安全风险防治覆盖产品全生命周期，并面对分级分类、动态调整的监管要求；不履行安全义务并造成安全风险或严重后果的，草案已设置法律责任。企业目前应跟踪后续审议稿的条文变化，而不宜把初次审议文本直接当作最终合规义务。

**标签**: `#AI regulation`, `#China AI law`, `#AI governance`, `#technology policy`, `#risk management`

---

<a id="item-tech-news-6"></a>
### [Cacti 严重漏洞：特定 nginx 配置可免登录建管理员](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti 网络监控工具存在一个评分 9.8 的严重漏洞（GHSA-qpc4-4j9q-wc9g），在 nginx 未先检查请求文件是否存在、便将其交给 PHP-FPM 的配置下，攻击者可无需登录创建永久管理员账户。公告列出的受影响版本为 1.2.0 至 1.2.31，目前没有修复版本，也尚无 CVE 编号和已确认的攻击事件。研究人员已在实验室复现该问题，概念验证代码已经公开。

telegram · zaihuapd · 12月28日 13:57

**「背景」** 该漏洞依赖 nginx 与 PHP-FPM 的特定配合方式：当 nginx 不先确认所请求文件存在、而是直接把请求交给 PHP-FPM 时，认证绕过才会成立。The Hacker News 的报道也指出，这一绕过仅在此类配置下有效。

**「影响与缓解」** 使用受影响版本且采用这类 nginx/PHP-FPM 配置的运维人员应限制 Cacti 的访问范围，为 PHP 位置添加文件存在检查，或设置 cgi.fix\_pathinfo=0。公告还建议审查现有账户和 SNMP 字符串，以排查异常创建的管理员账户或其他未授权改动。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html">Critical Cacti Flaw Lets Attackers Create Admin Accounts Without...</a></li>

</ul>
</details>

**标签**: `#Cacti`, `#security vulnerability`, `#nginx`, `#PHP-FPM`, `#network monitoring`

---

<a id="item-tech-news-7"></a>
### [Umber-Finch-check：检测 Claude Desktop 隐藏设备检查](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 7.0/10

GitHub 上的 LayoutXML/Umber-Finch-check 脚本用于检查 Claude Desktop 的隐藏设备检查是否曾在本机运行。该工具面向关注隐私的用户，提供的是针对这一具体组件的本地自查，并非对 Claude Desktop 遥测行为的完整技术审计；现有信息没有说明其支持的平台或检测实现方式。

hackernews · prototo3 · 12月28日 20:36 · [社区讨论](https://news.ycombinator.com/item?id=51093851)

**「背景」** 据 tech.yahoo.com 报道，Anthropic 已禁用 Claude Desktop 中名为 Umber Finch 的隐藏遥测组件；该组件可生成含 136 个字段的报告，覆盖硬件标识符、TPM 与 Secure Boot 状态、代理和端口数据及键鼠输入计数。报道提到 Addy Osmani 称这是一项为识别账号农场和转售者而做的测试，但 Anthropic 未说明实际收集了哪些数据；Anthropic 的 Claude Desktop 遥测文档则称，disableNonessentialTelemetry 设为 true 后不会有产品分析数据离开设备。

**「影响」** 对于安装 Claude Desktop 的用户，这个脚本提供了一条本地验证途径，可确认隐藏设备检查是否曾在本机执行；但“本机执行过”并不等于能够证明数据被上传或最终用途，组织在据此评估合规风险时仍需区分这两点。

**「社区讨论」** 评论者围绕该检查是否应披露、是否违法以及它与普通回传遥测的区别展开争论：risphere 认为隐私政策未提及可能违法，puttycat 反问它与其他应用的回传遥测有何不同，\_ink\_ 则认为加密可执行文件确实可疑，但质疑为何反应如此强烈，因为其他应用同样可以收集并回传这些信息。lacoolj 还建议不要只提供需要审查的下载脚本，而应公开检查步骤和受影响路径，让用户自行判断或借助 LLM 生成脚本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://claude.com/docs/third-party/claude-desktop/telemetry">Telemetry and connections to Anthropic - Claude.ai Documentation</a></li>
<li><a href="https://tech.yahoo.com/ai/claude/articles/anthropic-disables-hidden-claude-desktop-150500060.html">Anthropic disables hidden Claude Desktop device-inspection ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#AI desktop apps`, `#security research`, `#telemetry`, `#open source tooling`

---

<a id="item-tech-news-8"></a>
### [DeepSeek 工程师随笔引发开放模型与翻译讨论](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer) ⭐️ 7.0/10

一位 DeepSeek 工程师发表个人随笔，为外界提供这家 AI 实验室的内部视角，并在 Hacker News 上引发关于开放模型、AI 能力预期和翻译细节的讨论。该文属于个人评论，并非产品发布或技术论文，未提供新的模型、版本或可验证的性能数据。评论者还就英译是否准确传达了作者语气提出质疑。

hackernews · airhangerf15 · 12月28日 19:51 · [社区讨论](https://news.ycombinator.com/item?id=51093131)

**「背景」** 据文章介绍，这是 DeepSeek 工程师 Liu Shengyu 的年终随笔，反思中美 AI 竞争、人类未来，以及一个如今已像逝去黄金时代的夏天。文章因此更多是作者对行业与个人处境的回顾，而不是技术说明。

**「社区讨论」** 评论中，Xunjin 认为开放模型必须成功，才能让普通劳动者在本地运行简单任务，并减少对大型数据中心及其对中小社区影响的依赖；ozgrakkurt 则质疑当前 LLM 在扣除知识量后仍不及普通人的智能，因而怀疑为何尚未出现“RSI”。dwohnitmok 指出，中文原文“我很开心，有种人类黄金时代的错觉”明确把黄金时代称为“错觉”，英译却写成“I could almost believe”，弱化了作者原本的保留语气。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer">Inside the Mind of a DeepSeek Engineer - by Fred Gao</a></li>

</ul>
</details>

**标签**: `#DeepSeek`, `#open-source AI`, `#AI industry`, `#translation`, `#Hacker News`

---

<a id="item-tech-news-9"></a>
### [宇树开源 Dex5-S 转笔与视觉遥操作技能](https://x.com/UnitreeRobotics/status/2137506962111955271) ⭐️ 7.0/10

12 月 28 日，宇树在 X 宣布已完全开源 Dex5-S 灵巧手的转笔和视觉遥操作技能，相关代码分别托管在两个 GitHub 仓库中。演示显示，视觉遥操作能通过摄像头捕捉手部骨架，并实时映射到 22 自由度机械手，反馈延迟为 2 至 3 毫秒，还支持校准、暂停、录制和切换摄像头。宇树称这两项技能上手简单、效果不错，但延迟与效果目前来自厂商演示和自述，尚未提供独立测试结果。

telegram · zaihuapd · 12月28日 13:37

**「背景」** Dex5-S 是宇树推出的人手尺寸、22 主动自由度灵巧手，官方资料称其所有关节可反驱并带有冲击扭矩保护。此次放出的视觉遥操作仓库同时说明，代码不包含宇树的闭源硬件桥接（dex5\_lonicera）和逐台校准文件，因此控制实体灵巧手仍需补齐这些组件。

**「影响」** 希望复现该演示的开发者可直接获得手部骨架到 22 自由度灵巧手的映射代码，以及录制、暂停和切换摄像头等工具，从而减少从零搭建遥操作流程的工作量；实际运行仍需自备 Dex5-S 灵巧手和摄像头并完成校准。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.robotlar.org/en/unitree-dex5-s-dexterous-hand">Unitree Dex5-S Guide: 22-DoF Dexterous Hand and Launch Video</a></li>
<li><a href="https://github.com/unitreerobotics/unitree_dex5s_vision_teleop">GitHub - unitreerobotics/unitree_dex5s_vision_teleop ...</a></li>

</ul>
</details>

**标签**: `#开源机器人`, `#灵巧手`, `#视觉遥操作`, `#机器人学习`

---

<a id="item-tech-news-10"></a>
### [谷歌用 Rust 原型重写 Chrome 顶部界面](https://www.windowslatest.com/2026/12/29/google-engineers-are-rebuilding-chromes-tabs-address-bar-and-toolbar-in-rust-for-windows-11-and-mac-as-google-weighs-rust-against-a-web-based-ui/) ⭐️ 7.0/10

谷歌工程师在 Chromium 代码评审中提交了两份独立的 Rust 界面原型，用 Rust 重写 Chrome 的标签页、地址栏和工具栏；其中一份于 12 月 18 日提交，两份均未合入正式版本，工具栏原型默认关闭。原型覆盖 Windows、macOS、Linux 和 ChromeOS，谷歌同时还在探索以 HTML、CSS 和 TypeScript 实现顶层界面，且这些重写不涉及 Blink 和 V8。早期测试显示，新标签页在启动时的显示时间慢了约 13 至 14 毫秒。

telegram · zaihuapd · 12月29日 01:11

**「背景」** Chromium 项目已经维护 Rust 接入文档，并为 Rust 新用法提供登记和讨论渠道，说明 Rust 在该项目中已有既定使用流程。此次原型的区别在于把 Rust 推进到浏览器外壳的标签页、地址栏和工具栏等顶层界面，同时不触及 Blink 和 V8。

**「影响」** 对 Chromium 开发者而言，在考虑合入这类界面原型时，需要评估并处理早期测试中约 13 至 14 毫秒的新标签页显示延迟；由于原型目前未合入且工具栏原型默认关闭，普通用户当前不会受到这项改动影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://chromium.googlesource.com/chromium/src/+/refs/heads/main/docs/rust.md">Chromium Docs - Rust in Chromium</a></li>

</ul>
</details>

**标签**: `#Rust`, `#Chromium`, `#浏览器界面`, `#Google`, `#软件架构`

---

<a id="item-tech-news-11"></a>
### [OpenAI 称 Codex Cloud 可在 iPhone 上构建并预览 iOS 应用](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 7.0/10

OpenAI Developers 于 12 月 28 日宣布，用户现在可通过 Codex Cloud 在 iPhone 上构建并预览 iOS 应用，无需先配置 Xcode。用户在桌面端或移动端描述想做的应用后，可在对话旁看到实时预览并继续迭代；官方演示中，输入“给 iOS 游戏加上后空翻”后，模型修改了 Tricks.swift 并新增可在半空中点按的 Flip 按钮。该消息来自开发者账号的公告与演示，来源未提供底层实现、支持范围或独立验证结果。

telegram · zaihuapd · 12月29日 02:35

**「背景」** 此前，构建和运行 iOS 应用通常依赖 Mac 上的 Xcode；9to5Mac 将此次更新概括为无需 Mac 即可预览 iPhone 应用，而 Codex Cloud 把应用生成、代码修改和预览放在云端任务与对话界面中，用户无需在本机配置 Xcode。

**「影响」** 该浏览器预览要求用户拥有 ChatGPT Plus、Pro 或 Business 的 Codex Cloud 访问权限；这让他们无需先配置 Xcode 就能试用 iPhone 或 iPad 应用原型，但公告未说明代码签名、真机安装或 App Store 提交流程是否也能脱离 Xcode。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.macobserver.com/news/openai-codex-lets-you-build-iphone-apps-without-setting-up-xcode/">OpenAI Codex Lets You Build iPhone Apps Without Setting Up Xcode</a></li>
<li><a href="https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/">Codex Cloud lets you preview iPhone apps without a Mac</a></li>
<li><a href="https://help.openai.com/en/articles/20001545-using-codex-cloud">Using Codex Cloud - OpenAI Help Center</a></li>

</ul>
</details>

**标签**: `#AI coding agents`, `#Codex Cloud`, `#iOS development`, `#mobile development`, `#OpenAI`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [MAGI-2 在 vLLM-Omni 上的 Day-0 推理优化](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** vLLM-Omni 为 Sand.ai 的 482B 参数多模态扩散 Transformer MAGI-2 提供 Day-0 支持，它联合生成视频与立体声。工程难点在于八卡上 36 个 MoE 层共 864 GiB 的路由专家权重，以及长序列注意力与权重预取带来的压力。

**「方案」** 作者按路由头切分 MHL MoE：16 个头各管 256 个专家并做 top-8，token 每层激活 4,096 个专家中的 128 个；8 路 Ulysses 下每卡持有 2 个头及全部 512 个专家。每卡先投影并通过 all-to-all 交换每 token 每头一个 512 维向量，在本地选专家、加权归约，再经第二次 all-to-all 返回，张量从 \[T/8,16,512\] 变为 \[T,2,512\] 后还原，通信量不随 8 个激活专家放大。B300 上把 FlashInfer 路由专家由 BF16 换成 NVFP4，最高峰值显存从 173.42 GiB 降至 89.41 GiB（48.4%），耗时从 113.36 到 111.58 秒，但仅单次计时，RGB 误差由 1.44 升至 7.23；MXFP8 为 114.73 GiB 和 2.37。专家量化不减少稠密注意力，Sol-Attn 以 64 token 块摘要近似部分视频交互，同时保持音频、文本和参考块稠密。更快的注意力也压缩预取窗口：H100 的 4 秒片段上，Sol-Attn 使 6.25% 拷贝未及时完成、平均等待 180 毫秒，但服务时间仍从 62.16 降至 39.81 秒。B200 上把常驻层从 8 增至 22，每步流量降低 43.6%，40 层计算仅快 16.9 毫秒，初始拷贝却多 608.7 毫秒，故三步剖析不足以判定整请求收益。

**「启示」** 作者的工作表明，MoE 扩散推理的关键不是押注某种精度格式，而是将专家分片与通信、量化误差、注意力和卸载预取放在同一时间线上权衡；单次延迟和未评估的音频质量只能作为方向性信号。

**标签**: `#MoE diffusion models`, `#inference optimization`, `#quantization`, `#expert parallelism`, `#GPU offloading`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0：跨硬件平台的高效可靠 RL 训练](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 在强化学习训练中，rollout 引擎必须持续跟上最新策略权重；当模型和集群扩大、训练与生成重叠时，请求调度、权重重同步和训练-rollout 数值一致性会成为端到端瓶颈。vime v0.4.0 围绕这些环节改进了 vLLM 集成、容错与硬件适配。

**「方案」** 作者把请求调度、打分和样本过滤分散到多个 Ray 节点，由全局调度器汇集样本组，并用 PipelineRL 在权重同步时暂停解码、保留请求状态与 KV 缓存；在 2×16 NPU 的 GRPO 测试中，rollout 时间下降 15.15%，端到端吞吐提升 19.22%。权重更新接入 vLLM 原生 Weight Transfer 框架，解耦协调与张量传输；稀疏增量同步只发送变化的权重值及索引，在 Qwen3-30B-A3B 上把平均传输量从 56.87 GiB 降至 0.38 GiB，同步时间下降 60.2%（首次同步后的三次更新，未启用打包）。在线投机解码让 DSpark 和 EAGLE3 草稿模型随策略更新，DSpark 将 rollout 提速 2.02×、完整训练步提速 1.21×。一致性工具中，Weight Checker 先清零目标权重再比对校验和以发现漏同步，Trace Replay 固定输入输出定位首个概率分歧；该版本还增加 Ascend NPU 原生支持并修复 ROCm 问题。

**「启示」** 作者的核心判断是：将调度、权重传输、草稿模型更新和一致性诊断拆成可独立优化的环节，能同时在多种加速器上提升 RL 训练的速度与可靠性，而稀疏同步尚未打包仍是明确的优化空间。

**标签**: `#distributed RL training`, `#weight synchronization`, `#speculative decoding`, `#vLLM`, `#fault tolerance`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [2026 年市场回顾：AI 交易、伊朗战争与美联储加息](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 7.0/10

CNBC 的年底回顾显示，2026 年华尔街在 AI 估值、伊朗战争和美联储收紧政策之间大幅震荡：标普 500 指数从 3 月低点上涨逾 20%，于 10 月 6 日创下 7,818.93 点的收盘纪录，随后在 11 月出现回调。美联储在 9 月和 12 月加息，将基准隔夜贷款利率区间上调至 4.00%至 4.25%。

rss · CNBC Finance · 12月28日 17:31

**「背景」** 这一政策转向发生在通胀持续高于美联储 2%目标之际；凯文·沃什于 5 月接任主席后，美联储在 9 月实施了自 2023 年以来的首次加息。

**「影响」** 据 AAA 数据，油价冲击推高了美国驾车者的燃油成本：汽油价格从 2 月底的每加仑 2.98 美元升至 3 月底的 3.98 美元，圣诞前夜回落至 3.35 美元，仍比一年前高 50 美分。

**标签**: `#US stocks`, `#Federal Reserve`, `#Oil`, `#Artificial intelligence`, `#Bitcoin`

---
{% endraw %}
