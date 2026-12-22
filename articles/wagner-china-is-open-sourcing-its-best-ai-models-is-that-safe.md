---
title: "China is open-sourcing its best AI models. Is that safe?"
author:
  - "Gabriel Wagner"
source_url: "https://aisafetychina.substack.com/p/china-is-open-sourcing-its-best-ai"
published: 2026-09-30
created: 2026-12-22
accessed: 2026-12-22
llm-review:
  date: 2026-12-22
  model: "sonnet"
  version: "article-qc-v1.6"
  source:
    fetched: 2026-12-22
    kind: "live"
description: "How China weighs the risks and benefits of open-weight models"
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

When the world’s largest repository of AI models, Hugging Face, was hacked by [rogue OpenAI agents](https://openai.com/index/hugging-face-model-evaluation-security-incident/) in July, the company [had to rely on](https://huggingface.co/blog/security-incident-july-2026) an open-weight model from a Chinese developer to find out what happened.[^note-open-model-terms] The proprietary US models they tried to use during forensic analysis refused: their safety guardrails could not distinguish an incident responder from an attacker.

The episode landed in the middle of an intensifying debate on open models and AI safety.

Unsurprisingly, in China, it was met with pride that a Chinese open model had ultimately supported the company’s internal analysis of what happened. Although not without some _schadenfreude_, most saw the incident as a [genuine wake-up call for AI safety](https://aisafetychina.substack.com/p/brief-28-chinas-ai-regulator-flags), and as a demonstration of the defensive value of open models.

People often ask us: isn’t China concerned about the risks of increasingly powerful open models? This summer, Chinese labs released open models — Moonshot’s Kimi K3, Alibaba’s Qwen 3.8-Max, Z.AI’s GLM-5.3 — with capabilities only slightly behind the best US models. Critics worry that these open models could fall into the hands of criminal groups and enable widespread misuse. After all, the best AI models are already capable of enabling [sophisticated cyber attacks](https://arxiv.org/pdf/2606.13079) and an open version would be harder to control.

Are these fears warranted? And what do Chinese stakeholders think about it? We break it down.

![[attachments/wagner-china-is-open-sourcing-its-best-ai-models-is-that-safe-img1-f23f028f.webp]]

Open models are only somewhat behind proprietary ones. Source: [Artificial Analysis](https://artificialanalysis.ai/models/open-source?openness=openness-vs-intelligence).

#### 1) Why do people say open models are more dangerous? ^1-why-do-people

There are legitimate reasons why open-weight models carry unique risks:

-   **Open weights can be [fine-tuned](https://openai.com/index/estimating-worst-case-frontier-risks-of-open-weight-llms/) to [strip away safeguards](https://www.nature.com/articles/d41586-025-03228-9).** And doing so is cheap relative to the cost of building the model.
    
-   **Developers lose visibility and control.** In real-world deployment, safeguards are implemented not only in the model itself but also in its usage monitoring and input/output filters. With downloaded model weights, these filters fall away even when users do not maliciously fine-tune the model.
    
-   **An open release is irreversible.** A proprietary model can be patched, rate-limited, or withdrawn when the developer notices security issues. But once unleashed into the internet, it is nearly impossible to recall open weights.
    

![[attachments/wagner-china-is-open-sourcing-its-best-ai-models-is-that-safe-img2-3d71f3ab.webp]]

Data source: Guo et al, 2026, [“LLMs Can Unlearn Refusal with Only 1,000 Benign Samples.”](https://arxiv.org/html/2601.19231v1) Graph by Concordia AI.

#### 2) Are open models actually easier for bad actors to use? ^2-are-open-models

This is where things get more complicated, and the honest answer is we don’t really know. It depends on the specific actor, what they try to do, and the resources and expertise they have available.

> “Even if you open-source the model and tell people everything, the barrier is still very high.”
> 
> _LIANG Wenfeng (梁文锋), CEO of DeepSeek, in an [investor call](https://www.geopolitechs.org/p/deepseek-founder-liang-wenfeng-in)._[^note-2]

A malicious actor seeking to use AI has several options:

-   **Self-hosting an open model:** This requires significant technical expertise and capital. For the latest cutting-edge open models, the advanced chips needed cost hundreds of thousands of dollars.[^note-3] Maliciously fine-tuning a model would be even more costly and complex, though one could draw on [“uncensored” versions](https://huggingface.co/HauhauCS/Qwen3.8-27B-Uncensored-HauhauCS-Aggressive-MTP-GGUF) circulated online.
    
-   **Hosting an open model on a public cloud:** At around $50-150 per hour, this would be much cheaper than genuine self-hosting, but still significantly more expensive than commercial APIs.[^note-4] However, this would also open up some monitorability. If this path is the easiest, it would imply that the governance of cloud providers is an especially important, and perhaps neglected, element in AI governance.
    
-   **Jailbreaking a proprietary model:** This involves drafting specific prompts to bypass safety measures, which is not trivial and is getting more difficult as safeguards improve. But experts from the [UK AI Security Institute](https://www.aisi.gov.uk/frontier-ai-trends-report/pdf) can usually still do so within a matter of hours, and jailbreaks for widely-used frontier models are also [shared online](https://github.com/MDX-Tom/gpt-instruct). In a recent real-world demonstration, security researchers at Hacktron [got around Claude’s refusal](https://www.hacktron.ai/blog/hacking-openai) to write exploits simply by disguising their real-world target as a hacking competition exercise.[^note-5]
    

**So the real question is which of these is actually easiest, and it is remarkable how little evidence we have.**

One study on [AI usage by the terrorist group Boko Haram](https://casp.ac/reports/ai-enabled-terrorism) found that the group used proprietary American models and China’s DeepSeek alike, apparently through the standard chat interfaces rather than by modifying and self-hosting open weights.[^note-6] The study draws on interviews with former Boko Haram members, covering their AI usage primarily through 2024. It cannot reflect usage since then, or how other criminal and terrorist groups are using AI.

We urgently need more evidence to assess how different actors actually misuse different types of models in the real world.

#### 3) Are Chinese regulators aware of the risks? ^3-are-chinese-regulators

Yes. China’s leading AI standard-setting body (TC260) flagged that open models’ “safety mechanisms may be removed, weakened, or bypassed” and noted “the inability to implement system-wide updates and remediation” in its [main AI risk framework](https://aisafetychina.substack.com/i/216085368/key-chinese-safety-framework-expands-to-agents-cyber-deception-embodied-ai-and-more).[^note-7] The same committee has also [started drafting](https://www.tc260.org.cn/tc260/tzgg/202608/abb3277e7e7f4123b4e1878de58dee81.shtml) a dedicated open-source AI security standard.

The [TC260 Framework](https://aisafetychina.substack.com/i/216085368/key-chinese-safety-framework-expands-to-agents-cyber-deception-embodied-ai-and-more) singles out misuse for cyberattacks in particular:

> “Once the autonomous attack capabilities of large foundation models spread downstream through open applications or open-source releases, they may significantly lower the barriers to conducting sophisticated cyberattacks, while accelerating the speed and expanding the scope of attacks.”

This follows a growing recognition of AI-enabled cyber threats throughout 2026. The [draft Cybercrime Law](https://www.mps.gov.cn/n2254536/n4904355/c10386242/content.html) circulated in January 2026 would require generative AI providers to detect and block bulk generation of malicious code, and to preserve records for law enforcement. And [a senior official from China’s main AI regulator](https://aisafetychina.substack.com/p/brief-28-chinas-ai-regulator-flags) recently flagged increased coding capabilities that lower the threshold for cyberattacks as one of five major AI governance challenges.

Earlier this year, the Ministry of Commerce [reportedly](https://www.ft.com/content/6049a031-9e9b-464c-97bb-414da04d5a6a?syn-25a6b1a6=1) floated the possibility of restricting overseas downloads of certain models. However, such measures have not materialized yet.

Overall, China is proactively thinking about how to govern open models, though governance is still at an early stage. No government globally has this fully figured out.

#### 4) So why does China continue to support open models? ^4-so-why-does

Open models have benefits in facilitating AI research (including AI safety research), driving adoption and innovation, and contributing to diffusion of power. More specifically, they support China’s policy objectives:

**Domestically, China’s main AI strategy is the [“AI Plus” initiative](https://www.news.cn/politics/20250826/21f5785636b14373af2e5d85ef383344/c.html),** which aims to integrate AI into a wide range of sectors across the entire economy. Open models enable quick and cost-effective diffusion and adaptation for different industries.

**Internationally, China’s efforts have focused on capacity building for the Global South.** Open models are a credible way to back this promise as they provide developing countries an affordable alternative to expensive proprietary models. Because they can be run locally, Chinese open models are also powering sovereign AI programs [across](https://www.alibabacloud.com/en/press-room/alibaba-qwen-powers-ai-singapore-latest-llm) [the globe](https://www.prnewswire.com/news-releases/humain-unveils-humain-m3-a-frontier-arabic-language-model-developed-by-minimax-in-research-preview-on-humain-node-302869158.html).

> “AI development should not be a solo performance by a single country, but a symphony of international cooperation.”
> 
> _President Xi Jinping at the [World AI Conference 2026 in Shanghai](https://aisafetychina.substack.com/i/208293360/president-xis-speech-puts-significant-emphasis-on-safety-and-need-for-human-oversight)._

**Safety and security also play a role. The Chinese government recognizes the unique benefits of open models to cybersecurity.** Closed models deny capabilities not just to attackers but also to defenders. The OpenAI–HuggingFace incident encapsulated this.

While critics of open models are afraid of the democratization of advanced cyber capabilities, many in China believe that this democratization is precisely what is needed. In their view, restricted access programs like [Project Glasswing](https://www.anthropic.com/glasswing) currently simply do not deliver the level of diffusion that defenders need. Especially not on a global scale: Project Glasswing is largely limited to the West, leaving the rest of the world in what Chinese experts [call](https://aisafetychina.com/assets/State-of-AI-Safety-in-China-2026.pdf#page=69) “one-way transparency.” This is why Chinese labs are investing in [making their models available to defenders](https://huggingface.co/spaces/zai-org/OpenVuln).

> “When the sharpest spear is locked in the hands of a few, the best shield must belong to everyone.”
> 
> _Z.AI in their [announcement](https://mp.weixin.qq.com/s/JdBx3B12L7Mhxruf4Nfr4g) of GLM-5.3 with powerful cyber capabilities._

And China is not alone in this assessment. Many in the US, from [Nvidia](https://web.archive.org/web/20260913152256/https://blogs.nvidia.com/blog/open-secure-ai-alliance/) and [Meta](https://www.meta.com/thefutureisforeveryone/) to former White House AI czar [David Sacks](https://x.com/DavidSacks/status/2078984980588531855), are also highlighting the importance of open models for cyber defense.

![[attachments/wagner-china-is-open-sourcing-its-best-ai-models-is-that-safe-img3-e83de55d.webp]]

[Reflecting](https://www.qstheory.cn/20260903/e1d43f221ac74d89901e33066d47d985/c.html) on the OpenAI–HuggingFace incident, TANG Jie (唐杰), co-founder and Chief Scientist at Z.AI, noted the defensive value of open models, as well as the genuine need for better safety guardrails:

> “There are several lessons we can draw from this \[the HuggingFace–OpenAI incident\].
> 
> First is the importance of open source. Without an open-source model, Hugging Face would not have been able to construct that environment, reproduce the incident or identify the cause of the attack.
> 
> Second, both offensive security capabilities and safety guardrails are extremely important. A model needs to have the ability to conduct security testing, but it also needs defensive capabilities.
> 
> Does this mean that open-source models necessarily have an advantage over proprietary models? I think it is still too early to draw that conclusion.”
> 
> _TANG Jie (唐杰), co-founder and Chief Scientist at Z.AI_

**China’s reasoning is also that model-level controls can only go so far.** If cyber capabilities are going to diffuse sooner or later anyway, what matters most is building resilience in critical sectors. For example, new [cybersecurity](https://www.csrc.gov.cn/csrc/c101981/c7643145/content.shtml) [measures](https://www.nfra.gov.cn/cn/view/pages/ItemDetail.html?docId=1264207&itemId=951&generaltype=2) for financial institutions aim to elevate cybersecurity preparedness regardless of whether attackers use open or closed models or other tools.

**Overall, the prevailing view in China at the moment is that the risks of open models are still manageable, and that the benefits outweigh those risks.**

#### 5) Do the leading Chinese AI labs think about the security implications of open-sourcing their models? ^5-do-the-leading

Yes, though it is perhaps not top of mind.

Many labs have articulated awareness around the risks. For example, the [DeepSeek-R1 safety report](https://static-content.springer.com/esm/art%3A10.1038%2Fs41586-025-09422-z/MediaObjects/41586_2025_9422_MOESM1_ESM.pdf) notes that open-sourcing “introduces potential risks of misuse.” A _[Science](https://aisafetychina.substack.com/i/178467324/chinese-legal-and-industry-experts-publish-in-science-on-ai-regulation-and-frontier-governance)_ [article](https://aisafetychina.substack.com/i/178467324/chinese-legal-and-industry-experts-publish-in-science-on-ai-regulation-and-frontier-governance) co-authored with experts from Alibaba and DeepSeek likewise notes the possibility of “extreme risks” from dangerous misuse of open source models, and suggests “a more cautious approach” to frontier models.

However, most Chinese labs appear to believe that the risks their models currently pose are manageable and acceptable. Hence, most of them have not yet adopted specific risk management practices like staged release or tiered access.

A recent exception is [Z.AI’s release of GLM-5.3](https://aisafetychina.substack.com/p/brief-28-chinas-ai-regulator-flags) in August 2026:

-   **This was the first time a Chinese lab publicly justified a staged model release on safety grounds.** The model was accessible in the company’s API immediately, but Z.AI released the weights two weeks later to allow for “security hardening” to “limit potential offensive capability while preserving defensive value.”
    
-   **Also, Z.AI introduced tiered access and security reviews.** Cybersecurity practitioners can access a [cybersecurity-specific model version](https://mp.weixin.qq.com/s/DtINldEYbK4WzrgEzwchag) through a Beijing industry alliance. The model’s [bespoke license](https://huggingface.co/zai-org/GLM-5.3/blob/main/LICENSE) requires a security review for any Model-as-a-Service provider with over USD 10 billion revenue over 12 months.[^note-8]
    

It is possible that these practices could become more common over the coming months.

Open-weight risk management proposals from China are also growing more sophisticated. Just this week, Concordia AI together with Z.AI released a _[Frontier Open-Weight AI Risk Management Framework](https://concordia-ai.com/research/frontier-open-weight-ai-risk-management-framework/)._ To our knowledge, it is the first safety framework, both globally and in China, to focus specifically on the risks of open-weight models. It proposes measures for managing their distinct risks across the full risk management lifecycle, from risk identification and thresholds to mitigation and governance. This could become a foundation for more systematic risk management of open models.

![[attachments/wagner-china-is-open-sourcing-its-best-ai-models-is-that-safe-img4-141e3cb8.webp]]

#### 6) So where does all of that leave us? ^6-so-where-does

Chinese labs aren’t open-sourcing advanced models out of recklessness. There are real benefits of open models, including from a safety and security perspective, and risk mitigation is also slowly growing more sophisticated.

But the debate on open-weight governance and AI safety is far from over. As model capabilities increase and costs come down, threat models will change. What is a reasonable stance today may no longer be one tomorrow, and thoughtful people could disagree on where exactly to draw red lines. There is still an urgent need to improve open-weight risk management practices globally.

In principle, a shift in government policy is also possible. The Chinese government is constantly re-evaluating risks and benefits.

It is also good to keep in mind that most Chinese labs have never committed to always open-source their best models. With shifting incentives, their strategies could also shift.

> “Open-source is something we hope to continue doing in the long term, but that does not mean we will _only_ do open-source.”
> 
> _YANG Zhilin (杨植麟), CEO of Moonshot AI, [Zhang Xiaojun Podcast](https://www.xiaoyuzhoufm.com/episode/68ae86d18ce45d46d49c4d50)._

There may be genuine trade-offs: it may not be possible to fully realize the benefits of openness while mitigating all risks. Getting this right will require continued debate. And China must be a key actor in those discussions.

#### 7) What do you think? ^7-what-do-you

What do you think about open models and security? Do you disagree with our analysis? Please leave a comment.

Also: we are experimenting with this new Q&A format to communicate our analysis. Do you like this format? Are there other questions you’d like us to tackle in this way? Feel free to leave a comment or reach us at [info@concordia-ai.com](mailto:info@concordia-ai.com).

[^note-open-model-terms]: This post refers to "open models," "open-source models," or "open-weight models" to describe models whose weights can be downloaded and modified. We use these terms interchangeably and somewhat loosely for the sake of readability. In practice, openness follows a spectrum, and under some definitions "open source" would imply access to training data and code, which almost none of the mainstream “open models” provide. But Chinese developers, officials, and media commonly use 开源模型 ("open-source model") to describe precisely these models. This is in contrast to “closed” or “proprietary” models, which users can typically only access through an API or dedicated interface, with no way to directly access the model weights.
[^note-2]: Liang made this remark in a general discussion of the accessibility of open models, not as a specific comment on misuse risks. Nevertheless, the implication is the same: deploying cutting-edge open models requires significant resources and expertise.
[^note-3]: Buying the [smallest setup](https://vllm.ai/blog/2026-07-27-k3) that can run a 2.8 trillion parameter model like Kimi K3, a single node of eight NVIDIA B300 GPUs, [costs](https://epoch.ai/data/ai-chip-sales-documentation/methodology) about $51–55k per GPU. For eight GPUs, that’s around $410–440K. This does not yet take into account cooling, power, and networking.
[^note-4]: Renting the [smallest setup](https://vllm.ai/blog/2026-07-27-k3) that can run Kimi K3, a single node of eight NVIDIA B300 GPUs, [costs](https://www.thundercompute.com/blog/nvidia-b300-pricing) about $7-$18 per GPU-hour across providers. For eight GPUs, that’s around $57–142 per hour.
[^note-5]: The researchers used the exploit to take over OpenAI employees’ accounts, which they reported to OpenAI as part of a responsible disclosure.
[^note-6]: The report does not explicitly discuss how the terrorists accessed different models. Most respondents named ChatGPT as the first adopted and most heavily used system. Even for open models, the free web interface is likely the easiest route for such groups, compared with self-hosting or fine-tuning.
[^note-7]: The Framework reflects one of China’s key national standard-setting bodies’ broad views of the AI risk landscape, and may act as a precursor to future national standards. It does not directly impose binding requirements by itself.
[^note-8]: This continues a trend of custom licenses in recent open-weight releases by Chinese developers. Moonshot AI’s [Kimi K3 license](https://huggingface.co/moonshotai/Kimi-K3/raw/main/LICENSE) requires a separate agreement for some Model-as-a-Service businesses and [MiniMax’s H3 license](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE) prohibits local deployment in some jurisdictions. [Z.AI’s GLM-5.3 license](http://z.ai/) is so far the only instance where such a clause is used to require a security review.
