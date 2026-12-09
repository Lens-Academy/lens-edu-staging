---
id: 27bf231d-359f-4f21-a31e-6a7ec81332fa
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Have a working picture of what a large language model is: a neural network trained on vast amounts of text to predict what comes next, which writes by predicting one small chunk of text after another. What you give it, the prompt and everything else in its context, steers what it writes. Know, in outline, how these models went from autocomplete curiosities to the main route by which companies are trying to build general AI.

Most of today's debates about what AI can do and how it could go wrong are really about LLMs and the systems built on them. Knowing what they are lets you follow those debates, and notice when a claim, whether hype or dismissal, rests on a wrong picture of how they work.

**What you'll be able to do:**
- When asked, explain in a few sentences what an LLM is and how it produces text, using the **basic terms**.
- Given one of the **basic terms**, or a remark that uses it, say in a sentence what it means.
- Given an example of an LLM's output changing with its input (a different instruction, a pasted document, an earlier turn in the conversation), say how the prompt and context explain the change.
- Given one of the **milestones**, say roughly when it happened and what it showed or changed.
- Given one of the **reasons LLMs took the lead**, say in a sentence or two how it helped make LLMs the main route to general AI.

**Basic terms:**
- large language model (LLM)
- token
- next-token prediction
- prompt
- context and context window
- system prompt
- sampling
- base model vs. chat assistant
- pretraining and post-training, as the two phases of training
- multimodal model

**Milestones:**
- the transformer (2017)
- GPT-2 (2019)
- GPT-3 and few-shot prompting (2020)
- ChatGPT (2022)

**Reasons LLMs took the lead:**
- text records a wide range of human knowledge and skills
- the internet supplies huge amounts of text that needs no labelling
- one model can do many tasks, each set in plain language
- results improved predictably with more compute and data
- commercial success paid for ever bigger models

%% Not covered here: how pretraining and post-training work (Pretraining; Post-training); whether "it just predicts the next token" means it can't be capable ([[AI capabilities skepticism]]); whether future AI will be built mainly from LLMs ([[Beyond LLMs]]). %%

%% Why this node, and why these parts: Nearly every current capability and risk discussion assumes the learner knows what an LLM is, and Module 3 (training, personas, agents) builds on it, so it's needed even though it's off the module's main theme. The basic terms are the vocabulary people use without explaining (tokens, context window, system prompt, base vs. chat model); knowing them at the level of a sentence each is enough to follow conversations, and they set up the skepticism and training nodes without teaching them. The prompt-and-context ability is there because "what you put in steers what comes out" is the main practical intuition the scope note asks for, and it underlies later ideas such as personas and prompt injection. The milestones and the reasons give the "how they became the main route" part of the scope note at intuition level: a short history learners will hear referred to, and why text prediction turned out to be general. Pretraining and post-training are named only as the two phases, as the scope note says. We left out architecture detail (attention, embeddings), which isn't needed at this level, and reasoning models and agents, which belong to Module 3. %%

## Self-check
How well could you explain to a newcomer what a large language model is, how it produces its answers, and how these models came to lead AI?
- Easily. I could explain all three and handle a newcomer's follow-up questions. → mastered
- I know roughly how they work and the usual terms, but I couldn't tell how they came to lead. → check
- I use chatbots, but I couldn't explain what's going on inside one. → prime
- I'm not sure what a language model is. → learn

## Requires

## Helpful first

## Lenses
Underneath every chatbot reply, a model does one thing over and over: predicting what comes next. Start with the opening of 3Blue1Brown's chapter on transformers. Watch up to 6:43 (where he says "In this chapter…") and the short passage on context size (19:45–20:20). Notice how a model that only continues text is turned into a chatbot, and where the system prompt fits in. You can skip over the details of attention.

- [[../Lenses/3blue1brown-transformers-the-tech-behind-llms-deep-learning-chapter-5|Transformers, the tech behind LLMs (3Blue1Brown)]]

If the two phases of training are new to you, this shorter video by the same author covers them. Look for why a model trained to autocomplete internet text isn't yet a good assistant.

- Optional: [Large Language Models explained briefly (3Blue1Brown)](https://www.youtube.com/watch?v=LPZh9BOjkQs)

Why did this approach become the main route to general AI? The next lens describes the shift from one system per task to one model adapted to many. Look for which bottleneck learning from unlabelled text removed, and what few-shot learning lets a prompt alone do. The Level 1 reading on scaling laws covers the predictable gains from scale.

- [[../Lenses/AI Safety Atlas - Capabilities - Foundation Models|Foundation Models (AI Safety Atlas)]]

If you're unsure when the main milestones happened, read Simon Willison's 2023 talk from the start through its brief timeline. Notice which steps he treats as turning points.

- Optional: [Catching up on the weird world of LLMs (Simon Willison)](https://simonwillison.net/2023/Aug/3/weird-world-of-llms/)

That's the working picture. The cards go further: how a base model becomes an assistant, and why GPT-3 changed minds about scale.

- Going further: [Intro to Large Language Models (Andrej Karpathy)](https://www.youtube.com/watch?v=zjkBMFhNj_g): a late-2023 talk by an OpenAI founding member on what a model is, how pretraining produces a base model that "dreams" web documents, and how fine-tuning turns it into an assistant. Watch 0:20 to 21:05 ("LLM Inference" up to the Appendix), and "Multimodality" (33:32–35:00).
- Going further: [The Scaling Hypothesis (Gwern)](https://gwern.net/scaling-hypothesis): an influential essay written soon after GPT-3 appeared, by a leading proponent of the view that scale is the main route to general AI. Read the opening summary, up to "Meta-Learning", on what GPT-3's ability to learn new tasks from a few examples suggested.
