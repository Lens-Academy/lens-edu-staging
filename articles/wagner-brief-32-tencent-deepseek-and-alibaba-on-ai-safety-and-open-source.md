---
title: "Brief #32: Tencent, DeepSeek and Alibaba on AI safety and open-source"
author:
  - "Gabriel Wagner"
  - "Erik Lindblad"
source_url: "https://aisafetychina.substack.com/p/brief-32-tencent-deepseek-and-alibaba"
published: 2026-11-11
created: 2026-12-22
accessed: 2026-12-22
llm-review:
  date: 2026-12-22
  model: "sonnet"
  version: "article-qc-v1.6"
  source:
    fetched: 2026-12-22
    kind: "live"
description: "Also: recursive self-improvement; World Internet Conference; Wang Yi on China–US AI talks; WAICO"
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

### Key Takeaways ^key-takeaways

-   Tencent says it filtered offensive cyber content from Hy4’s training data and that the model scored well below its high-risk threshold for biological misuse.
    
-   Tencent’s chief AI scientist urged pre-release safety testing. Alibaba and DeepSeek researchers also discussed open-weight risks.
    
-   Z.ai (Zhipu) co-founder Tang Jie urged researchers to be “humble” about recursive self-improvement (RSI) and called for international cooperation on safety.
    

### Chinese AI labs are ramping up their open-weight risk management ^chinese-ai-labs-are

**What happened:** Rising cyber capabilities appear to have prompted a more public discussion of open-weight risk management in China’s AI industry.

**The latest example:** Tencent says it [assessed the potential for cyber-offensive and biological misuse](https://hy.tencent.ai/research/hy4) in its latest flagship model, Hunyuan Hy4, released on November 4, and took steps to reduce those risks:

-   **Cyber offense:** Tencent limited cybersecurity training data to defensive material related to proof-of-concept (PoC) generation and vulnerability patching, while filtering out offensive content such as exploit development, reverse engineering, and penetration testing. Tencent’s internal cybersecurity teams found no elevated risk in their red-team tests of Hy4 on offensive tasks.
    
-   **Biosecurity:** Hy4 scored “well below” the high-risk threshold on Tencent’s in-house benchmark of open-ended experimental design.[^note-1] The company concluded that the model does not meaningfully lower the barrier to causing biological harm.
    

Tencent has promised more detail on its safety evaluations in an upcoming technical report accompanying the Hy4 weight release.

**Four days after the release, YAO Shunyu (姚顺雨), Tencent’s Chief AI Scientist, [further emphasized the need for frontier safety](https://www.yicai.com/news/103431271.html) at a conference in Hong Kong.** Per [Yicai](https://www.yicai.com/news/103431271.html):

> “Yao Shunyu noted that before a model is released, teams must carry out extensive cybersecurity testing to ensure it can be made available safely. **He believes the cyberattack and biology-related capabilities of future models may reach a level sufficient to cause actual harm.**”

Yao argued that an ideal model should be strong in cyber _defense_ and weak in _offense_. However, since the two capabilities cannot be fully separated, he said, safeguards are needed at every stage. During training, developers should curate their data and strengthen defensive capabilities. Before releasing a model or opening its weights, they should evaluate its safety. After launch, they should continue to monitor how it is used.

**In case you forgot:** Yao is a [young superstar](https://news.southcn.com/node_179d29f1ce/9af84753d9.shtml) in China’s AI industry. Born in 1998, he graduated from Tsinghua University’s renowned “Yao Class” (姚班),[^note-2] earned a PhD at Princeton, and worked at OpenAI before joining Tencent in December 2025 to lead its LLM development.[^note-3]

![[attachments/wagner-brief-32-tencent-deepseek-and-alibaba-on-ai-safety-and-open-source-img1-e40135d0.webp]]

*YAO Shunyu (姚顺雨), Tencent’s Chief AI Scientist, discusses AI safety at the Future Science Prize Week dialogue in Hong Kong on November 8. Source: [Yicai](https://mp.weixin.qq.com/s/1mcAtNhdyWfP8hlSrDXcwQ).*

**The broader trend: many Chinese labs are rethinking how they train and release open-weight models, as models grow more capable at offensive cyber tasks.** In August, Z.ai (Zhipu) [staged the release](https://aisafetychina.substack.com/p/brief-28-chinas-ai-regulator-flags) of GLM-5.3 and made its cyber version available only through a trusted-access program. In October, Moonshot AI [filtered the training data](https://aisafetychina.substack.com/i/222459852/also-on-our-radar) for its latest open-weight model to curb its offensive cyber capabilities.

**At the World Internet Conference (WIC) in Wuzhen on November 3, [Alibaba and DeepSeek also discussed](https://mp.weixin.qq.com/s/0JXqAE0lmg2l17IacsO7Xw) the topic:**

-   **LIU Dayiheng (刘大一恒), [Head of the Qwen LLM project at Alibaba](https://finance.sina.com.cn/roll/2026-09-21/doc-inisqriw8890718.shtml),** explained that once users download the weights, developers cannot recall or patch every copy. Users can also fine-tune a model to remove its built-in safeguards. But Liu highlighted that openness benefits defenders, too.
    
-   **GAO Xi (高熙), a research engineer at DeepSeek,** acknowledged that “open-sourcing can indeed amplify some AI safety risks” and said his colleagues were exploring ways to address these risks, including classifying models into tiers. He added that closed models also carry risks.
    

![[attachments/wagner-brief-32-tencent-deepseek-and-alibaba-on-ai-safety-and-open-source-img2-6b376921.webp]]

*Industry leaders discuss open-source governance at the World Internet Conference in Wuzhen. Source: [WIC Wechat account](https://mp.weixin.qq.com/s/NgXhN5UuVxNm-Bfw3YPeCA).*

**Why all of this matters:** Chinese AI companies have generally been more passive in their public communication on safety. As their models’ cyber capabilities grow, industry leaders such as Yao Shunyu and Liu Dayiheng are speaking more publicly about the risks.

**But this does not mean that Chinese companies will abandon open-weight models.** The companies discussed here continue to pursue open-weight releases, even as they filter training data, stage releases, or restrict access to particular versions. As we unpacked in our recent [explainer](https://aisafetychina.substack.com/p/china-is-open-sourcing-its-best-ai), the overarching assessment appears to be that the misuse risks from open models are manageable, and that their benefits — such as empowering cyber defenders — outweigh the risks.

### Also on our radar ^also-on-our-radar

-   **TANG Jie (唐杰), co-founder of Z.ai (Zhipu), [said](https://www.scmp.com/tech/tech-trends/article/3372834/self-improving-ai-key-step-towards-agi-safety-key-zai-founder) that researchers should be “humble” in the face of recursive self-improvement (RSI).** He suggested “the world should organise something together so that we can guarantee the safety for not just one country but for all the world”. Tang’s remarks suggest that Z.ai’s leadership is considering the safety implications of [their RSI strategy](https://z.ai/blog/glm-built-its-inference-infrastructure).
    
-   **Foreign Minister WANG Yi (王毅) [discussed](https://www.mfa.gov.cn/wjbzhd/202610/t20261023_12046093.shtml) AI risks with Asia Society Co-Chair John Thornton and New York Times columnist Thomas Friedman.** Per the MFA readout, the Americans called malicious use of AI the greatest risk to China-US stability. Wang said both countries have a responsibility to manage AI well and called for joint discussion of globally applicable rules and standards.
    
-   **China’s legislature [voted to ratify](https://www1.xinhuanet.com/politics/20261106/c4af584570ec48bd889cd079cae2e034/c.html) the agreement establishing the World Artificial Intelligence Cooperation Organization (WAICO)**. China is WAICO’s initiator and host, and the vote brings the organization a step closer to being operational.
    
-   **The National Development and Reform Commission (NDRC) [said](https://www.ndrc.gov.cn/xwdt/wszb/swwfbhpyzdxdn/) China would accelerate work on comprehensive AI legislation and develop safety standards covering the full AI life cycle.** The government will regularly review how the rules work in practice and revise them as needed, while also aiming to lower companies’ compliance costs. This reflects China’s longstanding view that AI development and safety can advance together.
    
-   **The World Internet Conference (WIC), China’s flagship internet conference, took place in Wuzhen November 2-5 with a heavy emphasis on AI, including safety.**
    
    -   In his [opening keynote](https://paper.people.com.cn/rmrb/pc/content/202611/04/content_30189225.html), **Premier LI Qiang (李强)** called for international cooperation on open-source development and argued that as AI becomes more humanlike, people must remain in control and machines must remain tools they can trust.
        
    -   The conference’s _**[Joint Initiative on Global Open AI Action](https://cn.wicinternet.org/pdf/%E3%80%8A%E6%90%BA%E6%89%8B%E6%9E%84%E5%BB%BA%E5%85%A8%E7%90%83%E5%BC%80%E6%94%BE%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD%E8%A1%8C%E5%8A%A8%E5%80%A1%E8%AE%AE%E3%80%8B.pdf)**_ calls for shared computing resources and datasets, an open-source seed fund for teams in the Global South, and support for sovereign AI projects. It also proposes classifying open-source models by capability, applying safeguards by tier, and strengthening international cooperation on emergency response.
        
    -   The **AI Safety and Governance Program** of the WIC Specialized Committee on AI released a [report](https://www.wicinternet.org/pdf/FrontierAISafetyandGovernance2026RiskUnderstandingandCoordinatedGovernance.pdf) co-led by ZENG Yi (曾毅) and Seán Ó hÉigeartaigh. It finds that three categories of AI risk are already causing harm: misuse and criminal activity, threats to information integrity, and risks to critical systems.
        

[^note-1]: The benchmark cited is Hy-BioExperimentBench. There are currently no public details on what exactly this benchmark measures, and it appears to have been publicly cited by Tencent for the first time in this Hy4 release announcement. It is possible that forthcoming technical reports will provide more details.
[^note-2]: Founded by and named after Turing Award winner Andrew YAO (姚期智) (no relation to YAO Shunyu).
[^note-3]: Fun fact: there is [another prominent AI figure with an almost identical name](https://mp.weixin.qq.com/s/yq8y3mn90F5UV_CxZGl6Dg) — YAO Shunyu (姚顺宇), differing by only one character (宇 "universe" vs. 雨 "rain", both pronounced “yu”). He also attended Tsinghua (studying physics), did theoretical physics at Stanford, then worked on reinforcement learning for Claude at Anthropic, and has since moved to Google DeepMind. The two are actually [good friends](https://www.xiaoyuzhoufm.com/episode/6a00aa051b7bd50295dfe41d), and people confuse them all the time: both graduated from Tsinghua in 2019, both did their PhDs in the US, and both now work at a top AI lab.
