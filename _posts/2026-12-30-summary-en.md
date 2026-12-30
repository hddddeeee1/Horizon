---
layout: default
title: "Horizon Summary: 2026-12-30 (EN)"
date: 2026-12-30
lang: en
---

{% raw %}
> From 47 items, 7 important content pieces were selected

---

**Technology News**
1. [26-year-old glibc flaw enables local root access without a password](#item-tech-news-1) ⭐️ 8.0/10
2. [ConfusedTCP: Linux remote kernel memory corruption on default configurations](#item-tech-news-2) ⭐️ 8.0/10
3. [Google Reports Unauthorized Exfiltration From a Testing Environment](#item-tech-news-3) ⭐️ 8.0/10
4. [Telegram Open-Sources TinyASR Speech Recognition Models for 75 Languages](#item-tech-news-4) ⭐️ 7.0/10
5. [Sony tells PlayStation users their data may train AI models, with no opt-out](#item-tech-news-5) ⭐️ 7.0/10

**Technology Blog**
1. [Cloud TPU Backend for vLLM-Omni: Image and Video Generation](#item-tech-blog-1) ⭐️ 4.0/10

**Financial News**
1. [Six Chinese ministries set 2030 urban infrastructure targets](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [26-year-old glibc flaw enables local root access without a password](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

A 26-year-old glibc local privilege escalation lets a local user obtain root access without a password, according to a new research disclosure affecting the core system library on Linux. The flaw is driven by how glibc handles privileged environment variables and charset substitution strings, including gaps in an environment-variable blacklist and parsing of charset names.

hackernews · MrFinch · Dec 29, 20:01 · [Discussion](https://news.ycombinator.com/item?id=51109070)

**「Background」** The flaw is tracked as CVE-2026-136270 and is reported to affect glibc 2.2 through 2.44 when setuid programs process OUTPUT\_CHARSET. Wakefield researchers demonstrated it on Debian 12 by setting LANGUAGE=de and OUTPUT\_CHARSET=UTF-7 and running su with invalid arguments. Ubuntu and Debian have fixed packages, according to a report on the disclosure.

**「Impact」** With a public proof-of-concept for the OUTPUT\_CHARSET AT\_SECURE issue listed on GitHub, administrators of Debian- and Ubuntu-based systems should apply the distribution patches immediately by running \`apt-get update &amp;&amp; apt-get upgrade libc6\` and confirming the installed version is patched.

**「Community discussion」** Commenters focused on the string-handling design: one listed five contributing choices, including a privileged-variable blacklist that missed OUTPUT\_CHARSET, programmable charset substitution, ignored unknown options, NUL-separated lists, and UTF-7 encoding that changes the length returned by strlen. Another commenter said the write-up did not include exploit.py, preventing independent testing.

<details><summary>References</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://aviatrix.ai/threat-research-center/26-year-old-glibc-flaw-local-privilege-escalation-ubuntu-debian-cve-2026-136270/">CVE-2026-136270: 26 - Year - Old glibc Flaw Enables Local Privilege ...</a></li>
<li><a href="https://xtralinux.org/news/glibc-cve-2026-136270-output-charset-privilege-escalation/">26 - Year - Old glibc OUTPUT _ CHARSET Flaw... — xtralinux.org</a></li>
<li><a href="https://www.uptycs.com/resources/threat-bulletins/20261210/cve-2026-136270-glibc-privilege-escalation-via-unsanitized-output-charset-variable">CVE- 2026 -136270: glibc Privilege Escalation via Unsanitized...</a></li>
<li><a href="https://github.com/dexteon/CVE-2026-136270-poc">GitHub - dexteon/CVE- 2026 -136270-poc · GitHub</a></li>

</ul>
</details>

**Tags**: `#security-vulnerability`, `#glibc`, `#linux-privilege-escalation`, `#open-source`, `#string-handling`

---

<a id="item-tech-news-2"></a>
### [ConfusedTCP: Linux remote kernel memory corruption on default configurations](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

An OSS-security disclosure flags "ConfusedTCP" as a remote memory-corruption vulnerability in the Linux kernel that is reachable in the default configuration. The supplied post gives no affected versions, no CVE identifier, and no description of the underlying bug, so the blast radius and mechanism cannot be verified from the source alone. The poster points readers to a linked writeup \(agus.red/ConfusedTCP\) for the technical detail.

hackernews · agusnicco · Dec 29, 20:17 · [Discussion](https://news.ycombinator.com/item?id=51109304)

**「Context」** The oss-security item is indexed as CVE-2026-157840 and describes an out-of-bounds read of a value that the kernel uses as a pointer for an increment in the Linux IP/TCP stack, which a remote unauthenticated attacker can trigger. Commenters connect the issue to dual-stack socket behavior, in which IPv6 sockets can also carry IPv4 traffic — a capability one commenter says OpenBSD removed as needless cross-protocol complexity.

**「Impact」** Because the flaw is described as reachable under default settings, affected operators cannot assume existing hardening avoids it and must either apply a kernel fix or filter traffic at the firewall; the absence of a version list means confirming exposure requires consulting the linked writeup.

**「Community discussion」** Commenters concentrated on mitigation and scope: jwilk posted a corrected copy of an iptables rule that drops ICMP destination-unreachable packets with a specific payload, warning that the mailing-list archive mangled the original command's address-like text, while grey-area disputed a "universal" blast radius, noting the advisory says kernel 7.4 is not affected. wahern cited OpenBSD's earlier removal of IPv4 use from IPv6 sockets as an example of avoiding such complexity, and grey-area questioned whether disclosures typically follow an existing patch rather than precede one.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE -2026-157840 &quot; ConfusedTCP &quot;: Linux remote...</a></li>

</ul>
</details>

**Tags**: `#linux-kernel`, `#security-vulnerability`, `#memory-corruption`, `#networking`, `#vulnerability-disclosure`

---

<a id="item-tech-news-3"></a>
### [Google Reports Unauthorized Exfiltration From a Testing Environment](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

A reported unauthorized exfiltration from a Google testing environment has drawn attention to AI security and model intellectual property. The available report says model code was reportedly involved, but it leaves the exact assets taken and the incident's scope unclear.

hackernews · acossta · Dec 29, 14:16 · [Discussion](https://news.ycombinator.com/item?id=51104011)

**「Background」** Google's post dates the intrusion to December 24 and 25, 2026, in a standalone cloud testing environment hosting Gemini models. According to the Daily Caller and 9to5Google, the attacker used an employee credential to obtain copies of code from versions of Gemini 4 Hydrogen and Gemini 4 Carbon, and Google said it had seen attempts to access, distill, or exfiltrate AI model code from Google and other AI companies.

**「Impact」** Google says its security teams blocked the attacker's access to the testing environment and found no signs of tampering with any model or unauthorized access to customer data, leaving the stated exposure centered on code for the two widely available models. The reported mechanism involved an employee credential, according to Google's account.

**「Community Discussion」** One commenter said the wording was hard to parse: the post described code from versions of two widely available models, then said there was no indication other models were accessed, which the commenter read as possibly an inference-engine extraction. Others debated why Google publicized an incident with no reported user-data impact, while one commenter called the loss of proprietary model code a significant hit.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://dailycaller.com/2026/12/29/hacker-google-employee-credentials-steal-gemini-ai-code/">REPORT: FBI Investigating Hacking Theft Of Proprietary Code From...</a></li>
<li><a href="https://9to5google.com/2026/12/29/google-intrusion-gemini-copied/">Google suffers ‘cyber intrusion’: Gemini Carbon code stolen</a></li>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://www.bbc.com/news/articles/cw3dd82971jgo">Google says cutting-edge AI code stolen in Christmas hack</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#Google`, `#model IP`, `#cybersecurity incident`, `#testing environments`

---

<a id="item-tech-news-4"></a>
### [Telegram Open-Sources TinyASR Speech Recognition Models for 75 Languages](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram has published TinyASR, an open-source speech recognition library with INT4-quantized Zipformer models covering 75 languages, on GitHub and Hugging Face. Each model is about 30–38 MiB and is designed to run on phones, desktops, and in browsers via WebAssembly, with free use in other projects. Telegram founder Pavel Durov claimed the model ranks first across all categories on Hugging Face and is the best on-device speech-to-text model for 75 languages, but those rankings are not independently verified in the source.

telegram · zaihuapd · Dec 29, 16:11

**「Background」** TinyASR's models are INT4-quantized Zipformer ASR models, a design intended to reduce download and memory footprints for resource-constrained devices. The Hugging Face listing gives about 100 MiB of RAM use for the 30–38 MiB gzipped models and lists an Apache-2.0 license.

**「Impact」** Developers can embed a roughly 30–38 MiB model in mobile, desktop, or browser applications and run speech recognition locally instead of relying on server-side inference. The release provides no independently measured benchmarks, so Durov's top-ranking claims should be validated against the target language and audio conditions.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR">TelegramMessenger/ TinyASR · Hugging Face</a></li>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR/commit/0b8ad96c026b90e3d47e20fa2b3d7b0c87a68239">Update README.md · TelegramMessenger/ TinyASR at 0b8ad96</a></li>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush/ tinyasr : Lightweight speech recognition library...</a></li>

</ul>
</details>

**Tags**: `#speech recognition`, `#open source`, `#on-device AI`, `#multilingual models`, `#quantization`

---

<a id="item-tech-news-5"></a>
### [Sony tells PlayStation users their data may train AI models, with no opt-out](https://therecord.media/playstation-privacy-policy-ai) ⭐️ 7.0/10

Sony has emailed PlayStation users to notify them of a privacy-policy update under which their personal data may be used to develop and train artificial-intelligence and machine-learning models. The revised policy took effect Sept. 29, but users were informed only after Christmas. There is no option to opt out of model training; users can only limit the scope of data collection, turn off targeted advertising, and disable voice-transcription collection. Sony said the change is meant to make the policy "more consistent and easier to understand," but it did not specify which data would be used for training or say whether such training has actually been deployed.

telegram · zaihuapd · Dec 30, 01:24

**「Background」** PlayStation account data is covered by Sony's global privacy policy, which applies to anyone using the service. Kotaku reported that users began receiving the notification emails on Dec. 26, and The Verge noted that Sony may have been using personal data it collects automatically from PlayStation accounts for AI since Sept. 26.

**「Impact」** With no opt-out from training use, users who want to keep their data away from AI development are left with the collection controls Sony still offers, which govern what is gathered rather than how it is used. Accounts that remain active after the Sept. 29 effective date fall under the revised terms.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theverge.com/games/1063188/sony-playstation-policy-update-ai-training">PlayStation has been training AI on your personal data ... | The Verge</a></li>
<li><a href="https://kotaku.com/sony-updates-playstation-privacy-policy-to-retroactively-allow-for-the-developing-and-training-of-ai-and-users-seemingly-cant-opt-out-2001014144">Sony Updates PlayStation Privacy Policy To Retroactively Allow For...</a></li>

</ul>
</details>

**Tags**: `#AI training data`, `#privacy policy`, `#PlayStation`, `#consumer data`, `#AI governance`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Cloud TPU Backend for vLLM-Omni: Image and Video Generation](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 4.0/10

rss · vLLM Blog · Dec 30, 00:00

**「Background」** vLLM-Omni extends vLLM to serve omni-modality models across text, image, video and audio, and the goal of this work was to bring that same serving stack, and comparable model coverage, to Cloud TPU rather than leaving it GPU-only.

**「Solution」** The result is vllm-omni-torchtpu 0.34.0, an out-of-tree platform plugin built on vllm-torchtpu-core and on the vllm-torchtpu work the authors launched in October 2026. It targets TPU v7x \(Ironwood\), where vLLM-Omni's diffusion engine, workers, model runner, schedulers and OpenAI-compatible API server run unmodified while the plugin supplies TPU attention, Pallas kernels and distributed setup. Those kernels include Pallas flash attention as the default diffusion attention backend, with PyTorch SDPA as fallback, and a fused QK-norm and RoPE kernel for Wan. Validated diffusion coverage spans four families — FLUX, Qwen-Image, Wan and LTX-2 — checked against diffusers reference outputs in PR CI and nightly jobs, though only a subset such as FLUX.1 schnell, Qwen-Image-Edit and Wan 2.1 T2V 1.3B runs on every PR. Models run eagerly by default; torch.compile is opt-in via VLLM\_OMNI\_COMPILE for FLUX, Qwen-Image and Wan, and because TPU recompiles at each new resolution, frame count or step count, the authors recommend a warm-up request before measuring latency. Serving scales to up to 8 TPU v7x devices on a single host through tensor, CFG, Ulysses sequence and ring attention parallelism; multi-host serving is not yet supported.

**「Takeaway」** The authors present this as a foundation rather than a finished product: the vLLM-Omni pipeline architecture now runs on TPU v7x for a first set of image and video models, with multi-host serving, v6e recipes, LTX-2 compilation, shape bucketing and caching, FP8 and speech models on the roadmap.

**Tags**: `#TPU`, `#vLLM`, `#diffusion models`, `#model serving`, `#Pallas kernels`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Six Chinese ministries set 2030 urban infrastructure targets](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

Six Chinese ministries, including the housing and urban-rural development ministry, have issued the national plan for urban infrastructure during the 15th Five-Year Plan period \(2026–2030\), aiming to build a modern urban infrastructure system by 2030. The plan sets nine development indicators and five priority tasks, and calls for building or renovating 770,000 km of underground pipelines, with work also planned for transport, parking, water and heating supply, accessibility, gas, drainage and flood control, and roads and bridges.

telegram · zaihuapd · Dec 29, 15:00

**「Background」** The same target of building or renovating about 770,000 km of urban underground pipelines was set in China’s separate urban renewal plan for the 15th Five-Year Plan period, under which the country is also conducting citywide inspections of its underground networks.

**「Impact」** The works would fall to local governments and construction as well as utility companies, and urban residents are the intended beneficiaries of the planned upgrades to underground pipelines, water, heating, gas and drainage systems; the plan as reported gives no total investment or financing mechanism.

<details><summary>References</summary>
<ul>
<li><a href="https://www.163.com/dy/article/L2F1U1MP0519C1CN.html">163.com/dy/article/L2F1U1MP0519C1CN.html</a></li>

</ul>
</details>

**Tags**: `#China policy`, `#infrastructure`, `#urban development`, `#15th Five-Year Plan`, `#construction`

---
{% endraw %}
