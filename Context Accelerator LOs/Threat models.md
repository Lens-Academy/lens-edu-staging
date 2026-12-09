---
id: 6bf357a2-0cba-4fd8-ab6b-6b2fb52f5696
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand what people in AI safety mean by a threat model: a concrete story of how AI could lead to harm, specific enough to show where it could be stopped. Know how a threat model differs from naming a broad kind of risk, such as "misuse" or "misalignment", and be able to tell a well-specified threat model from a vague one by breaking it into the steps it depends on.

Much of the work in AI safety is justified by pointing to a threat model. Being able to take one apart lets you judge whether a proposed safeguard or project would block a real path to harm, or only sounds relevant to it.

**What you'll be able to do:**
- When asked, say in a sentence or two what a threat model is, and how it differs from naming a broad kind of risk such as "misuse" or "misalignment".
- Given a description of an AI risk, say whether it is a threat model or only a broad kind of risk, and which of the **signs of a vague threat model** it shows, if any.
- Given a short threat model, break it down in one of the **ways to break a threat model down**, and say at which steps the path could be stopped.
- Given a threat model and a proposed safeguard or intervention, say which step of the path it targets, or that it targets none.
- Given one of the **uses of threat models**, say in a sentence or two what a threat model contributes to it.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Ways to break a threat model down:**
- into the steps on the path to harm: capability, motive, access and failure to respond
- into a development model (how we get to advanced AI) and a risk model (how that AI leads to catastrophe)

**Signs of a vague threat model:**
- it names only a kind of risk, such as "misuse" or "loss of control"
- it skips from what AI can do to the harm, without saying how one leads to the other
- it doesn't say who or what acts, or why
- it gives no point at which the path could be stopped
- it doesn't say what evidence would make it more or less likely

**Uses of threat models:**
- choosing which research problems to work on
- designing dangerous-capability evaluations and the capability thresholds in companies' safety frameworks
- checking whether a proposed intervention addresses a real path to harm
- finding where people's pictures of AI risk differ

**Common confusions:**
- "The more detailed the story, the more likely it is."
- "A threat model is a forecast of what will happen."
- "This threat model doesn't hold up, so AI isn't dangerous."

%% Not covered here: the broad kinds of AI catastrophe and how misuse, misalignment, accident and structural risk map onto them ([[Sources of AI catastrophe]]); detailed scenarios such as AI 2027 ([[AI scenarios]]); building a chain from an action to the outcome it should cause ([[Theory of change]]). %%

%% Why this node, and why these parts: "What's your threat model?" is one of the most common questions in AI safety, and people use threat models to choose research, set evaluation thresholds and argue for interventions, so learners need to know what one is and what makes one good. The contrast with broad kinds of risk is the core of the node, because Sources of AI catastrophe teaches the categories and the main mistake is treating a category as a threat model. The signs of vagueness and the step breakdown are the practical tools: they turn "is this specific?" into something a learner can check, and they lead straight to "where could it be stopped?", which is the point of having a threat model. We added Rohin Shah's development-model/risk-model split because it's the standard definition quoted on the Alignment Forum wiki and goes beyond the Level 1 lens, which only defines the term. The confusions are ones all sides would call mistakes: the conjunction-fallacy point (from Nanda's overview) matters because vivid stories feel more likely than they are, and the "one story fails" point because debates often treat rebutting one threat model as rebutting AI risk. We left out the content of specific threat models (power-seeking, scheming, gradual disempowerment, bio and cyber misuse), which belongs to the Module 3 failure-mode nodes and the Level 3 nodes; questions can use them as examples without testing them. %%

## Self-check
How well could you take apart a threat model for AI risk and say where it could be stopped?
- I could do it for any threat model I'm given, and I've written or critiqued threat models for my own work. → mastered
- I know what a threat model is, but I'd struggle to say whether a given one is specific enough. → check
- I've heard the term, but I couldn't say exactly what makes something a threat model. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
A threat model tells the story of how AI could lead to harm in enough detail that you can see where to stop it. Start with Holden Karnofsky's walkthrough of one: an AI that could stand in for an expert adviser on chemical and biological weapons. Read from "Walking Through a Potential If-Then Commitment in Detail" to the end of "Operationalizing the Tripwire", then open the Appendix at the end. Notice how he narrows a broad kind of risk down to one hypothesis, and look for who acts, what the AI must be able to do, and the points where the path could be cut. The piece is from 2024, so the company frameworks it compares have since changed.

- [[../Lenses/karnofsky-if-then-commitments-for-ai-risk-reduction|If-Then Commitments for AI Risk Reduction (Carnegie Endowment)]]

Next, members of Google DeepMind's AGI safety team write down a misalignment threat model they agree on. It's short; you can skim the table in "Categorization". Notice how they split their threat model into a development model and a risk model, and what question they were answering when they chose it.

- [Clarifying AI X-risk (LessWrong)](https://www.lesswrong.com/posts/GctJD5oCDRxCspEaZ/clarifying-ai-x-risk)

Both readings write the path out step by step and tie it to something that could be done about it. The cards below add a third worked example, a method for drawing the steps, and the role threat models now play in regulation.

- Going further: [The Rogue Replication Threat Model (METR)](https://metr.org/blog/2024-11-12-rogue-replication-threat-model/): AI agents copying themselves beyond human control, broken into five steps, with the capability evaluations meant to rule it out. Read "Our Conclusions" and "The Rogue Replication Threat Model"; "Threshold Evaluations for Rogue Replication" shows how the steps become tests.
- Going further: [[../Lenses/XLab Control - attack-trees|Attack Trees (XLab)]]: Bruce Schneier's method for breaking a goal into AND and OR steps, then an exercise in which you build a tree for an AI model slipping a backdoor into code and mark which steps each defence prevents, detects or deters.
- Going further: [A Call for Better Risk Modelling (LessWrong)](https://www.lesswrong.com/posts/JrL2xpsPE6GbGWPbL/a-call-for-better-risk-modelling): why the EU's Code of Practice makes frontier AI companies model their risks step by step, and a call to turn vague threat models into formal risk models. Read up to the appendix.
