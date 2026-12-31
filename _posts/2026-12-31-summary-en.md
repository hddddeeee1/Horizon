---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: en
---

{% raw %}
> From 51 items, 11 important content pieces were selected

---

**Technology News**
1. [Ladybird ships Windows alpha for its independent browser engine](#item-tech-news-1) ⭐️ 8.0/10
2. [Five US agencies urge faster post-quantum migration; NIST sets 2027 curve ban](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenBMB VoxCPM2: Tokenizer-Free Multilingual TTS With Voice Design and Cloning](#item-tech-news-3) ⭐️ 7.0/10
4. [nv-uefi-unlocker: UEFI pre-driver NVIDIA GPU unlocking in Rust](#item-tech-news-4) ⭐️ 7.0/10
5. [NIST Cryptographic Transitions Spur Post-Quantum Timeline Debate](#item-tech-news-5) ⭐️ 7.0/10
6. [40C3 Talk Details Terminal-Emulator Fingerprinting via Escape Sequences](#item-tech-news-6) ⭐️ 7.0/10
7. [China's First Mandatory L2 Driver-Assistance Standard Takes Effect January 1, 2027](#item-tech-news-7) ⭐️ 7.0/10

**Financial News**
1. [Fed Minutes Signal More Rate Hikes, Some Open to Bigger Move](#item-finance-news-1) ⭐️ 9.0/10
2. [China regulator sets ten rules for food-delivery subsidies](#item-finance-news-2) ⭐️ 8.0/10
3. [China Regulators Inspect BYD, Seres and Others Over Supplier Payment Terms](#item-finance-news-3) ⭐️ 7.0/10
4. [Report: Samsung Seeks 30% Mobile DRAM Price Increase From Apple](#item-finance-news-4) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Ladybird ships Windows alpha for its independent browser engine](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

Ladybird, an independent open-source browser engine built from scratch, has released alpha builds for Windows. The release makes a non-Chromium engine available on Windows for testing, but it is an alpha rather than a stable browser release.

hackernews · frabjoused · Dec 30, 16:50 · [Discussion](https://news.ycombinator.com/item?id=51120999)

**「Background」** Ladybird is developed by the nonprofit Ladybird Browser Initiative and is funded entirely through donations, with Cloudflare, FUTO, Shopify, Proton and 37signals among its sponsors. The project says alpha builds were already available for macOS and Linux and that the Windows alpha can be downloaded starting with version 2026.53.0; it adds that Windows was originally planned much later.

**「Impact」** Developers considering a non-Chromium embedding stack can now include Windows in their tests, while Windows users can try the engine directly. Because this is an alpha, it is a test build rather than a stable production dependency.

**「Community discussion」** Commenters were enthusiastic about Ladybird as an embeddable non-Chromium engine, with one reporting using it as a rendering backend in a terminal graphics framework. Reported performance and memory experience varied: one macOS tester saw some canvas-heavy sites and a WASM instrument run slower than in Chrome, another measured about 112 MB on first launch rising to roughly 1.5 GB with several heavy sites before dropping, and a third noted no immediate outbound requests on first launch.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Ladybird_%28web_browser%29">Ladybird (web browser ) - Wikipedia</a></li>
<li><a href="https://ladybird.org/">Ladybird is a truly independent web browser , backed by a non-profit.</a></li>
<li><a href="https://ladybird.org/posts/windows-alpha/">Ladybird is now available for Windows - Ladybird</a></li>

</ul>
</details>

**Tags**: `#Ladybird`, `#web-browsers`, `#open-source`, `#web-engines`, `#windows`

---

<a id="item-tech-news-2"></a>
### [Five US agencies urge faster post-quantum migration; NIST sets 2027 curve ban](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

Five US agencies, including the NSA, issued a joint statement on December 30 calling for accelerated migration to post-quantum cryptography, while NIST issued same-day guidance setting hard deprecation and disallowance dates. The guidance deprecates elliptic-curve algorithms shorter than 384 bits immediately, including P-256 and Ed25519, and disallows them after December 31, 2027. It also names DSA, deprecated Diffie-Hellman groups, and pairing-based cryptography as the most vulnerable classes requiring immediate mitigation, and says RSA and similar algorithms are deprecated after the end of 2028 with a proposed full ban after the end of 2032. The release is policy guidance and a migration timeline rather than a newly shipped cryptographic product.

telegram · zaihuapd · Dec 31, 01:54

**「Background」** Post-quantum migration requires replacing public-key algorithms such as RSA and elliptic-curve signatures and key exchange with schemes intended to resist attacks from quantum computers. This statement follows an earlier NSA advisory, reported as a December 2 call, telling operators of national security systems to accelerate that transition immediately.

**「Impact」** Teams that use P-256, Ed25519, DSA, or the listed Diffie-Hellman groups in products or systems expected to follow US guidance must plan replacements before the end-2027 cutoff if they intend to stay aligned with the guidance, while RSA-dependent systems have the later 2028 and proposed 2032 milestones.

**「Community Discussion」** Commenters disagreed over whether the statement was a rehash: one said it adds specificity by naming algorithm classes and individual algorithms, while another called it a reiteration with greater urgency and speculated that the weaknesses are already being exploited. Others asked how the change will interact with FIPS requirements under NIST 800-171/CMMC 2.0 and whether the focus on Diffie-Hellman and pairing-based schemes represents a new emphasis.

<details><summary>References</summary>
<ul>
<li><a href="https://conectia.pro/en/blog/nsa-post-quantum-cryptography-advisory-migration">Is RSA Broken? The Panic Is False. The Migration Is Real | Conectia</a></li>
<li><a href="https://www.cybersecuritydatabase.org/en/reports/nsa-post-quantum-transition/">NSA calls for an immediate move to post - quantum cryptography ...</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#cryptography standards`, `#NIST guidance`, `#security policy`, `#deprecation timeline`

---

<a id="item-tech-news-3"></a>
### [OpenBMB VoxCPM2: Tokenizer-Free Multilingual TTS With Voice Design and Cloning](https://github.com/OpenBMB/VoxCPM) ⭐️ 7.0/10

OpenBMB's VoxCPM2 is a Python open-source text-to-speech project that emphasizes tokenizer-free multilingual speech generation, creative voice design, and voice cloning. The GitHub trending listing reports 46,821 total stars and 495 added today, but provides no benchmarks, release notes, or other technical details beyond the project description and language.

github · OpenBMB · Dec 31, 03:21

**「Background」** Conventional TTS systems often rely on an audio tokenizer to convert speech into discrete units before generation, whereas VoxCPM2 is presented as tokenizer-free. Third-party demo pages describe the VoxCPM family as covering 30 languages with 48 kHz output and allowing voice cloning from a short reference sample or voice design from a text description.

**「Impact」** Developers evaluating VoxCPM2 for multilingual TTS should plan their own quality, latency, and compatibility tests, because the GitHub listing supplies features and popularity metrics but no benchmarks or deployment details.

<details><summary>References</summary>
<ul>
<li><a href="https://speechtext.co/model/voxcpm">VoxCPM 2 Demo — Multilingual Text -to- Speech &amp; Voice Cloning</a></li>
<li><a href="https://voxcpm.app/">VoxCPM 2 — Free Tokenizer - Free TTS , Voice Cloning &amp; Design</a></li>

</ul>
</details>

**Tags**: `#text-to-speech`, `#multilingual`, `#voice-cloning`, `#open-source`, `#Python`

---

<a id="item-tech-news-4"></a>
### [nv-uefi-unlocker: UEFI pre-driver NVIDIA GPU unlocking in Rust](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

The open-source nv-uefi-unlocker project publishes a Rust-based UEFI pre-driver tool that it says unlocks NVIDIA GPU features such as resizable BAR and GPC/TPC controls on Windows, Linux, Hackintosh, and other EFI-bootable systems. Its described pipeline runs a SEC2 scrubber, FWSEC/WPR2, a signed Booter, and a “general-purpose arbitrary-PLM-attack falcgen-payload,” and the repository says it has been verified on most RTX 20, 30, and 40 series and GTX 16 series cards. A Tom’s Hardware report relayed with the item claims RTX 40-series core unlocks, including a 20% increase to 3,072 cores on RTX 4050 Mobile with a 13% benchmark gain, without hardware modification or VBIOS flashing. The supplied listing does not include independent validation, and the report notes that physical fuses cannot be bypassed, VRAM specifications do not change, and Secure Boot settings must be adjusted.

github · physicsdolphin · Dec 31, 03:21

**「Background」** GPU feature limits are applied in firmware during boot, before the operating-system driver loads, which is why the project targets the UEFI stage instead of a VBIOS image. A third-party project listing describes the tool as lifting NVIDIA Tensor compute limits before the driver loads, running from USB, and reverting on power loss.

**「Impact」** For users who test it, the unlock is a temporary pre-driver state change rather than a permanent upgrade: the item says a power cycle restores factory behavior, physical fuses still limit some cores, and Secure Boot must be adjusted, adding a configuration and compatibility step beyond a normal driver install.

<details><summary>References</summary>
<ul>
<li><a href="https://github.day/resources/nv-uefi-unlocker">nv - uefi - unlocker : UEFI pre-driver NVIDIA GPU unlocker for Windows...</a></li>

</ul>
</details>

**Tags**: `#UEFI`, `#NVIDIA GPUs`, `#firmware modification`, `#hardware unlocking`, `#Rust`

---

<a id="item-tech-news-5"></a>
### [NIST Cryptographic Transitions Spur Post-Quantum Timeline Debate](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 7.0/10

A NIST project page on cryptographic algorithm transitions is drawing Hacker News discussion for its post-quantum migration timelines, including deprecation of RSA and elliptic-curve cryptography on P-384 and larger curves after December 31, 2028. Commenters debated whether that schedule is too slow or too compressed, with one saying the page adds aggressive post-quantum targets but little beyond what was known the prior month. The supplied item is a link without page text, so the page's full details are not independently documented here.

hackernews · jacobedawson · Dec 30, 22:47 · [Discussion](https://news.ycombinator.com/item?id=51125724)

**「Background」** Post-quantum cryptography is intended to replace RSA and elliptic-curve cryptography, which protect secure connections, signed software updates, and digital certificates. NIST's transition page supplies the timetable for that replacement, stating that RSA and elliptic-curve cryptography on P-384 and larger curves are deprecated after December 31, 2028.

**「Impact」** For teams considering SSH-key and JWT changes, a migration guide notes that JWT migration must be verifier-first—every consumer needs ML-DSA support before a signer switches—and that key exchange is generally easier to migrate first.

**「Community discussion」** Commenters disagreed over urgency: one called the end-2028 deprecation of RSA and P-384 and larger elliptic-curve cryptography far too slow, while another said the page mainly adds aggressive post-quantum timelines and reveals little new information. A separate commenter asked which algorithms to use now for SSH keys and JWTs.

<details><summary>References</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/crypto-transitions">Cryptographic Algorithm Transitions | CSRC</a></li>
<li><a href="https://terencekok.com/blog/post-quantum-cryptography-why-it-matters-now/">Post - Quantum Cryptography and Why It Matters Now</a></li>
<li><a href="https://dev.to/syed_anzar/post-quantum-cryptography-migration-what-the-december-2026-deadlines-mean-for-your-tls-ssh-and-i8b">Post - Quantum Cryptography Migration : What the... - DEV Community</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#NIST`, `#cryptography standards`, `#security engineering`, `#software migration`

---

<a id="item-tech-news-6"></a>
### [40C3 Talk Details Terminal-Emulator Fingerprinting via Escape Sequences](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

A 40C3 conference talk, "Fingerprinting the Terminally Online: Lies, Damned Lies, and Term=xterm-256color," examines how terminal emulators can be fingerprinted by sending them carefully crafted escape sequences and observing their responses. It is aimed at security, privacy, and systems developers, and commenters highlighted a client-leak demonstration as a notable part of the presentation. The available material does not specify which terminals were tested or whether the fingerprinting code will be released.

hackernews · ryan-c · Dec 30, 13:37 · [Discussion](https://news.ycombinator.com/item?id=51118740)

**「Background」** Terminal emulators interpret ANSI/VT escape sequences sent by programs, and some queries trigger automatic replies such as cursor-position reports; implementations can differ in Unicode handling, response format, and timing. Those implementation-specific behaviors can therefore act as a fingerprint even when the TERM environment variable is set to a generic value like xterm-256color.

**「Impact」** A remote program or server that can send escape sequences to a user's terminal can potentially gather these behavioral signals to identify the terminal software, which is why commenters framed automatic capability detection as a privacy concern. Terminal developers and privacy-sensitive client authors may need to limit or normalize query responses if they do not want clients profiled this way.

**「Community discussion」** Commenters reported additional fingerprinting approaches: jquast described using unique Unicode width measurements and cursor-position-report latency, while icecheese cited font detection as useful for accurately rendering exported ASCII/Unicode art. nuc1e0n argued that automatic detection of 256-color or 24-bit ANSI support is unreliable and privacy-invasive, preferring explicit user selection, and Bender asked whether the demo's source code would be released.

**Tags**: `#terminal-emulators`, `#fingerprinting`, `#escape-sequences`, `#privacy`, `#security`

---

<a id="item-tech-news-7"></a>
### [China's First Mandatory L2 Driver-Assistance Standard Takes Effect January 1, 2027](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 7.0/10

China's State Administration for Market Regulation announced on December 30 that GB 47955—2026, the safety requirements standard for intelligent connected vehicle combined driving assistance systems, takes effect January 1, 2027. It is the country's first mandatory national standard for L2 combined driving assistance and divides functions into three categories: basic single-lane, basic multi-lane, and navigational driving assistance. The standard also sets requirements for driver state monitoring and human-machine interaction, clarifies the boundary of responsibility between driver and system, and adds data-recording obligations alongside test scenarios drawn from typical Chinese roads, including recognizing and responding to construction zones and navigating roundabouts. The source announcement gives no detail on transition arrangements for models already on sale or on the specific test thresholds involved.

telegram · zaihuapd · Dec 30, 13:38

**「Background」** The standard was developed under the Ministry of Industry and Information Technology and formally issued by the market regulator and the national standardization committee in late June 2026, with the January 1, 2027 effective date already attached at publication. The December 30 notice confirms that implementation timeline rather than introducing a new text.

**「Impact」** For automakers and ADAS suppliers selling in China, driver monitoring, human-machine interaction design, data logging, and performance in scenarios such as construction zones and roundabouts become mandatory compliance items tied to how a feature is classified among the three categories, so L2 systems that previously relied on voluntary standards will need to be validated against the national standard before the 2027 effective date.

<details><summary>References</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20260701A07LSK00">GB 47955 - 2026 ...</a></li>
<li><a href="https://finance.sina.com.cn/tech/roll/2026-07-02/doc-inifkixy0455182.shtml">finance.sina.com.cn/tech/roll/ 2026 -07-02/doc-inifkixy0455182.shtml</a></li>

</ul>
</details>

**Tags**: `#自动驾驶`, `#L2 辅助驾驶`, `#汽车安全`, `#技术标准`, `#中国监管`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Fed Minutes Signal More Rate Hikes, Some Open to Bigger Move](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

Minutes from the Federal Reserve's Dec. 8-9 meeting show almost all officials expect further interest-rate increases, with a couple saying a larger 0.5-percentage-point move could be appropriate if inflation fails to make convincing progress toward 2%. The Fed unanimously raised its key overnight borrowing rate to a range of 4%-4.25% at that meeting, and its projections pointed to at least two additional increases in 2027.

rss · CNBC Finance · Dec 30, 19:43

**「Background」** Inflation has remained above the Fed's 2% target for nearly six years, and officials attributed persistent price pressures to demand for data-center inputs, elevated energy prices and costs passed through from tariffs.

**Tags**: `#Federal Reserve`, `#Monetary Policy`, `#Interest Rates`, `#Inflation`, `#FOMC`

---

<a id="item-finance-news-2"></a>
### [China regulator sets ten rules for food-delivery subsidies](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

China's State Administration for Market Regulation on Dec. 30 issued ten rules on food-delivery platform subsidies, barring platforms from forcing or effectively forcing restaurants to join subsidy campaigns or making merchants or riders bear the cost. Platforms must disclose subsidy amounts, types and start and end times at least seven days in advance, and long-term, large-scale subsidies aimed at excluding or restricting competitors are prohibited.

telegram · zaihuapd · Dec 30, 12:53

**「Background」** The rules follow a public consultation on an earlier draft, which the regulator said was needed to curb irrational competition caused by platform subsidy and price battles.

<details><summary>References</summary>
<ul>
<li><a href="https://cbgc.scol.com.cn/news/7681452">市 场 监 管 总 局 就《 外 卖 平 台 补 贴 行 为 规 范 十 条 》公开征求意见|川观新闻</a></li>
<li><a href="https://m.21jingji.com/article/20260617/herald/35a8a7aa6ca94241ae41065c909c2303.html">市 场 监 管 总 局 就《 外 卖 平 台 补 贴 行 为 规 范 十 条 》公开征求意见 - 21财经</a></li>

</ul>
</details>

**Tags**: `#China regulation`, `#food delivery platforms`, `#platform economy antitrust`, `#gig workers and riders`, `#competition policy`

---

<a id="item-finance-news-3"></a>
### [China Regulators Inspect BYD, Seres and Others Over Supplier Payment Terms](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

China's Ministry of Industry and Information Technology, working with the State Administration for Market Regulation, sent teams including third-party experts to BYD, Seres, SAIC, Sunwoda and CALB to examine their payment methods and actual payment cycles and press them to comply with the Regulations on Ensuring Payment of Small and Medium-sized Enterprise Accounts. The ministry said it will set up a regular supervision and inspection mechanism that surveys and publicly releases assessments of how automakers and battery makers pay their suppliers.

telegram · zaihuapd · Dec 30, 10:01

**「Background」** The revised regulation, in force since June 1, 2025, bars large buyers from making payment to small and medium-sized suppliers conditional on first receiving money from a third party \[tool-1-1\]. After it took effect, major automakers including BYD, GAC and Geely announced they would shorten payment terms to the regulation's cap of no more than 60 days \[tool-1-3\].

**「Impact」** Small and medium-sized parts, materials and battery suppliers, which depend on these payments for working capital, are the group the effort targets, and the plan to publish assessments would expose the named automakers' and battery makers' payment records to outside scrutiny.

<details><summary>References</summary>
<ul>
<li><a href="https://zh.wikisource.org/wiki/%E4%BF%9D%E9%9A%9C%E4%B8%AD%E5%B0%8F%E4%BC%81%E4%B8%9A%E6%AC%BE%E9%A1%B9%E6%94%AF%E4%BB%98%E6%9D%A1%E4%BE%8B_%282025%E5%B9%B4%29">保 障 中 小 企 业 款 项 支 付 条 例 ( 2025 年) - 维基文库，自由的图书馆</a></li>
<li><a href="https://news.qq.com/rain/a/20250611A04LGS00">供 应 商 苦“ 账 期 ”久矣！ 广 汽 /比亚迪/吉利等集体宣布缩短至 60 ...</a></li>
<li><a href="https://libattery.ofweek.com/2026-07/ART-36001-8460-30692939.html">libattery.ofweek.com/ 2026 -07/ART-36001-8460-30692939.html</a></li>

</ul>
</details>

**Tags**: `#China regulation`, `#supply chain finance`, `#automotive`, `#battery`, `#SME payments`

---

<a id="item-finance-news-4"></a>
### [Report: Samsung Seeks 30% Mobile DRAM Price Increase From Apple](https://en.sedaily.com/article/20132686) ⭐️ 7.0/10

The Seoul Economic Daily reported that Samsung sought a roughly 30% price increase from Apple for mobile DRAM—the memory chips used in smartphones—and that Apple reportedly accepted. The report also said mobile DRAM contract prices could rise by as much as 21% quarter-on-quarter in the first quarter of 2027.

telegram · zaihuapd · Dec 31, 00:47

**「Background」** The report links the tighter mobile DRAM supply to chipmakers shifting production capacity toward high-bandwidth memory \(HBM\) and server DDR5 chips, leaving less capacity for phone memory.

**「Impact」** If similar increases spread across suppliers, they would raise component costs for smartphone makers such as Apple, while the report's declines in NAND flash prices point to lower costs for makers of flash-storage products.

**Tags**: `#移动DRAM`, `#存储芯片价格`, `#三星电子`, `#苹果`, `#半导体供应链`

---
{% endraw %}
