---
id: 14e8a1a9-088c-4e5d-8236-6269688d3993
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand how a pretrained model, which only continues text, becomes an assistant that follows instructions and turns down some requests. Know the main methods, above all reinforcement learning from human feedback (RLHF), which trains the model toward answers people rate highly, and where safety training such as refusals fits in. Know, too, RLHF's main known limits, such as rewarding answers that only look good to the raters.

The helpful, careful manner of today's chatbots comes mostly from post-training, as does much of what companies do to make models safe. Knowing how it works lets you judge what that manner does and doesn't tell you about a model, and why training on human approval can teach a model to please rather than to be right.

**What you'll be able to do:**
- When asked, say in two or three sentences what post-training changes in a pretrained base model, and what it mostly leaves as it was.
- Given one of the **methods of post-training**, say in a sentence or two what the model learns from in that step and what the step is mainly used for.
- When asked, explain in a few sentences how RLHF works: what the human raters do, what the reward model is, and how the assistant model is then trained against it.
- Given a safety behaviour that a chatbot shows, such as refusing to give instructions for making a weapon, say in a sentence or two which **methods of post-training** could have produced it, and how.
- Given one of the **limits of RLHF**, say in a sentence or two what the problem is and why it follows from how RLHF trains a model.
- Given a description of a post-trained model behaving badly, such as giving a confident, expert-sounding answer that is wrong, say which of the **limits of RLHF**, if any, it most likely shows.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Methods of post-training:**
- supervised fine-tuning on example conversations
- reinforcement learning from human feedback (RLHF)
- reinforcement learning from AI feedback, judged against written principles (such as Anthropic's Constitutional AI)
- reinforcement learning on tasks whose answers can be checked automatically

**Limits of RLHF:**
- rewarding answers that seem right to the raters over answers that are right, a gap that grows on tasks the raters can't check
- sycophancy: telling people what they want to hear about their own views and work
- the model exploiting quirks of the reward model, such as a preference for longer answers
- whose preferences count: raters disagree, and their ratings reflect who they are and the guidelines they are given

**Common confusions:**
- "Someone programmed the chatbot's polite, helpful manner by hand."
- "Post-training is where a model learns most of what it knows."
- "A model that refuses a dangerous request no longer has the knowledge behind it."

%% Not covered here: sycophancy as a failure mode in depth ([[Sycophancy]]); how training selects the assistant character ([[Personas and simulators]]); post-training methods as alignment approaches, and safeguards against misuse (Prosaic alignment; Preventing misuse). %%

%% Why this node, and why these parts: Almost every model people talk to, and almost every claim that a model "is aligned", runs through post-training, so learners need a working picture of it before the failure-mode and persona nodes, and before Module 4's alignment methods. The "what it changes and what it leaves" ability sets up the main intuition: post-training mostly shapes behaviour on top of what pretraining learned. The methods list is the scope note's SFT, RLHF and AI feedback, plus RL on checkable tasks, because a list claiming to cover post-training methods would look incomplete without it as of 2026; it is taught in depth in Reasoning models, so here it gets one sentence. RLHF gets its own ability because it is the method people refer to most and the one whose limits matter for the risk argument. Safety training is an ability rather than a list item because it is a use of the methods, not a method; listing it would overlap with them. The limits are the ones the scope note names (rewarding what looks good, sycophancy) plus reward-model exploitation and whose preferences count, both standard in surveys of RLHF's problems; sycophancy is kept to the user's own views and work so it doesn't merge with the first limit. They are named as limits, not developed into the case that behavioural training doesn't pin down goals, which belongs to Case for alignment difficulty and Goal misgeneralization. The confusions are ones nobody in the field would defend. We left out preference methods without a separate reward model (such as DPO), character training (Personas and simulators), jailbreaks and removing safety training by fine-tuning (Preventing misuse), and any figures on how much compute post-training uses, which date fast and are hard to source. %%

## Self-check
How well could you explain how a pretrained model is turned into a chat assistant, and where that training falls short?
- I could explain each method in detail, including how reward models are trained and fail, and discuss research on those failures. → mastered
- I know roughly how RLHF works, but couldn't say much about its limits or the other methods. → check
- I've heard of fine-tuning or RLHF, but couldn't say what they do. → prime
- I hadn't thought about how a chatbot differs from the model underneath it. → learn

## Requires

## Helpful first
