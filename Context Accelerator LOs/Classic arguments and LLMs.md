---
id: d71f7a60-efd9-4c52-8673-04f294f9bbf0
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand how the classic arguments for AI risk, worked out by Nick Bostrom and early MIRI researchers for an idealized agent that maximizes a utility function, apply to today's systems, which are grown through pretraining and reinforcement learning rather than built around an explicit goal. Know what each argument assumes about the agent, how language-model systems compare on those assumptions, and which parts different researchers think still hold.

Critics often say the classic case was about a kind of AI nobody ended up building; others reply that it applies more as models are trained to act as agents on long tasks. Knowing which step rests on which assumption lets you weigh such claims one step at a time, instead of accepting or dismissing the whole case at once.

**What you'll be able to do:**
- When asked, say in a sentence or two why the early arguments reasoned about an idealized utility maximizer rather than about any particular way of building AI.
- Given one of the **classic arguments**, say which of the **assumptions of the classic picture** it relies on, and what a trained system would have to be like for the argument still to apply to it.
- Given one of the **assumptions of the classic picture**, say in a sentence or two how today's systems built from language models compare with it, and whether training them with reinforcement learning to complete long tasks could change that.
- Given one of the **views on how far the arguments carry over**, or a remark that alludes to one, say in a sentence or two what it holds and the main reason its holders give.
- When asked, say in two or three sentences how the behavioral selection model (Alex Mallen and Buck Shlegeris, 2025) predicts what motivations a trained AI will have, and why on this model quite different motivations can fit the same training equally well.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Classic arguments:**
- the orthogonality thesis: almost any final goal can go with a high level of intelligence
- instrumental convergence: agents with almost any final goal would try to survive, keep their goals and gain resources
- perverse instantiation: a goal given to an AI being carried out in a way its designers never intended
- the treacherous turn: an AI behaving well while it is weak, and turning against its developers once it is strong enough
- coherence arguments: more capable agents will act more like expected utility maximizers

**Assumptions of the classic picture:**
- its final goal is given to it as an explicit objective, such as a utility function its designers write or load in
- it has one set of final goals, the same in every situation it meets
- its goals are about outcomes in the world over the long run, and it plans ahead to bring them about
- its goals are open-ended: more of what it values is always better, so it never reaches "enough"
- it optimizes close to perfectly, always picking the action that best serves its goals given what it knows

**Views on how far the arguments carry over:**
- that they mostly don't carry over: training a network on human data gives it the behavior and values it is trained towards, and doesn't produce an agent single-mindedly maximizing a goal (for example, Nora Belrose and Quintin Pope)
- that they carry over to the extent that training makes systems pursue goals persistently, which reinforcement learning on long tasks with real-world outcomes may do (for example, Evan Hubinger)
- that they carry over largely as before: any system capable of hard, novel work will steer towards outcomes, and a grown system ends up with whatever drives worked in training rather than the ones intended (for example, Eliezer Yudkowsky and Nate Soares)

**Common confusions:**
- "A system has a utility function only if one is written into its code."
- "The classic arguments apply only to a perfect utility maximizer, so any departure from one defeats them."
- "Reinforcement learning rewards a model, so a model trained with it will end up trying to get as much reward as it can."

%% Not covered here: what the expected utility model says and how risk arguments use it ([[Utility maximization]]); language models as playing characters, and what the assistant's words show about the network ([[Personas and simulators]]); whether economic pressure will make advanced AI agentic ([[Will AI be agentic?]]); the overall range of views on how hard alignment is ([[Alignment difficulty debate]]). %%

%% Why this node, and why these parts: "the classic arguments were about a different kind of AI" is one of the most common moves in current debates about AI risk, made both by people who think the risk case is outdated and by people who think it has been strengthened by RL-trained agents; learners who know the arguments (Utility maximization, Instrumental convergence, Orthogonality thesis) and the systems (Pretraining, Post-training, Personas and simulators) still need to connect the two. The node is organised around assumptions rather than around a verdict: the classic-arguments list names five arguments learners will meet, the assumptions list breaks the idealized agent into features that can be checked against LLMs one by one, and the core abilities pair them, so learners can say which step of which argument is affected by which difference. The comparison ability asks about RL on long tasks because that is where both sides locate the open question, without saying which way it goes. The three views are attributed and described in their holders' terms; they deliberately differ on applicability, not on how hard alignment is, which is Alignment difficulty debate's job. The behavioral selection model is one ability, as the scope note asks; it is a recent attempt to restate the argument for trained systems and also carries the reward-seeking question the Reinforcement learning node left out. The confusions are ones all three views would call mistakes: utility functions as descriptions of behavior vs. code, degree vs. all-or-nothing, and reward vs. the trained system's goal. Left out: shard theory as a named view (folded into the first view, and contested), mesa-optimization (Inner and outer alignment), the LLM-era "it learned our values" objection (Understanding vs. caring), the treacherous turn as evidence about current models (Scheming), coherence theorems in detail, and Carlsmith's restatement in terms of advanced planning systems (a possible reading, not a separate item). %%

## Self-check
How well could you say which parts of the classic arguments for AI risk still apply to AI systems trained the way today's models are?
- I could take any classic argument apart step by step for a system like today's models, and make each side's case on the steps they dispute. → mastered
- I know the classic arguments and how today's models differ from an idealized maximizer, but not which steps researchers think still hold. → check
- I know the classic arguments, but I haven't thought through how they apply to language models. → prime
- I've heard of arguments like instrumental convergence, but I couldn't say what they assume about the AI. → learn

## Requires

## Helpful first

## Lenses
The classic arguments for AI risk were worked out for an idealized agent, not for systems grown through training. Peter Salib and Simon Goldstein set out two of them and their doubts about applying them to language models. Read up to where they turn to their own proposal, legal rights for AIs.

- [Today's AIs Aren't Paperclip Maximizers. That Doesn't Mean They're Not Risky (AI Frontiers)](https://ai-frontiers.org/articles/todays-ais-arent-paperclip-maximizers)

Evan Hubinger, an alignment researcher, says which kinds of training he thinks could produce the agent the classic arguments describe. Read the first paragraph, then from "Inner alignment" to the end.

- [[../Lenses/Hubinger - Alignment remains hard (through long-horizon RL)|Alignment remains a hard, unsolved problem (AI Alignment Forum)]]

Nate Soares, co-author of *If Anyone Builds It, Everyone Dies*, answers the claim that language models turned out less goal-driven than expected.

- [Ability to solve long-horizon tasks correlates with wanting things in the behaviorist sense (AI Alignment Forum)](https://www.alignmentforum.org/posts/AWoZBzxdm4DoGgiSj/ability-to-solve-long-horizon-tasks-correlates-with-wanting)

Alex Mallen and Buck Shlegeris propose a way to predict what motivations training will produce. Read up to "If the reward signal is flawed, the motivations the developer intended are not maximally fit"; it's dense, so take it slowly.

- [[../Lenses/greaterwrong-the-behavioral-selection-model-for-predicting-ai-motivations|The behavioral selection model for predicting AI motivations (LessWrong)]]

For the first view in the list above in its holders' words, read "Values are easy to learn".

- Optional: [[../Lenses/optimism-ai-is-easy-to-control|AI is easy to control (Nora Belrose and Quintin Pope, AI Optimism)]]

The cards look at whether a trained network has a separate goal, and at what reinforcement learning does to its goals.

- Going further: [[../Lenses/carlsmith-clean-vs-messy-goal-directedness-section-2-2-3-of-scheming-ais|"Clean" vs. "messy" goal-directedness (Joe Carlsmith)]]: a section of Carlsmith's report on scheming, on whether an AI's goals can be told apart from the rest of its thinking. Read all of it.
- Going further: [Counting arguments provide no evidence for AI doom (LessWrong)](https://www.lesswrong.com/posts/YsFZF3K9tuzbfrLxo/counting-arguments-provide-no-evidence-for-ai-doom): Belrose and Pope's critique of one argument for scheming. Read "Against goal realism" and "Goal slots are expensive" for their side of the same question.
- Going further: [[../Lenses/turntrout-reward-is-not-the-optimization-target|Reward is not the optimization target (Alex Turner)]]: the 2022 essay behind much of the debate over whether reinforcement learning produces reward-seekers. Read up to "Anticipated questions".
