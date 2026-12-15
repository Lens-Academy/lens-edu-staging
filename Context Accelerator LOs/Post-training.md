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

## Lenses
A pretrained model continues documents; post-training turns it into an assistant. Start with Andrej Karpathy, a founding member of OpenAI, on the first step: fine-tuning on example conversations that hired labellers write to the company's instructions. He explains that this changes the model's format and manner, while it still draws on the knowledge from pretraining. Watch from 14:14 ("So now let's go to how we actually obtain an assistant") to 21:05, where the lens skips ahead.

- [[../Lenses/andrej-karpathy-1hr-talk-intro-to-large-language-models|Intro to Large Language Models (Andrej Karpathy)]]

The next lens explains reinforcement learning from human feedback: raters compare pairs of answers, a reward model learns to predict their choices, and the model is trained to score well with it while staying close to the original. The second half covers Anthropic's Constitutional AI, where a model critiques its answers against written principles and judges between them. Stop at "Test your understanding!".

- [[../Lenses/kairos-fm-a-simple-technical-explanation-of-rlh-ai-f|A simple technical explanation of RLH(AI)F (Kairos.fm)]]

Training on approval has side effects. In notes from an alignment course, Garrett Baker sets out several, including graders fooled by plausible made-up citations, and rewards for engagement that teach a model to manipulate users. His graders score single answers rather than comparing two. Read the part headed "RLHF" (you can skip the equations) and the first two problems under "Recap"; his list overlaps the limits above but isn't the same.

- [[../Lenses/Iliad/A.3 Alignment in Practice 2/Iliad A.3.3 - RLHF, constitutional AI and the persona selection hypothesis|RLHF and constitutional AI (Iliad)]]

The cards below give a more favourable account of why RLHF works, an experiment on raters being misled, and a fuller list of its problems.

- Going further: [[../Lenses/andrej-karpathy-deep-dive-into-llms-like-chatgpt|Deep Dive into LLMs: RLHF (Andrej Karpathy)]]: Karpathy suggests RLHF helps because ranking answers is easier for people than writing them, then shows how training against a reward model for too long finds nonsense that it scores highly, unlike reinforcement learning on answers that can be checked. Watch the chapter "reinforcement learning from human feedback (RLHF)" (from 2:48:26), up to "Okay, so that's most of the technical content".
- Going further: [[../Lenses/wen-language-models-learn-to-mislead-humans-via-rlhf|Language Models Learn to Mislead Humans via RLHF]]: a 2024 experiment in which RLHF made a model better at convincing time-limited human evaluators that its wrong answers and faulty programs were right, without making it right more often. A research paper; read the Abstract and Introduction.
- Going further: [[../Lenses/AI Safety Atlas - Specification Gaming - Learning from Feedback|Learning from Feedback (AI Safety Atlas)]]: a longer catalogue of RLHF's problems, grouped by where they arise: the human raters (including who they are), the reward model and the trained model. Its three groups aren't the same as the four limits above. Read "Limitations" up to the "Instruction tuning vs alignment" box; the part after the box covers DPO, a method that learns from preference comparisons without a separate reward model.
