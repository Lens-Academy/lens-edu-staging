---
id: d7457c7f-e4ac-4417-95e6-19fee14a03fb
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand the two ways AI uses compute: training, which builds a model once at great cost, and inference, which runs the finished model every time it's used. Know that running one copy takes only a tiny fraction of the compute that training took, so the compute that trained a model could run a great many copies of it, and that a growing share of AI compute goes to running models rather than training them.

Debates about AI progress and policy usually count the compute it took to train a model. Knowing how running a model differs lets you see what that figure leaves out, such as how many copies of a model could be at work once it's trained.

**What you'll be able to do:**
- Given one of the **key terms**, or a sentence that uses it, say in a sentence what it means.
- Given a description of something done with an AI model, such as answering a question, fine-tuning it or having it write training data for another model, say whether it is training or inference.
- When asked, say in two or three sentences how training and inference differ in cost, and why the total compute spent running a widely used model can exceed what it took to train it.
- When asked, explain in two or three sentences why the compute that trained a model could run very many copies of it at once.
- Given one of the **reasons for the shift toward inference**, say in a sentence how it increases the compute spent running models.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Key terms:**
- training
- training run
- fine-tuning (further training of a model that has already been trained)
- inference (also called running, serving or deploying a model)
- inference cost (often priced per token)

**Reasons for the shift toward inference:**
- many more people and businesses using AI
- reasoning models that write long chains of thought before answering
- AI agents that work through long tasks in many steps
- AI companies running models for their own work, such as research and producing training data

**Common confusions:**
- "Once a model is trained, most of its compute cost is behind it."
- "Running a model takes about as much computing power as training it."
- "AI companies spend most of their compute training new models."

%% Not covered here: what running many copies would let an AI do (Advantages of digital minds); how letting a model think longer improves what it can do ([[Scaling laws]]); why the shift to inference weakens rules based on training compute (Compute governance). %%

%% Why this node, and why these parts: We're including this node because people in AI safety constantly meet compute figures, and almost all of them are training figures; without the training/inference distinction learners misread what those numbers say about cost, about how much AI is actually being run, and about what a lab can do with a model once it has one. The key terms and the classifying ability give the basic distinction, with fine-tuning and synthetic data as the cases that trip people up. The cost ability is the core of "in cost and use": a one-off cost against a per-use cost that grows with use. The copies ability is the fact from the scope note with the biggest x-risk consequences, but we keep it to why it's true and leave what follows to Advantages of digital minds. The reasons for the shift are the drivers people cite, and the confusions are the ways people get the distinction backwards. We left out current figures for the inference share (estimates vary widely and date fast), hardware differences between training and inference chips, and how inference scaling buys capability, which is a line in Scaling laws. %%

## Self-check
How well could you explain the difference between training an AI model and running it, in cost and in the compute each uses?
- Easily: I could compare their costs, say roughly how many copies a model's training compute could run, and say where AI compute is heading. → mastered
- I know the difference, but I couldn't compare their costs or say which uses more compute overall. → check
- I've heard both terms, but I'm hazy on what inference means. → prime
- It's new to me. → learn

## Requires

## Helpful first
