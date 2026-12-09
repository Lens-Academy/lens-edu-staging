---
id: 409790be-2b4f-4a96-938f-091266922728
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand why people say modern AI systems are grown rather than built. Developers choose a system's design, its data and what it's scored on, but the skills and behavior it ends up with come out of training rather than being written by anyone. Know which parts people set directly and which they don't, and why that leaves nobody able to say fully how or why a model does what it does.

When an AI system does something odd, it's tempting to assume someone programmed it that way, or that engineers can find the faulty line and fix it. Knowing how little of a model's behavior is written down helps you judge such claims, and see why getting AI to do what we intend is hard even for careful developers.

**What you'll be able to do:**
- When asked, say in two or three sentences how making a modern AI system differs from writing traditional software, and what people mean when they say it is "grown, not built".
- Given an aspect of an AI system, say whether it is one of the **parts developers choose** or one of the **parts that come out of training**.
- Given one of the **consequences of growing AI**, say in a sentence or two why it follows from the system being trained rather than written.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Parts developers choose:**
- the design of the network (its architecture) and its size
- the training data
- the training objective: what the system is scored on
- the feedback and written guidelines used in later training
- the instructions it's given when it runs (system prompts)
- the software around it, such as tools it can use and filters on what goes in and out

**Parts that come out of training:**
- the values of its weights
- what it knows and what it can do
- the methods it uses internally to reach an answer
- its habits, style and personality
- abilities nobody planned for
- mistakes and unwanted behaviors

**Consequences of growing AI:**
- reading the code doesn't show why the system gave a particular answer
- its abilities and behaviors have to be found by testing, which can miss things
- abilities can appear that its developers didn't plan or predict
- an unwanted behavior can't be fixed by editing a line; it takes more training or added safeguards
- behaving well in tests doesn't show what the system has learned to aim for

**Common confusions:**
- "Someone must have programmed it to say that."
- "If it misbehaves, engineers can find the bug and fix it."
- "The companies that make these models know exactly how they work."
- "Anyone can download the weights, so we can see how it works."
- "Since nobody wrote its behavior, developers have no control over it."

%% Not covered here: how training adjusts a model's parameters ([[Machine learning]]); how feedback after pretraining shapes a model's behavior (Post-training); research into what happens inside models (Interpretability). %%

%% Why this node, and why these parts: The gap between "programmed" and "trained" is one of the commonest confusions among newcomers, and it sits under much of the case that alignment is hard: if nobody writes the behavior, nobody can simply write in the right goals or check them by reading the code. The two lists make the scope note's "what is and isn't explicitly programmed" concrete, and the list of what developers choose guards against the opposite mistake, that they have no control at all; the last confusion is there for the same reason. The consequences are included because they're why the point matters, but each stays at recognition: why a model can learn the wrong goal is Goal misgeneralization, and how far we can see inside models is Interpretability. The training mechanism is left to Machine learning, and named incidents of models misbehaving are left to the readings. %%

## Self-check
How well could you explain how a modern AI system's behavior comes about, and how that differs from ordinary software?
- I could explain it to a skeptic, say which parts developers set directly, and handle their follow-up questions. → mastered
- I know AI is trained rather than written, but not exactly what developers control or what follows from it. → check
- I've heard AI is "trained on data", but I couldn't say how that differs from programming it. → prime
- I've mostly assumed AI is programmed like other software, or never thought about it. → learn

## Requires

## Helpful first
