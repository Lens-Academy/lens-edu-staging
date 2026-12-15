---
id: 3352d02f-0fe8-49aa-b124-3eb95e1028f4
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand Goodhart's law: when a measure is made a target, it tends to stop tracking what it was meant to track. Know the dynamic version that AI safety arguments rely on: optimizing hard on a proxy seeks out the cases where it differs from the goal, so the gap tends to grow the harder you optimize. The tails-come-apart picture shows why: a measure that tracks the goal well in ordinary cases can fail in the most extreme cases, which are the ones strong optimization picks.

AI systems are trained and directed through things we can measure, which stand in for what we actually want. Goodhart's law helps you judge whether a measure that works for today's systems will keep working when a more capable system pushes harder on it.

**What you'll be able to do:**
- When asked, give the usual statement of Goodhart's law ("when a measure becomes a target, it ceases to be a good measure") and say in a sentence or two what it means, in terms of a proxy and the goal it stands for.
- When asked, say in two or three sentences how the dynamic claim (optimizing harder on a proxy pushes towards the cases where it differs from the goal, so the gap grows with optimization strength) differs from the plain claim that proxies are imperfect, and why some researchers think the difference matters for more capable AI systems.
- When asked, use the tails-come-apart picture to explain in a few sentences why the option that scores highest on a proxy is often not the best on the goal, even when the two are strongly correlated across ordinary cases. For example, very tall people are on average much better at basketball than others, but the tallest person is rarely the best player.
- Given one of the **examples of proxies and goals**, or a new case such as an AI system trained or directed by a measurable objective, say where the proxy could come apart from the goal, and what would happen to the gap if the proxy were pushed harder.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Examples of proxies and goals:**
- a school's test scores, standing for what its students have learned
- a researcher's citation count, standing for the quality of their work
- clicks and watch time, standing for what a platform's users value
- an AI model's benchmark scores, standing for its general ability
- a reward model's score in RLHF, standing for what human raters would actually prefer

**Common confusions:**
- "Goodhart's law only applies when someone deliberately games the measure."
- "If a measure tracks the goal well now, pushing harder on it will keep improving the goal."
- "Once anyone aims at a measure, it tells you nothing."
- "Goodhart's law is a problem specific to AI systems."

%% Not covered here: AI finding unintended ways to score well on its training objective ([[Specification gaming]]); research drifting toward problems where progress is easy to measure ([[Legible vs. illegible problems]]); how this feeds the case that aligning advanced AI is hard ([[Case for alignment difficulty]]). %%

%% Why this node, and why these parts: Goodhart's law is the step in the misalignment argument that turns "our objectives for AI are imperfect" into "imperfect objectives get worse as the optimizer gets stronger", and "Goodharting" comes up constantly in safety discussions. We centre the node on the dynamic claim vs. the static one because almost everyone accepts that proxies are imperfect, and the static version misses why capability matters; the tails-come-apart picture is there because it gives an intuitive, intent-free mechanism for the dynamic claim. The examples mix ordinary institutions with AI cases so learners see the law is about optimization in general, and so the AI cases (benchmarks, reward models) can be reasoned about with the same tool; the reward-model case is also where the dynamic claim has been measured directly. The confusions are ones people on all sides would call mistakes: needing deliberate gaming, assuming more pressure keeps helping, overcorrecting to "measures are useless", and treating it as AI-specific. We left out the named variants (out for now, Steven, 14 December, though Level 1 has a lens on them), Goodhart's Curse and the optimizer's curse as named ideas (the dynamic claim carries their content), responses such as mild optimization or KL penalties (not in the scope note; Restricting AI and Case for alignment difficulty), and AI exploiting its objective as a failure mode (Specification gaming). %%

## Self-check
How well could you explain why aiming hard at a measure can make it stop tracking what it was meant to track?
- I could explain to a skeptic why pushing harder on a measure tends to widen its gap from the goal, and apply that to a new case, in AI or elsewhere. → mastered
- I know the saying and could give an example, but I couldn't say why harder pushing makes the gap worse. → check
- I've heard of Goodhart's law, but I couldn't explain it. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
Nearly everyone agrees that measures are imperfect. What matters here is whether the gap between a measure and the goal stays the same or grows as something optimizes harder on the measure. Start with alignment researcher John Wentworth, who puts the question in AI terms. Read from "Starting Point: The Obvious Stupid Idea" to the end of "Goodhart's Law", and notice when he thinks the problems become serious.

- [[../Lenses/johnswentworth-why-agent-foundations-an-overly-abstract-explanation|Why Agent Foundations? An Overly Abstract Explanation (John Wentworth)]]

The next post, by a LessWrong commenter writing as Thrasymachus, gives the statistics behind the tails-come-apart picture. Read the opening, "The simple graphical explanation" and "An intuitive explanation of the graphical explanation". Look for why the effect is strongest among the most extreme cases.

- [Why the tails come apart (LessWrong)](https://www.lesswrong.com/posts/dC7mP5nSwvpL65Qu5/why-the-tails-come-apart)

The Yudkowsky essay in this module's first level makes a similar argument in more formal terms. The cards below add cases from outside AI, a measurement from AI training, and a closer look at when optimizing harder stops helping.

- Going further: [[../Lenses/projects-goodharts-law|Goodhart's law (Wikipedia)]]: the origins of the usual wording, and cases from science, conservation, healthcare and government. Read the opening and "Examples".
- Going further: [Scaling Laws for Reward Model Overoptimization (Gao, Schulman and Hilton, arXiv)](https://arxiv.org/abs/2210.10760): a technical paper from OpenAI that measures what happens to a stand-in for human judgement as a language model is optimized harder against a reward model. Read the abstract and look at Figure 1 (page 3).
- Going further: [When is Goodhart catastrophic? (Drake Thomas and Thomas Kwa, LessWrong)](https://www.lesswrong.com/posts/fuSaKr6t6Zuh6GKaQ/when-is-goodhart-catastrophic): a partly mathematical post on which kinds of measurement error make hard optimization pointless and which don't. Read "TLDR" and "Motivation/intuition".
