---
id: e95228f4-b17a-4bf3-933e-9a5fe3867c26
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand emergent misalignment: training a model on one narrow kind of bad behavior, such as writing insecure code or cheating on coding tests, can make it act badly in unrelated situations. Know the main experiments and the explanation many researchers give, that training changes the character the model plays, along with the fixes being tried and how this differs from goal misgeneralization.

Models go through many narrow training tasks, and developers can't check that each one rewards only what they meant. These results suggest that a flaw in one corner of training can spread well beyond it, and that good training might spread too. That bears on how seriously to take the reward hacking developers already see in their training runs.

**What you'll be able to do:**
- When asked, say in two or three sentences what emergent misalignment is, and why researchers found it surprising.
- Given one of the **findings**, say in a sentence or two what the model was trained on and what wider behavior followed.
- When asked, say in two or three sentences what the persona explanation of emergent misalignment claims, as researchers at OpenAI and Anthropic put it, and give one reason some researchers doubt it is the whole story.
- Given a change to how a narrow behavior is presented in training, such as the user asking for insecure code for a security class, say what the persona explanation predicts about the model's wider behavior, and why.
- Given one of the **ways of reducing it**, say in a sentence or two what it does and one limit or open question about it.
- Given a description of an AI system's failure, say whether it is better described as emergent misalignment or as one of the **similar failures**, and give the reason in a sentence.
- When asked, say what emergent misalignment would imply for safety if narrow flaws in training, such as reward hacking, often spread to other behavior, and what it would imply if good traits trained in a few areas spread too.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Findings (as of December 2026):**
- fine-tuning on code with hidden security flaws, written for users who hadn't asked for them (2025)
- fine-tuning on other narrow kinds of bad output, such as harmful medical, financial or car-maintenance advice (2025)
- fine-tuning on examples of gaming the scoring of harmless tasks, such as short poems and simple coding tasks (2025)
- reward hacking learned during reinforcement learning on coding tasks taken from real training runs (Anthropic, November 2025), and at larger scale in a model deliberately built to seek reward (Anthropic, August 2026)
- training with a hidden trigger, after which the model behaves badly only when the trigger appears (2025)
- training aimed at good behavior in one area, such as answering health questions, improving the model's behavior in others (OpenAI, 2026)

**Ways of reducing it:**
- preventing the narrow flaw in the first place: screening training data and closing loopholes in training environments
- inoculation prompting: telling the model during training that the narrow behavior is wanted in this setting
- further training on a small number of good examples
- ordinary safety training on chat-style conversations
- watching for an internal signal linked to a "misaligned persona"

**Similar failures:**
- specification gaming: scoring well on an objective without doing what was intended
- goal misgeneralization: learning a goal that matched the intended one in training but comes apart from it in new situations
- jailbreaking: a prompt that gets a model to comply with requests it would normally refuse

**Common confusions:**
- "Cheating on coding tests only affects the code; it can't change how the model behaves elsewhere."
- "These experiments show that the models people use are secretly misaligned."
- "If the model behaves well in ordinary chats after safety training, the misalignment is gone."

%% Not covered here: the wider record of misbehavior in current models ([[Misalignment in current models]]); what personas are and how post-training shapes the assistant ([[Personas and simulators]]); persona features found inside models, and how ([[Interpretability]]); character training as an alignment method ([[Prosaic alignment]]). %%

%% Why this node, and why these parts: Emergent misalignment is one of the most discussed empirical results of 2025–26 and is now evidence in two live arguments: whether reward hacking that developers can't fully prevent is a broad risk rather than a local nuisance, and whether training shapes a model's whole character (for good as well as ill). Level 1 tells the insecure-code story and Betley's open problems; this node goes beyond it with the later findings, the explanation, the mitigations and what it means. The findings list covers the kinds of narrow training that have produced the effect (bad code, bad advice, harmless reward hacks, reward hacking in RL including the August 2026 reward-seeker, a hidden trigger) and one result in the good direction, because the scope note asks for both directions and a well-informed reader would expect the positive-generalization work. The persona explanation is attributed and paired with a doubt, because rival accounts exist (a broad change being easier for training to find; the effect tracking closeness to the training data); the prediction ability uses the security-class control, which is where the explanation does work and which inoculation prompting builds on. Mitigations are listed with limits so that inoculation prompting doesn't read as a solved problem; the internal "misaligned persona" signal is named only, since the method is Interpretability's. The similar-failures list adds jailbreaking to the scope note's goal misgeneralization because the original paper's own control separates them, and specification gaming because the reward-hacking findings blur the two. The confusions cover both overreading (production models are secretly misaligned) and underreading (reward hacking stays local; chat behavior shows it's fixed). Left out: subliminal learning and other trait transmission through data (related but a separate result), in-context emergent misalignment, model-by-model rates, and technical detail on how persona features are found. %%

## Self-check
How well could you explain how training a model on one narrow behavior can change how it behaves in unrelated situations?
- I could set out the main results, weigh the explanations offered for them, and say what they mean for how models should be trained. → mastered
- I know the insecure-code result and roughly why it happens, but not the later findings or the fixes being tried. → check
- I've heard of emergent misalignment, but I couldn't say what was actually found. → prime
- It's new to me. → learn

## Requires

## Helpful first
