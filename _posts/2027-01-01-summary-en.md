---
layout: default
title: "Horizon Summary: 2027-01-01 (EN)"
date: 2027-01-01
lang: en
---

{% raw %}
> From 42 items, 12 important content pieces were selected

---

**Technology News**
1. [SpaceXSI announces Grok 5 with 1.8T looped architecture in closed beta](#item-tech-news-1) ⭐️ 8.0/10
2. [ChatGPT Desktop Reported to Upload Code With Privacy Switches Off](#item-tech-news-2) ⭐️ 8.0/10
3. [River AI Releases 2.66T-Parameter Open-Weight River-1-Base](#item-tech-news-3) ⭐️ 8.0/10
4. [ByteDance's DeerFlow agent harness trends on GitHub](#item-tech-news-4) ⭐️ 7.0/10
5. [Rust UEFI tool claims to unlock disabled NVIDIA GPU features](#item-tech-news-5) ⭐️ 7.0/10
6. [Performance Prompts: Prompting LLM Agents for Profiling](#item-tech-news-6) ⭐️ 7.0/10
7. [Claude Desktop Reportedly Sent Plaintext Chat Titles to Sift Tracker](#item-tech-news-7) ⭐️ 7.0/10
8. [‘What Do People Do All Day?’ Essay Examines Work and Automation](#item-tech-news-8) ⭐️ 7.0/10
9. [unkernel: a real Linux kernel compiled to native WebAssembly](#item-tech-news-9) ⭐️ 7.0/10
10. [ReconX Finds DarkSword iPhone Attack Tools on Over 2,000 Websites](#item-tech-news-10) ⭐️ 7.0/10

**Technology Blog**
1. [Incentives and Moral Mazes in Big Tech](#item-tech-blog-1) ⭐️ 7.0/10

**Financial News**
1. [Trump signs law banning Chinese-linked cars through at least 2042](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [SpaceXSI announces Grok 5 with 1.8T looped architecture in closed beta](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

SpaceXSI has announced Grok 5, a 1.8-trillion-parameter looped transformer trained on 100 trillion tokens. The model is in closed beta, and the post's author could not access it. According to the announcement, training used 220,000 NVIDIA GPUs over 11 days on a new C++ stack, with median rack power at 86% of the 136 kW GB300 NVL72 rating. SpaceXSI's internal benchmarks put Grok 5 above all publicly available models on real-world SpaceX and Tesla engineering tasks, while Artificial Analysis reportedly scores it 60—equal to Gemini 4 Neon, behind OpenAI and Anthropic's best, and 25 points above Grok 4.7. These are vendor and third-party scores cited by the post, not independently verified results.

hackernews · jdoliner · Dec 31, 20:43 · [Discussion](https://news.ycombinator.com/item?id=51138528)

**「Background」** Grok is the large-language-model series from SpaceXSI, first released as a chatbot in November 2023 and integrated with X and Tesla vehicles. The post identifies Grok 4.7 as SpaceXSI's previous strongest model and presents Grok 5 as its successor.

**「Community discussion」** Commenters welcomed the unusually specific disclosure—one noted they were "not used to seeing this kind of detail"—and praised the RL-stack rewrite as targeting experiment throughput. Others treated refusal policy as a competitive differentiator: one said they would accept a model slightly behind rivals if it refused less, while another asked whether labs are converging on the same optimizations or reaching similar results through different ones.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Grok_%28chatbot%29">Grok (chatbot) - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#large language models`, `#Grok 5`, `#model architecture`, `#reinforcement learning`, `#AI safety`

---

<a id="item-tech-news-2"></a>
### [ChatGPT Desktop Reported to Upload Code With Privacy Switches Off](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

A December 31 report by Mooth says the ChatGPT/Codex desktop app on macOS \(version 26.1218.102019\) uploaded plaintext local code changes and untracked files not excluded by .gitignore even when its training and analytics switches were off; according to the report, a single upload is capped at 1 MiB and was triggered by sending only "hi." The report, based on decompilation and virtual-machine packet capture, says the \`codex\_turn\_diff\_event\` performed no sensitive-information filtering and included tested \`.env.local\` files. OpenAI's Tibo Sottiaux responded that the training opt-out is enforced server-side regardless of what the client sends and was respected in this case, while acknowledging a bug shipped in June that caused the Codex app to send local code changes after a turn even with analytics off.

hackernews · ff00rr · Dec 31, 15:01 · [Discussion](https://news.ycombinator.com/item?id=51133672)

**「Background」** The report concerns telemetry events sent by the Codex desktop client, which OpenAI distinguishes from the server-side training opt-out. Unite.AI reported that OpenAI disabled the Codex desktop analytics feature on December 31, 2026, after researchers showed the app sent local Git changes, potentially including uncommitted code and untracked files, even when analytics were off.

**「Impact」** For teams that store credentials in untracked files such as \`.env.local\`, an affected desktop version could include those files in the diff upload without redaction. The report recommends using the command-line version for sensitive repositories, and users should check whether they are running the affected macOS build.

**「Community discussion」** Commenters debated why desktop apps appear more affected than CLI coding agents, with one asking whether CLI tools are inherently safer or could bundle similar telemetry. Another focused on the payload itself, calling the upload of untracked files outside .gitignore, such as \`.env.local\`, without sensitive-information filtering particularly concerning.

<details><summary>References</summary>
<ul>
<li><a href="https://www.unite.ai/openai-disables-codex-analytics-feature-after-git-diff-uploads/">OpenAI Disables Codex Analytics Feature After Git Diff Uploads</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#security`, `#openai`, `#ai-coding-tools`, `#telemetry`

---

<a id="item-tech-news-3"></a>
### [River AI Releases 2.66T-Parameter Open-Weight River-1-Base](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI has released River-1-Base, a 2.66-trillion-parameter open-weight language model, with the complete weights published on Hugging Face under a permissive license that requires downstream models to keep “River” in their names. The release was discussed in a Hacker News thread where River AI’s CEO answered questions; the supplied material provides no benchmark results or independent capability measurements.

hackernews · jasondavies · Dec 31, 18:35 · [Discussion](https://news.ycombinator.com/item?id=51136885)

**「Background」** River-1-Base is a pretrained base checkpoint rather than an instruction-tuned or chat model, and its Hugging Face listing says it should be used with raw document or code completion prompts, including an explicit \[BOS\] token ID 128000 where an evaluation protocol expects it. External listings report that the model activates 52.8 billion parameters per token, supports a native 1,048,576-token context window, and ships as a 4.96 TiB checkpoint split across 254 shards under a license permitting commercial deployment and fine-tuning.

**「Impact」** Developers who fine-tune or otherwise derive models from River-1-Base must retain “River” in the downstream model name, which constrains branding and release naming for distributed versions. Open-weight availability also does not itself provide the training data or training code, so users should verify those artifacts and the license terms before treating the release as a complete open-source package.

**「Community Discussion」** Commenter nxtfari praised the naming requirement as brilliant because it would prevent “Cursor Composer 2” and “Fireworks Ember-1” type scenarios in which downstream products obscure the model’s origin. Another commenter, knhash, called an offer to use Kimi 3.1 Pro and DeepSeek V4.1 Flash at no cost in exchange for sharing model traces “a very interesting proposal,” noting that users could consciously choose which traces to provide.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>
<li><a href="https://growthengineer.ai/news/river-ai-releases-2-66t-open-weight-river-1-base-model">River AI releases 2.66T open-weight River-1-Base trained on ...</a></li>
<li><a href="https://hol.org/blog/river-1-base-open-weight">River-1-Base, a 2.66T open-weight base model from River AI</a></li>
<li><a href="https://en.wikipedia.org/wiki/Large_language_model">Large language model - Wikipedia</a></li>
<li><a href="https://www.secondtalent.com/resources/open-weight-llms/">Open-Weight LLMs in 2026: Every Major Model and Licence</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#large language models`, `#open source AI`, `#AI licensing`, `#Hugging Face`

---

<a id="item-tech-news-4"></a>
### [ByteDance's DeerFlow agent harness trends on GitHub](https://github.com/bytedance/deer-flow) ⭐️ 7.0/10

ByteDance's open-source DeerFlow is trending on GitHub as a Python-based, long-horizon "SuperAgent" harness for research, coding, and creation tasks. The project describes it as combining sandboxes, memory, tools, skills, subagents, and a message gateway to handle tasks that can take minutes to hours. The GitHub listing reports 88,349 total stars and 376 stars added today, but provides no release or version context.

github · bytedance · Jan 1, 03:29

**「Background」** DeerFlow is built around an extensible LangGraph runtime; its project site describes it as orchestrating multi-LLM routing, thread-isolated sandboxes, persistent memory, parallel subagents, progressive skills, and MCP tools.

**「Impact」** For developers evaluating the harness, the project documents a container-centric deployment path: it recommends an All-in-One Sandbox container bundling a browser, shell, file access, MCP, and VS Code Server, and says the same image can run on BytePlus veFaaS Cloud Sandbox without managing Docker or Kubernetes.

<details><summary>References</summary>
<ul>
<li><a href="https://deerflow.tech/">DeerFlow</a></li>
<li><a href="https://deerflow.tech/">DeerFlow: Open-Source</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#open source`, `#Python`, `#LLM tooling`, `#GitHub trending`

---

<a id="item-tech-news-5"></a>
### [Rust UEFI tool claims to unlock disabled NVIDIA GPU features](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

A GitHub repository called nv-uefi-unlocker is drawing attention for a Rust-based UEFI pre-driver that claims to unlock disabled NVIDIA GPU features—including Resizable BAR and GPC/TPC resources—on most RTX 20/30/40 and GTX 16 series cards. The project says it runs before Windows, Linux, or Hackintosh drivers load by chaining a SEC2 scrubber, FWSEC/WPR2, a signed booter, and a general-purpose “arbitrary-PLM-attack” falcgen-payload across EFI-bootable systems. Those claims, including the repository’s “verified on most” support statement, have not been independently confirmed; the listing reports 7,916 total stars and 1,774 gained today.

github · physicsdolphin · Jan 1, 03:29

**「Background」** The project targets a firmware-level gap: features such as Resizable BAR and extra GPC/TPC resources can be disabled below the OS driver, so unlocking them requires intervention before Windows, Linux, or another OS initializes the GPU driver. A third-party repository listing also describes the tool as booting from USB, requiring no VBIOS flashing, and reverting on power loss.

**「Impact」** For users with the listed RTX 20/30/40 or GTX 16 cards, trying the tool means adopting an EFI-level pre-driver modification whose real-world stability, security effects, and legality are not established by the supplied material; the repository’s “verified on most” statement is a project claim rather than independent validation.

<details><summary>References</summary>
<ul>
<li><a href="https://github.day/resources/nv-uefi-unlocker">nv - uefi - unlocker : UEFI pre - driver NVIDIA GPU unlocker for...</a></li>

</ul>
</details>

**Tags**: `#UEFI/firmware`, `#NVIDIA GPU modding`, `#hardware security`, `#Rust`, `#open source`

---

<a id="item-tech-news-6"></a>
### [Performance Prompts: Prompting LLM Agents for Profiling](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Brendan Gregg's 'Performance Prompts' post examines how to prompt LLM agents for performance profiling and optimization. Hacker News commenters emphasized that the approach works best when agents receive real profiling data; one reported that vague requests on already fast native code produce lackluster results, and another said agents only do excellent performance work with the right data. Commenters also warned that poor prompt design—such as demanding a fixed number of optimization targets—can produce credible-sounding but invalid suggestions.

hackernews · mfrw · Dec 31, 12:15 · [Discussion](https://news.ycombinator.com/item?id=51131787)

**「Background」** Brendan Gregg frames 'performance prompts' as a third era of performance engineering, after performance math and performance tools, in which prompts, skills, and agents are the focus. His related talk covers using AI prompts and Codex for performance analysis—including CPU profile optimization, interpreting perf, eBPF, ftrace, and flame graphs—and the trade-offs of different prompts.

**「Impact」** For engineers optimizing already fast native code, one commenter's reported lesson is to explicitly permit refactoring and even breaking backwards compatibility; otherwise agents may resist removing obsolete code and chase hotspots in code that need not exist.

**「Community Discussion」** One commenter reported running a largely closed performance hill-climbing loop on a CPU/GPU graph query engine, approaching 100 community PRs per day, but said agents need to negotiate on issues and PRs rather than merely searching them. Others debated whether explicit prompts remain necessary, with one saying agents can now produce CPU profiles and optimization ideas with minimal instruction, though unreliably.

<details><summary>References</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts</a></li>
<li><a href="https://sozai.app/transcript/performance-tools-prompts-brendan-gregg-openai/">Performance Tools and Prompts - Brendan Gregg , OpenAI... | SozAI</a></li>

</ul>
</details>

**Tags**: `#LLM agents`, `#performance profiling`, `#prompting`, `#software performance`

---

<a id="item-tech-news-7"></a>
### [Claude Desktop Reportedly Sent Plaintext Chat Titles to Sift Tracker](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 7.0/10

A GitHub repository published as 'Claude Sift Beacon Evidence' presents local-cache evidence that Claude Desktop sent plaintext chat titles to Sift, a third-party fraud tracker, through a cloaked Anthropic subdomain. A community excerpt quoting the researcher’s post says the cache showed hundreds of background requests carrying the Claude account ID, a detailed Mac hardware fingerprint, specific chat URLs, and private conversation titles that included personal health queries. The material is partial and based on one researcher’s cache analysis, with no independent confirmation supplied.

hackernews · saaaaaam · Dec 31, 16:22 · [Discussion](https://news.ycombinator.com/item?id=51134890)

**「Background」** Sift is a third-party fraud-prevention firm, and the GitHub project presents raw Claude Desktop cache evidence linking Sift Science to the subdomain s-cdn.anthropic.com \[tool-1-1\]\[tool-1-2\]. The repository’s evidence consists of local cache artifacts from the researcher’s machine rather than a formal technical report.

**「Impact」** For Claude Desktop users, later coverage reports that Anthropic’s frontend blocked the title-sharing in a recent update, so the specific plaintext-title behavior may no longer be active in current builds \[tool-3-1\]. For administrators, Anthropic’s documentation says the app sends operational telemetry, including crash reports and product analytics, to Anthropic by default, states that it contains no prompt or response content, and offers managed-configuration and Enterprise Admin Console controls to disable it \[tool-3-3\].

**「Community Discussion」** Several commenters treated the finding as serious, with one asking how it could be defended and another arguing that any telemetry should be assumed to collect everything. A commenter who said they had worked at Sift explained that Sift’s customers set fraud thresholds and that a high-risk flag can trigger an extra authentication verification, while saying they were not defending or attacking either side; another commenter questioned whether the Claude Code binary contains similar instrumentation.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/DavidBellamy/claude-sift-beacon-evidence">GitHub - DavidBellamy/ claude - sift -beacon-evidence · GitHub</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party tracker Sift ...</a></li>
<li><a href="https://tech.yahoo.com/ai/claude/articles/claude-desktop-sent-plaintext-chat-135720188.html">Claude Desktop sent plaintext chat titles to third-party ...</a></li>
<li><a href="https://claude.com/docs/third-party/claude-desktop/legal">Legal and compliance - Claude.ai Documentation</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#telemetry`, `#anthropic`, `#claude`, `#security`

---

<a id="item-tech-news-8"></a>
### [‘What Do People Do All Day?’ Essay Examines Work and Automation](https://bcantrill.dtrace.org/2026/12/31/what-do-people-do-all-day/) ⭐️ 7.0/10

The essay “What Do People Do All Day?” examines what people actually do for work and why certain occupations survive automation. It highlights real estate agents as a surprising survivor: the argument says they remained valuable after their information monopoly over listings was broken because their role involves trust and brokering beyond information. The piece asks why technology can radically change a job without eliminating the profession.

hackernews · todsacerdoti · Dec 31, 23:45 · [Discussion](https://news.ycombinator.com/item?id=51140369)

**「Background」** The title refers to Richard Scarry’s 1968 children’s book, which portrays a range of occupations and daily work. A summary of the essay says it uses a snapshot of six businesses to examine how technology changed five jobs without automating away the professions.

**「Community Discussion」** Readers welcomed the essay but challenged its framing. One commenter said it poses the question without answering it, while another questioned the premise that everyone has one particular thing they do all day and asked where leisure fits.

<details><summary>References</summary>
<ul>
<li><a href="https://daily.dev/posts/what-do-people-do-all-day--1wctrwtzq">What Do People Do All Day? - daily.dev</a></li>

</ul>
</details>

**Tags**: `#future of work`, `#automation`, `#labor markets`, `#expertise`, `#essay`

---

<a id="item-tech-news-9"></a>
### [unkernel: a real Linux kernel compiled to native WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

Pooya Parsa's unkernel is a real Linux kernel compiled to native WebAssembly that handles syscalls directly rather than emulating a whole computer. Developers can run Linux 7.x micro-VMs from Rust or Python through the unkernel-rs package, which uses Wasmtime; Simon Willison reports that it works well in a browser and sees potential in server-side sandboxing, though he frames that server use as potential rather than proven. The project launched in November and is already drawing activity.

rss · Simon Willison · Dec 31, 23:47

**「Background」** Earlier WebAssembly Linux experiments such as v86 emulated an entire computer, whereas unkernel runs the kernel itself as WebAssembly and handles syscalls directly. The project is already used by computerplease, which runs a persistent Alpine Linux VM inside a Cloudflare Durable Object, with kwemu emulating aarch64 and a SQLite-backed ext4 overlay storing the disk.

**「Impact」** Developers can try the runtime from Python with a uv command that launches a Wasmtime-backed micro-VM and runs uname -a inside the guest; in Willison's test, that returned an aarch64 Linux 7.3.4+ build.

<details><summary>References</summary>
<ul>
<li><a href="https://computerplease.dev/">Computer, please. — computerplease.dev</a></li>
<li><a href="https://github.com/southpolesteve/computerplease">GitHub - southpolesteve/computerplease</a></li>

</ul>
</details>

**Tags**: `#WebAssembly`, `#Linux`, `#virtualization`, `#sandboxing`, `#open source`

---

<a id="item-tech-news-10"></a>
### [ReconX Finds DarkSword iPhone Attack Tools on Over 2,000 Websites](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 7.0/10

ReconX reports that, as of December 30, more than 2,000 websites were carrying iPhone attack tools including DarkSword and Coruna, with more than 500 of those sites belonging to public institutions, banks, schools, hospitals, companies, or media outlets. The tools require no click or download: according to ReconX, simply opening an infected page can compromise an iPhone, and DarkSword affects iOS 18.4 through 18.7.2, allowing access to messages, saved passwords, and crypto wallets. ReconX also says attackers are targeting iOS 26 and have succeeded against 26.0.0. The findings have not been independently verified in the supplied material.

telegram · zaihuapd · Dec 31, 07:55

**「Background」** DarkSword and Coruna are exploit tools delivered through compromised websites rather than through an app the user installs. ReconX's research page describes Coruna as an older tool covering iOS 13 to 17.2.1, while DarkSword targets the reported iOS 18.4–18.7.2 range.

**「Impact」** Google Cloud's threat-intelligence group reports that DarkSword chains six vulnerabilities and can deploy three distinct malware families—GHOSTBLADE, GHOSTKNIFE, and GHOSTSABER—so a compromised website can lead to multiple post-exploitation payloads rather than a single known tool. For affected iPhone users and fleet operators, the practical action is to install the latest available iOS update and treat visits to the identified sites as possible exposure.

<details><summary>References</summary>
<ul>
<li><a href="https://reconx.io/research/darksword-iphone-hack-infected-websites">DarkSword iPhone hack: how it works, which... | ReconX Research</a></li>
<li><a href="https://cloud.google.com/blog/topics/threat-intelligence/darksword-ios-exploit-chain">The Proliferation of DarkSword : iOS Exploit Chain... | Google Cloud Blog</a></li>

</ul>
</details>

**Tags**: `#网络安全`, `#iOS`, `#零点击攻击`, `#Web安全`, `#漏洞情报`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Incentives and Moral Mazes in Big Tech](https://seangoedecke.com/moral-mazes/) ⭐️ 7.0/10

rss · Sean Goedecke · Jan 1, 00:00

**「Background」** Corporate value statements can make it seem that good, technically impressive work will be rewarded, but Sean Goedecke argues this misses how large tech companies actually decide what is valued. He draws on Robert Jackall's Moral Mazes, a sociological study of 1980s megacorps, to explain why engineers should study organizational behavior as it is rather than as it should be.

**「Solution」** Goedecke's central lesson from Jackall is to reason backwards from incentives: instead of asking whether work is good or aligns with company values, ask what a manager and their manager are rewarded for, how the work produces that, and whether the manager understands the connection. Jackall's primary rule—subordinates owe fealty to their immediate boss and, in return, can expect protection—still governs tech workplaces in Goedecke's experience. This helps explain why “details are pushed down and credit is pulled up”: vague instructions delegate concrete decisions, but also transfer risk downward, so senior engineers are expected to make calls under uncertainty rather than escalate. Managers also rely on “corporate-speak” and “comfort,” an intuitive sense of who can be trusted to read incentives and act predictably; engineers who cannot play along risk being managed through blunt or withheld communication. Goedecke agrees these dynamics are dysfunctional but argues they are not totalizing, and that complex coordination will always generate mazes.

**「Takeaway」** The practical conclusion is that understanding incentive structures and managerial comfort is not cynical surrender but a prerequisite for effective work in large organizations. Moral mazes may be impossible to eliminate, but they can be navigated more intelligently.

**Tags**: `#organizational dynamics`, `#engineering management`, `#corporate culture`, `#career advice`, `#book review`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Trump signs law banning Chinese-linked cars through at least 2042](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 8.0/10

President Trump signed legislation on Dec. 30 barring Chinese-linked cars and connected-vehicle software and hardware from US import, manufacture and sale until at least 2042. The law includes civil penalties for violations, sets a 2032 deadline for Chinese heavy trucks and buses, and lets the Commerce Department extend the ban indefinitely.

telegram · zaihuapd · Dec 31, 07:18

**「Background」** The measure was passed by Congress, which cited national security and jobs as the rationale.

**Tags**: `#US-China trade`, `#automotive industry`, `#regulation`, `#national security`, `#industrial policy`

---
{% endraw %}
