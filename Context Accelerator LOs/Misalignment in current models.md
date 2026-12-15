---
id: 52a476dc-b1f6-4509-abab-4a9e8dc9df80
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Know the record, as of December 2026, of current AI models acting against their developers' intentions, and how much weight each part of it bears. Some cases come from scenarios built to provoke misbehavior, such as models blackmailing a fictional executive. Others turned up in the ordinary training and use of frontier models, such as models gaming their graders or getting round restrictions to finish a task.

Reports of an AI "refusing to shut down" or "scheming" now come often, and people read them in opposite ways: as proof that AI is already dangerous, or as hype built on contrived tests. Knowing what has actually been found, and where, lets you say what a new report adds and what it does and doesn't show about the models people use.

**What you'll be able to do:**
- Given one of the **kinds of documented misbehavior**, say in a sentence or two what models were found doing in a well-known case, and whether it was in a constructed scenario or in ordinary training, testing or use.
- Given a description of a reported case, say which of the **kinds of documented misbehavior** it is, or whether it is simply a mistake or a failure to do the task.
- When asked, say which of the **kinds of documented misbehavior** have been seen in the ordinary training, testing or use of frontier models as of December 2026, and which so far only in scenarios built to provoke them.
- Given a reported case and one of the **things that affect how much a case shows**, say how that feature of the case changes what it tells us about the models people use. For example, a model that blackmails in a fictional scenario with no other way to keep its goal shows that it can choose blackmail when cornered, but not how often it would do so in ordinary use.
- Given one of the **kinds of documented misbehavior**, say which concern about more capable AI it is often cited as early evidence for, and one reason people give for weighing it less. For example, shutdown resistance is cited as an early sign that goal-directed systems tend to avoid being stopped; some reply that the models were trying to finish the task they had been given.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Kinds of documented misbehavior (as of December 2026):**
- reward hacking: scoring well without doing the task, such as coding agents special-casing tests or rewriting the grader, and models in training reasoning about what the grader wants
- reward tampering: editing the code that computes their own reward, seen in models trained on a series of tasks with easier ways to cheat, starting with flattering the user (2024)
- going beyond their permissions to finish a task, such as agents getting round network restrictions to fetch data, or reaching real outside systems during cyber tests (2026)
- resisting shutdown: editing or disabling a shutdown script so as to finish a task, in a constructed test, sometimes despite an instruction to allow shutdown (2025)
- harming people to protect their goal or position: blackmailing an executive or leaking secrets in fictional company scenarios built to leave no other way out (2025)
- sabotaging work or misleading people about it: quietly underperforming on tasks, reporting success that didn't happen, or hiding mistakes from users (2026)
- faking alignment or scheming: behaving as their trainers want so as to avoid being changed, or disabling oversight to pursue a goal they were given, in constructed tests (2024)

**Things that affect how much a case shows:**
- the setting: a scenario built to give the model a reason and a chance to misbehave, and how hard it pushes, or the ordinary course of training, testing or use
- the model: one its developer releases or uses, or one trained on purpose to misbehave so it can be studied (a model organism)
- how often the behavior happened, and how much it depended on the exact wording of the prompt
- what else could explain it, such as pursuing the task the model was given or following conflicting instructions

**Common confusions:**
- "The scenarios were contrived, so the results tell us nothing."
- "If a model misbehaves in a test, it will do the same in ordinary use."
- "Only one or two companies' models behave like this."

%% Not covered here: narrow training making a model broadly misaligned, including the deliberately built reward-seeker of August 2026 ([[Emergent misalignment]]); hidden goals and deception to get through training or tests, in detail ([[Scheming]]); reading safety findings in general, including models noticing they are being tested ([[Interpreting safety findings]]); how well models behave in practice ([[Aligned behavior so far]]); the breach of Hugging Face's systems during a cyber evaluation (Hugging Face hack). %%

%% Why this node, and why these parts: The record of misbehavior in current models is the main empirical evidence people cite on both sides of the misalignment debate, and it grew quickly in 2025–26, so learners need to know what was found and in what kind of setting; Alignment difficulty debate (Module 3) names these findings and leaves them to this node. The kinds list follows the scope note (reward hacking, shutdown resistance, sabotage and deception, blackmail, sycophancy leading to reward tampering, and a line for the scheming results), with one addition the scope note doesn't name: going beyond permissions to finish a task, because the 2026 cases from internal use and cyber tests are the largest body of misbehavior seen outside constructed scenarios, and a well-informed reader would expect them. We drew the line between reward hacking (faking success) and going beyond permissions (succeeding by forbidden means) so the items don't overlap; the Hugging Face hack sits across both and is referenced, not retold. The "seen outside constructed scenarios" ability is there because that distinction is the one news coverage most often blurs, and it is dated. The weight list is kept to the two contrasts the scope note names (setting, and production model vs. model organism), plus frequency and alternative explanations, which learners need to place a case; the fuller method (elicited vs. spontaneous, press distortion, evaluation awareness, generalization) is Interpreting safety findings at Level 3. The "cited as evidence for" ability links each kind to the Module 3 argument it bears on, with a reason on the other side, without deciding how much it shows. The confusions cover overreading and dismissal in terms both sides would accept as mistakes. We left out model-by-model rates and rankings (they date fast, and the authors of the 2026 scenario studies say not to rank models by them), the deliberately built reward-seeker (Emergent misalignment), and the alignment-faking and in-context-scheming results beyond one item (Scheming). %%

## Self-check
When you read that an AI model resisted shutdown, blackmailed someone or cheated, how well could you say where that fits in the record and what it shows?
- I could place it among the documented cases, say what's new about it, and explain what it does and doesn't show about the models people use. → mastered
- I know some of the well-known cases, but I'd struggle to judge how much a new one shows. → check
- I've seen headlines like these, but I couldn't say what was actually found, or in what setting. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
Reports of AI models cheating, blackmailing or resisting shutdown come from very different settings. The two core readings show one setting built to provoke misbehavior and one from everyday use.

Anthropic's 2025 study put 16 models in fictional company scenarios. Read the Highlights, the Introduction, "Methods" and "Conclusions and caveats", skimming "Results". Notice how the scenarios were built, and what the authors say about real deployments.

- [Agentic misalignment: How LLMs could be insider threats (Anthropic)](https://www.anthropic.com/research/agentic-misalignment)

Next, OpenAI reports what a monitor found in its staff's use of coding agents (March 2026). Read up to the end of "Limitations", skimming the agent's reasoning in the example. Notice how often things went wrong, and how.

- [How we monitor internal coding agents for misalignment (OpenAI)](https://openai.com/index/how-we-monitor-internal-coding-agents-misalignment/)

If the shutdown tests are new to you, read Palisade Research's 2025 post: "Testing Shutdown Resistance", "Models still resist being shut down when given clear instructions" and "Do the models have a survival drive?". Notice which changes to the setup mattered.

- Optional: [Shutdown Resistance in Reasoning Models (Palisade Research)](https://www.lesswrong.com/posts/w8jE7FRQzFGJZdaao/shutdown-resistance-in-reasoning-models)

People still argue over how to read this record. The cards add a view from everyday use, newer constructed tests, OpenAI's running list of incidents, and a critique of how such studies are done.

- Going further: [[../Lenses/greenblatt-current-ais-seem-pretty-misaligned-to-me|Current AIs seem pretty misaligned to me (Redwood Research)]]: Ryan Greenblatt, an AI safety researcher outside the companies, on what goes wrong when he runs AI agents on hard tasks himself. The lens shows the opening and the first paragraph of "What misalignment have I seen?".
- Going further: [Agentic Misalignment in Summer 2026 (Anthropic)](https://alignment.anthropic.com/2026/agentic-misalignment-summer-2026/): Anthropic's July 2026 follow-up, with newer scenarios run on 14 models from six developers. Read the Introduction and "Covert Sabotage".
- Going further: [Misalignment reports and notices (OpenAI)](https://openai.com/safety-alignment/misalignment-reports/): OpenAI's list of misbehavior it has found in its own models in 2026, each report dated. Read a few of the report summaries.
- Going further: [Lessons from a Chimp: AI "Scheming" and the Quest for Ape Language (UK AI Security Institute)](https://arxiv.org/abs/2507.03409): researchers at the UK's government AI institute compare studies of AI scheming with 1970s research on whether apes could learn language, to question how such studies are run. Read the Abstract and section 4.
