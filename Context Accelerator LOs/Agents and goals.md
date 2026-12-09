---
id: aa4c9c20-652e-495d-bdfb-e6b98f661421
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand what it means to describe an AI system as an agent pursuing goals, and that people use "agent" in several senses. It can mean a system that acts as if choosing whatever gets it the outcomes it prefers, one that finds a new route to the same end when the usual one is blocked, a program that plans and acts in a loop, or an AI product that carries out tasks for you. None of these is the agreed definition, and a system can fit some senses and not others.

Many arguments about AI risk are about systems that pursue goals, and many replies say today's AI doesn't. Knowing the senses lets you check which one an argument needs, and whether the systems being built or sold fit it.

**What you'll be able to do:**
- Given one of the **senses of "agent"**, say in a sentence or two what it takes for a system to count as an agent in that sense.
- Given one of the **example systems**, say which of the **senses of "agent"** it fits, and where it fits only weakly or not at all.
- Given a claim about AI agents or AI goals, say which of the **senses of "agent"** it most likely relies on, and whether it would still hold in another sense.
- When asked, say in a sentence or two what it means to take the "intentional stance" towards a system, and why describing a system as having goals can be useful even when it's unclear whether it "really" has them.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Senses of "agent":**
- the decision-theoretic sense: acting as if choosing the actions that best achieve consistent preferences
- the adapting-to-obstacles sense: reaching the same end by different routes when circumstances change
- the planning-loop sense: repeatedly planning, acting, observing the result and planning again
- the product sense: "AI agents" sold as tools that carry out multi-step tasks for a user

**Example systems:**
- a thermostat
- a chess engine
- a chatbot answering a single question
- an AI coding agent working through a task with tools
- a person
- a company

**Common confusions:**
- "To have goals, a system would need feelings or consciousness."
- "'Agent' has one precise definition, so a system either is one or isn't."
- "If a company calls its product an AI agent, the product has goals of its own."
- "A language model just answers prompts, so it can't be part of an agent."

%% Not covered here: what intelligence is, framed as steering the world towards narrow targets ([[Intelligence as optimization]]); goals pursued for their own sake vs. as means to other goals (Terminal and instrumental goals); how AI agent products work (AI agents). %%

%% Why this node, and why these parts: We're including this node because much of the case for AI risk is phrased in terms of agents with goals, and people talk past each other because "agent" means different things: a theorist's ideal decision-maker, anything that adapts to reach an end, an LLM run in a loop, or whatever a company markets as an agent. The four senses are the ones in common use, and the core ability is matching a claim or a system to the sense it needs; the example systems are chosen to fit the senses unevenly, so learners see that agency comes in degrees and along different lines. We added the intentional stance because the usual reply to "does it really have goals?" is that goal-talk is justified by how well it predicts behaviour, and learners need that to follow the debate. The confusions are the ones that block the risk argument (goals require feelings) or come from the word's spread (one definition, marketing labels). We left out why goal-directed systems might seek power or resist shutdown, and the split between final and instrumental goals, which belong to Module 3, and how agent products are built, which is AI agents. %%

## Self-check
When someone says an AI system is an "agent" or "wants" something, how well can you tell what they mean?
- Easily: I could say which sense of the word a claim relies on, how well a given system fits it, and what that means for arguments about AI risk. → mastered
- I know the word is used in different ways, but I'd struggle to say which one a claim relies on. → check
- I use the word myself, but loosely, without a clear sense of what makes something an agent. → prime
- I haven't really thought about what it means. → learn

## Requires

## Helpful first

## Lenses
When people call an AI system an "agent" or say it "wants" something, they can mean quite different things. Start with philosopher Samir Okasha, who separates four concepts of agency. He writes about organisms, but the concepts come from AI, economics and philosophy. Notice what each concept demands of a system, and which ones count a thermostat. Read from "The second motivation" (in "Two Motivations"), where he describes treating organisms as if they were agents, up to "With these distinctions in mind".

- [[../Lenses/okasha-the-concept-of-agent-in-biology-motivations-and-meanings|The Concept of Agent in Biology (Okasha)]]

Many arguments for AI risk use a behavioural sense: reaching an outcome by whatever route works. In this online supplement to their book, Eliezer Yudkowsky and Nate Soares trace it from thermostats through wasps to beavers. Look for what separates a wasp that repeats its script from one that doesn't.

- [[../Lenses/IABIED - QA - The Road to Wanting|The Road to Wanting (If Anyone Builds It, Everyone Dies)]]

Companies now sell "AI agents", and engineers use the word for a language model running in a loop with tools. If you haven't seen how such systems are built, read "What are agents?" and "Agents" in this guide, and notice what its definition is about.

- Optional: [[../Lenses/anthropic-building-effective-ai-agents|Building Effective Agents (Anthropic)]]

The cards below go deeper into three ideas from these readings: wanting judged by behaviour, the intentional stance, and the decision-theoretic sense.

- Going further: [Ability to Solve Long-Horizon Tasks Correlates with Wanting Things in the Behaviorist Sense (Alignment Forum)](https://www.alignmentforum.org/posts/AWoZBzxdm4DoGgiSj/ability-to-solve-long-horizon-tasks-correlates-with-wanting): Nate Soares on why succeeding at long tasks in a messy world goes with "wanting" in a behavioural sense, steering towards a target despite obstacles, with no claim about feelings. Read the first part, up to where he turns to whether the AI wants the target it was trained on.
- Going further: [Grokking the Intentional Stance (LessWrong)](https://www.lesswrong.com/posts/jHSi6BwDKTLt5dmsG/grokking-the-intentional-stance): a summary of Daniel Dennett's view that a system has beliefs and desires to the extent that treating it that way predicts its behaviour, with the thermostat as the edge case. Read "Summarizing Dennett's position", "Thermostats again (but, really, are they agents?)" and "Takeaways for deconfusing agency".
- Going further: [[../Lenses/shah-coherence-arguments-do-not-entail-goal-directed-behavior|Coherence Arguments Do Not Entail Goal-Directed Behavior]]: Rohin Shah argues that any behaviour can be described as maximising some utility function, so calling a system an expected-utility maximiser says little about whether it pursues goals. Somewhat technical; read up to "There are no coherence arguments that say you must have preferences".
