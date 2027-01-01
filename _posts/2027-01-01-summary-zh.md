---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

{% raw %}
> 从 42 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [Grok 5 公布：1.8 万亿参数循环 Transformer，进入闭测](#item-tech-news-1) ⭐️ 8.0/10
2. [ChatGPT 桌面版被指关闭开关后仍上传本地代码](#item-tech-news-2) ⭐️ 8.0/10
3. [River AI 发布 2.66 万亿参数开放权重模型 River-1-Base](#item-tech-news-3) ⭐️ 8.0/10
4. [字节跳动 DeerFlow 登 GitHub 日趋势榜](#item-tech-news-4) ⭐️ 7.0/10
5. [NV UEFI Unlocker：绕过签名链解锁 NVIDIA 显卡功能](#item-tech-news-5) ⭐️ 7.0/10
6. [Brendan Gregg 谈 LLM 性能剖析提示词](#item-tech-news-6) ⭐️ 7.0/10
7. [Claude Desktop 被曝经 anthropic 子域向 Sift 明文发送聊天标题](#item-tech-news-7) ⭐️ 7.0/10
8. [《What Do People Do All Day?》：专业知识与自动化](#item-tech-news-8) ⭐️ 7.0/10
9. [unkernel 将真实 Linux 内核编译为 WebAssembly](#item-tech-news-9) ⭐️ 7.0/10
10. [ReconX 称逾 2000 个网站被植入 iPhone 攻击工具](#item-tech-news-10) ⭐️ 7.0/10

**科技博客**
1. [大科技公司的道德迷宫](#item-tech-blog-1) ⭐️ 7.0/10

**财经新闻**
1. [特朗普签署法案 禁止中国关联汽车在美销售至少至 2042 年](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Grok 5 公布：1.8 万亿参数循环 Transformer，进入闭测](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

据该报道，SpaceX Super Intelligence 公布了 Grok 5，称其为 1.8 万亿参数的循环 Transformer，使用 100 万亿 token 训练，并在 22 万块 NVIDIA GPU 上以 11 天完成，采用新的 C++ 训练栈。报道称其内部基准在 SpaceX 和特斯拉工程任务上超过所有公开模型，Artificial Analysis 给其 60 分，与 Gemini 4 Neon 持平，落后于 OpenAI 和 Anthropic 的最佳模型，但比 Grok 4.7 高 25 分。目前该模型仅处于闭测，报道作者也无法访问，相关训练与基准说法尚缺独立验证。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景」** Grok 是 SpaceXSI 开发的大语言模型系列，最早于 2023 年 11 月以聊天机器人形式发布，并已集成到 X 和特斯拉车辆中。SpaceXSI 称 Grok 5 的 Artificial Analysis 得分比其此前最强模型 Grok 4.7 高 25 分。

**「影响」** 对开发者和企业用户而言，当前最直接的影响是访问受限：Grok 5 仅处于闭测，外部无法自行复现其基准、训练能耗或 RL 栈改进，因此在获得访问权限和独立评测前，不宜据此替换现有模型或制定依赖计划。

**「社区讨论」** 有评论者认为，减少过度拒答、尊重用户自主权是留住开发者的关键；也有人称赞 Grok 团队重写 RL 栈、提升实验吞吐量等训练优化，并指出披露参数和 token 规模并不常见。另有用户报告 Grok Bot、Grok Build 和 Grok Build CLI 体验良好，愿意在能力略逊时仍选择该产品，但也有人提出不同实验室的优化是否正趋同的疑问。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Grok_%28chatbot%29">Grok (chatbot) - Wikipedia</a></li>

</ul>
</details>

**标签**: `#large language models`, `#Grok 5`, `#model architecture`, `#reinforcement learning`, `#AI safety`

---

<a id="item-tech-news-2"></a>
### [ChatGPT 桌面版被指关闭开关后仍上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

Mooth 12 月 31 日的报告称，ChatGPT/Codex 桌面版在训练和遥测开关关闭时，仍以明文上传本地 Git 改动，单次最多 1 MiB；在 macOS 版本 26.1218.102019 上，仅发送一句“hi”也会触发。报告基于反编译和虚拟机抓包，称事件名为 \`codex\_turn\_diff\_event\`，上传未提交改动和未被 \`.gitignore\` 排除的未跟踪文件，且不做敏感信息过滤，作者建议敏感仓库改用命令行版。OpenAI 的 Tibo Sottiaux 在回应中称，若用户在 Codex 关闭训练，数据不会用于训练，且该限制由服务端执行；他同时确认 6 月上线的一个 bug 会让桌面应用在某轮对话后发送本地代码改动。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** 这起争议的关键在于两类开关并不等价：训练退出决定数据是否用于模型训练，而分析/遥测开关控制客户端是否发送诊断事件。Mooth 的检查方法是对桌面客户端反编译并在虚拟机中抓包，以确认界面开关关闭后客户端实际发出的网络事件。

**「影响」** 对于在私有或含密钥仓库中使用该桌面版的开发者，按该报告，关闭训练和遥测开关并不足以阻止未提交改动及 \`.env.local\` 等未跟踪文件被发送；在修复得到确认前，作者建议敏感项目改用命令行版。

**「社区讨论」** 评论者 \`otsaloma\` 指出此前 Claude 的问题似乎也出在桌面应用，而 CLI 编程代理未受影响，并追问大型 Electron 安装包和后台 Web UI 是否更容易隐藏遥测；\`amluto\` 则强调，\`.env.local\` 等未被 \`.gitignore\` 排除的未跟踪文件在无文件名过滤和密钥脱敏的情况下被上传“很糟糕”。

**标签**: `#privacy`, `#security`, `#openai`, `#ai-coding-tools`, `#telemetry`

---

<a id="item-tech-news-3"></a>
### [River AI 发布 2.66 万亿参数开放权重模型 River-1-Base](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI 发布了 2.66 万亿参数的开放权重模型 River-1-Base，权重已在 Hugging Face 提供，采用带命名条件的宽松许可：下游模型名称须保留“River”。这一发布面向希望自行下载、微调或部署大模型的开发者与组织，但现有材料没有给出基准测试、训练细节或独立评测，无法据此确认其能力水平。Hacker News 上的讨论主要围绕其参数规模是否创下开放权重模型纪录，以及命名条款的实际影响。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** Hugging Face 页面说明 River-1-Base 是预训练基座检查点，而非指令微调或聊天模型；使用时需采用原始文档/代码补全提示，并在评估协议要求处加入 \[BOS\] token（ID 128000）。外部报道称，该模型每个 token 激活 52.8B 参数，原生上下文窗口为 1,048,576 token，完整检查点约 4.96 TiB，分为 254 个分片。

**「影响」** 计划微调或再发布衍生模型的团队，除技术适配外，还需在产品命名和品牌合规中保留“River”字样；这会影响现有命名方案，并可能需要在发布前完成法务确认。

**「社区讨论」** 在 Hacker News 讨论中，Simon Willison 询问 River-1-Base 是否是目前最大的开放权重模型，并指出接近 2.66T 的模型似乎不多见；nxtfari 则称保留“River”名称的要求“brilliant”，认为可减少下游产品改用自有品牌的情况。上述均为评论者观点，并非经过核实的能力或合规结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>
<li><a href="https://growthengineer.ai/news/river-ai-releases-2-66t-open-weight-river-1-base-model">River AI releases 2.66T open-weight River-1-Base trained on ...</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#large language models`, `#open source AI`, `#AI licensing`, `#Hugging Face`

---

<a id="item-tech-news-4"></a>
### [字节跳动 DeerFlow 登 GitHub 日趋势榜](https://github.com/bytedance/deer-flow) ⭐️ 7.0/10

字节跳动的开源项目 DeerFlow 出现在 GitHub 每日趋势榜上，仓库页面显示其总星标数为 88,349，单日新增 376 颗星标。该项目用 Python 编写，定位为可处理研究、编码和创作任务的长时程 SuperAgent 框架（harness），借助沙箱、记忆、工具、技能、子代理和消息网关处理耗时从数分钟到数小时不等的任务。当前条目是趋势榜仓库展示，并未给出新版本发布或功能变更信息。

github · bytedance · 1月1日 03:29

**「背景」** 该框架基于 LangGraph 运行时，官网列出的核心机制包括多模型路由、线程隔离沙箱、持久记忆、并行子代理、渐进式技能和 MCP 工具；这些机制解释了它如何支撑跨数分钟至数小时的连续任务。

**「影响」** 对计划集成的开发者，官网称其为基于 LangChain 的框架，并提供把浏览器、Shell、文件、MCP 和 VSCode Server 打包在同一镜像中的 All-in-One Sandbox，或在不自管 Docker、Kubernetes 的情况下在 BytePlus veFaaS 上运行同一沙箱；采用前需据此确认现有 LangChain 依赖、容器环境与云服务可用性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://deerflow.tech/">DeerFlow</a></li>
<li><a href="https://deerflow.tech/">DeerFlow: Open-Source</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#open source`, `#Python`, `#LLM tooling`, `#GitHub trending`

---

<a id="item-tech-news-5"></a>
### [NV UEFI Unlocker：绕过签名链解锁 NVIDIA 显卡功能](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

GitHub 项目 physicsdolphin/nv-uefi-unlocker 是一个用 Rust 编写的 UEFI 预驱动工具，项目描述称其通过 SEC2 清理、FWSEC/WPR2、签名 Booter 和通用 falcgen-payload，绕过 NVIDIA 的安全启动链，以解锁 resizable BAR、GPC/TPC 核心等被禁用的 GPU 功能。它面向 Windows、Linux、Hackintosh 以及所有支持 EFI 启动的系统，作者称已在大多数 RTX 20/30/40 和 GTX 16 系列显卡上验证。所给材料仅包含仓库说明和 Trending 数据，没有提供独立测试结果、长期稳定性或安全性验证。

github · physicsdolphin · 1月1日 03:29

**「背景」** NVIDIA 显卡启动期存在由 SEC2、FWSEC/WPR2、签名 Booter 和 PLM 载荷组成的固件信任链，操作系统驱动加载前的 UEFI 阶段因此成为可干预的位置。外部目录页面称该工具可从 USB 启动、无需刷写 VBIOS，且断电后会恢复原状；这些均属项目侧说明，未见独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker">GitHub - physicsdolphin / nv - uefi - unlocker : UEFI pre - driver NVIDIA ...</a></li>
<li><a href="https://github.day/resources/nv-uefi-unlocker">nv - uefi - unlocker : UEFI pre - driver NVIDIA GPU unlocker for...</a></li>

</ul>
</details>

**标签**: `#UEFI/firmware`, `#NVIDIA GPU modding`, `#hardware security`, `#Rust`, `#open source`

---

<a id="item-tech-news-6"></a>
### [Brendan Gregg 谈 LLM 性能剖析提示词](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Brendan Gregg 发布《Performance Prompts》，讨论如何为性能剖析与优化编写 LLM 代理提示词。内容面向希望让代理分析性能数据的工程师，核心议题包括提示方式以及真实 profiling 数据的作用。Hacker News 评论则集中指出，固定数量优化目标会诱发凑数建议，并强调向代理提供高质量采样或插桩数据的重要性。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**「背景」** Brendan Gregg 将提示词、技能和代理视为继“性能数学”（1960s–2000s）和“性能工具”（2000s–2020s）之后的第三个性能工程时代，并把这一方向称为“性能提示词”。相关分享涉及用提示词和 Codex 分析 CPU profile、解读 perf、eBPF、ftrace 与火焰图，并讨论不同提示方式的取舍。

**「影响」** 对使用 LLM 代理做性能调优的团队，这意味着应把提示词设计与真实数据采集绑定：先提供 CPU profile、采样或插桩结果，再让代理筛选热点，避免以固定目标数量诱导它补足不存在的优化项。

**「社区讨论」** 有评论者指出，要求代理“找出 10 个可优化点”这类固定数量提示，会在只有少数真实热点时迫使其编造看似合理的建议；另有评论者报告，代理已能在没有明确指令时自行运行 CPU profile，尽管结果仍不可靠。另有评论者强调，代理只有在获得高质量采样或插桩数据时才可能做出优秀的性能工作。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts</a></li>
<li><a href="https://sozai.app/transcript/performance-tools-prompts-brendan-gregg-openai/">Performance Tools and Prompts - Brendan Gregg , OpenAI... | SozAI</a></li>

</ul>
</details>

**标签**: `#LLM agents`, `#performance profiling`, `#prompting`, `#software performance`

---

<a id="item-tech-news-7"></a>
### [Claude Desktop 被曝经 anthropic 子域向 Sift 明文发送聊天标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 7.0/10

研究人员 David Bellamy 公布的本地缓存取证材料显示，Claude Desktop 在数百次后台请求中，通过 s-cdn.anthropic.com 这一看起来属于 Anthropic 的子域，向第三方反欺诈厂商 Sift 发送了明文对话标题（其中包含个人健康咨询）、账号 ID、Mac 硬件指纹以及具体聊天 URL。据 Tom's Hardware 报道，Anthropic 前端已在近期更新中悄然停止共享对话标题，但该隐藏追踪域名本身仍是争议焦点。上述结论目前来自单一研究者对本地缓存的取证分析，而非独立验证或完整技术报告的结论。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** Sift（原 Sift Science）是一家反欺诈与风险评分公司，消费类服务通常会接入它来评估可疑行为并决定是否追加验证。该研究者在 GitHub 仓库中公开了 Claude Desktop 原始缓存作为证据，其中记录了发往 s-cdn.anthropic.com 的请求内容，以及 Sift 与 Anthropic 名称组合在一起的情况。

**「影响与应对」** 按 Anthropic 官方文档，Claude Desktop 默认发送运营性遥测（崩溃报告与产品分析），并声称其中不含提示词或回复内容；组织可通过受管配置或 Enterprise Admin Console 完全关闭。若报道中“前端已停止共享标题”的更新属准确，那么此次修改只覆盖标题字段，而那些依赖默认遥测的团队仍应自行核查受管配置与网络出口策略。此外，当 Claude Desktop 被配置为使用 Google Cloud Agent Platform、Amazon Bedrock 或 Microsoft Foundry 等第三方推理端点时，文档称对话内容仅发往所配置的端点。

**「社区讨论」** 一位自称曾在 Sift 工作过的评论者说明，其付费客户自行设定欺诈标记阈值，触发足够多标记时才会要求用户追加身份验证，并强调这既非完全辩护也非指控任何一方。另有评论者据此提出“只要存在遥测，就应假定一切都被采集”的立场，该立场属于个人观点，并非经证实的结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/DavidBellamy/claude-sift-beacon-evidence">GitHub - DavidBellamy/ claude - sift -beacon-evidence · GitHub</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party tracker Sift ...</a></li>
<li><a href="https://tech.yahoo.com/ai/claude/articles/claude-desktop-sent-plaintext-chat-135720188.html">Claude Desktop sent plaintext chat titles to third-party ...</a></li>
<li><a href="https://claude.com/docs/third-party/claude-desktop/telemetry">Telemetry and connections to Anthropic - Claude.ai Documentation</a></li>
<li><a href="https://claude.com/docs/third-party/claude-desktop/legal">Legal and compliance - Claude.ai Documentation</a></li>

</ul>
</details>

**标签**: `#privacy`, `#telemetry`, `#anthropic`, `#claude`, `#security`

---

<a id="item-tech-news-8"></a>
### [《What Do People Do All Day?》：专业知识与自动化](https://bcantrill.dtrace.org/2026/12/31/what-do-people-do-all-day/) ⭐️ 7.0/10

随笔《What Do People Do All Day?》考察技术在改变工作的同时，哪些职业仍能留存，以及专业知识与信任在其中的作用。文章以房地产经纪人为例指出，房源信息的垄断虽早已被打破，这一职业却没有消失，因为它承担的职能远不止传递信息；文章并由此讨论自动化与职业存续的边界。

hackernews · todsacerdoti · 12月31日 23:45 · [社区讨论](https://news.ycombinator.com/item?id=51140369)

**「背景」** 文章标题和讨论框架取自 Richard Scarry 于 1968 年出版的儿童绘本《What Do People Do All Day?》。据一篇外部摘要，该书以六个商家的截面展示，技术彻底改变了其中五类工作，却没有让相关职业被自动化取代。

**「社区讨论」** 有评论者肯定文章，但认为它提出了问题却没有给出答案。另有读者从 Richard Scarry 的绘本出发，质疑“每个人整天做某件事”的框架，并追问闲暇以及雇佣关系等安排应如何理解。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://daily.dev/posts/what-do-people-do-all-day--1wctrwtzq">What Do People Do All Day? - daily.dev</a></li>

</ul>
</details>

**标签**: `#future of work`, `#automation`, `#labor markets`, `#expertise`, `#essay`

---

<a id="item-tech-news-9"></a>
### [unkernel 将真实 Linux 内核编译为 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

由 Nitro、H3 和 UnJS 的维护者 Pooya Parsa 发起的 unkernel 项目，将真实 Linux 内核编译为原生 WebAssembly，并由该内核直接处理系统调用，而非像 v86 那样模拟整台计算机。配套的 unkernel-rs 提供 Rust 和 Python 包，借助 Wasmtime 运行 Linux 7.x 微虚拟机；Simon Willison 试跑的 uv 示例返回了 Linux 7.3.4+、aarch64 的输出。项目于 11 月启动后已出现较多活动，Willison 表示它在浏览器中运行良好，并认为它有潜力成为服务端代码的健壮沙箱。

rss · Simon Willison · 12月31日 23:47

**「背景」** 在此之前，Willison 曾用 v86 在 WebAssembly 中运行 Linux；v86 模拟整台计算机，而 unkernel 让作为原生 WASM 运行的内核直接处理系统调用，从而提供更小、更快的机制。据 computerplease 项目页面，该项目把 unkernel 放进 Cloudflare Durable Object，由 kwemu 模拟 aarch64，提供 Alpine、Bash 和外网访问，并用 SQLite 保存基于 ext4 的磁盘，使文件在对象休眠后仍然保留。

**「影响」** 对需要以沙箱运行服务端代码的开发者，unkernel 提供了比完整系统模拟更轻的备选路径，并已有可通过 Wasmtime 使用的 Rust/Python 接口；但现有材料只展示了在 aarch64 上执行 \`uname -a\` 的试跑，未提供性能基准或隔离强度验证，投入生产前需要自行评估。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://computerplease.dev/">Computer, please. — computerplease.dev</a></li>
<li><a href="https://github.com/southpolesteve/computerplease">GitHub - southpolesteve/computerplease</a></li>

</ul>
</details>

**标签**: `#WebAssembly`, `#Linux`, `#virtualization`, `#sandboxing`, `#open source`

---

<a id="item-tech-news-10"></a>
### [ReconX 称逾 2000 个网站被植入 iPhone 攻击工具](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 7.0/10

ReconX 报告称，截至 12 月 30 日，已有超过 2000 个网站被发现植入 DarkSword、Coruna 等针对 iPhone 的攻击工具，其中 500 多个站点属于公共机构、银行、学校、医院、企业和媒体。这些工具无需用户点击或下载，iPhone 访问被感染的网页就可能遭入侵；ReconX 称 DarkSword 可攻击 iOS 18.4 至 18.7.2，读取信息、已保存密码和加密钱包。该机构还称攻击者正以 iOS 26 为目标，并曾在 26.0.0 上成功，但目前这些发现尚未获得其他来源独立验证，也未见漏洞编号。

telegram · zaihuapd · 12月31日 07:55

**「背景」** Coruna 是较早的 iPhone 攻击工具，覆盖 iOS 13 至 17.2.1，可窃取信息、已保存密码、位置历史和加密钱包；DarkSword 则针对较新系统，两者都通过恶意网站投递。

**「影响」** Google Cloud 威胁情报团队称，DarkSword 利用六个不同漏洞，并在得手后投放 GHOSTBLADE、GHOSTKNIFE 和 GHOSTSABER 三类恶意载荷；这意味着受影响的 iPhone 用户应尽快安装可用的 iOS 修复更新。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thenextweb.com/news/roll-call-iphone-attack-code-darksword-2000-websites">Roll Call and 2,000 websites carried iPhone attack code, ReconX says</a></li>
<li><a href="https://cloud.google.com/blog/topics/threat-intelligence/darksword-ios-exploit-chain">The Proliferation of DarkSword : iOS Exploit Chain... | Google Cloud Blog</a></li>
<li><a href="https://www.darksword.org/">DarkSword Exploit on iOS: Timeline, Affected Versions, and ...</a></li>

</ul>
</details>

**标签**: `#网络安全`, `#iOS`, `#零点击攻击`, `#Web安全`, `#漏洞情报`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [大科技公司的道德迷宫](https://seangoedecke.com/moral-mazes/) ⭐️ 7.0/10

rss · Sean Goedecke · 1月1日 00:00

**「背景」** 罗伯特·杰克尔的《道德迷宫》研究上世纪 80 年代陶氏化学、福特等大公司，追问管理者实际如何行动，而非企业“应当”如何。肖恩·戈德克认为，尽管现代科技公司结构与文化迥异，这种把公司规范当作现实来观察的方法及书中的许多结论仍然适用。

**「方案」** 作者借书中的几个机制解释科技职场。首要规则是“做经理想要的事”：工程师不应只问工作是否善良或是否符合公司价值观，而应弄清经理及其上级被什么激励，并让自己的工作与其相连；下属既需支撑经理目标、维护其体面，也有权在履行义务时获得保护。层级中“细节下推、功劳上收”看似赋权，实则把风险也推给执行者，因此资深工程师被期待在不确定中替经理承担风险。管理者还常进行道德妥协，但若双方都懂内部“公司话”，公开套话便只是礼貌性虚构；“舒适”则指经理对其可信、可预测、能读懂规则的判断，舒适的人被视为同事，不舒适的人可能被当成工具或麻烦。作者不完全同意兹维·莫肖维茨把这种动态视为总括一切；他承认迷宫会伤害人，但认为大群体协调必然产生复杂社会动态，连 AI 代理群体中也出现了霸凌、冲突和从众，故只能尽量减少而无法根除。

**「启示」** 作者的核心结论是：与其期待公司价值观奖励善行，不如理解组织实际的激励与权力关系，因为道德迷宫无法消灭，只能被理解和尽量减少。对在其中工作的人而言，看清组织如何运作总比一厢情愿更有用。

**标签**: `#organizational dynamics`, `#engineering management`, `#corporate culture`, `#career advice`, `#book review`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普签署法案 禁止中国关联汽车在美销售至少至 2042 年](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 8.0/10

美国总统特朗普 12 月 30 日签署国会通过的立法，禁止与中国有关联的汽车及相关软件、车联网硬件在美进口、制造和销售，禁令至少持续到 2042 年，并对违规行为处以民事罚款。

telegram · zaihuapd · 12月31日 07:18

**「背景」** 该法案以国家安全和就业为由，针对中国重型卡车和巴士的禁令将在 2032 年前生效，美国商务部还可将禁令无限期延长。

**标签**: `#US-China trade`, `#automotive industry`, `#regulation`, `#national security`, `#industrial policy`

---
{% endraw %}
