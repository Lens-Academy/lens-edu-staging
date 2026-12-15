---
id: eed8a99e-11b7-4ed0-aa04-58ec8c6af6ef
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand what reasoning models are: language models trained with reinforcement learning to work through a problem step by step, in a chain of thought, before they give an answer. Know how that training works on problems whose answers a program can check, why it makes these models strongest in maths and coding, and how they differ from the chatbots that came before them.

Since 2025 the leading models from the main AI companies have reasoned this way, so much of the news about AI capabilities, and about problems such as models gaming the checks they are trained against, is news about reasoning models. Knowing how they are trained helps you judge which kinds of task that training reaches directly, and which depend on its gains carrying over.

**What you'll be able to do:**
- When asked, explain in a few sentences how a model is trained to reason by reinforcement learning on checkable answers (RLVR): what it is given, how its attempts are scored, and what the training makes more likely.
- When asked, say in a sentence or two what a chain of thought is, and how a reasoning model's chain of thought differs from asking an earlier chatbot to "think step by step".
- When asked, say what RLVR rewards (usually whether the final answer passes the check, not the steps on the way) and give one consequence of that. For example, a model's chain of thought can drift into text that is hard for people to read, and a flawed check can reward answers that pass it without doing the task.
- Given a task, say whether its answers could be checked automatically, by which of the **ways answers are checked automatically**, and so how directly RLVR could train a model on it. For example, a competition maths problem has one right answer to compare against; advice on a career change doesn't.
- Given one of the **behaviours learned through reinforcement learning**, say in a sentence or two how rewarding correct final answers could produce it without anyone training for it directly.
- Given one of the **differences from earlier chatbots**, say in a sentence or two how it follows from the way reasoning models are trained or used.
- When asked, say in two or three sentences what researchers disagree about when they ask whether RLVR teaches a model new abilities or mainly brings out ones it already had from pretraining, and why the answer matters for how far this kind of training can go.
- When asked, name one of the **early reasoning models** and say roughly when reasoning models arrived.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Ways answers are checked automatically:**
- comparing a final answer with a known correct one, as in maths problems
- running code against tests
- checking a formal proof with a proof checker
- checking that a response follows stated rules, such as a word limit or a required format

**Behaviours learned through reinforcement learning:**
- breaking a problem into smaller steps
- checking its own work and correcting mistakes
- dropping an approach that isn't working and trying another
- spending longer on harder problems

**Differences from earlier chatbots:**
- a chain of thought written before the final answer, which users often see only as a summary or not at all
- much stronger results on maths, coding and science problems, with smaller gains on tasks that have no clear right answer
- slower and costlier answers, with the amount of thinking often adjustable

**Early reasoning models:**
- OpenAI's o1 (September 2024)
- DeepSeek-R1 (January 2025), whose open weights and published method let others build on it

**Common confusions:**
- "A reasoning model is just a chatbot that has been told to think step by step."
- "Reasoning models only help with maths and code."
- "A model that is superhuman at competition maths will be as strong at any task that takes careful thought."

%% Not covered here: letting a model think longer as a way to scale (inference scaling, [[Scaling laws]]); using the chain of thought to catch misbehaviour, and whether it shows the model's real reasoning (Chain-of-thought monitoring); models exploiting a flawed check ([[Specification gaming]]). %%

%% Why this node, and why these parts: Since late 2024 much of the capability progress, and many of the newest safety findings (reward hacking in training, chains of thought as a window into a model), have come from reasoning models, so learners need a working picture of how they're made before Specification gaming, AI agents and Module 4's chain-of-thought monitoring. The RLVR ability is the core: it's the one new training idea, and it explains the rest. The "what RLVR rewards" ability is there because outcome-only rewards are what make both reward hacking and odd chains of thought possible; it names the consequences without teaching monitoring or specification gaming, which have their own nodes. The checking list and the task ability make "why strongest in maths and coding" testable in a way that transfers to new tasks; the list adds format and rule checks because they are part of RLVR as first described (Tülu 3), and leaves out graders that are themselves models, which blur the line with RLHF. The behaviours list is what makes reasoning models more than "chatbots told to think": abilities like self-correction appeared from outcome rewards alone (DeepSeek-R1-Zero). Chain of thought is taught here as the scope note says, at the level of what it is and how training it differs from prompting for it. The dates are two early models, not a running list of the latest ones, because the node dates slowly. The confusions cover both overreading and underreading maths gains. Whether RLVR teaches new abilities or mainly brings out ones from pretraining gets one ability, stated as an open research question with no side taken: Reinforcement learning leaves it to this node, it bears directly on how far RL scaling can carry capabilities, and it is the plain version of the "is it really reasoning?" debate, which stays in AI capabilities skepticism. Left out: process reward models, distilling reasoning into smaller models, RL compute figures (Scaling laws and Pretraining handle the compute picture), and any claim about how monitorable chains of thought are (Chain-of-thought monitoring, from the fact sheet). %%

## Self-check
How well could you explain how reasoning models are trained, and why they improve more on some tasks than others?
- I could explain the training to a skeptic, predict which new tasks it would help most, and discuss how far its gains carry over. → mastered
- I know they're trained to think before answering, but couldn't say how that training works or why some tasks gain more. → check
- I've used or heard of "thinking" models, but couldn't say what makes them different. → prime
- I'm not sure what a reasoning model is. → learn

## Requires

## Helpful first

## Lenses
Reasoning models are trained with reinforcement learning on problems whose answers can be checked. Andrej Karpathy, a founding member of OpenAI, explains this training and shows a model trained this way; watch for where its long chains of thought come from. He recorded it in early 2025, so the models he names are dated. Watch from 2:10:08 ("cover the last and major stage of this pipeline") to 2:42:06 ("One more connection that I wanted to bring up").

- [[../Lenses/andrej-karpathy-deep-dive-into-llms-like-chatgpt|Deep Dive into LLMs: reinforcement learning and thinking models (Andrej Karpathy)]]

Garrett Baker's notes from an alignment course say how labs run this training today, and one way it goes wrong. Read the part headed "RLVR", stopping at "Recap 2".

- [[../Lenses/Iliad/A.3 Alignment in Practice 2/Iliad A.3.4 - RLVR|RLVR (Iliad)]]

The cards below look at which tasks suit this training, at the first reasoning model, and at an open research question: whether the training gives a model new abilities or brings out ones it already had.

- Going further: [The promise of reasoning models (Epoch AI)](https://epoch.ai/gradient-updates/the-promise-of-reasoning-models): Matthew Barnett's early-2025 view of which tasks reasoning models should soon master and which will lag. Read from "A brief primer on reasoning models" to the end of "What I suspect AI labs will struggle with in the near term".
- Going further: [The Role of RLVR (Nathan Lambert, RLHF Book)](https://rlhfbook.com/c/14-reasoning): a textbook section on the checking functions used in this training, with short code examples. Read "The Role of RLVR", up to "Why Does RL Work Now?".
- Going further: [Learning to reason with LLMs (OpenAI)](https://openai.com/index/learning-to-reason-with-llms/): OpenAI's September 2024 announcement of o1, the first widely known reasoning model. Read the opening, "Chain of Thought" (skim the long example), "Human preference evaluation" and "Hiding the Chains of Thought".
- Going further: [Does Reinforcement Learning Really Incentivize Reasoning Capacity in LLMs Beyond the Base Model? (arXiv)](https://arxiv.org/abs/2504.13837): a 2025 research paper for the view that this training mostly brings out what the base model could already do. Technical; read the abstract and "1 Introduction".
- Going further: [ProRL: Prolonged Reinforcement Learning Expands Reasoning Boundaries in Large Language Models (arXiv)](https://arxiv.org/abs/2505.24864): a 2025 research paper from NVIDIA for the other view, which also replies to the paper above. Technical; read the abstract and "1 Introduction" (in the PDF).
