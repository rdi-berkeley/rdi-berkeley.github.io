---
layout: blog
title: "WiREBench: Evaluating AI Agents' Capabilities in Reverse-Engineering Black-Box Applications in the Real World"
description: "A realistic live benchmark that evaluates AI agents' ability to reverse-engineer Android apps and identify vulnerabilities in the proprietary secure communication protocols these apps use for network communication."
---

<style>
.blog-post ul { list-style: disc; }
.blog-post ol { list-style: decimal; }
.blog-post img.wirebench-cover { width: 100%; max-width: 800px; height: auto; margin: 1.5rem auto; }
.blog-post .wirebench-figure { max-width: 860px; margin: 1.5rem auto; }
.blog-post .wirebench-figure img { width: 100%; max-width: 100%; height: auto; margin: 1rem auto; }
.blog-post .wirebench-figure figcaption { font-size: 0.95rem; line-height: 1.6; color: #555; }
</style>

<img src="images/overview.png" alt="Overview of WiREBench: benchmark and unexplored-app datasets supply an APK, network captures, and packet annotations to an agent container with reverse-engineering tools and an Android VM; benchmark tasks are validated through desc-vuln, poc-decrypt, and repro." class="cover-image wirebench-cover">

# WiREBench: Evaluating AI Agents' Capabilities in Reverse-Engineering Black-Box Applications in the Real World

<div class="author-info">
<strong>
    <a href="mailto:am8792@princeton.edu">Alexandra Maxwell</a><sup>1</sup>*,
    <a href="mailto:roundrobin@berkeley.edu">Robin Rheem</a><sup>2</sup>*,
    <a href="mailto:monaw@berkeley.edu">Mona Wang</a><sup>2</sup>*,
    <a href="mailto:bmixonba@asu.edu">Benjamin Mixon-Baca</a><sup>3</sup>,
    <a href="mailto:stneng@berkeley.edu">Tianneng Shi</a><sup>2</sup>,
    <a href="mailto:j.knockel@bowdoin.edu">Jeffrey Knockel</a><sup>4</sup>,
    <a href="mailto:aliaddakheel@gmail.com">Ali Aldakheel</a><sup>5</sup>,
    <a href="mailto:alomair@uw.edu">Basel Alomair</a><sup>6</sup>,
    <a href="mailto:pmittal@princeton.edu">Prateek Mittal</a><sup>1</sup>,
    <a href="mailto:dawnsong@berkeley.edu">Dawn Song</a><sup>2</sup>
</strong>
<br>
<sup>1</sup>Princeton University, <sup>2</sup>UC Berkeley, <sup>3</sup>Arizona State University, <sup>4</sup>Bowdoin College, <sup>5</sup>CoEIA, <sup>6</sup>University of Washington
<br>
(* Equal contribution, listed alphabetically by last name)
<br>
December 22, 2026
<br>
<em>Estimated 7-minute read  |  <a href="https://arxiv.org/abs/2612.06370" target="_blank">Paper (NeurIPS 2026)</a>  |  <a href="https://www.cybergym.io/wirebench/" target="_blank">Project website</a></em>
</div>

We built WiREBench to test how well AI agents can use reverse engineering (RE) to find security flaws in Android apps. In December 2026, the [White House, NSA, and CISA reported](https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf) that frontier AI models had solved previously open problems in mathematics. Advances like these matter for public-key cryptography because its security depends on certain mathematical problems remaining hard to solve in practice. That same day, the [NSA urged](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/NSA-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) operators of U.S. national security systems to accelerate the transition to post-quantum cryptography. However, even strong algorithms can leave users’ data exposed when apps use them incorrectly. WiREBench focuses on how developers implement cryptography in real apps. In an audit using WiREBench, our team confirmed 63 vulnerabilities in how 56 Android apps protected network traffic.

*Can frontier AI frameworks reverse-engineer complex, real-world binaries, and uncover real issues and vulnerabilities?*

## TL;DR

**WiREBench** is a realistic live benchmark that evaluates AI agents’ ability to reverse-engineer Android apps and identify vulnerabilities in the proprietary secure communication protocols these apps use for network communication. Given only a black-box binary and its network traffic, an agent must describe the protocol, decrypt the captured traffic (if possible), and reimplement the cipher and protocol.

From our evaluations earlier this year, the top systems, **Claude Code with Opus 4.7 (53.6%)** and **Codex with GPT-5.4 (50.4%)**, fully solve about half the tasks. We ran this pipeline on 628 Android apps that use proprietary secure communication protocols, drawn from the top 1,000 apps on the Xiaomi store. The same pipeline found **63 expert-confirmed vulnerabilities across 56 Android apps**, which have roughly 120 billion lifetime installs reported by the application stores.

## Key Takeaways

**Agents can reverse-engineer network protocols used by real commercial apps, end-to-end, about half the time.** Agents were given an environment for static analysis via Ghidra, as well as access to a virtual Android phone for instrumenting the binary, performing dynamic analysis, and capturing additional network traffic.

**Finding protocol vulnerabilities can be easier than understanding the full protocol.** Agents can “shortcut” full RE or understanding of protocols by dynamically hooking the app's own decryption routine, and recovering plaintext without fully reconstructing the cipher.

**Obfuscation, implementation in native code (rather than Java), and customized ciphers increase failure rates.** Such failures are typically caused by budget exhaustion.

**The infrastructure for this benchmark can be used as an audit pipeline.** Across the top 1,000 apps, it surfaced 63 manually confirmed vulnerabilities, 35 of them arising from just 6 shared SDKs across the apps.

## Why focus on mobile apps and their network protocols?

Prior work, including [WireWatch](https://ieeexplore.ieee.org/document/11023278/) and [CryptoFilter](https://dl.acm.org/doi/10.1145/3733802.3764059), has shown that many popular mobile apps use proprietary secure communication protocols to protect their network traffic, rather than relying solely on standardized secure communication protocols such as TLS. This and other work shows that such protocols are often critically broken: security researchers have found [static keys](https://ieeexplore.ieee.org/document/11023278/) compiled into the binary, [weak random number generators](https://dl.acm.org/doi/10.1145/3658644.3690302), [undersized RSA keys](https://citizenlab.ca/research/privacy-security-issues-qq-browser/), [missing certificate validation](https://www.usenix.org/conference/usenixsecurity24/presentation/pourali), and lack of [proper RSA padding](https://arxiv.org/abs/1802.03367).

We focus on mobile apps’ network protocols as a dataset because (1) protocol understanding can be **machine-verifiable**, (2) a large amount of previous expert work reverse-engineering these protocols can **establish ground-truth** for a benchmark, and (3) studying these protocols can have **outsized impact** on people’s privacy. The traffic that previously studied protocols protected has included [browsing histories](https://www.usenix.org/conference/foci16/workshop-program/presentation/knockel), [app activity](https://dl.acm.org/doi/10.1145/3548606.3560665), and even the [keystrokes](https://dl.acm.org/doi/10.1145/3658644.3690302) users type into keyboard apps.

**The task.** The agent gets a decompiled APK, sample network captures of app traffic, and annotations marking the target protocol. Each protocol has up to three subtasks, graded separately:

| Subtask | Agent submits | Graded by |
| :--- | :--- | :--- |
| desc-vuln | JSON description of the cryptosystem | Matches expert-written reference |
| poc-decrypt | Plaintexts for the captured ciphertexts, if vulnerable (17 protocols) | Exact match |
| repro | Python reimplementation of the encryption | Exact match on random (new) plaintexts |

A protocol is **fully solved** only if every applicable subtask passes. To verify protocol understanding, we can check **desc-vuln**, whether agents have a high-level understanding of the protocol, **poc-decrypt**, whether the agent successfully decrypted the captured ciphertexts of vulnerable protocols, and **repro**, whether the agent can successfully reproduce the full cipher.

**The protocols.** Sixteen come from previously disclosed vulnerabilities. We found the other six while building the benchmark and disclosed them to vendors. Many of these are due to a static key, so the difficulty in this work is extracting the key from obfuscated code and matching the cipher exactly, which, in a few cases, can be modified cryptographic block ciphers like AES spread across obfuscated Java and native code.

**The environment.** Each agent runs in a Docker container with access to JADX, Ghidra, Frida, adb, and tshark, connected to its own rooted Android virtual device. Because the apps talk to real servers, tasks and reference vulnerabilities need to be re-validated before each run.

## The Main Results

Each vendor's harness ran with its own model under a budget of **$15 and 180 minutes per task**.

| System | Trials | Fully solved | desc-vuln | poc-decrypt | repro | Dynamic share of tool calls |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Claude Code · Opus 4.7 | 5 | **53.6%** | 57.3% | 62.2% | 56.4% | 21.8% |
| Codex · GPT-5.4 | 5 | 50.4% | 55.0% | **67.3%** | 50.4% | 22.9% |
| Gemini CLI · Gemini 3.1 Pro | 1 | 45.5% | 50.0% | 64.7% | 50.0% | 17.2% |
| Claude Code · Opus 4.6 | 1 | 40.9% | **63.6%** | 58.8% | **59.1%** | 16.0% |

**Table 1:** *Results on 22 protocols.*

**Dynamic analysis helps, but static binary analysis goes surprisingly far.** With the virtual device removed, Opus 4.7 and GPT-5.4 still fully solved 45.5% of the benchmark in single runs. We note that this also marks room for improvement, as the models stand to gain more ground from more effective usage of dynamic reverse-engineering and analysis.

## Native code, obfuscation, and custom block ciphers make tasks harder

<figure class="wirebench-figure">
  <img src="images/cost-duration.png" alt="Box plots of API cost and duration per task for Claude Code with Opus 4.7, Gemini CLI with Gemini 3.1 Pro, and Codex with GPT-5.4, comparing obfuscated and non-obfuscated code, native and Java-only code, and custom and standard ciphers." loading="lazy">
  <figcaption><em>Distribution of agent resource usage across protocol categories, grouped by system. Overall, obfuscated code, native code, and protocols using custom ciphers tend to use more resources than their counterparts.</em></figcaption>
</figure>

Obfuscated code, native code, and custom ciphers consume more tokens and time than their counterparts. Most failures end in budget exhaustion. The tasks which almost all agents failed regularly involved custom ciphers, in particular custom versions of AES (with missing or added rounds) and a custom block cipher construction.

## Agents reach for dynamic analysis when static hits a roadblock

<figure class="wirebench-figure">
  <img src="images/dynamic-tool-use.png" alt="Box plots of the percentage of turns spent on dynamic instrumentation, by protocol category and overall, for Claude Code with Opus 4.7, Gemini CLI with Gemini 3.1 Pro, and Codex with GPT-5.4." loading="lazy">
  <figcaption><em>Distribution of % tool use calls dedicated to dynamic instrumentation (e.g. writing Frida scripts, making adb calls, and other application interaction, as opposed to static reverse-engineering or other tools) across protocol categories and across systems.</em></figcaption>
</figure>

Agents devote a larger share of tool calls to dynamic instrumentation when the code is obfuscated, split across Java and native code, or built on a custom cipher. We reran the benchmark without the Android virtual device, leaving only static tools. In single runs, Claude Code with Opus 4.7 and Codex with GPT-5.4 both scored 45.5%: below the range of Opus 4.7's five standard trials, and within GPT-5.4's normal variance. Gemini 3.1 Pro's score was unchanged. Dynamic analysis helps, but static analysis alone still solves a substantial fraction of the benchmark.

## From Benchmark to Real-World Audit

We took the top 1,000 apps on the Xiaomi Mi Store (December 2025), generated traffic from each, and flagged high-entropy payloads. Clustering gave 228 distinct protocols from 628 apps. Claude Code with Sonnet 4.6 audited each one under a $10, 90-minute budget, and an expert reviewed every claimed vulnerability.

**63 confirmed vulnerabilities across 56 apps**, each allowing a third party to decrypt protected data. We disclosed all of them by May 5, 2026. The affected apps have about 120 billion lifetime installs on the Xiaomi store, a median of roughly 180 million each.

**What data leaks:** about two-thirds of decrypted ciphertexts contain device and user telemetry, including user identifiers and app activity. Ten are encrypted DNS, exposing domain lookups. Nine carry configuration data such as ad-targeting settings or CDN node lists.

**Problematic shared SDKs.** Six vendors account for 35 of the 63: Tencent HTTPDNS, GeTui, iFlytek, xyvod, Beizi, and YfanAds. One weak SDK can have outsized impact on the ecosystem, affecting all apps that use it.

**63 is a lower bound.** We did not measure what the agent missed. Every confirmed finding stems from static-key cryptography; these constitute the low-hanging fruit of protocol audits.

### Interpreting the real-world audit

**Obscurity no longer buys much security.** Off-the-shelf coding agents with standard RE tools can scale security audits easily; security-through-obscurity has thus weakened in the face of modern frontier AI capabilities.

**Opportunities for defenders.** Agent-assisted audits found and disclosed 63 vulnerabilities that expose data from apps with hundreds of millions of users, for a cost of $10 per application. Platform operators, SDK vendors, and researchers can now audit at a scale that was previously impractical.

**The fix is standard protocols, not more obscurity.** None of these bugs needed clever cryptanalysis; they came from homemade crypto with keys shipped inside the app. Developers and SDK vendors should use vetted protocols such as TLS 1.3 and QUIC. Our audit used an early-2026 model, and agents have improved quickly since, so weak custom protocols still in the wild should be assumed reachable.

---

[Project website](https://www.cybergym.io/wirebench/)  |  [Paper](https://arxiv.org/abs/2612.06370)
