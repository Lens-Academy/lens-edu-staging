---
title: "📖 Top 10 China AI Stories in 2026: A Year-End Review"
author:
  - "Tony Peng"
source_url: "https://www.recodechinaai.com/p/top-10-china-ai-stories-in-2026-a"
published: 2026-12-14
created: 2026-12-22
accessed: 2026-12-22
llm-review:
  date: 2026-12-22
  model: "sonnet"
  version: "article-qc-v1.6"
  source:
    fetched: 2026-12-22
    kind: "live"
description: "Thanks to everyone who subscribed and read my stories this year!"
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

![[attachments/peng-top-10-china-ai-stories-in-2026-a-year-end-review-img1-c71320dc.webp]]

2026 was no ordinary year.

We witnessed the market debut of Anthropic and SpaceX, which created the two largest IPOs in human history. We watched with dropped jaws as Jensen Huang resigned and returned as the CEO of Nvidia. We were appalled by the progress of AI models leaping from writing code to self-improving repeatedly, conquering the Riemann hypothesis, and exposing deep vulnerabilities in modern cryptography.

By the end of the year, Gemini 3 felt like a relic from the last century—even though it had been the SOTA one year ago.

In China’s AI sector, it was also a year of remarkable breakthroughs alongside steep challenges. Chinese open models narrowed the gap with U.S. frontier models to just a few months, only to enter what many called their “darkest moment” as compute constraints tightened. Meanwhile, dancing robots stepped off the stage and into factories, pharmacies, and coffee shops. Tech giants shifted their focus from consumer chatbots to workplace assistants and personal agents. Zhipu AI and MiniMax went public, while DeepSeek bagged over $22 billion in private funding.

If you ask me to sum up China’s AI in 2026 in one sentence, I would say **“explosive growth, tempered by the test of proving global competitiveness, compute independence, and commercial payoff.”**

2026 meant a great deal to me personally, too. I changed jobs and joined a new company. I launched my first research project website, which has been growing well. I don’t see myself as a gifted writer, and my newsletter hasn’t grown as fast as some others covering Chinese AI, but **I will keep writing** (as long as my new company doesn’t forbid me from doing so!)

This marks my fourth year writing a year-end review of China’s AI industry. Looking back through everything I covered over the past twelve months to pick out the stories that truly mattered is always a joy. There is no strict evaluation here, so if you think I missed a story that deserves to be on this list, please let me know!

Finally, thank you for reading my newsletter. May the joys of the holiday season fill your heart and carry you into the new year. Wishing you and your family happy holidays and a wonderful year ahead! 🎊🎈

## 1\. China’s Race to AI Frontiers ^1-chinas-race-to

![[attachments/peng-top-10-china-ai-stories-in-2026-a-year-end-review-img2-cf4e523f.webp|DeepSeek's V4 model will run on Huawei chips, The Information reports - Reuters]]

The million-dollar question about China’s AI development boils down to one thing: **how good are its AI models?**

If we look back on 2026, in short, Chinese models came really close to the U.S. frontier in mid-2026, before the gap widened again. Meanwhile, Chinese AI labs keep making intelligence faster and cheaper.

**First is frontier intelligence.** Throughout the year, here are major Chinese models released in 2026:

-   Q1: Kimi K2.5, GLM-5, MiniMax M2.5, and Qwen3.5
    
-   Q2: DeepSeek V4 (Preview), Qwen3.7 Max, MiniMax M3, and GLM-5.2
    
-   Q3: Kimi K3, DeepSeek V4 (GA), GLM-5.3, DeepSeek V4.1 Flash, and MiMo v2.6
    
-   Q4: LongCat-2.5, Hy4, Ling 3.2 Flash, Qwen4-Max, StepFun Step 5, and MiniMax M4
    

The high point was July 17, when Moonshot released Kimi K3, a 2.8-trillion-parameter model with 104 billion active parameters and a one-million-token context window. It achieved frontier-level performance in long-horizon coding, agentic, reasoning, and vision tasks.

![[attachments/peng-top-10-china-ai-stories-in-2026-a-year-end-review-img3-2a1e2168.webp|Composite Kimi K3 architecture diagram with Kimi Delta Attention, gated multi-head latent attention, Attention Residuals, LatentMoE, and benchmark comparisons]]

Kimi K3 architecture and release-time benchmark comparisons. Source: [Sebastian Raschka](https://sebastianraschka.com/blog/2026/kimi-k3-architecture-notes.html).

Kimi K3 was only three points behind the leading U.S. model, according to the Artificial Analysis leaderboard. However, by October, the best Chinese model ranked ninth, behind eight U.S. models.

Third party analysts like [Rhodium](https://rhg.com/research/examining-chinas-ai-financing/) attributed the gap to compute constraints, restrictions on model distillation, and potentially faster AI-assisted R&D among U.S. labs. Artificial Analysis also updates its evaluation methodology from time to time, which partially contributes to the widening gap between closed and open-weight models.

**Second is efficiency.** Alongside these large flagship models, Chinese companies have continued developing Flash models optimized for low-cost, high-volume inference in 2026.

These Flash models generally fall into the 100–600 billion total parameter range, with around 5–25 billion active parameters per token. Representative models include GLM-5.3-Flash, DeepSeek-V4.1-Flash, and Ling-3.2-Flash. Moonshot AI is also [reportedly](https://technode.com/2026/12/11/kimi-reportedly-prepares-first-flash-model-with-support-for-chinese-chips/) preparing to release its first lightweight Kimi Flash model.

Efficiency is especially important as an AI agent executing a complex workflow can consume substantially more tokens than a chatbot answering a single question.

## 2\. Robots Become Serious Business ^2-robots-become-serious

![[attachments/peng-top-10-china-ai-stories-in-2026-a-year-end-review-img4-abf27bd9.webp]]

At a recent robotics event in China, when panelists were asked to summarize the sector in one word, one of their answers was **“confidence.”**

In 2026, Chinese robotics people have reasons to be confident. **First, China can mass-produce robots.** In the first half of 2026, global humanoid robot shipments surged 272% year-over-year to roughly 19,100 units, with Chinese manufacturers capturing more than 97% of worldwide volume, according to [Smart Analytics Global.](https://smartanalyticsglobal.com/global-humanoid-robot-shipments-2026-agibot-unitree/)

In August 2026, China’s humanoid champion Unitree went public on Shanghai's STAR Market, raising RMB 6.1 billion. Its shares surged as much as 629% on its trading debut. The company generated approximately RMB 1.7 billion in revenue in 2025.

**Second, some of the country’s brightest minds are building the software for robots.** Over the first six months of 2026, investors poured [93.5 billion yuan](https://finance.ifeng.com/c/8vkuj7m46BI) ($13 billion) into China’s embodied AI industry across 322 financing deals, a fivefold increase from a year earlier, according to research firm ITjuzi.

**Third,** **China is increasingly collecting high-quality robotic data.** As of September 2026, there are 117 embodied AI data collection, training and related projects across China.

Having watched Chinese EV makers take global markets by storm, China’s robot builders are betting that physical AI will follow the same playbook.

**But that ambition to dominate is also facing headwinds.** In the second half of 2026, US frontier models’ ability to power robots came as a major shock to China’s robotics sector. OpenAI’s GPT-6-Astra and Anthropic’s Fable 5.2 became sufficiently capable to serve as generalist robot policies.

Escalating export controls between the U.S. and China are also making cross-border expansion tougher. On July 28, the U.S. Federal Communications Commission blocked new foreign-made advanced robots, including networked humanoids and quadrupeds, from entering the U.S. market. China retaliated in December with its own export restrictions on advanced robotics.

While pilot programs are underway, such as packing and sorting in pharmacies and making 500-plus coffees a day, widespread commercial deployment remains slow. In October, [Reuters](https://www.investing.com/news/stock-market-news/china-slows-humanoid-robot-ipo-rush-as-hype-outruns-reality-4908236?utm_source=chatgpt.com) reported that Chinese regulators were **slowing the robotics IPO pipeline** amid concerns over frothy valuations and the gap between flashy demos and real commercial demand.

2027 will be a pivotal year for robotics. How quickly can manufacturers scale production? How broadly can these machines be deployed in the real world? And how fast can embodied AI models learn to handle new tasks without extra training?

## 3\. The Nvidia Saga and China's Silicon Independence ^3-the-nvidia-saga

![[attachments/peng-top-10-china-ai-stories-in-2026-a-year-end-review-img5-61ac77a8.webp]]

The biggest AI story of 2026 is unquestionably Jensen Huang’s resignation and return.

On November 12, Nvidia announced Huang’s resignation as CEO and board member following a series of media investigations into his reported extramarital affairs with at least three women, one of which raised national security concerns. Just 11 days later, in a dramatic reversal following direct intervention from U.S. President Donald Trump, Nvidia reinstated Huang as CEO and board member.

Days earlier, on November 16, the U.S. Department of Commerce unveiled a sweeping new round of export controls. The rules restrict Chinese AI companies from remotely renting advanced computing power at overseas data centers, tighten their access to foreign chip foundries such as TSMC and Samsung, and impose additional licensing requirements on countries deemed at high risk of diverting restricted chips to China.

In response, **Chinese tech companies are accelerating their pivot away from U.S. hardware.** [Reuters](https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/?utm_source=chatgpt.com) reported in December that Tencent, which had originally planned to spend at least RMB 30 billion on Nvidia chips in 2027, is now reconsidering its procurement strategy. ByteDance is also planning to ramp up investment in both in-house silicon and domestic suppliers.

Restrictions could constrain China’s near-term AI development, but they also hand domestic semiconductor makers a protected home market and an incentive to innovate.

Throughout 2026, major players like Meituan and Baidu have tapped domestic chips to train their flagship LLMs. Most recently, MiniMax optimized its M4 model to run on Huawei’s Ascend 950DT AI chips, while DeepSeek open-sourced production-grade inference code specifically built for the same hardware. DeepSeek is also reportedly training its next-generation flagship LLM on Huawei’s Ascend chips. [Bloomberg](https://www.bloomberg.com/news/articles/2026-12-12/huawei-says-ascend-shipments-topped-1-million-beat-expectations?taid=6b1cd5fe833b2c0001fca9e8&utm_campaign=trueanthem&utm_content=business&utm_medium=social&utm_source=twitter) reported that **Huawei has shipped over one million Ascend chips in 2026.**

And Ascend chips will not be the only training and inference chips in China. Alibaba’s T-Head (which is set to go public in 2027), Baidu’s Kunlunxin, Cambricon, and a few others will also be optimized for AI models to fill the void left by Nvidia.

## 4\. OpenClaw Fever Causes AI Anxiety ^4-openclaw-fever-causes

![[attachments/peng-top-10-china-ai-stories-in-2026-a-year-end-review-img6-c7e198ca.webp]]

The hottest word in the spring of 2026 across China was “raising lobsters.”

On March 6, nearly 1,000 people lined up outside Tencent’s Shenzhen headquarters just to get OpenClaw—an open-source agent tool whose red lobster logo gave the craze its nickname—installed on their computers. Similar queues formed outside Baidu’s offices in Beijing.

China’s tech giants quickly moved to capitalize on the momentum, triggering a corporate gold rush in the following two months. Tencent rolled out QClaw, ByteDance introduced ArkClaw, Moonshot launched KimiClaw, and Zhipu debuted AutoClaw, while major cloud providers competed fiercely to offer hosted installations.

Yet everyday users soon ran into high token costs, clunky setups, and growing vulnerabilities to security hacks. Government agencies and state-owned enterprises were reportedly warned against installing OpenClaw on office machines.

By September, the initial euphoria had evaporated, as the U.S. overtook China in active OpenClaw deployments.

**The OpenClaw wave also exposed a very real cultural nerve: AI anxiety (AI 焦虑).**

Chinese people are often portrayed as being optimistic about new technologies, yet the rush to install the claw agent showed a widespread fear among ordinary Chinese workers. Many people felt that they could fall behind their peers and lose their jobs if they failed to master new AI skills. While tech companies view AI as a historic growth engine, ordinary workers in a competitive job market see it as just another box they have to check to keep their jobs.

While OpenClaw did not end up as the dominant AI agent, the spring frenzy proved there is massive appetite for autonomous, personal AI agents, pushing Chinese tech firms to build smoother, more accessible commercial alternatives.

## 5\. The Battle of AI Workplace Assistants ^5-the-battle-of

![[attachments/peng-top-10-china-ai-stories-in-2026-a-year-end-review-img7-1ee3bc70.webp]]

The next major battle in Chinese AI is not for the chatbot. It is for the desktop.

After spending billions acquiring consumer chatbot users in 2025, China’s tech firms spent 2026 competing to own the workplace where knowledge workers do their jobs. According to QuestMobile, **China’s AI office sector rose to 193 million monthly active users (MAU) in October 2026.**

Unlike earlier AI writing assistants, these workplace assistants—inspired by Claude Cowork—go far beyond drafting articles. They analyze files, design presentations, generate dashboards, operate across separate applications, and execute multi-step workflows. As these tools mature, three major products have emerged to carve up the market: Tencent’s **WorkBuddy,** ByteDance’s **Doubao Work,** and Alibaba’s **QwenWork.**

Alibaba’s QwenWork is a consolidation of several internal agent initiatives, which in total were serving 46.7 million monthly active users in October. QwenWork connects directly into DingTalk, allowing teams to build automated workflows across documents, customer data, and Alibaba’s broader business software suite.

Tencent said its WorkBuddy has surpassed 10 million daily active users by November, making it the centerpiece of the company’s AI turnaround. WorkBuddy’s core edge lies in its seamless bridge between WeCom (formerly known as WeChat Work) and WeChat, enabling employees to execute tasks while effortlessly pulling in external client conversations and mini-program workflows.

Launched on August 25 as a standalone agentic office product, Doubao Work crossed 8 million daily active users in November. Built around Feishu (Lark), Doubao Work stands out for its tight integration with collaborative documents, project boards, and ByteDance’s coding and agent-building tools like TRAE and Coze.

For tech giants, AI workplace agents offer a clearer path to monetization than free consumer chatbots. Enterprise customers are willing to pay for measurable productivity gains. Once an agent is embedded into an organization’s internal data and daily routines, it becomes difficult to switch.

## 6\. The Rise of Personal AI Agents ^6-the-rise-of

![[attachments/peng-top-10-china-ai-stories-in-2026-a-year-end-review-img8-99780d06.webp]]

The next major consumer AI interface is shifting from a question-answering chatbot to an always-on personal assistant. The vision is an agent that understands its user, remembers their preferences, and completes tasks reliably on their behalf.

Meta’s launch of Muse in September served as a major catalyst. The app hit 2.5 million downloads in 13 days and topped the U.S. App Store, prompting Chinese tech firms to accelerate their competing rollouts. Muse probably drew inspiration from **Manus**, which also entered the fray by launching Cue, a standalone personal-agent app that equips each AI agent with its own email address, phone number, wallet, and cloud computer.

In late October both Chinese startups and internet giants joined the race. A startup called **Today AI** announced it had raised over $200 million in cumulative funding from Ant Group, Tencent, and HongShan (Sequoia China) to build its personal assistant, Today. Days later, Ant Group unveiled **LingGuang 2.0**, upgrading its multimodal assistant with persistent memory to proactively anticipate user needs and manage long-running tasks.

Around the same time, Tencent moved its cloud-based agent LightVela into developer testing alongside **Xiaowei (小微)**, an AI assistant being tested directly inside WeChat. Meanwhile, ByteDance launched its dedicated personal assistant **Xiaodou (小豆)**, and Alibaba rolled out **Qwen Go!** to focus on real-world task completion and commerce.

In this race, China’s consumer internet giants hold a distinct structural edge. Unlike Western tech firms whose services are often fragmented across standalone apps, Chinese platforms operate integrated ecosystems spanning payments, e-commerce, food delivery, ride-hailing, and social messaging.

Plugged directly into those services, a personal agent can do far more than answer questions—it can handle purchases, track price drops, book appointments, and execute routine errands.

As a result, the battle for personal agents will not be won on model performance alone, but on memory, user experience, trust, and deep service integration.

## 7\. AI Takes Over Microdramas ^7-ai-takes-over

![[attachments/peng-top-10-china-ai-stories-in-2026-a-year-end-review-img9-d44d5de2.webp|吴蓉：三个月流量120亿！从《持械入宋》火爆看AI短剧产业的破局]]

China’s AI video revolution has arrived—not in Hollywood, but in the bite-sized microdramas people watch on their phones.

China’s vertical short-drama industry was already a sensation, overtaking the country’s annual cinema box office in 2024 and surpassing RMB 100 billion in 2025. In 2026, generative AI fundamentally rewrote its production economics.

Powered by domestic video generation models such as ByteDance’s Seedance, Kuaishou’s Kling, and Alibaba’s HappyWan, small teams can now generate lifelike actors, environments, dialogue, and visual effects without physical sets, camera crews, or traditional shoots. As a result, between January and September 2026, China released roughly 490,000 microdramas—15 times the full-year total for 2025. More than 90% of those new productions relied on AI.

One of the breakout hits is called _**Armed into the Song Dynasty**_ **(持械入宋)**. This is a historical time-travel series produced by a small remote team with no traditional film background. Yet it racked up more than **12 billion views** across platforms and topped **370 million views in a single day** after rolling out over 1,000 sub-two-minute episodes.

That low-cost production engine quickly began reshaping global entertainment as well. According to Axios, AI-generated series surged from just 3% of new releases on leading microdrama apps outside China at the beginning of 2026 to roughly two-thirds by summer.

Yet the flood of AI microdramas soon triggered quality concerns. By December, Chinese regulators moved to tighten oversight amid growing complaints over repetitive plots, low production standards, and inappropriate AI-generated content.

In many ways, China’s microdrama boom offers an alternative path of AI’s real-world economic impact than widely-recognized enterprise software. This is a massive consumer industry with an established revenue model whose entire supply chain reorganized around generative AI in a matter of months.

## 8\. China’s AI Compute Capital ^8-chinas-ai-compute

![[attachments/peng-top-10-china-ai-stories-in-2026-a-year-end-review-img10-3392fa18.webp]]

Construction of data centers and intelligent computing facilities in Ulanqab’s Grassland Cloud Valley. Source: Visual China Group

Just 350 kilometers northwest of Beijing, the Inner Mongolian city of Ulanqab (乌兰察布) is emerging as one of China’s most critical AI infrastructure hubs. Once known primarily for agriculture and grasslands, the city has seen its data center pipeline surge rapidly over the past two years, jumping from 36 signed projects in December 2024 to **over 100 projects by November.** The abundant renewable power and a naturally cool climate make Ulanqab an ideal hub for electricity-hungry data centers.

China’s biggest AI players and cloud providers are driving that expansion at gigawatt scale. In July, Bloomberg reported that DeepSeek was planning roughly one gigawatt of computing infrastructure in Ulanqab. One month later, the city signed five major infrastructure agreements, including a gigawatt-scale computing center for ByteDance’s Volcano Engine. Huawei, Kuaishou, VNET, and UCloud have also established or expanded facilities across the city.

According to Goldman Sachs Global Investment Research, Chinese tech companies have committed to **roughly 12.5 gigawatts of planned data center capacity in Ulanqab.**

For decades, China’s technology economy was heavily concentrated in coastal and commercial powerhouses like Beijing, Shanghai, Shenzhen, and Hangzhou. Generative AI is tilting the map toward inland cities where cheap land, cool air, high-speed network backbones, and massive green energy grids create a massive cost advantage.

However, as the country rushes to erect data centers and expand power generation at unmatched speed, manufacturing enough advanced AI chips to fill those steel buildings remains a challenge.

## 9\. Chinese AI Labs Grow up and Cash In ^9-chinese-ai-labs

![[attachments/peng-top-10-china-ai-stories-in-2026-a-year-end-review-img11-3103d83b.webp|China's Zhipu AI Makes Landmark IPO, Beating America's OpenAI and Anthropic]]

Knowledge Atlas Technology, or Zhipu AI, listed on the Hong Kong Stock Exchange on January 8, 2026, at HK$116.20 per share.

Chinese foundation model developers have secured unprecedented financing in 2026, signaling that domestic and global investors are willing to write massive checks for these AI upstarts.

The year opened with a historic debut for Zhipu AI and MiniMax. Zhipu AI listed in Hong Kong on January 8 and raised about $560 million, followed a day later by MiniMax, which raised $620 million in its IPO.

As the year progressed, the scale of private fundraising reached a new level. DeepSeek reportedly raised $7.4 billion in its first external funding round before a subsequent raise **exceeding 100 billion RMB (~$15 billion)** ahead of a potential domestic listing.

Meanwhile, Moonshot AI raised $3.5 billion at a $35 billion valuation in July, then closed an additional round pushing its valuation to roughly $50 billion as it eyed a Hong Kong IPO in the first quarter of 2027.

Yet the market conditions grew tougher by autumn. While Hong Kong’s overall IPO market enjoyed a blockbuster year—with EY forecasting $55.2 billion in full-year proceeds, roughly 50% higher than in 2025—fatigue began setting in during the final quarter. By late November, an estimated 610 companies were queued up in Hong Kong’s listing pipeline, and eight of the city’s 10 largest IPOs exceeding $1 billion were trading below their offer prices. Chinese media Caixin reported in October that surging share supply was colliding with capital outflows, while The Wall Street Journal reported in November that mainland securities regulators were temporarily holding back new domestic IPO submissions to clear existing backlogs.

China’s leading AI labs have proved enough technical strength to attract venture capital. DeepSeek and Moonshot now hold enough private cash to keep funding compute and research even if listing windows narrow.

Whether those breakthroughs translate into durable revenue, disciplined computing costs, and sustainable returns remains a challenge. As 2027 approaches, public investors are poised to ask China’s frontier labs far tougher questions about profitability, differentiation, and pricing power.

## 10\. AI Safety Concerns Gain Traction ^10-ai-safety-concerns

![[attachments/peng-top-10-china-ai-stories-in-2026-a-year-end-review-img12-67431565.webp|US-China AI safety talks face hurdle over how to define 'serious' incidents: analysts - South China Morning Post]]

For years, China’s AI governance conversation centered primarily on content moderation and ideological compliance. In 2026, that focus expanded toward AI safety, model autonomy, cyber offense, and harmful misuse.

Academic and industry research reflects that rapid shift. According to Concordia AI’s annual _**[State of AI Safety in China](https://concordia-ai.com/research/state-of-ai-safety-in-china-2026/)**_ report, monthly Chinese research output on frontier AI safety climbed roughly 60% between June 2025 and April 2026. Research into autonomous agent safety surged from 8% of new safety publications in early 2025 to around 27% in the first quarter of 2026, while mechanistic interpretability grew to roughly 15%. Even so, transparency has lagged behind technical research: only five of ten leading Chinese foundation model developers disclosed safety evaluation results alongside any model release during the reporting period, and none did so consistently.

By late 2026, however, major labs began translating safety concerns into concrete release constraints. Alibaba, Tencent, Zhipu AI, MiniMax, and Moonshot AI had shipped advanced models with deliberately curtailed offensive cyber capabilities. DeepSeek published (yet unexpectedly retracted) a systemic risk management framework governing future open-weight releases across four risk domains: offensive cybersecurity, chemical and biological hazards, harmful manipulation, and loss of human control. Under DeepSeek’s policy, when models reach the true frontier, open-weight release becomes strictly conditional on establishing a documented margin of safety.

For China’s AI ecosystem, the stakes of this transition are uniquely complex. Open-weight releases have been one of Chinese developers’ most effective and competitive marks globally. As models grow more capable, labs have to preserve speed and openness while proving they can pace the frontier responsibly.

AI safety also gained a foothold in bilateral diplomacy. On September 26, following the Trump-Xi summit in Washington, the U.S. and Chinese governments announced plans to **establish an incident communication mechanism** for AI-related emergencies alongside ongoing technical dialogues. While an agreement in principle is no guarantee of an operational hotline, it signals recognition on both sides that frontier AI risks cross borders even amid fierce technological rivalry.

At the same time, formal safety frameworks offer a rare opening—suggesting that U.S.-China AI relations need not be defined solely by export controls, intellectual property disputes, and zero-sum competition.
