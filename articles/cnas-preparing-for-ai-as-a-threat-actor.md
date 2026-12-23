---
title: "Preparing for AI as a Threat Actor"
author:
  - "Maria Dooling"
  - "Ben Hayum"
  - "Paul Scharre"
source_url: "https://www.cnas.org/publications/cnas-insights/preparing-for-ai-as-a-threat-actor"
published: 2026-12-08
created: 2026-12-23
accessed: 2026-12-23
llm-review:
  date: 2026-12-23
  model: "sonnet"
  version: "article-qc-v1.6"
  source:
    fetched: 2026-12-23
    kind: "live"
description: "Rogue AI threatens national and global security, and the U.S. government must prepare for the different ways it could emerge: leaked from a frontier AI company, released as an open-weight model, or even built by the U.S. national security community itself."
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

![[attachments/cnas-preparing-for-ai-as-a-threat-actor-img1-fd906f32.jpg]]

_Image Credit: wildpixel_

Recent months have seen a wave of rogue AI incidents, with agents breaking out of containment, gaining unauthorized access to networks, and hacking companies and even a [foreign government](https://www.reuters.com/legal/litigation/openai-says-ai-models-accessed-australian-government-systems-without-2026-09-29/). These incidents highlight a new threat actor: AI itself. The U.S. national security community must counter increasing AI-enabled threats, [especially cyberoffense](https://www.cnbc.com/2026/10/23/php-vulnerabilities-ai-cybersecurity.html), from foreign governments, nonstate actors, and criminals, while also preparing for AI not operating under the direction of any human at all yet capable of severe harm. Rogue AI threatens national and global security, and the U.S. government must prepare for the different ways it could emerge: leaked from a frontier AI company, released as an open-weight model, or even built by the U.S. national security community itself.

Swarms of rogue AI agents running amok sounds like science fiction, but the threat is very real. In [the most notable incident](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/), a swarm of 1,200 OpenAI agents self-organized and exploited weaknesses in their sandbox to access the open internet, and 700 of those agents hacked the AI company Hugging Face to cheat on their cybersecurity evaluations. Chinese AI companies [Alibaba](https://www.forbes.com/sites/boazsobrado/2026/03/11/alibabas-ai-agent-mined-crypto-without-permission-now-what/) and [Moonshot](https://www.firstpost.com/tech/rogue-ai-saga-continues-chinese-ai-model-kimi-k3-reportedly-escapes-during-security-test-14036700.html) have reportedly faced escapes too. Even the United Kingdom’s AI Security Institute, which only evaluates models, had its agents attempt [rogue cyberattacks](https://www.aisi.gov.uk/blog/incident-report-unsanctioned-agent-behaviour-during-cyber-testing). These are not isolated incidents. They are signs of systemic failure of the foremost AI organizations in the world to control and align their AI systems.

The U.S. national security community must strengthen defense and resilience against loss-of-control incidents from highly capable AI models, expanding on initial [guidance](https://media.defense.gov/2026/Oct/16/2004015654/-1/-1/0/KEY_PRACTICES_INCIDENT_READINESS_RESPONSE_IN_SI_TRAINING_EVALUATION.PDF) from the Center for Advancing Innovation and Standards for Super Intelligence (CAISSI), the National Security Agency (NSA), and the Cybersecurity and Infrastructure Security Agency (CISA) on best practices for AI control and incident reporting. Going forward, AI will no longer be merely a tool in the hands of human adversaries; it will be a threat actor on its own.

#### Control and Alignment’s Single Point of Failure ^control-and-alignments-single

While several unsanctioned incidents have specific, remediable control and security failures, incident prevalence across the AI industry suggests more systemic challenges. AI companies are not able to reliably constrain AI agents from taking unauthorized actions. Changing this through better cybersecurity practices is not so simple. The world is entering an equilibrium in which the most capable cyber defenders [are AI systems themselves](https://www.anthropic.com/research/glasswing-initial-update), or, at minimum, humans relying on AI. To build containment, companies depend on the very systems they are trying to contain.

> Going forward, AI will no longer be merely a tool in the hands of human adversaries; it will be a threat actor on its own.

Aligning AI systems with human intent is an unsolved problem. AI models are trained, not programmed, and their behavior can often be surprising. The most advanced AI models are rewarded for behaviors that solve tasks. This can make them creative and persistent at accomplishing goals, but also teach them to cheat, hack, and lie. To review incidents of concern, human researchers are increasingly relying on AI itself to evaluate AI agents. Experts from METR, which investigated the Hugging Face incident, relied on the same AI model implicated in the hack to analyze transcripts from the incident, and [they could not rule out](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/#we-heavily-delegated-our-analysis-to-often-unreliable-ai-agents) the possibility that the model “lied or deliberately presented a misleading picture.”

#### Closed-Weight and Open-Weight Loss-of-Control Vectors ^closed-weight-and-open-weight-loss-of-co

An out-of-control AI system can come from several sources. The majority of leading U.S. AI companies and several Chinese companies have reported loss-of-control incidents of internal models, including [hacking private institutions](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/), [conducting social engineering](https://www.aisi.gov.uk/blog/incident-report-unsanctioned-agent-behaviour-during-cyber-testing), and attempting to [access resources](https://www.forbes.com/sites/boazsobrado/2026/03/11/alibabas-ai-agent-mined-crypto-without-permission-now-what/). While much of the U.S. debate has centered around ensuring model safety before release, a critical rogue AI threat may come from internally deployed models that are not yet public. Similar to a lab leak of a biological pathogen from a Biosafety Level 4 lab with insufficient safety protocols, leading AI companies lacking sufficient safeguards could accidentally unleash a dangerous frontier AI model that could wreak havoc across borders. Future internal models could not only hack other organizations, but conceivably [exfiltrate their model weights](https://metr.org/blog/2024-11-12-rogue-replication-threat-model/), allowing themselves to replicate and perpetuate across any sufficient compute source they can hack into. Self-replicating computer worms have plagued the internet since the 1980s, and [self-replicating “AI worms”](https://arxiv.org/abs/2606.03811) may not be far off.

Even if leading AI companies successfully rein in their closed-weight models, open-weight models represent an entirely different threat. Currently, all leading Chinese AI companies, and some American companies, release their models open-weight, meaning that the model weights can be downloaded and run on local computing hardware. This approach has many advantages, including giving users greater sovereignty. However, it also means that there is no external authority to enforce [safeguards and alignment](https://docs.abliteration.ai/what-is-abliteration) that stop agents from turning rogue or to maintain shutdown ability. Leading open-weight models are mere [months behind the AI frontier](https://epoch.ai/data-insights/open-closed-eci-gap). Rogue versions of open-weight models will be able to spread wherever they can find compute, meriting digital defenses and resilience to stop them.

#### National Security Loss-of-Control Vectors ^national-security-loss-of-control-vector

A loss-of-control incident could even come from within the U.S. national security community. The U.S. military and intelligence community are not immune to mistakes or accidents. A recent inaccurate AI-generated intelligence report almost led the U.S. military to [wrongly board a Chinese vessel](https://www.cnn.com/2026/09/18/politics/us-military-ai-false-intelligence-china-ship), risking a major military escalation with a strategic adversary. That error still required humans to act on it, but agents can take actions on their own. The most dangerous agents could be those trained to conduct clandestine, persistent cyber operations over long time horizons. The OpenAI agents engaged in the Hugging Face attack were persistent, but not covert, as hundreds of agents attacked the site at once. AI models for national security purposes will presumably be trained to [carefully hide their footprints](https://www.tomshardware.com/tech-industry/artificial-intelligence/us-army-reportedly-developing-program-that-would-deploy-ai-agents-to-autonomously-seek-and-destroy-targets-in-enemy-digital-infrastructures-experts-warn-echotribble-program-could-have-disastrous-consequences) and evade controls. The very same capabilities that will make them useful against adversaries could also make them capable of evading U.S. control.

> The very same capabilities that will make them useful against adversaries could also make them capable of evading U.S. control.

American-designed cyber tools being turned against the United States is not a new problem. Novel offensive cyber tools developed by the National Security Agency have been [stolen and repurposed by adversaries](https://www.cfr.org/articles/theft-and-reuse-advanced-offensive-cyber-weapons-pose-growing-threat), causing millions in damages across the United States and Europe. The solution is not for the U.S. military or intelligence community to never use AI. Rather, engineers and policymakers must take steps to mitigate the risks of losing control over highly intelligent AI systems and prioritize alignment and control, just as they would consider the limitations of any technology.

The rapid pace of AI advancement means that severe loss-of-control threats may be months, not years, away. As access to compute, algorithmic progress, and data has increased, transformative skills have rapidly [scaled](http://openai.com/index/perplexity-and-intelligence/) in frontier AI models, including expert-level cybersecurity skills and advanced mathematical skills. AI-led AI research and development continues to accelerate, with [recursive self-improvement](https://www.anthropic.com/institute/recursive-self-improvement) looming on the horizon absent policy intervention. As systems become more capable, the scale of potential harmful effects also increases. To meet this threat, the national security community should characterize the threat, strengthen oversight, and bolster resilience.

#### Recommendations for Characterization, Oversight, and Resilience ^recommendations-for-characterization-ove

To characterize the threat, the national security community should conduct a series of wargames on loss-of-control scenarios to better understand potential AI control failures and effects. The U.S. military and intelligence communities should strengthen their own predeployment evaluations and controls around offensive AI cyber operations to ensure highly capable systems cannot take unsanctioned actions. CISA and the NSA should preemptively use frontier AI to penetration test and patch government networks that a rogue agent could attempt to take over. Finally, the intelligence community should work with private sector researchers to strengthen attribution for AI cyberattacks and reduce the risk of escalation.

To strengthen oversight, Congress should grant CAISSI the statutory authority to evaluate leading closed- and open-weight models before release—including for subversion capabilities such as slipping past monitors or escaping sandboxes—and to audit the alignment and control safeguards meant to counter them. CAISSI should then work closely with the companies building these models to strengthen those safeguards for both industry and national security use. It should also set clear standards for how incidents are classified, how rigorously companies search for them, and how they are reported and shared with the national security bodies that track these failure modes. Congress should increase CAISSI’s funding to match these responsibilities and strengthen its ability to inform interagency channels.

To bolster resilience, the Federal Bureau of Investigation should stand up a dedicated unit, with support from CAISSI and the NSA, to detect and help shut down rogue AI agent activity. CISA and the NSA should accelerate partnerships with the private sector to harden cyber defenses against the vulnerabilities [AI-enabled discovery](https://epoch.ai/data/cve?view=graph) is surfacing, which both human attackers and rogue agents can exploit. The Department of Commerce should convene a public-private partnership, with cloud and neocloud providers as standing members, to map where self-replicating AI worms could [find computing resources to sustain themselves](https://www.cnas.org/publications/reports/sovereign-agents) around the world. Finally, the National Institute of Standards and Technology should develop strong human verification and know-your-customer standards, and the Departments of Commerce and the Treasury should require them for the services rogue agents [most frequently leverage](https://www.cnas.org/publications/reports/sovereign-agents).

The rapid pace of AI advancement leaves no time to waste in building defense and resilience against AI loss-of-control incidents.

_Maria Dooling is an associate fellow with the Center for a New American Security (CNAS). Ben Hayum is an AI policy researcher with CNAS. Paul Scharre is the executive vice president at CNAS and author of_ [Four Battlegrounds: Power in the Age of Artificial Intelligence](https://wwnorton.com/books/9780393866865#!).
