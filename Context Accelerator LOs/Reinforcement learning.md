---
id: abb56265-f7dc-4084-9157-aadf6707cf6d
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand reinforcement learning: training a system by letting it try things and rewarding what works, instead of showing it examples to copy. Know how game-playing systems such as AlphaGo and AlphaZero learned this way to beat the best human players, where the rewards come from when language models are trained this way, and why the reward used in training isn't necessarily the goal the trained system ends up with.

Since 2024, AI companies have greatly expanded the reinforcement learning they use on their newest models, and many worries about how training could go wrong turn on what a reward actually teaches. Knowing how this kind of training works helps you judge such claims, and see how training can produce behaviour that nobody demonstrated.

**What you'll be able to do:**
- When asked, explain in two or three sentences how reinforcement learning trains a system, using the **key terms** to say what the system does, what it gets back and what changes as a result.
- Given one of the **key terms**, or a sentence that uses one, say in a sentence what it means there.
- Given one of the ways **how reinforcement learning differs from learning from examples**, say in a sentence or two what it means and what it makes easier or harder. For example, a system that learns only from its own attempts can find better ways than any it was shown, but learns little until some of its attempts earn a reward.
- Given a task, say in a sentence or two whether reinforcement learning or learning from examples would suit it better, and why, considering whether good examples exist and whether attempts can be scored cheaply.
- When asked, say in two or three sentences how AlphaGo and AlphaZero learned to play, what each learned from, and why reinforcement learning could take them past the best human players.
- Given a description of a step in training a language model, say whether it is reinforcement learning or learning from examples, and if it is reinforcement learning, which of the **sources of reward in training language models** it uses.
- When asked, say in a sentence or two how the reward shapes what a system learns, and why that doesn't necessarily make getting the reward, or what its designers meant it to stand for, the goal the trained system pursues.

**Key terms:**
- environment
- action
- reward
- episode
- policy
- self-play

**How reinforcement learning differs from learning from examples:**
- the feedback is a score for what the system did, not a correct answer to copy
- the system learns from its own attempts, so it has to try things out, including ones that fail
- the reward may come only after a long series of actions, so the system has to learn which of them earned it

**Sources of reward in training language models:**
- ratings by people, through a reward model trained to predict them (reinforcement learning from human feedback)
- judgments by an AI model, for example against written principles or a grading rubric
- automatic checks of the result, such as whether a maths answer is right, code passes its tests or a task in a software environment was completed

%% Not covered here: how RLHF works and its limits ([[Post-training]]); training models to reason step by step on checkable answers ([[Reasoning models]]); systems exploiting a flawed reward ([[Specification gaming]]). %%

%% Why this node, and why these parts: Post-training, Reasoning models, Specification gaming and Goal misgeneralization all assume learners know what learning from rewards is, and it's the part of training that has grown fastest since 2024, so learners need the basic picture before those nodes. The core is the contrast with learning from examples (Machine learning and Pretraining teach that side): the differences list gives the three standard ones, and the task-suitability ability turns them into a judgement learners can use when they hear that some skill will or won't be trained with RL. AlphaGo and AlphaZero are the scope note's classic case and the clearest demonstration that RL can go past human examples; AlphaGo started from human games and AlphaZero didn't, which makes the contrast concrete. Other game systems (Atari, Dota, StarCraft) are left out as more of the same. For language models the list is where the reward comes from, not the post-training methods themselves, so it doesn't reteach Post-training's methods list; the ability is to recognise RL in a described training step. The reward-vs-goal point is a single ability, worded with "not necessarily", as the scope note asks: enough to set up Goal misgeneralization and Specification gaming without teaching the debate over whether trained systems become reward-seekers (Turner's "Reward is not the optimization target" vs. replies, and recent reward-seeking findings). Left out: algorithms (Q-learning, policy gradients, value functions), exploration–exploitation as a term, and whether RL on language models adds new abilities or mainly draws out what pretraining learned, which is contested and belongs nearer Reasoning models. The key terms are the vocabulary of safety writing about RL ("RL environments", "the policy", "per episode"); "agent" is left out because Agents and goals already covers its senses. %%

## Self-check
How well could you explain how reinforcement learning trains an AI system, and how it's used on today's language models?
- I could teach it in depth: how AlphaGo learned, how language models are trained with rewards, and what a reward does and doesn't teach. → mastered
- I know the basic idea of learning from rewards, but couldn't say much about how it's used on language models. → check
- I've heard of reinforcement learning, but couldn't say how it differs from other ways of training. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
Reinforcement learning trains a system by scoring what it does, not by giving it answers to copy. Andrej Karpathy, a founding member of OpenAI, shows how it works for language models and for AlphaGo. Watch 2:10:59 ("And so let's now focus on reinforcement learning") to 2:26:20 ("Okay, so that is the high-level process"), then 2:42:06 ("One more connection") to 2:53:34 ("So let me show you a cartoon diagram"). In the second part, look for where the reward comes from in each case.

- [[../Lenses/andrej-karpathy-deep-dive-into-llms-like-chatgpt|Deep Dive into LLMs: reinforcement learning (Andrej Karpathy)]]

AlphaGo started from human games. Read DeepMind's page on AlphaZero, which came after it, if you don't know what AlphaZero learned from.

- Optional: [AlphaZero: Shedding new light on chess, shogi, and Go (Google DeepMind)](https://deepmind.google/research/breakthroughs/alphazero/)

Language models are now trained this way inside "RL environments": software in which a model attempts tasks and is graded. If that term is new to you, read the first two questions of this FAQ from Epoch AI, up to "Which companies build RL Environments?". The second says when labs train on examples instead.

- Optional: [[../Lenses/denain-an-faq-on-reinforcement-learning-environments|An FAQ on reinforcement learning environments (Epoch AI)]]

The cards below give the standard terms more formally, and one view of what a reward does and doesn't teach.

- Going further: [[../Lenses/AI Safety Atlas (Google Docs)/Atlas - Specification Gaming - Reinforcement Learning|Reinforcement Learning (AI Safety Atlas)]]: a short textbook-style recap of the basic terms, including environment, action, reward and policy, with notation you can skip. Read from "Primer" to the end of "Policies".
- Going further: [[../Lenses/turntrout-reward-is-not-the-optimization-target|Reward is not the optimization target (Alex Turner)]]: a 2022 essay on whether a system trained with rewards comes to pursue the reward itself; one side of a live debate. Read the opening, up to the heading The siren-like suggestiveness of the word “reward”.
