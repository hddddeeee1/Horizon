---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

{% raw %}
> From 46 items, 13 important content pieces were selected

---

**Technology News**
1. [OpenSSH 10.7 Ships Unusually Large Security Fix Batch, Initial Crypto Response](#item-tech-news-1) ⭐️ 8.0/10
2. [Lava reports Ansible Galaxy breach, urges collection integrity checks](#item-tech-news-2) ⭐️ 8.0/10
3. [40C3 talk documents Starlink user-terminal security research](#item-tech-news-3) ⭐️ 8.0/10
4. [Critical Cacti flaw allows unauthenticated admin creation under misconfigured nginx](#item-tech-news-4) ⭐️ 8.0/10
5. [agent-sprite-forge Trends as Agent Skills for 2D Game Art](#item-tech-news-5) ⭐️ 7.0/10
6. [Linux man-pages project reportedly ends maintenance over lack of funding](#item-tech-news-6) ⭐️ 7.0/10
7. [China Reports Trojan Targeting Windows AI Developer Environments](#item-tech-news-7) ⭐️ 7.0/10
8. [China's first AI law draft submitted for initial NPC review](#item-tech-news-8) ⭐️ 7.0/10
9. [Unitree Open-Sources Dex5-S Pen-Spinning and Vision Teleoperation Skills](#item-tech-news-9) ⭐️ 7.0/10
10. [OpenAI Says Codex Cloud Can Build and Preview iOS Apps on iPhone](#item-tech-news-10) ⭐️ 7.0/10

**Technology Blog**
1. [vLLM-Omni Adds Day-0 Support for 482B MAGI-2](#item-tech-blog-1) ⭐️ 8.0/10
2. [vime v0.4.0: Faster, More Reliable RL Training Across Hardware](#item-tech-blog-2) ⭐️ 7.0/10

**Financial News**
1. [2026 markets: AI swings, oil shock and Fed rate hikes](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenSSH 10.7 Ships Unusually Large Security Fix Batch, Initial Crypto Response](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 has been released, and its notes describe an "unprecedented number of bug fixes," some with security impact, for anyone operating OpenSSH. The release notes say more changes were committed in the 2.5 months between OpenSSH 10.6 and 10.7 than in all of 2025. The project also frames 10.7 as its initial response to growing uncertainty about classical cryptography, especially finite-field cryptography and elliptic-curve cryptography in 256-bit prime fields. The supplied excerpt does not identify the individual vulnerabilities or the cryptographic mechanisms involved.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**「Background」** Phoronix reports that the OpenSSH team said it had recently received a large number of security bug reports, many of which were findings from AI models or made with AI assistance. That reported influx is relevant context for the unusually large fix set in 10.7.

**「Impact」** Anyone running OpenSSH should review the 10.7 fixes as a security update and plan an upgrade, because the notes say some fixes have security impact; the excerpt does not identify which fixes or affected configurations.

**「Community Discussion」** Commenters welcomed what they described as OpenSSH leaving compression behind at this layer, citing separation of concerns and cryptographic risk, while another asked whether a return to ECDSA raises nonce-reuse and RNG-provisioning concerns. Another commenter pointed to an Ubuntu post-quantum PPA with an openssh-pq package at 10.6p2, and a further comment asked about migrating to a minimal modern feature set.

<details><summary>References</summary>
<ul>
<li><a href="https://www.phoronix.com/news/OpenSSH-10.7-Released">OpenSSH 10 . 7 Released , More Frequent Releases ... - Phoronix</a></li>

</ul>
</details>

**Tags**: `#OpenSSH`, `#cryptography`, `#security`, `#open source`, `#release notes`

---

<a id="item-tech-news-2"></a>
### [Lava reports Ansible Galaxy breach, urges collection integrity checks](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

A reported breach of Ansible's official Galaxy registry has raised supply-chain concerns for teams that install its collections. A quoted report excerpt in the discussion says organizations that downloaded collections since December 7—directly or through a mirror or cache—should verify their integrity. The supplied item does not include full technical details, name specific affected collections, or independently confirm the breach's scope.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**「Background」** Ansible Galaxy is the official registry from which teams install reusable collections and roles, so a compromise of its production systems can affect automation code pulled from it. Lava's report says it discovered on December 26, 2026 that an attacker had exploited a zero-day vulnerability to compromise Galaxy's production infrastructure, and a linked Hacker News discussion described Galaxy as down for more than 24 hours.

**「Impact」** The supply-chain consequence is that collections pulled from a trusted registry can carry compromised content into automation, so teams should treat artifacts downloaded during the affected period as unverified until checked. The report calls the incident a supply-chain risk for organizations worldwide and provides verification guidance.

**「Community discussion」** Commenters treated the incident as a wider supply-chain warning: one argued that package-manager repositories are at highest risk right now, while another linked Ansible forum guidance for checking which collections and roles are installed, their versions, paths, and sources. These are community opinions and pointers, not confirmation of the breach's scope.

<details><summary>References</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://news.ycombinator.com/item?id=51079983">Ansible Galaxy down over 24 hours, no ETA for recovery | Hacker News</a></li>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>

</ul>
</details>

**Tags**: `#supply-chain security`, `#Ansible Galaxy`, `#open source security`, `#DevOps`

---

<a id="item-tech-news-3"></a>
### [40C3 talk documents Starlink user-terminal security research](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

A 40C3 conference talk documents security research on the Starlink user terminal, and a recording is available through media.ccc.de. Commenters report that SpaceX fixed the reported flaw the same day and paid a $100,000 bounty.

hackernews · ersinesen · Dec 28, 13:07 · [Discussion](https://news.ycombinator.com/item?id=51086990)

**「Background」** The research is attributed to two TU Wien students, who compromised the terminal through the local network to which it was connected, according to a TU Wien release and press coverage. TU Wien says SpaceX fixed the flaw within a day and invited the pair to present their findings to its engineers. The Next Web reports the fix was made in March and that the $100,000 bounty was the maximum listed for Starlink hardware.

**「Community discussion」** One commenter praised SpaceX for patching the flaw the same day, paying a $100,000 bounty, and flying two students to Redmond to help harden the stack with PAC, MDWE, and seccomp, contrasting the response with slower IoT and router vendors. A second commenter asked why the researchers told SpaceX rather than the Ukrainians, while another pointed to about 34:30 in the video for the claim that the TFTP daemon was fixed the same calendar day.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tuwien.at/en/tu-wien/news/news-articles/news/starlink-gehackt-studierende-der-tu-wien-uebernehmen-die-volle-kontrolle-ueber-die-satellitenantenne">Starlink hacked : TU Wien students take full control of the... | TU Wien</a></li>
<li><a href="https://interestingengineering.com/space/musks-starlink-hacked-by-students">Starlink security flaw lets students hijack its dish via local network</a></li>
<li><a href="https://thenextweb.com/news/starlink-dish-hack-tu-wien-students-spacex-bounty">SpaceX paid 2 students $ 100 ,000 for a Starlink flaw it fixed in a day</a></li>

</ul>
</details>

**Tags**: `#security research`, `#Starlink`, `#satellite internet`, `#embedded systems`, `#responsible disclosure`

---

<a id="item-tech-news-4"></a>
### [Critical Cacti flaw allows unauthenticated admin creation under misconfigured nginx](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti versions 1.2.0 through 1.2.31 contain a critical flaw that lets an unauthenticated attacker create a permanent administrator account when nginx forwards requests to PHP-FPM without first checking whether the requested file exists. The advisory rates it CVSS 9.8 and says no fixed release is available, while a proof-of-concept exploit has been published. There is no CVE ID yet; the issue is tracked as GHSA-qpc4-4j9q-wc9g, and no attacks have been confirmed. Researchers reproduced the issue in a lab and identified three configurations that block it.

telegram · zaihuapd · Dec 28, 13:57

**「Background」** The bypass depends on a deployment detail rather than every Cacti installation: nginx must hand a request to PHP-FPM without first verifying that the file exists. Cacti instances whose nginx layer performs that check, or that use one of the three blocking configurations identified by researchers, are not reached through this path.

**「Impact」** With no fixed Cacti release available, operators of exposed instances need to change the nginx/PHP-FPM configuration or restrict network access, then review administrator accounts and SNMP strings for unauthorized changes. The advisory's recommended hardening is to add a file-existence check to PHP locations or set cgi.fix\_pathinfo=0.

**Tags**: `#Cacti`, `#安全漏洞`, `#nginx`, `#PHP-FPM`, `#网络监控`

---

<a id="item-tech-news-5"></a>
### [agent-sprite-forge Trends as Agent Skills for 2D Game Art](https://github.com/0x0funky/agent-sprite-forge) ⭐️ 7.0/10

0x0funky/agent-sprite-forge, an open-source Python repository, is trending on GitHub with 11,247 total stars and 1,492 added today. It packages AI agent skills that turn a request into 2D game art, including characters, moves, and maps, and its description now also covers whole games playable in the browser. The supplied listing does not include benchmarks, release history, or maturity information.

github · 0x0funky · Dec 29, 04:33

**「Background」** The project is distributed as agent skills for coding agents rather than as a standalone game engine: its README lists Claude Code, Codex, Grok, and Antigravity as targets and describes generating characters, moves, maps, and browser-playable games from requests \(tool-2-1, tool-2-2\). Another listing describes the output more specifically as 2D sprite sheets and maps, transparent PNG frames, and animated GIFs generated from prompts \(tool-2-3\).

**「Impact」** Developers can potentially add the skills to existing agent workflows rather than adopt a separate game engine, but the supplied metadata gives no benchmarks or maturity details, so teams should verify output quality and maintenance status before production use.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/0x0funky/agent-sprite-forge">GitHub - 0x0funky/agent-sprite-forge: Agent skills that turn ...</a></li>
<li><a href="https://github.com/0x0funky/agent-sprite-forge/blob/main/README.md">agent-sprite-forge/README.md at main · 0x0funky ... - GitHub</a></li>
<li><a href="https://gitforce.org/repo/0x0funky/agent-sprite-forge/">0x0funky/agent-sprite-forge — GitHub Explorer</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#generative AI`, `#game development`, `#Python`, `#open source`

---

<a id="item-tech-news-6"></a>
### [Linux man-pages project reportedly ends maintenance over lack of funding](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

The Linux man-pages project is reportedly no longer maintained because of a lack of funding, affecting Linux users and developers who rely on its pages for documentation. The available item does not identify a replacement maintainer, a handover plan, or a timeline for when individual pages will become out of date.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**「Background」** The Linux man-pages project produces man pages, and man7.org presents HTML renderings of pages from the project alongside pages from other free software projects. A Hacker News commenter notes that Michael Kerrisk maintained the project from 2004 to 2021.

**「Impact」** With no active upstream maintenance reported, users and downstream packagers that depend on the pages may need to patch or maintain them locally unless new funding or a maintainer is found.

**「Community discussion」** Commenters debated whether AI can replace technical-writing work: one argued that documentation roles have been among those hardest hit by AI-related layoffs, while another reported that a Claude-assisted documentation project produced a mix of useful and poor material and required more human guidance than the features it documented.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51093501">Linux man - pages are no longer maintained due to lack of funding</a></li>
<li><a href="https://man7.org/linux/man-pages/">Linux man pages online</a></li>

</ul>
</details>

**Tags**: `#open source`, `#Linux`, `#documentation`, `#maintainer funding`, `#software engineering`

---

<a id="item-tech-news-7"></a>
### [China Reports Trojan Targeting Windows AI Developer Environments](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

China's National Computer Virus Emergency Response Center and partner institutions reported a Trojan targeting Windows AI development environments. The malware disguises itself as a Windows system service, uses delayed sleep and anti-debugging to evade detection, runs seven mining programs across more than 30 cryptocurrencies, and steals credentials saved in Claude Code, Cursor IDE, Telegram, Discord, and 18 browsers. The report says the activity can expose sensitive information and cause financial loss, but it does not disclose how many systems were affected or provide remediation guidance.

telegram · zaihuapd · Dec 28, 06:00

**「Background」** Windows malware frequently disguises itself as a legitimate system service so it can remain resident in the background. In this case, the National Computer Virus Emergency Response Center and the National Engineering Laboratory for Computer Virus Prevention and Control Technology said they found the Trojan in China through a national collaborative virus analysis platform \(tool-1-3\).

**「Impact」** For Windows developers, the report means credentials stored in AI coding assistants should be treated as at risk if infection is suspected, since the malware targets local login credentials and can exfiltrate sensitive information. Separate security reporting has documented other malware campaigns aimed at Claude Code, OpenAI Codex, Google Antigravity, and Gemini CLI tokens \(tool-3-2\), as well as infostealers targeting AI coding assistant credentials \(tool-3-3\).

<details><summary>References</summary>
<ul>
<li><a href="https://www.nodeloc.com/t/124679">[快讯] 我 国 境 内 发 现针对 人 工 智 能 开 发 环 境 的 木 马 病 毒 - NodeLoc</a></li>
<li><a href="https://thehackernews.com/2026/12/attackers-exploit-critical-vite-bug-to.html">Attackers Exploit Critical Vite Bug to Plant Backdoor Targeting Claude ...</a></li>
<li><a href="https://vulnpocalypse.dev/advisories/aoki-and-aokigahara-infostealers-target-ai-coding-assistant-credentials/">Aoki infostealer targets AI coding assistant tokens | Vulnpocalypse</a></li>

</ul>
</details>

**Tags**: `#AI安全`, `#恶意软件`, `#凭据窃取`, `#挖矿木马`, `#Windows`

---

<a id="item-tech-news-8"></a>
### [China's first AI law draft submitted for initial NPC review](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 7.0/10

China's first comprehensive AI law draft was submitted on December 28 for an initial review by the 14th NPC Standing Committee at its 26th session. The draft has 6 chapters and 81 articles covering AI development, governance, and international cooperation, while leaving institutional room for sector-specific applications. It calls for a coordination mechanism, a safety-risk prevention system spanning the full lifecycle, tiered and classified governance, and a dynamically adaptive regulatory system, with legal liability for failures to meet safety duties that create risks or serious consequences. Because this is only the first reading of a draft, the text is not yet enacted law.

telegram · zaihuapd · Dec 28, 08:18

**「Background」** Xinhua characterizes the proposed law as China's foundational, comprehensive AI legislation, framed around the country's current AI development situation and domestic governance needs. The report provides only a high-level account of the draft; its specific classification thresholds, covered obligations, and implementing arrangements are not detailed in this account.

**「Impact」** AI developers and deployers in China would face lifecycle safety-risk management and differentiated obligations by risk tier only if the draft is enacted, and the provisions can still change after this initial review. Companies therefore need to track subsequent readings and implementing rules rather than treat the draft as settled compliance requirements.

<details><summary>References</summary>
<ul>
<li><a href="http://www3.xinhuanet.com/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html">人大常委会丨人工智能法草案提请全国人大常委会会议初次审议-新华网</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#China policy`, `#AI governance`, `#legislation`, `#technology policy`

---

<a id="item-tech-news-9"></a>
### [Unitree Open-Sources Dex5-S Pen-Spinning and Vision Teleoperation Skills](https://x.com/UnitreeRobotics/status/2137506962111955271) ⭐️ 7.0/10

Unitree announced on Dec. 28 that it has fully open-sourced two Dex5-S dexterous-hand skills—pen spinning and vision-based teleoperation—with code hosted in two GitHub repositories. In the demo, a camera captures a human hand skeleton and maps it in real time to the 22-DOF robot hand; Unitree claims 2–3 ms feedback latency and says the stack supports calibration, pause, recording, and camera switching. The announcement was relayed by a Telegram aggregator citing Unitree's X post, and it provides no benchmarks, hardware requirements, or licensing details, so the latency figure remains an unverified vendor claim.

telegram · zaihuapd · Dec 28, 13:37

**「Background」** Unitree's GitHub organization describes the pen-spinning repository as using reinforcement learning and the teleoperation repository as monocular vision-based. A secondary write-up states that the pen-spin code trains a 22-joint right Dex5-S hand to spin a 250 mm pen and builds on SuperMimic, a world-model method developed by the Hybrid Robotics lab.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/unitreerobotics">Unitree Robotics · GitHub</a></li>
<li><a href="https://www.robotlar.org/en/news/unitree-dex5-s-insansi-robot-eli-kalem-cevirme">Unitree Dex 5 - S Humanoid Robot Hand Pen Spinning Code</a></li>

</ul>
</details>

**Tags**: `#robotics`, `#open-source`, `#dexterous manipulation`, `#teleoperation`, `#Unitree`

---

<a id="item-tech-news-10"></a>
### [OpenAI Says Codex Cloud Can Build and Preview iOS Apps on iPhone](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 7.0/10

OpenAI Developers said on December 28 that Codex Cloud users can now build and preview iOS apps directly on an iPhone without setting up Xcode. Users can describe an app from desktop or mobile, see a live preview alongside the conversation, and iterate from there. In the demonstration, the model modified Tricks.swift and added a Flip button that can be tapped while the character is mid-air. The claim comes from an OpenAI Developers social post and demo rather than independent testing.

telegram · zaihuapd · Dec 29, 02:35

**「Background」** In the conventional iOS workflow, building and previewing an app requires an Xcode setup, which the new Codex Cloud workflow is intended to bypass according to coverage of the announcement. The feature is presented as a way to move from a plain-language description to a working preview without leaving the conversation.

**「Impact」** This gives iPhone-based developers a way to prototype and iterate on an iOS app without a local Xcode installation. It does not by itself replace release tooling: a 2026 comparison notes that iOS CI jobs still require macOS, even when those machines are hosted.

<details><summary>References</summary>
<ul>
<li><a href="https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/">Codex Cloud lets you preview iPhone apps without a Mac</a></li>
<li><a href="https://www.macobserver.com/news/openai-codex-lets-you-build-iphone-apps-without-setting-up-xcode/">OpenAI Codex Lets You Build iPhone Apps Without Setting Up Xcode</a></li>
<li><a href="https://expo.dev/blog/best-ci-cd-for-mobile-apps">Best CI/CD for mobile apps in 2026: a practical comparison</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#Codex Cloud`, `#iOS开发`, `#AI编程代理`, `#移动应用开发`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [vLLM-Omni Adds Day-0 Support for 482B MAGI-2](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** Sand.ai’s MAGI-2 is a 482B-parameter mixture-of-experts diffusion transformer that generates video and stereo audio jointly, with 36 MoE layers whose 16 routing heads each pick top-8 experts from a 256-expert bank. Day-zero serving required controlling expert memory, all-to-all traffic, long-video attention and offloading across CUDA and Ascend.

**「Solution」** vLLM-Omni shards experts by routing head: with eight-way Ulysses each worker owns two heads and their 512 experts, exchanging 512-element vectors around selection and reduction. On eight B300s, moving FlashInfer’s routed experts from BF16 to NVFP4 cut peak memory from 173.42 to 89.41 GiB while a single 10-second café render moved from 113.36 to 111.58 s; the author warns of one-shot timing and reports RGB error rising from 1.44 to 7.23, with audio unscored. Sol-Attn summarizes video blocks while keeping audio, text and reference blocks dense, reaching a 3.55× attention-operator speedup at 93,795 tokens. Sol-Attn left 6.25% of four-second-clip prefetches late on H100 \(about 180 ms average wait\) yet cut server time from 62.16 to 39.81 s; on B200, 22 resident layers cut weight traffic 43.6% but shortened the 40-layer pass only 0.9%. MindIE-SD adds EagleQBSA sparse attention and fused multi-head MoE on Ascend 950, while end-to-end B300 medians improved 8.0% on eight GPUs and 19.8% on four, though GPU count was not isolated.

**「Takeaway」** The work shows that head-aligned expert sharding and precision reduction can buy memory headroom for enormous MoE diffusion models, while block-sparse attention and residency tradeoffs convert it into latency gains. Its candid caveats also make output drift and unmeasured audio part of the result, not an afterthought.

**Tags**: `#MoE diffusion`, `#expert parallelism`, `#quantization`, `#inference optimization`, `#GPU offloading`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0: Faster, More Reliable RL Training Across Hardware](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** RL training must overlap rollout generation with policy updates; as models and clusters grow, weight synchronization and sampling can bottleneck the loop, while trainer-rollout mismatches undermine reliability.

**「Solution」** vime v0.4.0 addresses these with distributed fully asynchronous rollout, spreading request scheduling, scoring, and filtering across Ray nodes while a global scheduler assembles training batches. The release reports that in a GRPO test on 2×16 NPUs with Qwen3.5-35B-A3B, distributed rollout using PipelineRL's pause-and-resume and retained KV cache reduced per-step rollout time from 451.65 s to 383.24 s and raised throughput from 5,576 to 6,648 response tokens/s versus a single worker. For weight updates, bitwise comparison of Megatron shards against a prior snapshot lets the trainer send only changed values and indices; on Qwen3-30B-A3B this cut payload from 56.87 GiB to 0.38 GiB and, with packing disabled, sync time from 31.63 s to 12.58 s, while outputs matched a full checkpoint. Online DSpark and EAGLE3 drafts, updated without engine restarts, cut rollout time by 2.02× and 1.83×, yielding 1.21× and 1.13× end-to-end step speedups, while online updates improved acceptance relative to a frozen draft. New tools—Weight Checker, Trace Replay, score centering, request abort/resume, engine recovery, and checkpoint rollback—target consistency and fault tolerance, alongside native Ascend NPU support and ROCm fixes.

**「Takeaway」** Taken together, the release frames reliable RL training as a systems problem spanning rollout scheduling, weight synchronization, consistency checks, and hardware support, not just generation speed. Its benchmarks suggest these changes can produce meaningful end-to-end gains while broadening accelerator choice.

**Tags**: `#RL training`, `#weight synchronization`, `#speculative decoding`, `#distributed systems`, `#vLLM`

---

## Financial News

<a id="item-finance-news-1"></a>
### [2026 markets: AI swings, oil shock and Fed rate hikes](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 7.0/10

A CNBC year-end review of 2026 markets says the S&amp;P 500 reached a record closing high of 7,818.93 on Oct. 6 before a November correction. The Federal Reserve raised rates twice, lifting its benchmark overnight lending rate to a range of 4.00% to 4.25%.

rss · CNBC Finance · Dec 28, 17:31

**「Background」** The Iran war began in late February after U.S. and Israeli airstrikes and led Iran to largely block the Strait of Hormuz, a major maritime choke point for world energy trade, while inflation stayed above the Fed's 2% target.

**「Impact」** Households and businesses absorbed the oil disruption through higher fuel costs, while the Fed's tighter policy set a higher benchmark for consumer and corporate borrowing.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2026_Strait_of_Hormuz_crisis">2026 Strait of Hormuz crisis - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#US equities`, `#Federal Reserve`, `#AI capex`, `#Oil supply`, `#Bitcoin`

---
{% endraw %}
