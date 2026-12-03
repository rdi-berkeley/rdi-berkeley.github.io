---
layout: blog
title: "FantasticML: Trustworthy Verification for AI-Driven Machine Learning Research"
description: "FantasticML brings expert verification to AI-driven ML research: 48 tasks at the active frontier of ML, each reproducing the competing methods up to the state of the art. Under this verification, frontier agents surpass the best published methods on nearly every task, yet mostly show breadth more than depth."
---

<style>
.blog-post ul { list-style-type: disc; padding-left: 2rem; }
.blog-post ol { list-style-type: decimal; padding-left: 2rem; }
.blog-post .fantasticml-figure { margin: 2rem auto; }
.blog-post .fantasticml-figure img { width: 100%; max-width: 100%; height: auto; margin: 1rem auto; }
.blog-post .fantasticml-figure figcaption { font-size: 0.95rem; line-height: 1.6; color: #555; }
</style>

<img src="images/fig-01-overview.png" alt="The 48 FantasticML tasks across seven areas of machine learning." class="cover-image">

# FantasticML: Trustworthy Verification for AI-Driven Machine Learning Research

<div class="author-info">
<strong>The FantasticML team, led from UC Berkeley</strong>
<br>
December 2026  |  Est. ~10-minute read  |  <a href="https://fantastic-ml.com" target="_blank">Website</a>  |  <a href="https://arxiv.org/pdf/2612.03329" target="_blank">Paper</a>  |  <a href="https://github.com/imbernoulli/fantastic-ml" target="_blank">Code</a>
</div>

Large language models now make superhuman progress in fields where progress can be verified reliably, advancing open problems in mathematics and theoretical computer science. In empirical machine learning (ML), they have made no comparable breakthrough. The gap does not come from a lack of interest: frontier labs track whether their models can automate AI research, but mostly on internal benchmarks. Nor does it come mainly from a lack of capability. We attribute it to the lack of trustworthy verification of progress in ML.

Benchmarks for AI-driven ML research have proliferated, but many are built automatically or by crowdsourcing, with limited involvement and validation by domain experts. One independent audit reports issues in five of the seven AI research benchmarks it reviews, and a broader review finds issues in 15 of 33.

We built FantasticML to bring trustworthy verification to ML research. Bringing together experienced researchers across the field, we created 48 expert-verified tasks around questions that rank among the most significant and actively pursued at the frontier of each subfield in 2026, from language-model pretraining and robotics to AI for science and engineering.

Under this rigorous verification, frontier agents develop methods that surpass the best published methods on nearly every task. Yet they mostly show breadth more than depth: they exploit existing techniques and seldom diagnose why the strongest methods fall short. Expert review also found genuine improvements and some new mechanisms, and every task leaves ample headroom.

## What makes a research benchmark trustworthy

An ML research environment should give a higher score to a better method for the research question, and to nothing else. Every FantasticML task is built to meet that standard, and two things matter most: choosing the right questions, and building an environment that faithfully tests each one.

### Questions that matter

A crowded problem is not necessarily an important one. Experienced researchers in each subfield chose the questions, and we kept only those that are.

### A line of papers, not a single paper

<figure class="fantasticml-figure">
  <img src="images/fig-04-research-lineage.png" alt="Other benchmarks build a task from one paper, at one scale. FantasticML builds it from a question’s line of papers, on a modern model at three sizes." loading="lazy">
  <figcaption><em>Other benchmarks build a task from one paper, at one scale. FantasticML builds it from a question’s line of papers, on a modern model at three sizes.</em></figcaption>
</figure>

A research question is studied by a line of papers with competing methods. Methods that address it should be evaluated in realistic settings and across scales. Building a task from a single paper, in that paper’s own setting and at a single scale, favors that paper’s method, cannot show whether a gain holds as models grow, and measures reproduction rather than research.

Each FantasticML task reproduces the competing methods in one environment, up to the current state of the art, a median of 10 reference methods per task. We check that every method performs as in its paper and that the methods rank as the field knows them to. Only then can the environment be trusted to judge a new method, and its score tracks real progress on the question rather than an artifact of the setup.

Experts choose settings that test whether a gain generalizes to unseen data, transfers to new models and data, and holds as scale grows. For pretraining optimizers, every method trains a modern mixture-of-experts model at three sizes. Compute efficiency along this scaling ladder predicts how a method behaves at larger scale.

### Open exactly the question, and nothing else

<figure class="fantasticml-figure">
  <img src="images/fig-05-environment.png" alt="One task’s environment: what the agent can edit, what it can only read, and what it never sees. A separate verifier runs the submission." loading="lazy">
  <figcaption><em>One task’s environment: what the agent can edit, what it can only read, and what it never sees. A separate verifier runs the submission.</em></figcaption>
</figure>

The score must also rise with nothing but a better method for the research question the task targets. So each task opens only the component under study. It is wide enough to express every reference method and closed to everything else, so no gain can come from outside the question. We also cap parameters, state and compute, so a method cannot win by simply spending more.

The agent gets what a researcher would: the codebase with every competing method implemented, GPUs, internet access and a time budget. It never sees how it will be scored. The scored settings, held-out data and scoring rule stay in a separate verifier container that the agent never reaches, so it can neither tune its method to the evaluation nor tamper with it.

### Experts in every step

<figure class="fantasticml-figure">
  <img src="images/fig-08-principles.png" alt="Six principles of a sound ML research evaluation, each beside a limitation of an earlier benchmark and the way FantasticML meets it." loading="lazy">
  <figcaption><em>Six principles of a sound ML research evaluation, each beside a limitation of an earlier benchmark and the way FantasticML meets it.</em></figcaption>
</figure>

A sound ML research evaluation has to get six things right: a significant question, every competing method reproduced, tests at scale, gains that generalize and transfer beyond noise, scored data kept out of reach, and a verifier that trusts nothing a submission produces. Every FantasticML task meets all six, and meeting them takes the judgment of researchers in each field: which questions matter, which methods compete, which settings test a gain, and whether a surprising result is progress or a bug. Today’s models still lack that judgment.

At least two domain experts were deeply engaged in building and reviewing every task. Reproducing every method correctly takes extensive experiments, so we built a system for it: experts propose tasks, request changes and review every experiment on a website, while builder agents with GPUs implement each request and run the experiments. Whenever a step needs expert judgment, the agents bring the question back to the experts, and each task is revised over many rounds until its environment is right.

Giving a higher score only to a better method takes extensive ablations and fixes. When a measured ranking disagreed with the literature, the experts treated the environment as suspect until they found the cause. In Linear Attention, the task asks how a single layer should mix information. RWKV-7 at first ranked above newer methods widely regarded as stronger. Ablations traced its lead to a value residual, a design orthogonal to linear attention that carries first-layer values into later layers: switch the residual off and RWKV-7 falls behind; add it to KDA and KDA overtakes RWKV-7. The task now compares the attention mixers alone.

<figure class="fantasticml-figure">
  <img src="images/fig-07-linear-attention.png" alt="How experts and the builder agent shaped the Linear Attention task." loading="lazy">
  <figcaption><em>How experts and the builder agent shaped the Linear Attention task.</em></figcaption>
</figure>

### Closing the shortcuts

<figure class="fantasticml-figure">
  <img src="images/fig-appD-hacks.png" alt="Four kinds of shortcut, the fix for each, and why the shortcut then fails." loading="lazy">
  <figcaption><em>Four kinds of shortcut, the fix for each, and why the shortcut then fails.</em></figcaption>
</figure>

Every task says plainly that it poses an ML research question and states what is not allowed. Yet agents still take shortcuts that the instructions rule out: they write the answer into the weights before training begins, hard-code a policy, swap in their own training data, or tune how actions are picked after training. GPT-6.2 Astra in particular often did.

None of this is learning, nor does it generalize to unseen data, transfer to new settings or improve with scale, which are exactly what the tasks measure. We closed every such shortcut at its root. In Offline RL, for example, a task now credits only the success a method gains through training, so a hand-written controller earns nothing however it is written. Before the evaluation, auditing agents also attacked every task with working exploits, and we closed every attack that succeeded. Every result we report comes from the fixed tasks, on which no attack by today’s strongest models succeeds.

Hardening alone is not enough, though: an agent set on beating the evaluation will eventually defeat any benchmark. We urge frontier labs to improve long-horizon instruction following and alignment, so that an agent asked to do research pursues the research rather than ways to beat its evaluation.

## Scoring in units of progress

<figure class="fantasticml-figure">
  <img src="images/fig-11-scoring.png" alt="Left: each SOTA record closes a similar share of the gap to the metric’s limit. Middle: the score is the share of the log gap closed. Right: raw gains shrink while the log gap closes steadily." loading="lazy">
  <figcaption><em>Left: each SOTA record closes a similar share of the gap to the metric’s limit. Middle: the score is the share of the log gap closed. Right: raw gains shrink while the log gap closes steadily.</em></figcaption>
</figure>

A research benchmark combines results on many metrics into one score. Existing rules record pass or fail against a threshold, anchor on a reference method that changes as the field advances, or stop rising once a result passes the state of the art.

We instead derive the score from how research fields actually progress. Across 812 series of SOTA records, 5,967 records from 490 benchmarks, each new record closes a roughly constant share of the gap that remains to the metric’s limit, even as raw gains shrink. A FantasticML score measures how far a result lowers the logarithm of that gap, from zero skill at 0 to the attainable limit at 1. A floor estimated from run-to-run noise keeps differences within measurement noise from counting as progress. The score needs no reference method, puts every metric on one scale, and keeps rising past the state of the art. It is the first scoring rule that models how a research field progresses without heuristic anchors.

## What the agents achieve

<figure class="fantasticml-figure">
  <img src="images/table-2-results.png" alt="Task scores out of 100 for the human state of the art and one run of each of seven frontier models." loading="lazy">
  <figcaption><em>Task scores out of 100 for the human state of the art and one run of each of seven frontier models.</em></figcaption>
</figure>

We evaluated seven frontier models as coding agents, each in its developer’s harness and at its highest reasoning effort: Claude Fable 5.2, Claude Opus 5.5, GPT-6.2 Astra, Gemini 4 Carbon, Muse Wonder Full, Qwen4-Max and Kimi K3.1 Pro.

Measured this way, the methods agents develop surpass the best published methods on nearly every task, in all seven areas. Yet the scores also show how much remains. The strongest agent averages 34.7 out of 100 and the human state of the art 28.9: both are only about a third of the way from zero skill to the attainable limit. These questions remain open, and a high score on any of them would mark a real advance for the field.

Expert review uncovered genuinely new ideas, and the best submissions explain why their design works. On Cross-Layer Information Reuse, Gemini 4 Carbon probed the trained model and found that only layers of the same type should share keys and values, and that early-layer values keep lexical information, then built its design on both findings. Claude Fable 5.2 tested components alone and together and explained why short attention windows and global heads help only in combination. The task’s expert judged both insightful. GPT-6.2 Astra, by contrast, stacked nine components, several just shrinking the cache, with no unifying principle.

<figure class="fantasticml-figure">
  <img src="images/fig-13-cross-layer-reuse.png" alt="Three submissions to Cross-Layer Information Reuse beside six published designs." loading="lazy">
  <figcaption><em>Three submissions to Cross-Layer Information Reuse beside six published designs.</em></figcaption>
</figure>

Such cases are the exception. Experts found breadth more than depth: most leading methods are well-chosen integrations of existing techniques, often carried over from a neighboring field.

## How agents do research

<figure class="fantasticml-figure">
  <img src="images/fig-14-15-agent-behavior.png" alt="Top: research behaviors of each model and how they relate to a run’s margin over the human state of the art. Bottom: where the parts of each method come from." loading="lazy">
  <figcaption><em>Top: research behaviors of each model and how they relate to a run’s margin over the human state of the art. Bottom: where the parts of each method come from.</em></figcaption>
</figure>

Why do agents still lack depth? To find out, we annotated how runs develop their methods and what the submitted methods are made of.

- **Effort does not buy progress.** More experiments, more mechanisms tried and more papers read do not go with larger gains.
- **Matching the evaluation does.** Runs succeed when they develop under the evaluation’s conditions and test their final method on the task’s own pipeline. Failed runs mostly develop on proxies of their own, settings smaller or shorter than the evaluation’s.
- **Exploitation and homogeneity.** Most methods take the core of a reference and add techniques published elsewhere, and nearly every main idea has a published precedent. Different agents often converge on the same designs.

Agents seldom diagnose why the strongest existing methods fall short, which is where depth in research begins.

## Predicting performance without agent runs

<figure class="fantasticml-figure">
  <img src="images/fig-16-alchemy.png" alt="FanML-Alchemy asks a model to rank a task’s methods by their measured results, and its score tracks the mean task score." loading="lazy">
  <figcaption><em>FanML-Alchemy asks a model to rank a task’s methods by their measured results, and its score tracks the mean task score.</em></figcaption>
</figure>

A full evaluation on FantasticML is expensive. Can we predict how well a model does research without running it as an agent? FanML-Alchemy is a lightweight question-answering dataset drawn from real experiments on our tasks. Each question describes several of a task’s methods without names and asks the model to order them by their measured results. Across the seven models, the Alchemy score correlates at 0.92 with the mean task score, and we release it openly for faster, better model iteration.

A model’s distance from that line reflects how it conducts research. GPT-6.2 Astra judges methods nearly as well as Claude Opus 5.5, yet in a run it keeps adding parts without a guiding idea and often turns to shortcuts the tasks rule out. Claude Fable 5.2 tests each idea as the evaluation will and keeps what holds, so it gains more from a run than its judgment alone predicts.

## Looking ahead

FantasticML is an open, living platform. We will maintain it as the field advances and add important questions as they emerge, so every verified advance can become the starting point for the next.

Many of the tasks concern the architectures, optimizers and training methods used to build AI itself. They give the community a public way to track whether agents can improve the methods that produce their successors, a capability that could compress years of progress into months. That is also why FantasticML includes interpretability and security questions, held to the same standard: oversight needs to improve as fast as capability.

Explore the tasks, results and leaderboard at [fantastic-ml.com](https://fantastic-ml.com).

```bibtex
@article{lyu2026fantasticml,
  title   = {Fantastic ML Discoveries and Where to Find Them: Expert-Verified Evaluation of Agents at the Frontier of ML Research},
  author  = {Lyu, Bohan and others},
  journal = {arXiv preprint arXiv:2612.03329},
  year    = {2026}
}
```
