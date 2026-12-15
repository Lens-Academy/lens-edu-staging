---
id: 224003a0-2176-4a54-bd48-7b2db55a6a59
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand the common split of the alignment problem into two parts: outer alignment, choosing a training objective that rewards what we actually want, and inner alignment, getting a trained model that actually pursues that objective. Know that the terms come from the idea of mesa-optimization, a trained model that is itself an optimizer with an objective of its own, and why some researchers argue that the split makes the problem harder rather than easier.

Researchers use these terms, often loosely, to say where a failure came from and which part of the problem a method works on. Knowing what each part asks lets you notice when progress on one, such as a better reward signal, is being taken as progress on the other.

**What you'll be able to do:**
- When asked, say in a sentence each what outer alignment and inner alignment are, and whether each is a property of the training objective or of the trained model.
- Given one of the **key terms from mesa-optimization**, say in a sentence what it means.
- When asked, explain the evolution analogy behind the terms: what in it plays the part of each of the **key terms from mesa-optimization**, what it is meant to show, and one difference between evolution and training a model that people point to when they question it.
- Given a description of an AI system doing something its developers didn't intend, say whether it is better described as a failure of outer alignment, a failure of inner alignment, or neither (for example, the system wasn't capable enough, or someone misused it), and give the reason in a sentence. Specification gaming is the standard example of the first and goal misgeneralization of the second.
- Given the claim that a model which scores well on its training objective must be inner aligned, say in a sentence or two what is wrong with it.
- When asked, say in a sentence or two how the use of "inner alignment" has widened since the term was introduced, and why the wider use doesn't require the model to be a mesa-optimizer.
- Given a description of a safety method or result, say which of the two parts of the problem it mainly works on, and what it leaves open about the other. For example, a better way for raters to check a model's answers works on the objective, but doesn't show that the model learned to pursue it.
- Given one of the **objections to the split**, say in two or three sentences what it claims, and how someone who finds the split useful might reply.

**Key terms from mesa-optimization:**
- base optimizer
- base objective
- mesa-optimizer
- mesa-objective

**Objections to the split:**
- that it turns one hard problem into two harder ones: finding an objective that is safe to optimize as hard as possible, and getting a model that pursues exactly that objective
- that the terms were built for models that are explicit optimizers, which today's models may not be
- that the same failure can often be described as either kind, depending on which situations the objective is judged on

%% Not covered here: the senses of "alignment", such as intent vs. impact ([[Definitions of AI alignment]]); how each kind of failure arises, with its examples ([[Specification gaming]], [[Goal misgeneralization]]); a model that hides a misaligned goal to get through training, or deceptive alignment (Scheming). %%

%% Why this node, and why these parts: We're including this node because "inner" and "outer" alignment are among the most used terms in alignment writing, and learners will meet them in readings and conversations long after the course; they also give a way to sort failures and methods by which part of the problem they touch. Specification gaming and Goal misgeneralization already teach the two failure modes, so this node teaches the vocabulary on top of them: the two definitions (including what each is a property of, the commonest slip), classifying new cases, and mapping methods to the half they address, which is where the terms earn their keep strategically. Mesa-optimization is in as the origin of the vocabulary, with its four terms and the evolution analogy, which is how most people first meet it; we left out pseudo-alignment and deceptive alignment (the latter belongs to Scheming in Module 4) and whether current models contain mesa-optimizers, which is open and hard to test fairly. The widened meaning of "inner alignment" is in because readers otherwise find sources that seem to contradict each other. The scope note names one objection (Turner's "one hard problem into two"); we added two short ones (the terms assume explicit optimizers; the boundary depends on framing) because they are the other criticisms people make of the split and each makes a separate point. We left out shard theory and "reward is not the optimization target" as positions in their own right; they are background to the first objection. Defenders' replies appear only through an ability, so the node doesn't pick a side. %%

## Self-check
How well do you know the terms "inner alignment" and "outer alignment", and the idea of mesa-optimization behind them?
- I could teach them: sort any failure or safety method between the two, explain mesa-optimization, and argue either side of whether the split helps. → mastered
- I know what each term means, but I'd struggle to sort a new case or say what critics of the split object to. → check
- I've heard the terms, but I couldn't say what each one covers. → prime
- They're new to me. → learn

## Requires

## Helpful first

## Lenses
The terms "inner" and "outer" alignment come from a 2019 paper on learned optimization. Rob Miles explains that paper in this video. Use it for the four key terms, the two halves of the problem and the evolution analogy. Stop at 13:41 ("Now, this is, in a sense, not really a new problem"), and skip the question after the video, which is about the part you skipped.

- [[../Lenses/AFSRA - The Other AI Alignment Problem, Mesa-Optimizers and Inner Alignment|The Other AI Alignment Problem (Robert Miles)]]

Alex Turner, an alignment researcher, argues against splitting the problem this way. Read his post up to the heading "I: Robust grading is unnecessary, extremely hard, and unnatural". It quotes the original definitions and a later one by Evan Hubinger: compare what each asks of the trained model.

- [Inner and outer alignment decompose one hard problem into two extremely hard problems (LessWrong)](https://www.lesswrong.com/posts/gHefoxiznGfsbiAu9/inner-and-outer-alignment-decompose-one-hard-problem-into)

Turner's is not the only doubt about the split. The cards below take up two more, and a challenge to the evolution analogy.

- Going further: [Categorizing failures as "outer" or "inner" misalignment is often confused (LessWrong)](https://www.lesswrong.com/posts/JKwrDwsaRiSxTv9ur/categorizing-failures-as-outer-or-inner-misalignment-is): Rohin Shah on whether a given failure can be sorted into one kind, and what he thinks the split is still good for. Read up to the appendix.
- Going further: [[../Lenses/AI Safety Atlas - Goal Misgeneralization - Goal-Directedness|Goal-Directedness (AI Safety Atlas)]]: a textbook section on what it would mean for a trained network to be an optimizer inside, and which kinds of training are more likely to produce one. Read "Learned Optimization", including its closed box on machine learning paradigms, and stop at "Emergent Optimization".
- Going further: [Evolution provides no evidence for the sharp left turn (EA Forum)](https://forum.effectivealtruism.org/posts/MasQBKhGCbEn7E48R/evolution-provides-no-evidence-for-the-sharp-left-turn): Quintin Pope, a critic of arguments that alignment is very hard, on how far evolution can tell us about training. Read only the subsection "Human 'misalignment' with inclusive genetic fitness provides no evidence for AI misalignment".
