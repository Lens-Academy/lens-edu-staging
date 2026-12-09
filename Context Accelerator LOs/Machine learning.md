---
id: 95d58fee-6763-44e1-8418-a9a645e77ef3
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand the basic idea of machine learning: instead of following rules someone wrote, a system is shown data, and its parameters are adjusted over and over until it does better on an objective. Know that the result is called a model, in the sense of a mathematical model rather than a product model, and that its learned parameters are its weights. Whoever has a copy of the weights has the model itself.

Because a model is its weights, anyone who gets hold of them, whether by open release or by theft, can run the model and change it. That's why so much discussion of AI security and openness comes down to who holds the weights.

**What you'll be able to do:**
- When asked, explain in two or three sentences how a machine learning system comes to do a task, using the **key terms**: what it's given, what gets adjusted, and toward what.
- Given one of the **key terms**, or a sentence that uses one, say in a sentence what it means there.
- Given a scenario in which a model's weights are released openly, stolen, copied or kept secret, say what whoever holds them can now do, and what they don't get from the weights alone.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Key terms:**
- training data
- objective
- parameters
- training
- model (in the mathematical sense)
- weights

**Common confusions:**
- "ChatGPT is the model." (a product treated as the model it runs)
- "Chatting with a model changes its weights."
- "Open weights means you get the code and the training data too."

%% Not covered here: why nobody writes or fully understands a model's behavior ([[Built vs. grown]]); what models are made of and why deep learning took over ([[Neural networks]]); learning from rewards (Reinforcement learning). %%

%% Why this node, and why these parts: We're including this node because nearly everything later in the course, from how models are trained (Module 3) to weight security and open release, assumes a learner knows that AI behavior comes from adjusting parameters against an objective, and that the result is a file of numbers. The key terms are the vocabulary people use without explaining; recognizing them is enough. The weights scenario is the ability that matters most for x-risk: it's what makes theft, open release and proliferation real issues, and learners should see both what weights give (the model, to run and modify) and what they don't (training data, code). The confusions are the three mistakes about models and weights that most often derail conversations about deployment and openness, and all sides would agree they're mistakes. We left out gradient descent, loss curves and the supervised/unsupervised taxonomy, per the scope note, and generalization and overfitting, which aren't named there and aren't needed for the weights point. %%

## Self-check
How well could you explain how a machine learning system learns, and what a model's weights are?
- Easily. I could teach it to a newcomer, including what someone could and couldn't do with a model's leaked weights. → mastered
- I know the basic idea of learning from data, but I'm vague on what weights are or why they matter. → check
- I've heard terms like "training" and "weights", but I couldn't explain how the learning happens. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
Nobody writes down the rules a chatbot follows. Its behavior comes from training, in which a huge set of numbers is adjusted again and again. Start with this short 3Blue1Brown video on how a language model is trained, and watch up to where it introduces the transformer. Notice what the model is given, which numbers change, and what they are changed toward.

- [Large Language Models explained briefly (3Blue1Brown)](https://www.youtube.com/watch?v=LPZh9BOjkQs)

Machine learning took over from an older approach in which researchers wrote the rules themselves. If that contrast is new to you, read the first section of Richard Ngo's introduction, "Paradigms of artificial intelligence". Look for what he means by "free parameters".

- Optional: [A short introduction to machine learning (Alignment Forum)](https://www.alignmentforum.org/posts/qE73pqxAZmeACsAdF/a-short-introduction-to-machine-learning)

What does someone get when a company releases a model's weights? If you're unsure, read the first two sections of this article on OpenAI's open-weight models, up to "Open or no, GPT-OSS turns up the heat". Notice what it says the release leaves out.

- Optional: [OpenAI's GPT-OSS Challenges Meta's Leadership in Open-Weight AI (IEEE Spectrum)](https://spectrum.ieee.org/open-ai-models)

Since whoever holds the weights holds the model, who gets access to them is a central question for AI security. The cards below look at how developers control access, and at the threat of theft.

- Going further: [[../Lenses/AI Safety Atlas - Strategies - Misuse Prevention Strategies|Misuse Prevention Strategies (AI Safety Atlas)]]: the range of ways to give access to a model, from internal use only, through an API, to fully open weights, and why stolen weights make controls on access irrelevant. Read from the start to the Ajeya Cotra quote, and the first paragraph of "Internal Access Controls".
- Going further: [[../Lenses/nevo-securing-ai-model-weights-preventing-theft-and-misuse-of-frontier-models|Securing AI Model Weights (RAND)]]: why weights are the "crown jewels" of an AI developer, the range of attackers from opportunistic criminals to nation states, and what labs should do first. Read "Summary" and "Recommendations".
