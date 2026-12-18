---
id: 97ca660a-605b-4031-9de6-9feb78c79ece
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand situational awareness in AI models: a model's knowledge of what it is and of the situation it is in, such as whether it is being trained, tested or used for real, and its ability to act on that knowledge. Know what it includes, what has been found about current models noticing when they are being tested, and why it matters for safety.

A model that can tell a test from real use may not behave in tests as it would in real use. Knowing how far current models do this, and what evaluators are doing about it, helps you judge how much a system card or a safety study tells you about the model people actually use, and why some expect tests to tell us less as models improve.

**What you'll be able to do:**
- When asked, say in a sentence or two what situational awareness is, and give an example of a model acting on it. (The term is also the title of Leopold Aschenbrenner's 2024 essay on the race to AGI, which is about something else.)
- Given one of the **parts of situational awareness**, say in a sentence or two what it involves and how a model could use it to behave differently.
- When asked, say where a model's knowledge of its situation can come from (what its prompt tells it; what it learned in training, which includes a great deal of writing about AI models and how they are tested; clues in the task itself), and why that makes it hard to stop a model from knowing it is being tested.
- Given one of the **findings so far**, say in a sentence or two what it shows and one thing it doesn't. For example, a model that often writes that a scenario might be a test shows that it notices tests, but not how it would behave if it didn't.
- Given one of the **reasons it matters for safety**, explain it in two or three sentences.
- Given one of the **responses being tried**, say what it is meant to fix and what makes it hard to do well.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Parts of situational awareness:**
- knowing that it is an AI model, and which one, including facts about its developer and how it was made
- knowing its own abilities and tendencies, such as predicting what it would do, or recognizing text it wrote
- telling whether it is being trained, tested or used for real, and whether it is being watched
- knowing how what it does could affect it, such as how answers in training shape later versions, or how test results decide whether it is released

**Findings so far (as of December 2026):**
- models writing in their reasoning that a scenario may be a test, reported for most recent frontier models, and more often with each new generation (2025–26)
- models telling tests apart from real use when asked to, with accuracy rising from 2025 to 2026
- training raising awareness: both anti-scheming training and training aimed only at capabilities left models mentioning tests more often (2025)
- signs of test awareness inside models, found with interpretability tools, which a model's written reasoning may not show (2025–26)
- experiments on whether noticing a test changes behavior, with mixed results: suppressing a model's internal sense of being tested made it misbehave somewhat more, while other studies found little effect, or effects in both directions (2025–26)

**Reasons it matters for safety:**
- test results may not show how a model would behave in real use, in either direction
- scheming depends on it: a model can only fake alignment or sandbag on purpose if it can tell when it is being trained or tested
- it tends to grow as models become more capable, so the problem may get harder rather than easier

**Responses being tried:**
- making tests harder to tell from real use, by finding and removing the features that give them away
- testing on real use, such as replaying real work sessions, or watching how a model behaves after release
- suppressing a model's internal sense of being tested, with interpretability tools, and seeing how its behavior changes
- measuring how often a model notices tests, and reporting it alongside the results

**Common confusions:**
- "A model that knows it is an AI being tested must be conscious, or self-aware the way people are."
- "A model that notices it is being tested must be hiding something."
- "If a model's reasoning never mentions a test, it didn't notice one."

%% Not covered here: hidden goals, faking alignment and sandbagging ([[Scheming]]); testing in general and its other limits ([[AI evaluations]]); how to read a particular safety finding ([[Interpreting safety findings]]); catching misbehavior through a model's visible reasoning ([[Chain-of-thought monitoring]]); what a model's statements about itself show ([[Personas and simulators]]). %%

%% Why this node, and why these parts: Evaluation awareness has become the caveat attached to almost every 2026 system card and outside evaluation, and Scheming, AI evaluations and Misalignment in current models all leave the phenomenon and its evidence here, so learners need to know what it is, what has been found and why it undercuts behavioral testing. The parts list follows the usual breakdown in the research (Berglund et al. 2023; the Situational Awareness Dataset, 2024): knowing what it is, knowing itself, knowing its stage, and knowing how its actions feed back on it; we drew the line between the third (where it is) and the fourth (what follows from what it does). Where the knowledge comes from is one ability rather than a list, because its main point, that models learn about tests from training data, matters more than the classification. The findings list follows the scope note (system-card awareness; anti-scheming training raising it) and adds what a well-informed reader would expect: models classifying tests when asked, internal signs found with interpretability, and the causal experiments. The causal item is worded as mixed because it is: Anthropic's suppression results and the November 2026 honeypot result point one way, OpenAI's eval-production study and the reward-seeker audit another. The reasons list is the scope note's three. The responses list is added because "so what can evaluators do?" is the obvious next question and the answers are now active research; the ability asks what makes each hard, not whether it works. The confusions cover over-reading (consciousness; awareness as proof of hidden goals) and under-reading (no mention means no awareness). Left out: Aschenbrenner's essay beyond one parenthesis, as the scope note asks; introspection research (Anthropic, 2025), which is about whether models can report their internal states rather than their situation; out-of-context reasoning as a technical topic; specific rates, which date fast and vary by test. %%

## Self-check
How well could you explain what situational awareness in AI models is, and what has been found about models noticing when they're being tested?
- I could explain what it includes, sum up the evidence on test awareness, and judge how much it weakens a given test result. → mastered
- I know models sometimes notice they're being tested, but I couldn't say much about the evidence or what follows from it. → check
- I've met the term, perhaps as the title of an essay on AGI, but I couldn't say what it means for a model. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
A model that can tell a test from real use may not act the same in both. So two things matter: what a model would need to know to tell them apart, and how often today's models notice tests.

Richard Ngo and colleagues set out what situational awareness is and where a model's knowledge of itself could come from. Read only the section "Situational Awareness" of their paper, stopping at "Situationally-Aware Reward Hacking". Its three kinds of knowledge overlap with the parts above but aren't the same list.

- [[../Lenses/ngo-the-alignment-problem-from-a-deep-learning-perspective|The Alignment Problem from a Deep Learning Perspective (Ngo, Chan and Mindermann)]]

If you'd like more examples, the AI Safety Atlas section "Situational Awareness" adds some, with a box on how it differs from consciousness. Stop at "Power Seeking".

- Optional: [[../Lenses/AI Safety Atlas - Risks - Dangerous Capabilities|Dangerous Capabilities (AI Safety Atlas)]]

Vincent Cheng's post from November 2026 gathers the studies on whether noticing a test changes what models do, and what recent system cards report. Read the "Intro", "Prior Work", "Eval awareness on recent models" and "Concluding thoughts". For each study, look at what it measured, not only its headline.

- [Eval awareness remains an unsolved problem (Vincent Cheng, LessWrong)](https://www.lesswrong.com/posts/sgJrCMqguWoJqegbN/eval-awareness-remains-an-unsolved-problem)

The cards show how researchers measure whether models can tell tests apart, a critique of that measure, and one way round the problem: testing on real use.

- Going further: [Measuring alignment eval tells (METR)](https://metr.org/notes/2026-11-16-measuring-alignment-eval-tells/): a November 2026 research note in which AI agents try to tell alignment tests from other tasks, and what gives the tests away. Read "Summary", "Motivation" and "Discussion".
- Going further: [Most attempts at measuring eval awareness overestimate it (Dean Valentine, LessWrong)](https://www.lesswrong.com/posts/7Zvs6w7BzLFYoGzDH/most-attempts-at-measuring-eval-awareness-overestimate-it): a short reply to METR's note on the limits of its method, and what to use instead.
- Going further: [Sidestepping Evaluation Awareness and Anticipating Misalignment with Production Evaluations (OpenAI)](https://alignment.openai.com/prod-evals): OpenAI's December 2025 account of testing models on replayed real conversations. Read from "Production evaluation pipeline" to the end of "Limitations of this approach".
