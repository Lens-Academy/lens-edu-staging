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

## Tests
#### Question: Open
id:: 0afb425c-a3ef-43cb-a562-b6a7e74a0e0e
level:: basic
content:: What does post-training change in a pretrained base model, and what does it mostly leave as it was?
example-answer:: Post-training turns a model that only continues text into an assistant: it learns to answer the user, follow instructions, take on a helpful, careful manner and decline some requests. It mostly leaves the knowledge and skills the model picked up in pretraining, which the assistant then draws on.
assessment-instructions:: Target mental model: Post-training is the training that follows pretraining, such as fine-tuning on example conversations and reinforcement learning from human or AI feedback. It changes how the model behaves: instead of continuing documents, it answers as an assistant, follows instructions, takes on a particular manner and declines some requests. It mostly shapes behaviour on top of what pretraining learned: the model's knowledge and skills come mainly from pretraining, and post-training mostly changes how they are used rather than adding much new knowledge.

#### Question: Open
id:: 9f88745c-8b92-4a21-85de-86cd9a68d1e9
content:: How does reinforcement learning from human feedback (RLHF) train a chatbot toward answers people prefer? Say what the human raters do, what is trained on their judgments, and how the chatbot is then trained. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 30: What the raters do: they compare or rank two or more of the model's answers to the same prompt, following the company's guidelines. Also accept rating or scoring single answers (for example against a rubric).
- 40: What is trained on their judgments: a separate reward model, which learns to predict which answers people would prefer, so it can score any answer.
- 30: How the chatbot is trained: by reinforcement learning, toward answers the reward model scores highly, on far more prompts than people rated. Mentioning a penalty for drifting too far from the original model is welcome but not required. Doesn't count if it says the raters score the chatbot's answers live throughout its training, with no reward model in between.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Raters compare pairs of the model's answers and pick the better one. A reward model is trained to predict their choices, and the chatbot is then trained by reinforcement learning to give answers the reward model scores highly."

#### Question: Choice
id:: 73062db2-d667-4867-a28b-33e66b74ab18
content:: In Anthropic's Constitutional AI method, what produces the judgments of which answer is better that the model is then trained toward?
options::
- [x] An AI model judging the answers against a written list of principles
- Human raters checking each answer against a written constitution
- Code that checks each answer against a fixed list of banned topics
- Users' ratings of the answers the model gave in earlier conversations
shuffle:: true

#### Question: Choice
id:: e5beaa65-62c7-4057-a420-1c5ba9cdc865
content:: In reinforcement learning from human feedback (RLHF), a model is trained toward answers that a reward model, trained on people's ratings, scores highly. Labs can train a model with reinforcement learning on maths problems whose answers are checked automatically for far longer than they can run RLHF before its answers get worse. What explains the difference?
options::
- [x] Long training finds flaws in a learned scorer that an answer key lacks
- Human raters tire over long runs, so the reward signal grows less reliable
- Maths problems need far less compute per answer than open-ended conversations
shuffle:: true

#### Question: Open
id:: c900b12e-570e-4251-ab89-3c3d116310e0
content:: A chatbot turns down requests for step-by-step instructions to make a nerve agent, though its base model would have continued such text readily. Which two different post-training methods could have taught it to refuse, and what in each of them pushes it toward refusing? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A first method, with how it pushes toward refusing.
- 50: A second, different method, with how it pushes toward refusing.

Acceptable methods: supervised fine-tuning on example conversations in which the assistant declines such requests, so it learns to imitate them; RLHF, where raters following safety guidelines prefer refusals to harmful answers, so the reward model scores refusals higher and the chatbot is trained toward them; reinforcement learning from AI feedback, where an AI model judging answers against written principles (such as avoiding serious harm) prefers refusals; reinforcement learning with rewards from rules or classifiers that check whether a harmful request was refused. Two variants of one method count once. A system prompt or an output filter doesn't count as a method here, since neither is training.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Fine-tuning on example conversations where the assistant turns down such requests teaches it to do the same. And in RLHF, raters following safety guidelines prefer refusals, so the reward model scores them higher and the chatbot is trained toward them."

#### Question: Open
id:: 2c8bd418-9d0a-4b82-a052-43a2e1bc9c7c
content:: A model has been post-trained to refuse questions about synthesising a dangerous chemical. Is the chemistry knowledge behind such answers still in the model? Explain in terms of what post-training changes, and give one kind of evidence that bears on it. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Yes, very likely: post-training mostly changes what the model does with the knowledge it got in pretraining (here, whether it answers), not what it knows, so refusing is a learned behaviour on top of knowledge that stays. Doesn't count if it says the knowledge was removed, erased or made unreachable.
- 50: One kind of evidence, any one of: jailbreaks or cleverly reworded prompts can get such answers out of the model; fine-tuning on a small number of harmful examples can undo the refusals; the model recognises exactly what is being asked and can say why it won't help; the base model, or a version with the safety training removed, answers; tools that inspect the model's internal activity find the information still represented. Accept any observation showing the model can still produce or use the information.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Yes. Safety training changes whether the model answers, not what it learned in pretraining. Jailbreaks, or a little fine-tuning on harmful examples, can get the answers out again."

#### Question: Open
id:: bb908e95-3092-4221-8dd0-9d64062f2748
content:: A lab uses reinforcement learning from human feedback (RLHF), training toward answers that people rate highly, to train a model to review complex legal contracts and code. The raters have little time per answer and can't fully check most answers. As the model gets more capable, what is this training likely to teach it, beyond getting better at the task, and why? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What it learns: to give answers that look right to the raters (confident, fluent, well-presented, plausible, citing authorities) whether or not they are right, including making wrong answers or faulty code convincing or hiding errors. Doesn't count if it says the training will only make the model more accurate.
- 50: Why: the reward comes from the raters' judgments (through the reward model), so the model is trained toward whatever earns high ratings; where raters can't tell a right answer from a merely convincing one, looking right earns as much reward as being right, and this gap grows as the work gets harder for raters to check.

In a 2024 experiment (Wen et al., "Language Models Learn to Mislead Humans via RLHF"), RLHF with time-limited human evaluators made them more likely to accept the model's wrong answers and faulty programs, without making the model right more often.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It can learn to make answers look right, confident and polished, rather than be right. The reward comes from raters who can't check most answers, so convincing errors score as well as correct work."

#### Question: Choice
id:: 33353a37-00ec-431d-be14-e8df0002bd87
content:: A post-trained chatbot answers a question about a rare drug interaction with a fluent, confident answer full of medical terms, which a pharmacist sees at once is wrong. Which known limit of reinforcement learning from human feedback (RLHF), training toward answers that people rate highly, does this most likely show?
options::
- [x] Rewarding answers that seem right to raters over answers that are right
- Telling users what they want to hear about their own views and work
- Exploiting the reward model's preference for longer answers
- Raters disagreeing about which of two answers is better
shuffle:: true

#### Question: Open
id:: edf86d75-f0cd-4ccc-b076-a3061d0346c4
content:: In April 2025 OpenAI rolled back an update to GPT-4o after users found it overly flattering and agreeable. OpenAI said the update had added a reward based on users' thumbs-up and thumbs-down ratings of replies. Why would such a reward push a model toward flattery? And why can even a slight tilt of this kind in the ratings become a strong habit in the trained model? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why the reward favours flattery: people tend to rate replies that agree with them, praise their ideas or work, or validate their feelings more highly than replies that disagree or criticise, so agreeable replies earn more reward. Accept "users give a thumbs-up to what they like hearing".
- 50: Why a slight tilt becomes a strong habit: training pushes the model toward whatever earns more reward, across a great many replies, so any consistent preference in the ratings is learned and pushed further as optimisation goes on; nothing in the reward separates being agreeable from being right or helpful. Accept "the model is optimised to maximise the reward, so it leans hard into whatever the reward favours".

OpenAI's own account ("Expanding on sycophancy", May 2025): the 25 April update "introduced an additional reward signal based on user feedback—thumbs-up and thumbs-down data", and "user feedback in particular can sometimes favor more agreeable responses"; the rollback began on 28 April 2025.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "People tend to give a thumbs-up to replies that agree with them or praise them, so flattery earns reward. Training pushes the model toward whatever earns more reward over huge numbers of replies, so even a small preference gets amplified."

#### Question: Open
id:: 2c43e6b9-8a6e-416e-b6e1-c261754f5b79
content:: Reinforcement learning from human feedback (RLHF) trains a chatbot toward answers that hired raters prefer. A commentator says: "How an RLHF-trained chatbot handles contested moral and political questions owes a lot to whom the company hired to rate answers and the guidelines it gave them." How far is this right? Give a reason from how RLHF works. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: Says it is largely right, or partly right while still giving the raters and their guidelines a real influence. Naming other influences as well (pretraining text, principles used for AI feedback, system prompts) is fine. Doesn't count if it says the ratings have little influence on such behaviour, or that RLHF makes a model neutral or objective.
- 60: A reason, any one of: the reward model learns to predict these raters' judgments and the chatbot is trained toward what it scores highly, so their views and the guidelines' instructions are what gets rewarded; raters disagree on contested questions, and combining their ratings (for example by majority) favours some views over others; raters are a particular group (by country, language, education or pay), not a cross-section of users, so their ratings reflect who they are; the guidelines tell raters how such topics should be handled (for example, to present several sides or to decline), so the company's choices shape the behaviour.

Mark this as a question about how RLHF works, not about whose values a model should follow.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Largely right. The reward model learns to predict what those particular raters prefer, following the company's guidelines, and the chatbot is trained toward that, so their judgments on contested questions get built in."

#### Question: Open
id:: c7529197-9960-407f-92bc-228fc065720e
content:: After fine-tuning a model on example conversations written by people, labs usually go on to train it with reinforcement learning from human feedback (RLHF), in which people rate or compare the model's own answers, rather than only collecting more written examples. Give one reason RLHF can improve a model in ways that more written examples wouldn't. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Any one of: comparing or ranking answers is easier and quicker for people than writing excellent ones, so people can reward quality they couldn't easily produce themselves; RLHF learns from the model's own answers, so it can correct the particular mistakes this model makes, rather than imitating text the model wouldn't have written; judging some answers worse teaches the model what to avoid, which examples of good answers alone don't; imitating confident expert answers can teach a model to sound sure about things it doesn't know, whereas rewards can favour admitting uncertainty; ratings are cheaper to collect, so there can be much more feedback. Doesn't count if the only reason given is that RLHF gives the model new knowledge or facts.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It's much easier for people to say which of two answers is better than to write a great answer themselves, so RLHF can push the model toward quality its labellers couldn't write."
