---
id: d339e3f2-e0c8-41cc-89f2-3c0874373222
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand how training a model to predict the next token in huge amounts of text gives it broad knowledge and skills. Predicting text well can require modelling the people and processes that produced it, so a model can learn far more than which words tend to follow which. Know what the resulting base model is like, which abilities appear without anyone training for them, and what pretraining alone doesn't give, such as an assistant that follows instructions or reliable honesty.

Every later stage of training works on the model that pretraining produces, which already carries knowledge, habits and pictures of people and of AI. Knowing what that starting point is like helps you judge claims about what models can learn from text alone, and about where their good and bad behaviour comes from.

**What you'll be able to do:**
- When asked, explain in a few sentences why predicting text well can require a model to learn about what produced the text, and give an example of text whose next words can't be predicted without knowledge or reasoning.
- Given a prompt, say how a base model would likely continue it, and how the kind of document the prompt looks like (a forum post, a textbook, an interview transcript) shapes the content, quality and voice of what it writes.
- Given one of the **abilities nobody trained for directly**, say in a sentence or two how training on next-token prediction alone could produce it.
- Given one of the **things pretraining alone doesn't provide**, say in a sentence or two why a model trained only to predict text would lack it.
- When asked, say roughly how pretraining has compared with later training in the data and compute it uses, and why that makes pretraining the main source of a model's knowledge.
- Given something that pretraining text says about people, their values or AI itself, say in a sentence how it could show up in what the model knows or how it behaves. For example, stories and discussions about AI systems are part of what a model learns about what AI systems are like.

**Abilities nobody trained for directly:**
- learning a new task from a few examples or an instruction in the prompt (in-context learning)
- translating between languages
- summarizing a text
- answering factual questions across many fields
- writing code
- doing arithmetic

**Things pretraining alone doesn't provide:**
- behaving as an assistant: answering the user, following instructions and declining harmful requests
- reliably saying what is true, rather than what is likely to be written
- a consistent set of goals or values that it acts on

%% Not covered here: what goes into the data ([[Training data]]); how performance grows with scale, and whether pretraining scaling has stalled ([[Scaling laws]]); "it just predicts the next token" as an objection ([[AI capabilities skepticism]]). %%

%% Why this node, and why these parts: The rest of Module 3 (post-training, personas, the misalignment argument) assumes learners know what pretraining makes and what it leaves out, and both "it's only autocomplete" and "it learned our values from our text" turn on it. The first ability is the core: AI capabilities skepticism leaves "why prediction can need rich internal models" to this node, and it's the main intuition for why a simple objective yields broad capability. The base-model ability goes beyond Large language models, which only names base vs. chat model, by asking how the kind of document steers the output; that sets up Personas and simulators without teaching it. The list of untrained abilities makes "abilities nobody trained for" concrete; we left out whether abilities emerge suddenly with scale, which is contested and belongs to scaling. The "doesn't provide" list sets up Post-training; we wrote the goals item as "a consistent set of goals or values that it acts on" so it doesn't take a side on whether a base model has goals in some other sense. The compute comparison is past tense ("has compared") because RL compute has grown fast and may now rival pretraining in the newest models. The point about what the data says about people, values and AI is one ability, as the scope note asks; how much of it survives post-training is left to Personas and simulators and Understanding vs. caring. Left out: architecture and loss curves (not needed at intuition level), data sources (Training data) and scaling trends (Scaling laws). %%

## Self-check
How well could you explain how training on huge amounts of text gives a model its knowledge and skills, and what that training leaves out?
- Easily: I could explain it to a skeptic, predict how a base model would handle a given prompt, and say what later training has to add. → mastered
- I know models learn by predicting text, but I couldn't say why that teaches so much, or what a base model is like. → check
- I know chatbots are trained on lots of text, but not what that training does. → prime
- I'm not sure what pretraining is. → learn

## Requires

## Helpful first
