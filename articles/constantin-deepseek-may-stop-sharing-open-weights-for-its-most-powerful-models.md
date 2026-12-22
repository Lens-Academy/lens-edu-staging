---
title: "DeepSeek may stop releasing its most powerful AI models as open weights"
author:
  - "Ana Maria Constantin"
source_url: "https://thenextweb.com/news/deepseek-open-weights-safety-policy-frontier-models"
published: 2026-12-06
created: 2026-12-22
accessed: 2026-12-22
llm-review:
  date: 2026-12-22
  model: "sonnet"
  version: "article-qc-v1.5"
  source:
    fetched: 2026-12-22
    kind: "live"
description: "DeepSeek says the question is 'rarely whether to release, but through which channel and on what terms', and sets a three-tier test for open weights."
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

The policy is the first formal framework of its kind from a Chinese AI developer, the SCMP says. Every model up for open weights will also be tested with DeepSeek's safety filters off.

![DeepSeek may stop releasing its most powerful AI models as open weights](https://media.thenextweb.com/2026/04/DeepSeek.avif)

Credit: JarTee / Shutterstock

DeepSeek, the Chinese lab known for giving away its AI models, may stop releasing its most powerful ones as open weights. Its new safety policy, published on Thursday, holds back any model that matches the world’s leading systems in one of four risk areas. Such a model stays closed unless DeepSeek documents a margin of safety.

The four areas are cyberattacks, chemical and biological threats, harmful manipulation of people, and AI escaping human control. Debby Wu of [Bloomberg](https://www.bloomberg.com/news/articles/2026-12-03/deepseek-may-limit-open-source-releases-citing-safety-issues) reported the change on Thursday.

Until now, DeepSeek has published its model weights and inference code under the MIT licence. Its [model disclosure page](https://cdn.deepseek.com/policies/en-US/model-algorithm-disclosure.html) still says so. Open weights mean anyone can download a model, run it locally and change it, including its safeguards.

> “The question is rarely whether to release, but through which channel and on what terms,” DeepSeek wrote in the policy.

## Three tiers, one trigger ^three-tiers-one-trigger

The policy sorts each new model into three levels, judged separately in each risk area. DeepSeek can put a model weaker than the strongest open-weight rival online and release it as usual.

A model at or above that rival, but below the frontier, needs a red-line analysis and strict mitigations. DeepSeek’s AI Technology Ethics Committee must approve it, and the company will consider a staged release.

The top tier is any model that reaches the frontier in a single area. Its weights stay closed unless the analysis ends with that documented safety margin.

DeepSeek will also test every open-weight candidate with its online safety filters switched off. Those filters stay on DeepSeek’s servers, so a downloaded model would not have them. The committee needs at least seven members. The team that evaluates a model must be separate from the team that releases it.

## China’s labs move on safety ^chinas-labs-move-on

Chong Ming Lee of the [South China Morning Post](https://www.scmp.com/tech/tech-trends/article/3376814/deepseek-may-keep-its-most-powerful-ai-models-closed-source-safety) called it the first formal framework of its kind from a Chinese AI developer.

It follows similar steps by rivals. Alibaba and Tencent recently released advanced models with weaker offensive cyber skills, according to Bloomberg. Moonshot said it had [cut its hacking skills](https://thenextweb.com/news/moonshot-kimi-k3-1-pro-open-weight-cyber) in Kimi K3.1 Pro, and Alibaba kept [Qwen4-Max weights closed](https://thenextweb.com/news/alibaba-launches-qwen4-max-flagship-ai-model-without-open-weights).

DeepSeek’s own models have faced outside tests. In October, a Beijing safety group found that one [resisted shutdown](https://thenextweb.com/news/deepseeks-latest-model-still-resists-shutdown-in-safety-tests) in some runs. Last month, DeepSeek paid Concordia AI for [an independent test](https://thenextweb.com/news/deepseek-pays-for-outside-test-of-whether-v4-pro-could-escape-human-control) of V4 Pro.

AI safety has also become an area of cooperation between Washington and Beijing, Eduardo Baptista of [Reuters](https://www.reuters.com/legal/litigation/chinas-deepseek-sets-limits-open-source-models-global-ai-safety-fears-mount-2026-12-03/) noted. Officials from both countries held talks on it in September.

## What stays open ^what-stays-open

DeepSeek says it remains committed to open weights. It argues they help research, outside inspection and local defences. The policy covers future releases and does not say DeepSeek will pull existing models.

The company also admits the limits of its own rules. It says there is no consensus yet across the four areas on where the red lines sit, and it calls post-release monitoring indirect and incomplete.

> The red lines “rest principally on expert judgment in frontier safety”, DeepSeek wrote.
