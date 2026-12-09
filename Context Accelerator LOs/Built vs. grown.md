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

## Lenses
Ordinary software does what its programmers wrote. Modern AI is made differently: developers set up the conditions, and training produces the rest. Start with this essay by Eliezer Yudkowsky and Nate Soares, adapted from their book arguing that superintelligence built with today's methods would kill everyone. Look for which parts they say engineers make and understand, and why they compare the numbers inside an AI to a person's DNA.

- [[../Lenses/AI Is Grown, Not Built|AI Is Grown, Not Built (The Atlantic)]]

The essay can make it sound as if developers have no say at all. In this video about xAI's chatbot Grok, watch Chapter Two, "Woke Nonsense" (2:52–7:45), which goes through the stages where developers can step in. Notice what a change to the system prompt does and doesn't change.

- [[../Lenses/hours-mechahitler-anatomy-of-an-ai-meltdown|MechaHitler: Anatomy of an AI Meltdown (AI in Context)]]

Lab leaders admit they don't fully understand their models, but that isn't the same as understanding nothing. If you're unsure what researchers can see inside a model today, read "Efforts to understand AIs' internals are still in their infancy" in this Q&A from the book's website. Notice what it took to fix one simple mistake.

- Optional: [[../Lenses/IABIED - QA - Do Experts Understand AIs|Do experts understand what's going on inside AIs? (If Anyone Builds It, Everyone Dies)]]

The cards below add a lab leader's view of why this opacity matters, more on xAI's struggle to steer Grok, and why knowing the training process isn't knowing the model.

- Going further: [The Urgency of Interpretability (Dario Amodei)](https://www.darioamodei.com/post/the-urgency-of-interpretability): Anthropic's CEO says generative AI is "grown more than built", and links this opacity to why misbehavior is hard to predict and jailbreaks can only be found by trying. Read the opening and "The Dangers of Ignorance"; "A Brief History of Mechanistic Interpretability" adds what researchers have found inside models so far.
- Going further: [[../Lenses/hours-mechahitler-anatomy-of-an-ai-meltdown|MechaHitler: Anatomy of an AI Meltdown (AI in Context)]]: how xAI tried and failed to fix Grok through its system prompt, and why a grown model has no line of code to correct. Watch Chapters Five and Six (16:54–23:24).
- Going further: [[../Lenses/IABIED - QA - Gradient Descent Matters|Why does gradient descent matter? (If Anyone Builds It, Everyone Dies)]]: a short Q&A on why "we built it, so we understand it" confuses the readable code that grows an AI with the AI itself.
