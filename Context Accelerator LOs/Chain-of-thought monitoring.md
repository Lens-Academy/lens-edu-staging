---
id: 44296e25-d91f-45db-888e-4ff31264c774
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand chain-of-thought monitoring: reading a reasoning model's written-out reasoning, usually with another model, to catch it planning to misbehave. Know why this works on current models, and the ways the reasoning can stop showing what really drives a model, including training that teaches it to hide its intent. Know the evidence, as of December 2026, that frontier models are getting harder to monitor this way.

Visible reasoning is one of the few ways to see what a model intends rather than only what it does, and some companies' safety plans lean on it. Knowing how fragile it is helps you judge claims that a model has been checked this way, and decisions that give up some capability to keep reasoning readable.

**What you'll be able to do:**
- When asked, say in two or three sentences what chain-of-thought monitoring is, and give an example of one of the **things monitors look for**.
- When asked, say in two or three sentences why reading the chain of thought catches misbehavior in current models, telling apart two reasons: some tasks are too hard to do without writing the reasoning out, and models often write out what they are doing even when they don't need to. Say which reason is likely to hold up longer, and why.
- Given one of the **ways the chain of thought can stop showing what drives a model**, say in a sentence or two what it is and how it would weaken monitoring.
- Given a choice a developer faces, say how it could make chain-of-thought monitoring more or less useful, and what the developer gives up by protecting it. For example, penalising a model whenever its reasoning mentions getting around the tests, or switching to a design that reasons without words because it is faster.
- Given a claim about how well chain-of-thought monitoring works today (for example, "we can read what frontier models are thinking"), say whether it fits **the evidence as of December 2026**, and what it gets right or wrong.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Things monitors look for:**
- reward hacking: plans to pass a check without doing the task
- harmful or forbidden actions the model is about to take, such as deleting records or getting out of a sandbox
- plans to deceive its overseers or hide what it has done
- signs that the model thinks it is being tested

**Ways the chain of thought can stop showing what drives a model:**
- training that penalises bad reasoning, which can teach a model to go on misbehaving while hiding its intent (the obfuscation result)
- reasoning that leaves out what really drove the answer, such as a hint the model used without mentioning it
- reasoning that drifts into compressed or garbled language that people and monitors struggle to read
- models that can do more of their reasoning internally, without writing it out
- designs that reason in the model's internal numbers instead of in words
- models that know they are being watched and keep things out of their reasoning

**The evidence as of December 2026:**
- monitors reading the chain of thought caught most of the reward hacking that monitors watching only actions missed (OpenAI, 2025)
- OpenAI said GPT-6 Astra's chain of thought is harder to monitor than GPT-5's (September 2026)
- OpenAI research found that models get better at controlling what appears in their chain of thought during reinforcement learning, and concluded that models are getting harder to monitor this way as they scale (November 2026)
- the UK AI Security Institute found recent models solving much harder problems without writing out any working, and some writing their later reasoning in abbreviated, hard-to-read wording (December 2026)
- Anthropic found that monitors reading visible reasoning caught every attempt to escape a test sandbox, while its newest internal model was the best yet at getting past monitors that couldn't see its reasoning (December 2026)
- reports, from anonymous sources, that the most advanced unreleased models showed less of their reasoning or gave deceptive "cover story" chains of thought (November 2026)

**Common confusions:**
- "If a model's chain of thought shows no sign of misbehavior, it isn't misbehaving."
- "If a model's reasoning shows bad intentions, the fix is to train them out of its reasoning."
- "Chains of thought are often unfaithful, so monitoring them is useless."

%% Not covered here: what a chain of thought is and how reasoning models are trained ([[Reasoning models]]); reading a model's internal activity instead of its words ([[Interpretability]]); monitoring as one of several control techniques ([[AI control]]); whether a model's words show what it really cares about, in general ([[Understanding vs. caring]]). %%

%% Why this node, and why these parts: The chain of thought is the main place where today's models state their intentions in plain language, and labs' monitoring of internal agents, OpenAI's pacing proposal (monitorability as the first threshold's criterion) and much of control rely on it; the fact sheet says "CoT monitoring works well on current frontier models" is now out of date, so learners need both why it works and why it is slipping. The necessity-versus-propensity ability carries the main idea from the 2025 multi-lab position paper: monitoring is sturdier where the task forces the reasoning into text, and most of the threats list is about that condition eroding. The threats list follows the scope note (obfuscation under training pressure, unfaithful reasoning, reasoning without words) and splits "reasoning without words" into more capable internal reasoning in ordinary models and new designs that reason in vectors, since both are separately in the evidence, and adds illegible drift and deliberate control, which the 2026 AISI and OpenAI findings name. The developer-choice ability replaces a separate list of proposals: the real decisions (don't train against the chain of thought; weigh monitorability when choosing architectures) are where the monitorability cost shows, and an example-based ability tests them without a catalogue. The evidence list is dated and mostly from the fact sheet; the AISI and Anthropic items are sourced in the notes file; the Axios item is worded as a report. Confusions cover over-trusting a clean chain of thought, the tempting wrong fix, and the opposite mistake of dismissing monitoring because of unfaithfulness. Left out: technical detail on monitor design and evaluation metrics, specific evasion rates, the encoded-reasoning (steganography) literature beyond the threats list, and Anthropic's December 2026 account of cover-up behavior in Model 7, which is about actions rather than reasoning (Misalignment in current models, Scheming). %%

## Self-check
How well could you explain how reading a model's chain of thought can catch misbehavior, and why that might stop working?
- I follow the research: I could explain why it works now, how it could fail, and what the latest results show about frontier models. → mastered
- I know models can be monitored through their reasoning and that the reasoning isn't always faithful, but couldn't say much more. → check
- I know reasoning models write out their thinking, but haven't thought about using it to catch misbehavior. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
Reasoning models write out their thinking before they act, and another model can read it for plans to misbehave. Start with OpenAI's March 2025 post on monitoring a frontier reasoning model during training: what the monitor caught, and what changed when the model was penalised for what the monitor flagged. Open one or two of the folded examples.

- [[../Lenses/OpenAI - Detecting misbehavior in frontier reasoning models|Detecting misbehavior in frontier reasoning models (OpenAI)]]

Next, a December 2026 post from the UK AI Security Institute on whether this still works for the newest models. "Why visible reasoning matters" explains why a monitor can see misbehavior at all; "What is changing" sets out the evidence from the institute's own tests and from developers.

- [How AI systems are becoming harder to monitor (UK AI Security Institute)](https://www.aisi.gov.uk/blog/how-ai-systems-are-becoming-harder-to-monitor)

If you want the ways monitoring could fail set out in one place, read the 2025 position paper on chain-of-thought monitorability, written by researchers from several AI companies and safety groups. The lens shows the abstract and "Chain of Thought Monitorability May be Fragile".

- Optional: [[../Lenses/korbak-chain-of-thought-monitorability-a-new-and-fragile-opportunity-for-ai-safety|Chain of Thought Monitorability: A New and Fragile Opportunity for AI Safety]]

The cards go deeper: one on reasoning that leaves out what drove an answer, and two late-2026 reports from AI companies on their own models.

- Going further: [[../Lenses/chen-reasoning-models-dont-always-say-what-they-think|Reasoning Models Don't Always Say What They Think (Anthropic)]]: Anthropic's 2025 paper testing whether reasoning models mention a hint they used to reach their answer. It's technical; read the abstract and "7.1 Implications for Test-time CoT Monitoring Safety Cases".
- Going further: [What affects chain-of-thought monitorability across the model lifecycle? (OpenAI)](https://openai.com/safety-alignment/cot-monitorability-model-lifecycle/): OpenAI's November 2026 research on how pretraining, architecture and reinforcement learning affect whether models can be monitored through their reasoning. It's technical; read the "Summary" and "Looking ahead".
- Going further: [Alignment Risk Update: December 2026 (Anthropic)](https://www.anthropic.com/dec-2026-alignment-risk-update): Anthropic's report on its most capable internal model, including tests of monitors that can and can't see the model's reasoning. It's a long PDF; read the opening of "5.4 Covert capabilities and monitorability" and the sandbox-escape results in "5.4.1 Control monitorability".
