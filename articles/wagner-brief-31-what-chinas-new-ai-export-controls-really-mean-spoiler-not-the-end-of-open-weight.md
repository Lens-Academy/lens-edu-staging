---
title: "Brief #31: What China’s new AI export controls really mean (spoiler: not the end of open weight)"
author:
  - "Gabriel Wagner"
  - "Erik Lindblad"
source_url: "https://aisafetychina.substack.com/p/brief-31-what-chinas-new-ai-export"
published: 2026-10-29
created: 2026-12-23
accessed: 2026-12-23
llm-review:
  date: 2026-12-23
  model: "sonnet"
  version: "article-qc-v1.6"
  source:
    fetched: 2026-12-23
    kind: "live"
description: "Also: Kimi curbs cyber offense; AI’s employment impact"
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

**In this issue, we focus on one big topic: the intricacies of China’s proposed AI export controls. We close with a few other notable developments, including how Moonshot AI filters cyber offense data, and how the government aims to address AI-driven unemployment.**

## The proposed AI export controls ^the-proposed-ai-export

**What happened:** China has proposed rules that would give the government a say over whether certain AI technologies can be exported. A draft revision of the _[Catalogue of Technologies Prohibited or Restricted from Export](https://www.mofcom.gov.cn/zwgk/zcfb/art/2026/art_0a31a3c9ac404f7a9b0e917ce3412997.html)_ released by the Ministry of Commerce (MOFCOM) and the Ministry of Science and Technology (MOST) on October 16 would add 40 items to the Catalogue, of which 23 are AI-related, covering certain large language models, agents, chip designs, compute clusters and offensive cyber tooling (the remaining 17 items relate to biomedicine and photovoltaics).

**These rules are complicated, and we unpack all the details below. But first, our high-level take:**

-   Some Chinese frontier models and agents will likely need a license to be exported. Crucially, this is not the end of Chinese open models, for which MOFCOM promises “automatic licenses.” The immediate impact on frontier developers could be surprisingly limited.
    
-   MOFCOM explicitly cites AI-enabled cyberattacks and misuse by non-state actors as motivations for the update.
    
-   The bigger story is that this would introduce a new regulatory tool. Until now, China’s binding AI rules have come mainly from the Cyberspace Administration of China (CAC) and regulated AI _as a service offered to the public within China_. This catalogue would regulate the technology itself (model weights, checkpoints, architecture, agent harnesses) at the point where it leaves China, and would bring MOFCOM and MOST into the picture.[^note-1]
    
-   **In short: China is moving to add a new tool to its AI regulatory toolbox. That doesn’t mean it will use that tool as a hammer to crush frontier open models anytime soon.**
    

#### Now, into the details. ^now-into-the-details

#### Is this even about AI safety? ^is-this-even-about

**Yes. MOFCOM [explicitly said](https://www.mofcom.gov.cn/xwfb/xwfyrth/art/2026/art_d7661dbf62794345a221404f82a25959.html) the proposed rules are motivated by AI safety, in particular misuse by non-state actors and malicious entities:**

> “The various inherent and derivative risks arising from AI have already drawn a high degree of attention from countries around the world. Among the AI technologies proposed for control on this occasion, technologies such as AI-driven autonomous generation and mutation of malicious code can be used to attack critical information infrastructure, defense and military industry, core government affairs and other sensitive systems, or to bypass the national security defense system. Were they to be acquired by non-state actors or malicious entities, they could cause harm to national security and to the common security of humanity.” (emphasis added)

This follows months of growing concern about AI-enabled cyber risks inside the Chinese bureaucracy, voiced, for example, in the [Chair Statement of the World AI Conference](https://aisafetychina.substack.com/i/208293360/chairs-statement-names-specific-frontier-risks-including-cybersecurity-and-terrorist-misuse) and a [press conference of China’s lead AI regulator](https://aisafetychina.substack.com/p/brief-28-chinas-ai-regulator-flags). **While those were statements of intent, the draft MOFCOM rules would put regulatory teeth behind concerns about AI-enabled cyber risks.**

**AI safety is likely not the only motivation, though.** Chinese [legal commentators](https://mp.weixin.qq.com/s/jJ36kwHrzC-TQSxJ4kXDmQ) also frame the revision in terms of economic and supply-chain security and protecting technologies of strategic value.[^note-2] A CCTV-affiliated [commentary](https://mp.weixin.qq.com/s/hoeaIXEFagSHugSgMjFe9g) noted that as China reaches the frontier in more fields, managing its own technology has become a new priority after years of defending against foreign blockades.

#### What does the process actually look like? ^what-does-the-process

**What is already in effect now:** Since the draft’s release, exporters must register (登记) any technology that is on the Catalogue. This is just a temporary mechanism for regulators to gather information until the Catalogue is finalized. While some Chinese lawyers [suggest](https://mp.weixin.qq.com/s/UsuQHDO5xiHAS_1p_RSynA) authorities could use this registration process to suspend exports in especially sensitive cases, this is **different** from the eventual licensing process. According to a [state-affiliated social media account](https://mp.weixin.qq.com/s/hoeaIXEFagSHugSgMjFe9g), DeepSeek and MiniMax have already “smoothly” completed this registration (presumably for their [latest](https://huggingface.co/MiniMaxAI/MiniMax-M3.1-Flash) [models](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017) released since the draft Catalogue was published).

**When the Catalogue is finalized and comes into effect, the process will become more complex.** Not everything in the Catalogue would be “banned” from export; the majority of items could still be legally exported with a license. (For a full list of the AI-related items in the Catalogue, see the Appendix at the end of this post.) There are two tiers:

-   **6 items with J codes (禁, e.g. 266402J) — prohibited.** You simply cannot export them.
    
-   **17 items with X codes (限, e.g. 266404X) — restricted.** You need a license to export them.
    

Our diagram breaks it down:

![[attachments/wagner-brief-31-what-chinas-new-ai-export-controls-really-mean-spoiler-not-the-end-of-open-weight-img1-633f935c.webp]]

**As this diagram makes clear, one key factor determining the ultimate impact on AI developers is whether a technology falls into the prohibited or restricted tier.**

Even for “restricted” items, this does give MOFCOM a significant say. You only need to remember the TikTok story to see that obtaining a license is not always straightforward. In 2020, the catalogue [was revised](http://images.mofcom.gov.cn/fms/202008/20200828200911003.pdf) to add, among other items, “recommendation of personalized information services based on data analysis,” which gave Beijing an effective veto over any sale of TikTok’s US business. ByteDance [applied for an export license](https://www.mofcom.gov.cn/cms_files/filemanager/xwfbhzhibo/zhibo_1350.html) for its recommendation algorithms that year but never obtained it. It was only in early 2026, more than five years later, that ByteDance licensed the algorithm [to a US joint venture](https://newsroom.tiktok.com/announcement-from-the-new-tiktok-usds-joint-venture-llc?lang=en).

**But most cases of exporting “restricted” AI technologies will likely be far smoother than the TikTok case.**

#### The elephant in the room: open models ^the-elephant-in-the

**MOFCOM [has been explicit](https://www.mofcom.gov.cn/xwfb/xwfyrth/art/2026/art_d7661dbf62794345a221404f82a25959.html) that the revision is not meant to change China’s supportive stance on open-source:**

> “The Chinese government is committed to making AI an important source of momentum for promoting common prosperity and safeguarding common security. In order to support the building of an open-source innovation ecosystem for AI, facilitation measures such as automatic licensing will apply to technology exports in circumstances such as the open-sourcing of AI-category technologies. … Relevant technologies that have already entered the public domain through open source, the publication of academic papers and similar means are proposed not to be brought within the scope of export management, so as to create a favorable environment for international exchange and cooperation on AI technology.”

There are essentially two separate types of favorable treatment for open-source here:

-   **Full exemption for** _**already open-sourced**_ **AI technologies:** The rules would not retroactively apply to technologies that have already been open-sourced.
    
-   **“Automatic licenses” for** _**yet-to-be open-sourced**_ **AI technologies** _**in the “restricted” category:**_ These are not “exempt” from the regulation, so they will need to get a license. But practically speaking, getting a license to open-source AI in the “restricted” category should be very simple, with what MOFCOM calls “file and go” (即报即出) licensing. However, items in the “prohibited” category cannot be exported by definition.
    

**Is open-sourcing even considered an export?** The actual rules are somewhat ambiguous,[^note-3] but Chinese lawyers seem relatively confident that this is indeed the case. As one [put it](https://mp.weixin.qq.com/s/UsuQHDO5xiHAS_1p_RSynA):

> “In the past, the compliance boundary around open-sourcing technology was fairly blurred. This revision explicitly identifies ‘open-sourcing’ as a form of technology export — that is, open-sourcing controlled technology to overseas parties is equivalent to a technology export.”

**This suggests open-sourcing models is considered an “export.” The real-world impact then hinges on whether frontier open models would fall within the “restricted” or “prohibited” tier. As a trade lawyer summarized to [Caixin](https://companies.caixin.com/2026-10-16/102494131.html):**

> “Where a technology falls into the restricted category, the technology export operator must still complete declaration formalities, and may then carry out open-sourcing in accordance with laws and regulations after obtaining a licence; where it touches the red line of the prohibited category, outward export in the form of open-sourcing is strictly prohibited.”

The promise of “automatic licenses” only makes sense as long as frontier open models fall in the “restricted” tier. As another lawyer told [Caixin](https://companies.caixin.com/2026-10-16/102494131.html):

> “If frontier open models were handled as prohibited for export, then the automatic-licensing path that encourages open-source cooperation would hit a dead end.”

#### Which raises the question: would frontier models fall in the “restricted” or “prohibited” tier? ^which-raises-the-question

**This is where things get complicated, and ultimately we will have to wait until the rules are in effect to get a clearer picture. Our initial assessment is that some Chinese frontier models and agents would almost certainly fall in the “restricted” category, but it is much less clear whether they could be considered “prohibited”.**[^note-4]

There are four different paths by which frontier models and agents could qualify for the different tiers:

**1) Several Chinese frontier models will almost certainly be considered “restricted” based on simple quantitative indicators.** But there are no analogous, higher-value thresholds within the “prohibited” tier, meaning models cannot be considered “prohibited” based on size or general capability thresholds alone.

![[attachments/wagner-brief-31-what-chinas-new-ai-export-controls-really-mean-spoiler-not-the-end-of-open-weight-img2-f25ca710.webp]]

**2) Large models could also face controls based on training data: models trained on “important data” (重要数据) would fall into the “restricted” tier, and those trained on the even more sensitive “core data” (核心数据) would fall into the “prohibited” tier.** China is still fleshing out definitions for these terms in [laws](https://digichina.stanford.edu/work/translation-data-security-law-of-the-peoples-republic-of-china/), [regulations](https://www.cac.gov.cn/2024-09/30/c_1729384452307680.htm), [classification standards](https://openstd.samr.gov.cn/bzgk/std/newGbInfo?hcno=F0C385EDC38CBF277AEC021F23126ADE), and [sector catalogues](https://std.samr.gov.cn/hb/search/stdHBDetailedCNF?id=2F7B4471A6C6F3B1E06397BE0A0A6557). As AI developers usually don’t disclose full training data, it is difficult to judge how exactly this provision would affect Chinese frontier models. But since general-purpose models are trained mostly on public internet data, they are rather unlikely to include “core data,” though this cannot be fully ruled out.

From an AI safety perspective, an interesting case is that of domain-specific models such as biological foundation models or biological design tools. According to China’s [main classification standard](https://openstd.samr.gov.cn/bzgk/std/newGbInfo?hcno=F0C385EDC38CBF277AEC021F23126ADE), several types of biological data could be considered “important,” including data reflecting genetic information, data on major emerging infectious diseases or data that could be used to make bioweapons or carry out bioterrorism. Biological data that could pose “serious harm” to national security could even be defined as “core data.” Interestingly, MOFCOM’s Catalogue here refers specifically to “large models,” so it’s unclear whether smaller, domain-specific models are covered.

![[attachments/wagner-brief-31-what-chinas-new-ai-export-controls-really-mean-spoiler-not-the-end-of-open-weight-img3-b2d04120.webp]]

**3) Some general-purpose AI agents could plausibly be considered “restricted,” but likely not “prohibited,” because the prohibited tier only covers agents specifically used in sensitive fields.**

![[attachments/wagner-brief-31-what-chinas-new-ai-export-controls-really-mean-spoiler-not-the-end-of-open-weight-img4-2debcb95.webp]]

**4) AI-enabled cyber capabilities can also fall under both tiers. Of the four paths, this is the one most clearly motivated by AI safety and security, but also the one leaving the most open questions.** “AI-assisted vulnerability discovery technology” (人工智能辅助漏洞挖掘技术) falls under the restricted tier; “malicious code generation and mutation technology” (恶意代码生成与变异技术) and two related evasion technologies fall under the “prohibited tier.” Both are classified as “information countermeasure technology” (信息对抗技术), which is an entirely separate category from the large-model and agent entries. That placement raises the question of whether general-purpose systems could qualify here at all, or whether these entries are aimed only at purpose-built cyber tooling.[^note-5]

![[attachments/wagner-brief-31-what-chinas-new-ai-export-controls-really-mean-spoiler-not-the-end-of-open-weight-img5-865ab145.webp]]

#### What’s the takeaway? ^whats-the-takeaway

**Overall, it is very likely that some Chinese frontier AI systems will need to get government approval before being exported if the catalogue is adopted in its current form. It is much less likely that these systems could be considered “prohibited” for export, though it also cannot be ruled out.** Domestic trade lawyers [recommend](https://mp.weixin.qq.com/s/BwaXUuW0DC1TJS843PDQTQ) that Chinese AI companies proactively seek direct contact with government departments to resolve these uncertainties.

#### What to watch for next ^what-to-watch-for

This is a draft. Anyone (including you!) can submit comments until November 15. While the broad contours are unlikely to change fundamentally, details could be adjusted, and the final version could clarify some of the open questions. The interim “registrations” will also serve as a concrete data-gathering tool for MOFCOM, which may allow it to refine some details.

## Also on our radar ^also-on-our-radar

-   **Moonshot AI has [deliberately curbed the offensive cyber capabilities](https://mp.weixin.qq.com/s/Q6Z-skAUH_na9g37VWbHew) of its latest open-weight model, Kimi K3.1 Pro, by filtering its training data.** The company says it identified and removed cyber-offense-related data from both mid-training and reinforcement learning, lowering the model’s performance on their own in-house vulnerability discovery and exploitation benchmark from 90.5% to 81.0%. Moonshot says it does “not want to release open weights that push the absolute frontier of cyber-offense capability,” and that K3.1 Pro still trails frontier closed models that have been public for at least three months. The move is another sign of slowly maturing [open-weight risk management](https://aisafetychina.substack.com/p/china-is-open-sourcing-its-best-ai) at Chinese frontier labs, following Z.AI’s [staged release of GLM-5.3](https://aisafetychina.substack.com/p/brief-28-chinas-ai-regulator-flags#%C2%A7in-a-first-a-chinese-company-postpones-open-model-release-due-to-safety-concerns) with additional security hardening in August.
    
-   **The State Council issued [guidelines on adapting to AI’s impact on employment](https://www.gov.cn/zhengce/content/202610/content_7084107.htm), China’s first dedicated policy document on the issue.** Beyond job creation and retraining, it calls for “prudently managing the scope, intensity, and pace” of AI deployment in labor-intensive industries, while encouraging use of AI in industries with labor shortages or hazardous working conditions. It shows how China is aiming to reap employment benefits from AI, while managing the societal impacts.
    
-   **China’s Ambassador for Disarmament Affairs [told the UN](https://un.china-mission.gov.cn/hyyfy/202610/t20261020_12043896.htm) that as AI converges with biological and chemical technologies, misuse risks are rising and “the threshold for terrorist attacks is falling.”** This adds to a growing engagement on AI and chemical security with international institutions, following a [series of workshops](https://aisafetychina.substack.com/p/brief-28-chinas-ai-regulator-flags) on the topic jointly hosted by the Chinese government and the Organisation for the Prohibition of Chemical Weapons (OPCW).
    
-   **China released a new [draft national standard on autonomous laboratories](https://std.samr.gov.cn/gb/search/gbDetailed?id=57E2AC9F75E5174AE06397BE0A0A2DDC), including safety and security requirements.** It requires human confirmation for high-risk tasks, along with human takeover and emergency-stop capabilities. Major protocol changes, such as new synthesis routes, new chemicals or parameters beyond historical experience, require human review. Models must be tested against risks including prompt injection, poisoning, jailbreaking, and ability to refuse dangerous instructions.
    
-   **China released its [plan for “informatization” and digital development for the 15th Five-Year Plan period (2026–2030)](https://www.cac.gov.cn/rootimages/uploadimg/1794509046730333/1794509046730333.pdf).** It calls for strengthening “agile governance” mechanisms for AI, establishing a security risk assessment system for AI applications in key sectors, and improving evaluation and filing for new forms such as AI agents, on-device large models, and anthropomorphic interactive services. The plan also targets over 90% adoption of AI agents by 2030, alongside developing an agent maturity evaluation system and agent identity standards.
    
-   **Fangcun AI (方寸跃迁), a third-party AI safety organization with core members from Tsinghua University, published its first public evaluation report: a [safety evaluation](https://fangcunleap.com/public/reports/fangcun_eval_deepseek_v4_1_flash_1017.pdf) of DeepSeek’s V4.1 Flash-1017.** Their scope draws on the Safety and Security chapter of the EU General-Purpose AI Code of Practice, focused on evaluation integrity, loss of control, and harmful manipulation. It shows how the landscape of safety evaluations focused on frontier risks, including those drawing on international frameworks, continues to grow in China.
    

## Feedback and Suggestions ^feedback-and-suggestions

Have a tip, question or a subject you want us to cover? Let us know at [info@concordia-ai.com](mailto:info@concordia-ai.com).

<callout title="Appendix" collapse="closed">

## Appendix: the 23 AI technologies proposed for export control in full ^appendix-the-23-ai

![[attachments/wagner-brief-31-what-chinas-new-ai-export-controls-really-mean-spoiler-not-the-end-of-open-weight-img6-82695636.webp]]

![[attachments/wagner-brief-31-what-chinas-new-ai-export-controls-really-mean-spoiler-not-the-end-of-open-weight-img7-bac26c75.webp]]

![[attachments/wagner-brief-31-what-chinas-new-ai-export-controls-really-mean-spoiler-not-the-end-of-open-weight-img8-b54e26ec.webp]]

</callout>

[^note-1]: Remember that MOFCOM also operates the China-US economic and trade consultation mechanism, which appears to be housing the [bilateral AI talks](https://aisafetychina.substack.com/i/220464203/ai-safety-outcomes-from-xi-trump-summit-exceeded-our-expectation).
[^note-2]: Recent deals, such as Meta’s failed acquisition of Manus, may also have played a role. In January, MOFCOM [said it would assess the deal](https://www.mofcom.gov.cn/xwfbzt/2026/swbzklxxwfbh2026n1y8r/index.html) for consistency with export control, technology import and export, and outbound investment rules. Ultimately, the [NDRC blocked the deal](https://zfxxgk.ndrc.gov.cn/web/iteminfo.jsp?id=20623) in April through a foreign investment security review, not through MOFCOM’s technology export rules. The revised Catalogue could give MOFCOM more say over similar deals in future.
[^note-3]: The Catalogue’s [governing regulations](https://www.gov.cn/gongbao/content/2019/content_5468926.htm) define a technology export as a transfer effected “by way of trade, investment, or economic and technical cooperation.” It is not immediately obvious that a company releasing weights to the public is doing any of those three. The [MOFCOM announcement](https://www.mofcom.gov.cn/zwgk/zcfb/art/2026/art_0a31a3c9ac404f7a9b0e917ce3412997.html) is more specific: in listing what must be registered during the interim period, it names (1) transferring ownership of technology abroad, such as an IP assignment; (2) licensing domestic technology for overseas use, such as an IP licence; and (3) a change in the owner or actual controller of domestic technology to an overseas entity. Open-sourcing arguably fits the second category: an MIT or Apache licence is a form of IP licence. Only a footnote in the Catalogue becomes even more explicit: automatic licensing applies to “technology exports in circumstances such as the open-sourcing of technology.”
[^note-4]: We focus here on frontier models and agents, as these are most relevant to AI safety, e.g. we do not unpack the rules related to data centers, semiconductors, AI-generated content detection systems, etc.
[^note-5]: Something like ARTEX, the penetration-testing agent whose Chinese developer [took it closed-source](https://www.reuters.com/world/china/chinese-developer-makes-artex-ai-agent-closed-source-after-korean-bank-hack-2026-10-09/) this month after several misuse cases.
