---
id: 12a4037c-7008-4a9a-b4d9-b32296df8be9
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand how AI models are tested for danger, and how much the tests can show. Tests ask what a model is able to do in dangerous areas such as cyberattacks or biological weapons, what it chooses to do when it has a reason and a chance to misbehave, and whether it has goals it keeps hidden. Know who runs these tests and how their results feed into decisions about releasing a model.

Many of the safety commitments AI companies make, and their claims that a model is safe enough to release, rest on these tests. Knowing what a test can and can't establish lets you read a system card or an outside evaluator's report for what it actually shows, rather than taking a passed test to mean a safe model.

**What you'll be able to do:**
- When asked, say in two or three sentences how evaluations are meant to reduce risk, and where their results go. For example, they are meant to detect dangerous capabilities or behavior early enough for a developer to add safeguards, restrict a release or hold a model back, and their results are reported in a model's system card and checked against the thresholds in the company's safety framework.
- Given one of the **kinds of evaluation**, say in a sentence or two what question it asks about a model, and describe a test of that kind.
- Given a description of a test, say which of the **kinds of evaluation** it is and, if it tests a capability, which of the **dangerous capabilities tested** it bears on.
- Given one of the **dangerous capabilities tested**, say in a sentence or two what a test for it checks and what harm it is meant to give warning of.
- Given one of the groups under **who runs evaluations**, say what access to a model it usually has, and how that affects how far its results work as an outside check.
- Given one of the **limits of testing**, say in a sentence or two what it is and what it means for how much a passed test shows. For example, in 2026 government and independent evaluators reported that some frontier models often reasoned about whether they were in a test, which made low rates of misbehavior hard to read.
- Given a claim that rests on a test result (for example, "the system card shows the model can't help anyone make a biological weapon", or "the model never tried to deceive its testers"), say which of the **limits of testing** apply to it and what further evidence would make it stronger.

**Kinds of evaluation:**
- dangerous-capability evaluations: whether a model can do something dangerous when pushed to do its best
- propensity evaluations: what a model chooses to do in scenarios that give it a reason and a chance to misbehave, such as deceiving, sabotaging work or resisting oversight
- alignment audits: open-ended investigations, by people or by AI agents built for auditing, that look for hidden goals or unwanted traits, sometimes with interpretability tools
- red-teaming of safeguards: people or automated attackers trying to get a model past its refusals and other safeguards against misuse

**Dangerous capabilities tested:**
- biological and chemical weapons: giving real help to someone trying to make one
- cyberattacks: finding and exploiting flaws in software, and carrying out attacks
- autonomy and self-replication: acting for long periods without help, getting resources, and copying itself onto other computers
- AI research: doing or speeding up the work of building more capable AI

**Who runs evaluations:**
- the developer, with its own staff and outside experts it hires
- independent organizations given access by the developer, such as METR and Apollo Research
- government institutes, such as the UK AI Security Institute

**Limits of testing:**
- incomplete elicitation: a test that finds no dangerous capability doesn't show it is absent, since better prompts, tools or fine-tuning, by the developer or by users after release, may bring it out
- models noticing they are being tested: a model may behave better when it suspects a test, or do worse on purpose on a capability test (sandbagging)
- distance from real use: tests check only the scenarios someone thought to build, and a score doesn't say directly how much harm a model could cause in the world
- limited access and independence: outside testers often get little time and partial access, and the developer may review what they publish

%% Not covered here: how capability benchmarks are built and read ([[Benchmarks]]); how results trigger safeguards under companies' frameworks ([[Frontier safety frameworks]]); government testers in detail ([[AI safety institutes]]); models' awareness of being trained, tested or deployed in general ([[Situational awareness]]); what tests have found so far ([[Misalignment in current models]]); how to read a particular finding ([[Interpreting safety findings]]). %%

%% Why this node, and why these parts: Testing is the step almost every other safety measure leans on: frameworks tie safeguards to test results, system cards report them, governments negotiate access to run them, and safety cases cite them. So learners need to know what kinds of test exist and, above all, what a passed test does and doesn't show. The kinds-of-evaluation list follows the scope note (dangerous capabilities, misaligned propensities, hidden objectives through auditing, red-teaming); we kept capability and propensity apart because Self-exfiltration (Module 3) already teaches that distinction and the evaluation world is organized around it, and we framed red-teaming as testing the safeguards against misuse, so it doesn't overlap with propensity tests of the model's own choices. The four dangerous capabilities are the ones companies' frameworks and third-party evaluators test most; we left out persuasion (dropped from some frameworks) and "undermining control" (in some frameworks, covered in Frontier safety frameworks). Who runs evaluations is there because independence and access are the main things to ask of a reported result; the institutes themselves are AI safety institutes (Level 3). The limits get the most weight, as the scope note asks: elicitation and models noticing tests are the two named, and we merged sandbagging into the second because it is one way a model's awareness of a test distorts the result; coverage and independence complete the list. How results trigger safeguards is only a line (Frontier safety frameworks), and evaluation awareness as a phenomenon with its evidence is Situational awareness. We left out benchmark mechanics, evaluation tooling and specific scores, which date fast. %%

## Self-check
How well could you say what safety testing of an AI model involves, and what its results can and can't show?
- I've read system cards or evaluators' reports, and could explain what kinds of test they rely on and what the results don't show. → mastered
- I know models are tested for dangerous capabilities before release, but I couldn't say much about the tests' limits. → check
- I've heard of AI evaluations or system cards, but I couldn't say what they test. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
Most safety commitments rest on testing models, so it matters what kinds of test exist and how much a passed test shows. Start with this short guide by Marius Hobbhahn and colleagues at Apollo Research, an independent evaluator. The lens shows its first two sections. Read it for the difference between testing what a model can do and what it tends to do. Their "red-teaming" is wider than the red-teaming of safeguards in the list above.

- [[../Lenses/A starter guide for evals|A starter guide for evals (Apollo Research)]]

The UK AI Security Institute summarised its first two years of testing in December 2025, so its figures are already dated. Read the "Executive Summary", which ends where "1. Introduction" begins, to see what a government tester looks for and how it reports what it finds.

- [Frontier AI Trends Report (UK AI Security Institute)](https://www.aisi.gov.uk/frontier-ai-trends-report)

Peter Barnett and Lisa Thiergart put the sceptical side: what testing can't establish, however carefully it's done. Read from "3 What AI evaluations cannot do" to the end of the lens; notice which limits matter for misuse and which for a misaligned model.

- [[../Lenses/What AI evaluations for preventing catastrophic risks can and cannot do|What AI evaluations can and cannot do (Barnett and Thiergart)]]

If you haven't followed recent system cards, this post shows how one of these limits appears in 2026 reports on frontier models. Read the "Intro", up to "In this post, I:".

- Optional: [Eval awareness remains an unsolved problem (LessWrong)](https://www.lesswrong.com/posts/sgJrCMqguWoJqegbN/eval-awareness-remains-an-unsolved-problem)

The cards show two ways of auditing a model for hidden goals or unwanted traits, and an outside evaluator's account of its access.

- Going further: [Auditing language models for hidden objectives (Anthropic)](https://www.anthropic.com/research/auditing-hidden-objectives): a 2025 experiment in which teams who didn't know how a model had been trained tried to find the goal it was given. Read up to the end of "A blind auditing game", then the "Conclusion".
- Going further: [[../Lenses/anthropic-petri-an-open-source-ai-auditing-tool|Petri: an open-source auditing tool (Anthropic)]]: Anthropic's 2025 tool in which one model runs test scenarios on another and a judge model scores the transcripts. Read up to "Case study: Whistleblowing behavior".
- Going further: [Summary of METR's predeployment evaluation of Claude Opus 5.5 (METR)](https://metr.org/blog/2026-09-22-claude-opus-5-5/): an independent evaluator's report from September 2026. Read the opening note and "Summary of evidence" for what access METR had and who could edit the text.
