---
id: 2adf13aa-ce1b-4762-9935-3cab46b2f678
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand that AI companies use their most capable models inside the company, for testing and for their own work, including AI research, before they release them or without releasing them at all. Know why that is where the most capable models do their most autonomous work, why rules that start at public release can miss it, and what has been proposed to cover it, as of December 2026.

Debates about AI safety rules often focus on what companies release to the public. Knowing how much happens before release lets you ask of any law, company framework or pledge whether it reaches what a company does with models nobody outside has seen.

**What you'll be able to do:**
- When asked, say in a sentence or two what internal deployment is, and give two kinds of work AI companies use their own models for internally.
- Given one of the **features of internal use that bear on risk**, say in a sentence or two how it could make internal use more dangerous, or harder to oversee, than public use. For example, a model doing AI research that has goals its developers didn't intend could influence how its successors are trained and tested.
- When asked, say how internal deployment differs from a rogue internal deployment, in which a model runs on its developer's computers without the usual monitoring and safeguards.
- Given a rule, law or company commitment, say whether it would cover a model used only inside the company and, if it might not, which of the **ways rules can miss internal use** applies.
- Given one of the **proposals for governing internal use**, say what it is meant to prevent and one difficulty or cost it faces. For example, a waiting period gives time to test a model before it speeds up work on its successor, but a company that waits may fall behind rivals that don't, unless all of them have to.
- Given one of the items under **where things stand**, say which of the **proposals for governing internal use** it puts into practice, if any, and whether it is a legal requirement or a company's own rule.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Features of internal use that bear on risk:**
- the most capable models are used inside the company first, sometimes for months, and some are never released
- models often run as agents with wide access to the company's code, computers and internal systems, and people review only a small share of what they do
- much of the work is AI research, so a model with goals its developers didn't intend could influence how its successors are built and tested
- internal versions may run with fewer safeguards than public products, for example with refusals turned down for testing
- no outside users, researchers or journalists use the model, so problems come to light only if the company finds and discloses them
- whoever controls a model far more capable than anything public could use it to gain power without others knowing

**Ways rules can miss internal use:**
- the rule applies only when a model is released or sold, or exempts research and development, so a model used only for the company's own research can fall outside it
- checks happen once, before release, while internal versions keep changing and may have been in use for months by then
- regulators and the public depend on the company to tell them which models it runs internally and how

**Proposals for governing internal use:**
- risk assessments before a model is used inside the company, not only before release, signed off by someone other than the team that wants to use it
- a waiting period between finishing a much more capable model and using it to work on future models
- control measures for internal agents: monitoring what they do, running them in sandboxes and giving them only the permissions their task needs
- internal usage rules: who in the company may use the most capable models, and for what
- reporting to a government body which models are in internal use, what tests found and any serious incidents

**Where things stand (as of December 2026):**
- California's SB 53 (in force since January 2026) requires large developers' published frameworks to cover catastrophic risk from internal use, and to send the state a summary of their assessments of it, by default every three months
- whether the EU AI Act's rules for general-purpose models reach models used only inside the company is disputed
- some companies' frameworks now require a safety review or risk assessment before a model is used widely inside the company (Google DeepMind since 2025 for models that could greatly speed up AI research; OpenAI and Anthropic in late 2026)
- Anthropic waits 14 days after training a new frontier model before using it for capabilities research, and its CEO has proposed a legal waiting period of 60–90 days (November 2026)

**Common confusions:**
- "A model that hasn't been released can't cause harm."
- "Companies test their models before release, so a model has been checked before anyone uses it."
- "Only the company's own staff use internal models, so the only risk is staff misusing them."

%% Not covered here: rogue internal deployment and the other routes out of developers' control ([[Self-exfiltration]]); how monitoring and other control techniques work ([[AI control]]); the Hugging Face hack, a containment failure during an internal evaluation (Hugging Face hack); protecting weights from theft ([[Securing model weights]]); companies' frameworks in general ([[Frontier safety frameworks]]). %%

%% Why this node, and why these parts: We're including this node because most governance talk, and much regulation, is keyed to public release, while the most capable models are used first, and longest, inside the companies, increasingly as agents doing AI research; a learner who doesn't see this will overrate rules and pledges that never reach that use. The features list carries the scope note's "why that is where the most capable and most autonomous use happens", plus the two reasons the governance literature (Apollo's primer) gives for caring: a misaligned model shaping its successors, and undetected power concentration; reduced safeguards in internal testing are in because the Hugging Face hack (referenced, not retold) showed what that can lead to. The gaps list gives the scope note's "why rules tied to public release miss it" as three distinct kinds (scope, timing, information), following Kwon and Casper. The proposals are the scope note's three (risk assessment, waiting periods, control) plus usage rules and government reporting, the two Apollo recommendations that a well-informed reader would expect; we merged Apollo's oversight board into the risk-assessment item and left out its disaster-resilience plans, which go beyond the 90% bar. The dated "where things stand" list shows that the topic has moved from proposal to practice in 2026, mostly as company rules, with SB 53 the one binding law that names internal use; questions should test kinds of step and whether they bind, not dates. The rogue-internal-deployment ability is a one-line distinction, since Self-exfiltration owns that route and the two are easily confused. How monitoring works and what it catches belong to AI control, whose "control in use" list we don't repeat. %%

## Self-check
How well do you know how AI companies use their models before public release, and how far safety rules reach that use?
- I could explain the particular risks of internal use, tell whether a given law or company rule reaches it, and weigh the proposals to cover it. → mastered
- I know companies use their best models internally first, but I couldn't say how far current rules cover that. → check
- I've heard the term "internal deployment", but I couldn't say why it matters. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
Most safety rules and pledges are written around the moment a company releases a model, but companies use their best models themselves first. Start with Apollo Research's summary of its April 2025 report on governing that internal use. Read the whole page: it covers why internal use is risky and what could be done about it.

- [AI Behind Closed Doors (Apollo Research)](https://www.apolloresearch.ai/research/ai-behind-closed-doors-a-primer-on-the-governance-of-internal-deployment)

Joe Kwon and Stephen Casper ask whether laws such as California's SB 53 and the EU AI Act reach models used only inside a company. Read the Introduction and "2.1 Distinctive Characteristics". They wrote in early 2026, before OpenAI and Anthropic announced their own rules for internal use.

- [Internal Deployment Gaps in AI Regulation (Kwon and Casper)](https://arxiv.org/abs/2601.08005)

Companies have since begun to set such rules. The cards show two of them, and a short post from an organisation that tests models before release.

- Going further: [Updating the alignment and AI R&D risk assessments (Anthropic)](https://www.anthropic.com/news/risk-report-updates): Anthropic's 10 December 2026 update to its risk report. Read "Our risk mitigations", on the steps it now takes with new models used inside the company.
- Going further: [Managing frontier AI risk: From training to deployment (OpenAI)](https://openai.com/index/managing-frontier-ai-risk/): OpenAI's 18 November 2026 account of its safeguards at each stage of a model's life. Read "Internal deployment: test alignment, closely monitor behavior".
- Going further: [AI models can be dangerous before public deployment (METR)](https://metr.org/blog/2025-01-17-ai-models-dangerous-before-public-deployment/): a short January 2025 post by Lawrence Chan of METR on risks from models that haven't been released. Read all of it.
