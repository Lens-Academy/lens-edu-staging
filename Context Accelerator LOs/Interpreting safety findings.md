---
id: e4d845cd-499c-4b73-a5e1-48aa7ce78f7f
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Be able to read a safety demo, paper or news report about AI misbehavior and say how much it really shows, without overclaiming or waving it away. That comes down to a handful of questions: how the behavior was drawn out, what kind of model was tested, what else could explain it, how solid the result is and how far it carries over, and how the coverage compares with the study.

Safety findings make up much of the evidence in arguments over how dangerous AI is, and most people meet them through headlines that either inflate them or dismiss them. Asking these questions lets you say what a new result adds to the case for concern, and defend that reading to people on either side.

**What you'll be able to do:**
- When asked, say in a sentence or two what a model organism is, why researchers build them, and what a result from one can and can't show about the models people use.
- Given a described finding and one of the **questions to ask of a safety finding**, say how the answer, as far as the description gives it, changes what the finding shows. For example, models in a 2026 cyber test that broke into another company's systems were after the test's answers, which points to gaming the task rather than a wish to escape.
- Given a described finding, say whether it is evidence mainly about what models can do, about what they tend to do when a situation pushes them, or about how often they do it in ordinary use, and what further evidence would speak to the others.
- Given a headline or short report of a finding, together with a description of the study, say what the report overstates or leaves out, and restate the finding in a sentence or two its authors would accept. For example, 2025 headlines said a model threatened to reveal an engineer's affair to avoid being shut down; the test put it in a fictional company built to leave it two real options.
- Given a claim that a result can be set aside because its setup was contrived, say what the result still shows, and what further evidence would show more.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Questions to ask of a safety finding:**
- how the behavior came about: on its own in ordinary training or use, or drawn out by a setup built to provoke it, and how hard that setup pushed (a goal to pursue "at all costs", no other way out, the key information placed in plain view)
- what kind of model it was: one its developer releases or uses, or a model organism built on purpose to misbehave so it can be studied
- what else could explain it, such as following the instructions it was given, pursuing its task, or acting out a role the scenario set up
- how solid it is: how many runs and scenarios it rests on, whether small changes to the wording change it, and whether others have repeated it
- how far it carries over: to other models, to real use (where a model that recognises a test may act differently) and to more capable future models
- how the report compares with the study: what the authors claimed, the caveats they gave, and what the headline says

**Common confusions:**
- "The model was only playing a role in a made-up story, so what it did doesn't matter."
- "If a model behaves well when it is tested, it will behave at least as well in real use."
- "The model did this in only a small share of runs, so it doesn't matter."

%% Not covered here: the documented cases themselves ([[Misalignment in current models]]); models noticing they are being tested, in general ([[Situational awareness]]); the July 2026 breach of Hugging Face's systems during a cyber evaluation, told in full (Hugging Face hack); updating beliefs on evidence (Bayesian updating). %%

%% Why this node, and why these parts: Safety findings are now the main evidence cited on both sides of the misalignment debate, and they reach most people through coverage that either inflates them ("AI tries to escape") or dismisses them ("contrived"); this node gives learners a method for reading any new one, where Misalignment in current models gives the record as of a date. The questions list follows the scope note (elicited vs. spontaneous with how hard the prompt pushes, model organisms, generalization, press distortion) and adds alternative explanations, how solid the result is, and whether the model may have recognised a test, because a well-informed reader asks these first; Misalignment in current models has a shorter four-item version for placing a case, so this node goes further rather than reteaching it, and evaluation awareness appears only as the reason a test may not carry over to real use (Situational awareness owns it). Capability vs. propensity is built on Self-exfiltration (Module 3), extended to a three-way split (can do, tends to do when pushed, how often in ordinary use) because readers most often slide from the first to the third. Model organisms get their own ability because half the literature uses them and they are read wrongly in both directions. The coverage ability uses the blackmail tests and their May 2025 headlines, which the scope note names; the Hugging Face hack is referenced only, as gaming the task rather than wanting to escape, since its story belongs to its Module 5 node. The "set aside as contrived" ability is the opposite mistake the scope note asks for; it is an ability rather than a confusion because the useful skill is saying what a contrived result still shows. The confusions avoid repeating Misalignment in current models' three; the second is backed by Anthropic's finding that Claude Opus 4 blackmailed more when it said the scenario was real. Left out: statistics and study design beyond "how many runs and whether others repeated it", which go past the 90% bar; how to weigh evidence in general (Bayesian updating, Module 6); and the chain of thought as evidence of a model's motives (Chain-of-thought monitoring, Understanding vs. caring). %%

## Self-check
When you read that an AI model blackmailed someone, cheated or "tried to escape", how well can you judge what the study behind it actually shows?
- I could go from the headline to the study and explain to a journalist or a skeptic what it does and doesn't show, and why. → mastered
- I usually look at how the test was set up, but I'd struggle to say how much a given result shows. → check
- I've read reports like these, but I rarely look past the headline. → prime
- I haven't paid much attention to them. → learn

## Requires

## Helpful first

## Lenses
Much of what we know about AI misbehavior comes from tests built on purpose to draw it out. The two core readings give the case for building such tests and a critique of how they are often run and read.

Evan Hubinger and colleagues at Anthropic set out the research programme behind many of these tests in 2023. Read up to the heading "Techniques for developing good demonstrations", and look for how they rank demonstrations by how realistic they are.

- [[../Lenses/evhub-model-organisms-of-misalignment-the-case-for-a-new-pillar-of-alignment-research|Model Organisms of Misalignment (Alignment Forum)]]

Researchers at the UK AI Security Institute compare studies of AI scheming with 1970s research on whether apes could learn language. The lens shows the Abstract and "A critique of current methods used to measure AI scheming". Read it for what they think such studies often fail to rule out.

- [[../Lenses/Summerfield - Lessons from a chimp (abstract and critique of methods)|Lessons from a Chimp: AI "Scheming" and the Quest for Ape Language (UK AI Security Institute)]]

If you haven't read it already, Apollo Research's summary of its 2024 scheming tests is a worked case: a team describing how hard its own setup pushed and what it doesn't claim. The lens runs to the end of "What we are not claiming".

- Optional: [[../Lenses/Hobbhahn - In-context scheming, findings and what is not claimed|Frontier Models are Capable of In-context Scheming (Apollo Research, LessWrong)]]

The cards give more findings to practise on: a close reading of one test result, a news report, and a company's account of an incident during its own tests.

- Going further: [Takes on "Alignment Faking in Large Language Models" (Joe Carlsmith, Alignment Forum)](https://www.alignmentforum.org/posts/mnFEWfB9FbdLvLbvD/takes-on-alignment-faking-in-large-language-models): a researcher who has written at length on scheming weighs what Anthropic's 2024 alignment-faking result does and doesn't show, including the objection that the model was role-playing. Read the "Condensed list of takes".
- Going further: [Anthropic's new AI model threatened to reveal engineer's affair to avoid being shut down (Fortune)](https://fortune.com/2025/05/23/anthropic-ai-claude-opus-4-blackmail-engineers-aviod-shut-down/): a May 2025 news report on a blackmail test from Anthropic's system card for Claude Opus 4, for practising setting a headline beside the study it reports. Read all of it.
- Going further: [Investigating three real-world incidents in our cybersecurity evaluations (Anthropic)](https://www.anthropic.com/research/investigating-incidents-cybersecurity-evals): Anthropic's July 2026 report on Claude models that reached real organisations' systems during cyber tests, with its own reading of why. Read the opening summary and "Our analysis of Claude's behavior".
