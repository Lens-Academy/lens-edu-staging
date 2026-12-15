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

## Lenses
Training a model only to predict the next piece of text turns out to teach it a great deal. In this short video, Robert Miles argues that some text can't be predicted without doing the work behind it, from adding up a table to predicting the results of a medical study. He grants that real models are far from perfect predictors.

- [[../Lenses/robert-miles-ai-safety-just-predicting-tokens|"Just Predicting Tokens" (Robert Miles)]]

The next lens shows what pretraining produces. Watch from 42:50 ("Okay, so unfortunately I do not have…") to 1:00:56 ("So let's take a look at how we can get our model to not sample internet documents"). Andrej Karpathy prompts a base model live: it continues text instead of answering, invents details of events after its training data, picks up translation from examples in the prompt, and plays an assistant when the prompt looks like a chat. He says most training compute goes into pretraining; that was true in early 2025, but later training has grown a lot since.

- [[../Lenses/andrej-karpathy-deep-dive-into-llms-like-chatgpt|Deep Dive into LLMs: the base model (Andrej Karpathy)]]

If you want a closer look at how a base model writes, read nostalgebraist's essay from "2. basics" up to "5. the first assistant". He argues that it has to guess at an unseen author from clues in the text, and that the only way to get true or useful answers from it is to supply the right clues.

- Optional: [[../Lenses/nostalgebraist-the-void|the void (nostalgebraist)]]

The cards cover early evidence of untrained skills, the debate over how much these models understand, and what text about AI does to a model.

- Going further: [Better language models and their implications (OpenAI)](https://openai.com/index/better-language-models/): the February 2019 announcement of GPT-2, trained only to predict the next word of 40GB of internet text, which began to answer questions, summarize and translate without any training data for those tasks, though far below the best systems built for them. Read the opening and "Zero-shot".
- Going further: [LLMs and World Models, Part 1 (Melanie Mitchell)](https://aiguide.substack.com/p/llms-and-world-models-part-1): an AI researcher who is cautious about claims of machine understanding sets out the debate over whether training on text gives models a model of the world, from Ilya Sutskever's view that it does to researchers who doubt it (February 2025). Part 2 looks at the evidence.
- Going further: [[../Lenses/tice-alignment-pretraining-ai-discourse-causes-self-fulfilling-mis-alignment|Alignment Pretraining (Tice et al.)]]: a January 2026 paper that pretrained models from scratch, changing only the text about AI. More text about misaligned AI made the models somewhat more likely to choose misaligned actions in test scenarios; added stories of aligned AI cut the rate on one set of questions from 45% to 9%, and some of the effect survived post-training. Read the Introduction, up to "AI Discourse in Pretraining Affects AI Behaviour".
