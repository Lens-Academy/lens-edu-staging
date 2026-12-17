---
id: c5122ddb-b902-43bc-b354-056dbf6848b2
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand what AI developers do to stop people using their models to cause serious harm, such as getting help with a cyberattack or a biological weapon. Know the main safeguards, from what a model learns in training to who is allowed to use it, and what each one does. Know how jailbreaks get around them, and why releasing a model's weights lets anyone strip most of them away.

When a company says a model is safe to release, much of its case against misuse rests on these safeguards. Knowing what each one does and how it can fail helps you judge that case, and follow decisions about whether a model should be released, to whom and in what form.

**What you'll be able to do:**
- Given one of the **safeguards**, say in a sentence what it does and whether it acts on what the model knows, on how it responds, on what goes in and out while it is used, or on who can use it.
- Given one of the **safeguards**, say whether it would still work after the model's weights were released or stolen, and why. For example, a classifier that runs on the developer's servers does nothing for someone running their own copy.
- When asked, say in two or three sentences how these safeguards are meant to reduce the risk of catastrophic misuse, and which kinds of attacker they do least against.
- Given one of the **kinds of jailbreak**, or a description of an attempt that uses one, say in a sentence or two how it gets the model to answer, and which **safeguards** could still catch it.
- Given one of the **limits of safeguards**, say in a sentence or two what it is and which **safeguards** it affects most.
- Given one of the **recent examples**, say which safeguard or weakness it shows.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Safeguards:**
- training the model to refuse harmful requests
- leaving hazardous knowledge out of the pretraining data
- removing hazardous knowledge from a trained model (unlearning)
- circuit breakers, which interrupt the model's internal processing when it starts to produce harmful content
- classifiers that screen each request and response, and block those that look harmful
- monitoring how accounts use the model over time, and banning those that misuse it
- controlling who can use the model: releasing it in stages, or giving its most dangerous capabilities only to vetted users

**Kinds of jailbreak:**
- role-play and fictional framing
- hiding the request in a code, cipher or rarely used language
- many-shot jailbreaking: filling a long prompt with examples of the model complying
- strings of text found by automated search that make the model comply
- building up to the request gradually over many turns
- splitting a harmful task into pieces that each look harmless

**Limits of safeguards:**
- no safeguard stops every attempt: testers have found jailbreaks for every major model they have tried, though finding them has become slower
- blocking harmful requests also blocks some harmless ones, especially where defenders need the same knowledge as attackers
- knowledge kept out of a model can be put back, by fine-tuning on it or by supplying it in the prompt
- safeguards on one model do little if a similarly capable model without them is easy to get, such as an open-weight model released a little later

**Recent examples:**
- Anthropic giving its Mythos Preview model, which is strong at finding software flaws, only to selected partners who use it to fix them (April 2026)
- Anthropic withdrawing its Fable 5 model for over two weeks in June 2026 after a US government order over a reported jailbreak, and bringing it back with a classifier that blocks the technique
- UK government testers building a jailbreak that worked across many cyber requests against a pre-release OpenAI model with about half the effort needed for its predecessor (November 2026)
- Anthropic pausing general release of new frontier models until its misuse classifiers improve, while updates to existing models continue (announced 30 November 2026)

**Common confusions:**
- "Once a model has been trained to refuse, that can't be undone."
- "A safeguard that can be jailbroken does nothing."
- "Open-weight models are safe as long as their developer trained them to refuse."

%% Not covered here: the biological and cyber risks themselves (AI and biorisk; AI and cybersecurity); how refusal training works, and why refusing doesn't remove the knowledge ([[Post-training]]); the wider debate over releasing weights ([[Open vs. closed weights]]); testing models for dangerous capabilities ([[AI evaluations]]); theft of weights ([[Securing model weights]]); combining safeguards in layers ([[Defense in depth]]). %%

%% Why this node, and why these parts: Misuse is one of the four sources of catastrophe (Sources of AI catastrophe) and one of the two routes in Risk argument structure, and its middle premise, that attackers get the help they want "through openly released models, stolen weights or getting past safeguards", is exactly what these safeguards are for; learners need to know what stands between a capable model and a would-be attacker, and how thin it can be. The safeguards list is the scope note's measures, plus usage monitoring and account bans, which a well-informed reader would expect (companies' threat-intelligence reports describe catching and banning misusers) and which catches attacks that per-request classifiers miss; each item says what the measure does, not how. The two abilities on safeguards carry the theory of change: where each acts, and whether it survives the weights getting out, which is the scope note's point about open weights without taking on the open-weights debate. The theory-of-change ability asks how the safeguards are meant to reduce risk (raising the cost of misuse for most attackers, rather than stopping a determined, well-resourced one) without stating the answer. Jailbreaks are a list of kinds because "jailbreak" covers several distinct tricks and recognising them is the useful skill; why jailbreaks work at all (safety training competing with helpfulness, and not covering every form a request can take) is left to readings and questions. Limits are the trade-offs people argue about: over-refusal and dual use, knowledge that can be put back, and the weakest-link problem. The recent examples are dated and show access limits, a classifier response to a jailbreak, a robustness regression and Anthropic's November 2026 pause on new releases; questions should test which safeguard or weakness each shows, not dates. The confusions are mistakes all sides would accept; the "already online" objection is contested and sits in Risk argument structure. We left out how refusal training works and the confusion that refusing removes knowledge (Post-training teaches both), how each technique works internally, prompt injection (an attack on agents and their users rather than misuse by the user; AI agents, AI and cybersecurity), watermarking and other defenses in society (Defense in depth), and the bio and cyber threats themselves (Module 6). %%

## Self-check
How well could you explain what AI developers do to stop their models being misused, and how those measures get bypassed?
- I could explain how each main safeguard works and gets bypassed, which survive an open-weights release, and what recent cases showed. → mastered
- I know models are trained to refuse and can be jailbroken, but couldn't say much about other safeguards or their limits. → check
- I've heard of jailbreaks, but couldn't say how developers try to prevent misuse. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
Developers rarely rest on one measure to keep a model from helping with an attack; they stack several, at different points between the training data and the user. The Atlas section below is the survey: read it for where each safeguard sits and which ones depend on the developer keeping control of the model. Read "External Access Controls" and "Technical Safeguards", stopping at "Socio-technical Strategies"; the collapsed callouts are optional, and so is "Internal Access Controls", which is about protecting weights from theft.

- [[../Lenses/AI Safety Atlas - Strategies - Misuse Prevention Strategies|Misuse Prevention Strategies (AI Safety Atlas)]]

How well those measures hold up is a separate question. The UK AI Security Institute stress-tests safeguards together with developers; its trends report (December 2025) sets out what that testing has found and what the Institute thinks safeguards can still buy. Read Section 4, "Safeguards".

- [Frontier AI Trends Report, Section 4 (UK AI Security Institute)](https://www.aisi.gov.uk/frontier-ai-trends-report)

If you'd like one safeguard close up, Anthropic describes the classifier system it runs today: what it screens, what it costs in wrongly blocked requests, and the kinds of attack that defeated the previous version.

- Optional: [[../Lenses/anthropic-next-generation-constitutional-classifiers|Next-generation Constitutional Classifiers (Anthropic)]]

The cards go further into single safeguards, and into why safety training can be talked around at all.

- Going further: [[../Lenses/anthropic-enhancing-model-safety-through-pretraining-data-filtering|Pretraining Data Filtering (Anthropic)]]: an experiment in removing weapons-related material from the training data before training, which is the one safeguard here that changes what the model knows rather than how it behaves. Read the Introduction and "Conclusions and future directions" (August 2025).
- Going further: [[../Lenses/anthropic-countering-misuse-of-ai-september-2026|Countering misuse of AI (Anthropic)]]: a threat-intelligence report, for what account monitoring and bans look like in practice and where the company says classifiers alone cannot decide. Read the introduction to "Detecting and countering biological misuse of AI", "A note on dual use", and the "Conclusions" after the five case studies.
- Going further: [Jailbroken: How Does LLM Safety Training Fail? (Wei, Haghtalab and Steinhardt)](https://arxiv.org/abs/2307.02483): the standard account of why jailbreaks work at all, with a set of attacks built from it. Technical, and the oldest reading here; Sections 1 to 3 (July 2023).
