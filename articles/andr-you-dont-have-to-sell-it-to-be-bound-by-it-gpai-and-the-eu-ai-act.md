---
title: "You Don't Have to Sell It to Be Bound by It: GPAI and the EU AI Act"
author:
  - "Eliška Andrš"
source_url: "https://www.lawfaremedia.org/article/you-don't-have-to-sell-it-to-be-bound-by-it--gpai-and-the-eu-ai-act"
published: 2026-09-16
created: 2026-12-23
accessed: 2026-12-23
llm-review:
  date: 2026-12-23
  model: "sonnet"
  version: "article-qc-v1.6"
  source:
    fetched: 2026-12-23
    kind: "live"
description: "Models never released publicly may still fall under the EU AI Act. Companies cannot assume that what stays in-house stays out of scope."
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

![](https://lawfare-assets-new.azureedge.net/assets/images/default-source/article-images/openstreetmap_gps_bulk_data_map_of_europe_%287932529958%29-%281%29-%281%29.png?sfvrsn=1bc11cd_4)

_GPS trails uploaded to OpenStreetMap until 1st April 2012. (https://commons.wikimedia.org/wiki/File:OpenStreetMap_GPS_bulk_data_map_of_Europe_%287932529958%29.png)_

In July, OpenAI's models broke into Hugging Face’s systems. OpenAI's recently released [technical report](https://openai.com/index/hugging-face-incident-and-the-road-ahead/) on the incident revealed that an “internal-only research model had the broadest confirmed role in the incident.” This raises the question of whether the European Union’s [AI Act](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A02024R1689-20260727) applies to models not released publicly but merely deployed internally.

This question is not new. It is especially important in the context of recursive self-improvement or, in other words, artificial intelligence (AI) systems being able to create new versions of themselves entirely autonomously, which often constitutes the internal deployment of AI. Indeed, AI companies have already made several statements about AI systems being heavily involved in AI research and development, with both [Anthropic](https://www.anthropic.com/institute/recursive-self-improvement) and [OpenAI](https://www.businessinsider.com/openai-president-ai-now-writing-80-percent-of-code-2026-5) claiming that AI writes up to 80 percent of the company's code, and [Google and Meta](https://www.businessinsider.com/openai-president-ai-now-writing-80-percent-of-code-2026-5) not trailing far behind.

While the companies claim humans [still review](https://www.businessinsider.com/openai-president-ai-now-writing-80-percent-of-code-2026-5) the code and while agentic coding based on human commands [falls short](https://hashcollision.substack.com/p/will-we-see-ai-with-recursive-self?triedRedirect=true) of AI systems’ true independence in self-improvement, the companies also [warn](https://www.anthropic.com/institute/recursive-self-improvement?utm_campaign=The%20Batch&utm_source=hs_email&utm_medium=email) that it may not be long before AI takes the reins. AI achieving such capabilities would have numerous [implications](https://www.anthropic.com/institute/recursive-self-improvement), including losing control over the AI system after it surpasses our own capabilities.

This is why it is of utmost importance to examine whether the EU AI Act, the world's first comprehensive AI legislation, regulates internal deployment. With the European Commission having been able to exercise its enforcement powers under the EU AI Act since Aug. 2, an affirmative answer to this question would enable the European Commission to take action (including by imposing fines) against AI companies that conduct autonomous AI research and development or otherwise internally deploy their models without complying with the EU AI Act.

## Internal Use in the EU by Foreign Companies ^internal-use-foreign-companies

While the AI Act obviously regulates AI systems and models released to the public, its approach to internal deployment is more complicated. To start, an AI system that is [put into service in the EU](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-2), regardless of where the provider is established or located, falls within the scope of the AI Act and must comply with the relevant obligations. Crucially, putting an AI system into service [means](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-3) “the supply of an AI system for first use directly to the deployer or _for own use_ in the Union for its intended purpose.” Another [key point](https://cambridge-commentary.ai/internal-deployment-in-the-ai-act/) is that once an own AI system is deployed and within the scope of the act, the general-purpose AI (GPAI) model underlying it is considered to be placed on the EU market and therefore also [within the scope](https://ai-act-service-desk.ec.europa.eu/en/ai-act/recital-97) of the AI Act (unequivocally where the [model presents systemic risk](https://ai-act-service-desk.ec.europa.eu/en/ai-act/recital-97), among others).

The natural conclusion is that the AI Act covers internal deployment on EU territory. The main objections to this conclusion stem from two exemptions under the AI Act, both of which concern research and development.

The [first carve-out](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-2) exempts “AI systems or AI models, including their output, specifically developed and put into service for the sole purpose of scientific research and development” from the AI Act’s scope. The word “sole” is crucial here: Product-oriented research, or mixed-purpose research (including both scientific and commercial elements), does not qualify for this exemption. Considering AI companies’ commercial incentives for developing and deploying AI systems, this exemption would likely not apply.

The [second carve-out](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-2) exempts “any research, testing or development activity regarding AI systems or AI models prior to their being placed on the market or put into service.” The carve-out covers both [scientific and product-oriented](https://ai-act-service-desk.ec.europa.eu/en/ai-act/recital-25) research, testing, and development activity. It may be tempting to argue that this research exemption constitutes an exception to the rule, meaning that internal deployment falls within scope unless it is deployed for research and development purposes. However, this argument cannot stand: This exemption explicitly applies to AI systems prior to (any) deployment. The exemption is therefore intended to apply before the AI system is put into service, whether externally or internally.

It [remains unclear](https://cambridge-commentary.ai/internal-deployment-in-the-ai-act/) what precise types of research activities prior to deployment may be covered by this latter exemption. In any case, the verdict seems clear: If an AI system is deployed internally on EU territory, the EU AI Act bites.

## The Life Cycle Obligations ^life-cycle-obligations

Importantly, the above does not cover all the situations in which internal deployment triggers the EU AI Act's rules. Arguably, if a provider ever intends to place its model on the EU market, then this model must be compliant from the very beginning of the research and development phase, not from the moment it is placed on the EU market, as also suggested by recitals [114](https://ai-act-service-desk.ec.europa.eu/en/ai-act/recital-114) and [115](https://ai-act-service-desk.ec.europa.eu/en/ai-act/recital-115), the [Code of Practice](https://code-of-practice.ai/?section=safety-security#commitment-1-safety-and-security-framework-2), and the [European Commission guidelines](https://digital-strategy.ec.europa.eu/en/library/guidelines-scope-obligations-providers-general-purpose-ai-models-under-ai-act). The reason for this is that many of the EU AI Act's obligations, such as [compliance with EU copyright law](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-53), [training data record-keeping](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-53), drawing up several aspects of the [technical documentation](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-53), and achieving certain levels of [systemic risk assessment and mitigation](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-55), can be complied with only during development of the model, because they can only be observed live or because they directly inform the way in which the model is developed. As a result, any attempt to comply with GPAI model obligations retroactively may be unsatisfactory.

## Compliance Now, Enforcement Later ^compliance-now-enforcement-later

Consequently, the scope of the EU AI Act is limited for GPAI models not yet on the EU market in a [temporal](https://cambridge-commentary.ai/article-2/) rather than a substantive sense. In other words (with one potential caveat introduced below), the European Commission cannot enforce the GPAI model rules unless the GPAI model is either (a) placed on the EU market or (b) integrated into an AI system internally or externally deployed in the EU (because the GPAI model is thereby considered to be placed on the EU market). Once the model is considered placed on the EU market, however, it will only be free from any possibility of enforcement action if it complied with the EU AI Act from the start of its [large pretraining run](https://digital-strategy.ec.europa.eu/en/library/guidelines-scope-obligations-providers-general-purpose-ai-models-under-ai-act).

Furthermore, it may be difficult to argue that an internal model is only used to train commercialized models and is never itself placed on the EU market, especially in light of the European Commission’s [understanding](https://digital-strategy.ec.europa.eu/en/library/guidelines-scope-obligations-providers-general-purpose-ai-models-under-ai-act) of a model’s life cycle. Concretely, the European Commission considers all modifications of a model downstream of the same large pretraining run to constitute part of the same model. Given the complexity of the development pipeline, isolating a single artifact that never forms even part of a model placed on the EU market may prove challenging.

## The Possibility of Premarket Enforcement ^possibility-of-premarket-enforcement

There is one possible way for the European Commission’s enforcement powers to reach a model before market placement. Where the provider plainly intends to place it on the EU market, it is arguable that the European Commission can verify whether the development-stage obligations conditioning lawful placement have been met. An immediate premarket check of this kind is not alien to European regulatory design. Under Article 26(7) of the [Deforestation Regulation](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32023R1115), customs authorities may verify compliance before the product enters circulation, and Articles 56 and 60 of the Regulation concerning the Registration, Evaluation, Authorisation and Restriction of Chemicals ([REACH](https://eur-lex.europa.eu/eli/reg/2006/1907/oj/eng)) make the placing of the most hazardous substances conditional on prior authorization.

The AI Act contains no express premarket authorization mechanism for GPAI models. A plausible anchor is [Article 93(1)(c)](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-93), which lets the European Commission restrict the making available on the EU market or withdraw a model. Importantly, an “[AI system withdrawal](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-3)” is defined as “any measure aiming to prevent an AI system in the supply chain being made available on the market.” A power directed at market withdrawal (and potentially also restricting the making available of a model on the market) therefore appears to have a premarket placement effect. One possible interpretation of this power is that the European Commission may verify compliance with the GPAI model obligations prior to them being placed on the EU market. The fact that the cited definition only refers to AI systems is plausibly a drafting error, owing to the late introduction of GPAI models to the legislative text.

In conclusion, premarket oversight may be permitted once intended market placement establishes the necessary EU nexus. A legislative amendment to the AI Act should ideally clarify the temporal reach of the commission's power to conduct premarket compliance checks.

## The EU Must Act ^eu-must-act

Two main conclusions follow from this. First, even internally deployed models or systems, and even those currently not being deployed in the European Union, may in certain circumstances be required to comply with the EU AI Act’s rules. This includes assessing and mitigating possible systemic risks of the model, which explicitly include the [loss of control](https://code-of-practice.ai/?section=safety-security#appendix-1-4-specified-systemic-risks) of the model under the accompanying Code of Practice. Failure to do so could (now or in the future) entail [removal](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-93) of the model from the market or a [fine](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-101) of up to 3 percent of the company's annual total worldwide turnover.

Second, the European Commission should make it a priority to clearly delineate between internal deployment and the AI Act's two research exemptions, as well as clarify the temporal reach of its power to conduct premarket compliance checks, make relevant providers aware of their obligations if they internally deploy their AI systems, and take enforcement action, if necessary.

The EU and the world cannot afford to ignore systems run behind closed doors, which is precisely where the frontier is being pushed. Once AI can truly rewrite itself autonomously, it will be too late.

_\[Written with a contribution by Kathrin Gardhouse, Senior AI Governance Associate at The Future Society\]_
