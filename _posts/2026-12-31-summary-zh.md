---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

{% raw %}
> 从 51 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [Ladybird 发布 Windows Alpha 版](#item-tech-news-1) ⭐️ 8.0/10
2. [美五机构呼吁加速后量子迁移，NIST 设 2027 年禁用期限](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenBMB/VoxCPM2：无分词器多语言 TTS](#item-tech-news-3) ⭐️ 7.0/10
4. [nv-uefi-unlocker：声称解锁 NVIDIA GPU 计算单元的 UEFI 工具](#item-tech-news-4) ⭐️ 7.0/10
5. [NIST 后量子迁移列出 2028 年 RSA/ECC 弃用时限](#item-tech-news-5) ⭐️ 7.0/10
6. [用转义序列指纹识别终端仿真器](#item-tech-news-6) ⭐️ 7.0/10
7. [L2 组合驾驶辅助首个强制性国标 2027 年实施](#item-tech-news-7) ⭐️ 7.0/10

**财经新闻**
1. [美联储会议纪要：官员预计还需进一步加息，部分人愿考虑 50 个基点](#item-finance-news-1) ⭐️ 9.0/10
2. [市场监管总局出台外卖补贴“十条”，禁止平台强制商家骑手分摊补贴成本](#item-finance-news-2) ⭐️ 8.0/10
3. [工信部、市场监管总局现场督导车企与电池企业账期管理](#item-finance-news-3) ⭐️ 7.0/10
4. [报道：三星向苹果提出约 30%的移动 DRAM 涨价](#item-finance-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Ladybird 发布 Windows Alpha 版](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

Ladybird 宣布其 Windows 平台的 alpha 版本现已可供下载，从而为这个独立开源浏览器引擎新增了一个桌面平台。该构建属于早期测试版本，而非稳定版，官方也未给出功能冻结或正式版时间表。此前该引擎主要面向 macOS 和 Linux。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 由非营利组织 Ladybird Browser Initiative 专用开发，完全依靠捐赠运营，赞助方包括 Cloudflare、FUTO、Shopify、Proton 和 37signals。Ladybird 官网显示，Windows alpha 与现有的 macOS、Linux 构建并列提供，起始版本为 2026.53.0，官方称原本计划更晚才推出 Windows 版本。

**「社区讨论」** 有评论者认为，Ladybird 是首个真正适合嵌入的非 Chromium 引擎，理由是性能好、运行时小、API 易用且许可证合适，并预计会出现类似 Electron/Tauri 的项目；另有用户在 macOS 上测得，重度 canvas 站点和 WebAssembly 音频应用比 Chrome 略慢，后者的延迟约多 50–100 毫秒。一名用户列出其内存观察：空白启动约 112MB，打开 google.com 约 204MB，播放 YouTube 视频约 570MB，打开五六个繁重站点约 1.5GB，关闭后回落至约 180MB，并称浏览器速度较快；另一位用户则表示，这是其首次启动后未立即发出外连请求的浏览器，并发现 Firefox 签名的 uBlock Origin xpi 可正常安装。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Ladybird_%28web_browser%29">Ladybird (web browser ) - Wikipedia</a></li>
<li><a href="https://ladybird.org/posts/windows-alpha/">Ladybird is now available for Windows - Ladybird</a></li>

</ul>
</details>

**标签**: `#Ladybird`, `#web-browsers`, `#open-source`, `#web-engines`, `#windows`

---

<a id="item-tech-news-2"></a>
### [美五机构呼吁加速后量子迁移，NIST 设 2027 年禁用期限](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

美国国家安全局等五家机构于 12 月 30 日发布联合声明，呼吁加速向后量子密码迁移；NIST 同日更新指南，将小于 384 位的椭圆曲线算法（包括 P-256、Ed25519 等）列为已弃用，并于 2027 年 12 月 31 日后禁用。声明点名 DSA、已弃用的 Diffie-Hellman 组和配对密码为最脆弱、需立即缓解的类别。指南还提出，RSA 等算法将在 2028 年底后弃用，并拟于 2032 年底后全面禁用；这些日期来自指南和联合声明，而非已生效法规。

telegram · zaihuapd · 12月31日 01:54

**「背景」** 后量子密码迁移是指用能抵御量子计算机攻击的公钥算法，替换 RSA、椭圆曲线等现有体系。据公开报道，NSA 此前已在 12 月 2 日呼吁国家安全系统运营方立即加速迁移，亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和 Oracle 在数小时内表态支持。

**「影响」** 依赖 P-256、Ed25519 或旧 Diffie-Hellman 组的系统需在 2027 年底前替换相关证书、协议配置和加密库；RSA 使用方则有到 2028 年底弃用、2032 年底全面禁用的过渡窗口。

**「社区讨论」** 评论区的分歧集中在这是否只是旧公告的重复：有人认为新版给出了更具体的算法类别和个别算法，也有人认为内容基本重复、只是语气更急，并推测相关弱点可能已被利用（后者是个人猜测）。另有评论者关注这些时限会如何影响 NIST 800-171/CMMC 2.0 中的 FIPS 加密要求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://conectia.pro/en/blog/nsa-post-quantum-cryptography-advisory-migration">Is RSA Broken? The Panic Is False. The Migration Is Real | Conectia</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#cryptography standards`, `#NIST guidance`, `#security policy`, `#deprecation timeline`

---

<a id="item-tech-news-3"></a>
### [OpenBMB/VoxCPM2：无分词器多语言 TTS](https://github.com/OpenBMB/VoxCPM) ⭐️ 7.0/10

GitHub 日榜条目显示，OpenBMB/VoxCPM 将 VoxCPM2 定位为无需分词器的多语言文本转语音项目，支持语音设计和克隆。项目以 Python 实现，当前总星标 46,821，当日新增 495。该条目未给出模型规模、评测结果、版本发布说明或许可证信息，因此这些能力目前只能视为项目宣称。

github · OpenBMB · 12月31日 03:21

**「背景」** 据其 Hugging Face 演示页面，VoxCPM 是无需音频分词器的多语言 TTS 系列，演示复盖 30 种语言，并展示语音设计、可控克隆和 48 kHz 音频输出 \[tool-2-2\]。项目网站还称，用户可以从简短样本克隆已获许可的参考声音 \[tool-2-3\]。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://speechtext.co/model/voxcpm">VoxCPM 2 Demo — Multilingual Text -to- Speech &amp; Voice Cloning</a></li>
<li><a href="https://voxcpm.app/">VoxCPM 2 — Free Tokenizer - Free TTS , Voice Cloning &amp; Design</a></li>

</ul>
</details>

**标签**: `#text-to-speech`, `#multilingual`, `#voice-cloning`, `#open-source`, `#Python`

---

<a id="item-tech-news-4"></a>
### [nv-uefi-unlocker：声称解锁 NVIDIA GPU 计算单元的 UEFI 工具](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

GitHub 仓库 physicsdolphin/nv-uefi-unlocker 提供一个用 Rust 编写的 UEFI 预驱动工具，面向 Windows、Linux、Hackintosh 及其他 EFI 启动系统，声称可解锁 Resizable BAR、GPC/TPC 等 NVIDIA GPU 功能。项目描述给出的流程为 SEC2 scrubber→FWSEC/WPR2→签名 Booter→通用 falcgen-payload，并称已在多数 RTX 20/30/40 与 GTX 16 系列上验证；仓库目前有 6,121 颗星，单日新增 1,170 颗。随附 Telegram 帖文称，社区实测中 RTX 4050 移动版核心数增加 20% 至 3072，RTX 4080 可解锁至追平 4080 Super，RTX 4090 核心增至 16896；这些结果来自该帖文，尚无独立验证。该工具在 UEFI 阶段修改临时寄存器，无需硬件改卡或刷写 VBIOS，断电即恢复原厂状态，但无法绕过物理熔断、显存规格不变，并需调整安全启动设置，帖文仅建议硬核玩家尝鲜。

github · physicsdolphin · 12月31日 03:21

**「背景」** UEFI 预驱动是在操作系统加载显卡驱动之前执行的固件阶段代码，能在 GPU 驱动接管前修改初始化相关的临时寄存器。NVIDIA 部分计算单元和功能会被软屏蔽，这类工具正是试图在固件早期阶段改变其可见性，而不依赖操作系统内的驱动。

**「影响」** 帖文给出的 RTX 4050 移动版在核心数增加 20% 后跑分提升 13%，实际收益低于核心数增幅；用户不应按核心数等比例预期性能，且显存规格不会随解锁改变。由于解锁仅维持到断电并需要调整安全启动，它更适合可接受临时配置的实验用户，而非依赖固定安全启动状态的生产设备。

**标签**: `#UEFI`, `#NVIDIA GPUs`, `#firmware modification`, `#hardware unlocking`, `#Rust`

---

<a id="item-tech-news-5"></a>
### [NIST 后量子迁移列出 2028 年 RSA/ECC 弃用时限](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 7.0/10

NIST 的“加密算法过渡”项目页面列出了后量子迁移时间表，评论引用的页面文字称 2028 年 12 月 31 日之后 RSA 以及 P-384 及以上曲线的椭圆曲线密码将被弃用。页面在 Hacker News 上的讨论认为，这次变化的重点是要求整体转向后量子算法，而不只是换到更大的曲线，并质疑时间表是否足够激进。讨论还延伸到实际工程问题：普通开发者和用户应如何为 SSH 密钥和 JWT 选择算法。所给材料仅为项目链接和评论，未附 NIST 正式公告全文，具体适用范围和约束仍需查证。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**「背景」** 后量子迁移的背景是，RSA 和椭圆曲线密码保护着大量安全连接、软件更新签名和数字证书，因此替换范围会覆盖现有公钥基础设施。NIST 的过渡页面据此把 RSA 和 P-384 及以上曲线的 ECC 列为 2028 年 12 月 31 日后弃用的算法，并给出高价值联邦系统在 2030 年 12 月 31 日前完成抗量子密钥建立的目标。这些是页面列出的计划性时间表，并非已完成的迁移结果。

**「影响」** 对仍依赖 RSA/ECC 的团队，实际约束是迁移顺序：密钥交换可先切换到混合或后量子方案，而签名迁移更难，且 JWT 必须等所有验证方支持 ML-DSA 后才能改用新签名算法。公开迁移指南因此建议先盘点 TLS、SSH、PKI 和 JWT 依赖，再分阶段实施，避免在弃用期限前一次性切换。

**「社区讨论」** 评论中，有人认为 2028 年弃用期限对快速变化的风险来说仍然太长，也有人猜测页面可能在为 1 月中旬更具体的公告铺路，或暗示 256 位 ECC 遭遇的是经典攻击而非量子攻击。另有用户直接询问应为 SSH 密钥和 JWT 准备哪些算法，显示实际迁移指导仍不清晰。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/crypto-transitions">Cryptographic Algorithm Transitions | CSRC</a></li>
<li><a href="https://rxhill.com/insights/articles/post-quantum-encryption-health-legal-data">Post - quantum encryption for health and legal data | Rx Hill</a></li>
<li><a href="https://terencekok.com/blog/post-quantum-cryptography-why-it-matters-now/">Post - Quantum Cryptography and Why It Matters Now</a></li>
<li><a href="https://dev.to/syed_anzar/post-quantum-cryptography-migration-what-the-december-2026-deadlines-mean-for-your-tls-ssh-and-i8b">Post - Quantum Cryptography Migration : What the... - DEV Community</a></li>
<li><a href="https://cloudrps.com/blog/post-quantum-cryptography-cloud-migration/">Post - Quantum Cryptography : Cloud Migration Guide</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST`, `#cryptography standards`, `#security engineering`, `#software migration`

---

<a id="item-tech-news-6"></a>
### [用转义序列指纹识别终端仿真器](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

一场 CCC 演讲探讨了终端仿真器如何因自动应答精心构造的转义序列而被指纹识别：接收数 KB 查询后，不同实现的响应内容、时序及 Unicode 宽度处理会暴露可区分特征。这对通过终端运行不可信程序的用户以及开发终端相关工具的工程师具有直接意义；演讲还提到字体探测的用例，但现有材料未提供完整演示或代码发布说明。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** 终端程序可以通过标准输出发送查询转义序列（例如请求光标位置），终端仿真器通常会自动回复；不同实现如何计算 Unicode 字符宽度、如何编码回复以及响应多快，都可能成为识别依据。第 40 届混沌通信大会（40C3）的议程将该报告列为 Ryan Castellucci 的演讲。

**「影响」** 对于在 SSH 等远程会话中运行不可信程序的用户，这意味着终端类型和配置可能被服务端程序被动识别；评论者指出，依赖启发式自动探测可能既不可靠，也会带来隐私顾虑，必要时可改为让用户显式说明终端能力。

**「社区讨论」** jquast 报告称，Unicode 宽度测量和光标位置报告（CPR）的自动响应延迟都能用于识别终端；icecheese 则举出 Durdraw 导出 Unicode 艺术 PNG/GIF 时获知字体可提高还原度的实际用例。nuc1e0n 质疑依赖启发式自动探测的可靠性和必要性，认为这近似隐私侵犯，不如直接询问用户；也有评论者询问指纹代码是否会公开。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://streaming.media.ccc.de/40c3/distribute">Live streaming from the 40th Chaos Communication Congress</a></li>

</ul>
</details>

**标签**: `#terminal-emulators`, `#fingerprinting`, `#escape-sequences`, `#privacy`, `#security`

---

<a id="item-tech-news-7"></a>
### [L2 组合驾驶辅助首个强制性国标 2027 年实施](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 7.0/10

市场监管总局 12 月 30 日宣布，《智能网联汽车 组合驾驶辅助系统安全要求》（GB 47955—2026）强制性国家标准将自 2027 年 1 月 1 日起实施，这是我国 L2 级组合驾驶辅助领域的首个强制性国标。标准按功能将组合驾驶辅助分为基础单车道、基础多车道和领航驾驶辅助三类，并对驾驶员状态检测、人机交互作出规定，厘清驾驶员与系统的责任边界。试验场景涵盖施工区域识别与响应、环岛通行等国内典型道路场景，同时提出数据记录要求。

telegram · zaihuapd · 12月30日 13:38

**「背景」** L2 级组合驾驶辅助由系统承担部分转向、加速和制动任务，但驾驶员仍需持续监督并在需要时接管。该标准由工业和信息化部组织制定并归口，市场监管总局（国家标准化管理委员会）发布，属于针对组合驾驶辅助系统的统一强制性安全要求。

**「影响」** 自 2027 年 1 月 1 日起，车企和 ADAS 供应商提供的相关 L2 功能须按三类功能界定，并满足驾驶员状态检测、人机交互、施工区域和环岛等场景测试及数据记录要求，产品定义、驾驶员监控与测试验证方案需据此调整。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://jxt.hubei.gov.cn/bmdt/rdjj/202607/t20260713_5975299.shtml">jxt.hubei.gov.cn/bmdt/rdjj/202607/t20260713_5975299.shtml</a></li>
<li><a href="https://news.qq.com/rain/a/20260701A07LSK00">GB 47955 - 2026 ...</a></li>

</ul>
</details>

**标签**: `#自动驾驶`, `#L2 辅助驾驶`, `#汽车安全`, `#技术标准`, `#中国监管`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美联储会议纪要：官员预计还需进一步加息，部分人愿考虑 50 个基点](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

美联储 12 月 8-9 日会议纪要显示，几乎所有与会官员都认为在基准情形下进一步上调联邦基金利率目标区间可能是合适的，部分官员表示，如果通胀未能令人信服地向 2%回落，加息 50 个基点（而非通常的 25 个基点）也可能变得合适。该次会议一致决定将利率上调 25 个基点至 4%-4.25%区间，点阵图显示 2027 年至少还需加息两次。

rss · CNBC Finance · 12月30日 19:43

**「背景」** 纪要称，通胀已连续近六年高于美联储 2%的目标，官员把通胀的持续性部分归因于数据中心建设所需投入品的需求、能源价格高企和关税转嫁成本，多数与会者认为抗通胀进展“已停滞”，且尽管金融条件自 10 月会议以来有所收紧，仍“未抑制总需求”。

**「影响」** 部分官员指出，要让通胀及时回到 2%，所需的足够紧缩政策立场可能伴随劳动力市场一定程度的走软；同时市场目前高度预期美联储在 1 月 26-27 日的下次会议上再加息 25 个基点，交易员并预计 2027 年晚些时候还会有最后一次加息。

**标签**: `#Federal Reserve`, `#Monetary Policy`, `#Interest Rates`, `#Inflation`, `#FOMC`

---

<a id="item-finance-news-2"></a>
### [市场监管总局出台外卖补贴“十条”，禁止平台强制商家骑手分摊补贴成本](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

市场监管总局 12 月 30 日发布《外卖平台补贴行为规范十条》，规定平台不得强制或变相强制平台内商家参加补贴活动，也不得要求商家或骑手承担补贴成本；平台如开展补贴，须至少提前 7 日公开补贴金额、类型和起止时间等交易规则信息。

telegram · zaihuapd · 12月30日 12:53

**「背景」** 市场监管总局曾在 2026 年 6 月就同一文件公开征求意见，当时指出平台“拼补贴、控流量”导致行业非理性竞争，需加以规范，正式版本在此基础上出台。

**「影响」** 对餐饮商家来说，规范还要求平台开展的补贴不得导致商家以低于成本的价格销售商品，以保护商家参与促销时的定价空间。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://m.21jingji.com/article/20260617/herald/35a8a7aa6ca94241ae41065c909c2303.html">市 场 监 管 总 局 就《 外 卖 平 台 补 贴 行 为 规 范 十 条 》公开征求意见 - 21财经</a></li>
<li><a href="https://www.cls.cn/detail/2577548">外 卖 补 贴 “ 十 条 ”落地 平 台 不得强制 商 家 骑 手 承担 补 贴 成本</a></li>

</ul>
</details>

**标签**: `#China regulation`, `#food delivery platforms`, `#platform economy antitrust`, `#gig workers and riders`, `#competition policy`

---

<a id="item-finance-news-3"></a>
### [工信部、市场监管总局现场督导车企与电池企业账期管理](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

工信部会同市场监管总局近期组织第三方机构专家赴比亚迪、赛力斯、上汽集团、欣旺达、中创新航等企业现场督导调研，核查货款支付方式、管理机制和实际付款周期，督促其落实《保障中小企业款项支付条例》、及时支付供应商账款。工信部表示，下一步将建立监督检查机制，按“企业报送、专班核查、专家评议、公开发布”的思路，常态化开展汽车和动力电池企业账款支付情况调研评估。

telegram · zaihuapd · 12月30日 10:01

**「背景」** 修订后的《保障中小企业款项支付条例》自 2025 年 6 月 1 日起施行，要求大型企业向中小企业支付款项的期限不超过 60 日；条例施行后不久，多家车企即宣布将供应商账期缩短至 60 日以内。

**「影响」** 若督导与后续监测落实到位，为这些整车和电池企业供货的中小企业有望更快收回货款，减少垫资带来的资金压力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20250611A04LGS00">供 应 商 苦“ 账 期 ”久矣！ 广 汽 /比亚迪/吉利等集体宣布缩短至 60 ...</a></li>

</ul>
</details>

**标签**: `#China regulation`, `#supply chain finance`, `#automotive`, `#battery`, `#SME payments`

---

<a id="item-finance-news-4"></a>
### [报道：三星向苹果提出约 30%的移动 DRAM 涨价](https://en.sedaily.com/article/20132686) ⭐️ 7.0/10

据《首尔经济日报》报道，三星已向苹果提出约 30%的移动 DRAM 涨价要求；苹果据悉已接受，但这一消息未获官方确认。报道称，2027 年第一季度移动 DRAM 合约价环比最高或上涨 21%。

telegram · zaihuapd · 12月31日 00:47

**「背景」** 高带宽内存（HBM）和服务器用 DDR5 挤占晶圆产能，令手机等移动设备所需的 DRAM 供应趋紧，而通用 NAND 则出现供应过剩迹象。

**标签**: `#移动DRAM`, `#存储芯片价格`, `#三星电子`, `#苹果`, `#半导体供应链`

---
{% endraw %}
