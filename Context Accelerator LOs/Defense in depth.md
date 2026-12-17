---
id: 499b7aa6-a77e-4390-a092-81fb017da952
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand defense in depth: guarding against AI catastrophe with several imperfect safeguards, stacked so that harm gets through only if all of them fail. It's often pictured as Swiss cheese slices whose holes rarely line up. Know what the layers look like against misalignment and against misuse, and why stacking them helps only as far as they fail independently, including the worry that a capable adversary, such as a model hiding its goals, could get through several at once.

Most safety plans from AI companies and governments rest on many partial safeguards rather than one that must work. Asking whether those safeguards share a weakness lets you judge how much protection a plan really adds up to, and where a different kind of safeguard would do the most good.

**What you'll be able to do:**
- When asked, say in two or three sentences what defense in depth is and why several imperfect safeguards can together give far more protection than any one of them. For example, if three independent layers each miss one attempt in ten, only about one attempt in a thousand gets past all three.
- Given a safeguard, say which of the **layers against misalignment** or **layers against misuse** it belongs to, and what kind of failure it is meant to catch that the other layers might miss.
- Given a description of a safety plan and the threat it is meant to address, say which layers the plan includes and which steps on the path to harm it leaves without any layer.
- Given a set of layers, say whether their failures are likely to be independent, pointing to any of the **ways layers can fail together** that applies, and what that means for how much protection they give together.
- When asked, say why a model that hides misaligned goals could get past several layers against misalignment at once, and what kind of layer is meant to hold even then. For example, control measures are designed on the assumption that the model may be trying to get past them.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Layers against misalignment:**
- alignment training, meant to give the model the goals its developers intend
- tests and audits before deployment, for dangerous capabilities and misaligned behavior
- interpretability checks on what happens inside the model
- control measures while the model runs, such as monitoring by other models, human review of a sample of its actions, and limited permissions
- security around the model's weights and computers, so that the model can't copy itself out

**Layers against misuse:**
- refusal training
- classifiers that screen requests and responses as they happen
- detecting and responding to misuse afterwards, such as reviewing usage, rewarding people who report jailbreaks, and banning accounts
- access controls, such as identity checks, or giving the most dangerous capabilities only to vetted users
- keeping the weights secure, so that no one can run the model without its safeguards
- defenses in society, such as screening orders for synthetic DNA and fixing software vulnerabilities before attackers find them

**Ways layers can fail together:**
- layers that rely on the same thing, such as monitors built on the same model they watch, or several checks that all judge the model only by its behavior
- an attacker who gets past the layers one at a time, helped by learning which layer stopped each attempt
- a single breach that removes several layers at once, as when stolen weights leave behind every safeguard around the deployed model
- pressure that weakens every layer at once, such as a race to release, or each team relaxing because it counts on the others

**Common confusions:**
- "Each safeguard can be beaten, so stacking them is pointless."
- "Each layer stops most failures, so together they make catastrophe vanishingly unlikely."
- "Adding another safeguard can only make the system safer."

%% Not covered here: how each layer works ([[Prosaic alignment]], [[AI evaluations]], [[Interpretability]], [[AI control]], [[Preventing misuse]]); speeding up protective technologies ([[Differential technological development]]); arguing that a system is safe enough to deploy ([[Safety cases]]); asking how a plan could fail as a habit of thought (Security mindset). %%

%% Why this node, and why these parts: Defense in depth is the stated logic behind most real safety plans (companies' frameworks, Google DeepMind's "two lines of defense" against misalignment, Anthropic's layered misuse safeguards), and Endgame strategies points to it as the way the broad strategies get combined, so learners need to know what it promises and when it delivers. The node adds little new content about individual safeguards, which belong to the Level 2 approach nodes; its value is in the one idea that layering multiplies protection only when failures are independent, so the two layer lists are names that let questions place a safeguard, and the weight goes on the ways layers fail together and the scheming worry. The two lists follow the scope note's split by threat pathway; weight security appears in both because it does a different job in each (stopping a model copying itself out; stopping people running it without safeguards). The ways layers fail together are drawn from the defense-in-depth literature (shared dependencies, adaptive attackers who learn which layer blocked them, common-mode breaches, organisational pressure) and tied to AI examples; the scheming worry gets its own ability because it is the strongest objection to relying on layers against misalignment, with control given as the kind of layer meant to hold anyway, without claiming it does. The plan-gap ability links the node to Threat models (Module 2), since a layer only helps if it sits on a step of a real path to harm. The confusions cover both directions (dismissing layering, overrating it) plus the less obvious point that a layer can add risk. We left out the quantitative reliability engineering behind the Swiss cheese model, the nuclear-safety history of the term beyond a mention in readings, and any ranking of which layers matter most, which is contested and would make questions about opinions. %%

## Self-check
How well could you judge whether a set of AI safeguards really adds up to layered protection?
- I could take a real company's safety plan, say which of its safeguards could fail together and why, and argue where a different kind of layer would help most. → mastered
- I know the Swiss cheese idea and the usual layers, but I'd struggle to say when layers might fail together. → check
- I've heard of defense in depth, but I couldn't say what the layers are for AI. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
Most AI safety plans stack several imperfect safeguards instead of trusting one. The question is when stacking really multiplies protection. Read the AI Safety Atlas from the top of the page up to "Defensive Acceleration (d/acc)": it sets out the Swiss cheese idea and what the idea depends on.

- [[../Lenses/AI Safety Atlas - Strategies - Socio-Technical Strategies|Socio-Technical Strategies (AI Safety Atlas)]]

If you haven't seen a company's safeguards against misuse set out layer by layer, read Anthropic's plan from October 2024: find "Deployment Safeguards" and stop at "Security Safeguards". Try placing each layer in the lists above.

- Optional: [[../Lenses/anthropic-responsible-scaling-policy|Responsible Scaling Policy (Anthropic)]]

Ryan Greenblatt and Buck Shlegeris of Redwood Research describe two lines of defense against a model that may be hiding misaligned goals. Read it for what each line has to assume about the model.

- [[../Lenses/The case for ensuring that powerful AIs are controlled|The case for ensuring that powerful AIs are controlled (Redwood Research)]]

The cards add a company's plan against misalignment, a test that broke a layered defense, and two critiques of relying on many weak layers.

- Going further: [Securing the future of AI agents (Google DeepMind)](https://deepmind.google/blog/securing-the-future-of-ai-agents/): Google DeepMind's June 2026 summary of how it layers control on top of alignment for the AI agents it uses internally. Read from the start through "Scaling security as AI gets smarter".
- Going further: [Layered AI Defenses Have Holes (FAR.AI)](https://far.ai/news/defense-in-depth): FAR.AI and the UK AI Security Institute test an attack built for a pipeline of input filter, model and output filter, and make recommendations. Short; read it all.
- Going further: [When is defense in depth unhelpful? (Oscar Delaney, EA Forum)](https://forum.effectivealtruism.org/posts/pqgw7kwrhtBRS4B6A/when-is-defense-in-depth-unhelpful): a short post weighing the case for and against spreading effort over many layers, with a section on AI safety. Read it all.
- Going further: [[../Lenses/Security Mindset and Ordinary Paranoia|Security Mindset and Ordinary Paranoia (Eliezer Yudkowsky)]]: a dialogue about computer security, one passage of which questions piling up weak defenses. Read from Coral's "Okay, so... you thought of putting the encrypted password file" to her reply ending "putting out risk-fires".
