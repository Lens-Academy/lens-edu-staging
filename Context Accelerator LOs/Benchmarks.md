---
id: c3d07b9d-d558-48ec-8e06-21a0e9104f82
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand how AI capabilities are measured with benchmarks: fixed sets of tasks, scored automatically, so that different models can be compared on the same test. Know the main kinds of benchmark, from knowledge and reasoning tests to coding and agentic tasks, and the ways a score can mislead, such as test questions leaking into training data or a test becoming too easy to tell the best models apart.

Model announcements, forecasts of AI progress and companies' safety commitments all lean on benchmark scores. If you know how benchmarks are built and where they go wrong, you can tell what a new result actually shows, and notice when the hardest tests no longer say much about the strongest models.

**What you'll be able to do:**
- When asked, say in two or three sentences what a benchmark is, and why fixed, automatically scored tasks make models easy to compare but limit what a score can show.
- Given one of the **kinds of benchmark**, or a short description of a benchmark, say what ability it measures and name a kind of real-world work that a high score on it wouldn't show.
- Given one of the **ways a score can mislead**, say in a sentence or two what it is and how it can make a score overstate or misrepresent a model's ability.
- Given a claim based on benchmark results, such as one from a model announcement, say which of the **ways a score can mislead** most apply to it and what other evidence would make it more or less convincing. For example, a claim that a new model beats human experts on a set of science questions published years earlier raises the question of whether those questions were in its training data.
- Given one of the **common misreadings**, or a new remark that makes the same mistake, say in a sentence or two what is wrong with it.
- When asked, say why it matters for AI safety that the hardest benchmarks are being saturated within a year or two of release: for tracking and forecasting progress, and for showing that a model can't yet do something dangerous. For example, ARC-AGI-3 went from frontier models scoring under 1% at its launch in March 2026 to about 100% by that autumn.

**Kinds of benchmark:**
- knowledge: questions on facts across many subjects (such as MMLU)
- reasoning: hard problems in maths and science written by experts, or new puzzles to work out from a few examples (such as GPQA, FrontierMath, Humanity's Last Exam and ARC-AGI)
- coding: fixing real bugs or writing programs, checked by running tests (such as SWE-bench)
- agentic tasks: multistep work using tools, a computer or the web (such as OSWorld, and the task suites behind METR's time horizons)

**Ways a score can mislead:**
- saturation: the best models score near the maximum, so the benchmark can no longer tell them apart
- contamination: test questions or their answers have leaked into the model's training data
- training aimed at the benchmark: developers tune models toward a benchmark's kind of task, so the score rises faster than the wider ability it was meant to measure
- errors in the benchmark: wrong answer keys, or automatic checks that reject correct answers or accept wrong ones
- distance from real tasks: benchmark tasks are self-contained, clearly specified and easy to check, unlike much real work
- different test conditions: the same model can score very differently depending on its tools, number of attempts or time to think, so scores reported under different conditions can't be compared
- selective reporting: developers publish the benchmarks and model versions that look best and leave out the rest

**Common misreadings:**
- "It beats human experts on this benchmark, so it can do the experts' job."
- "Scores on this benchmark have stopped rising, so AI progress has stalled."
- "Scores rose this fast, so the benchmark must have leaked."
- "This model scores higher than that one, so it's better at everything."

%% Not covered here: testing models for dangerous capabilities ([[AI evaluations]]); what frontier models can do now ([[Current AI capabilities]]); METR's time-horizon graph ([[AI time horizons]]); the skeptical view that benchmark scores overstate real-world ability ([[AI capabilities skepticism]]). %%

%% Why this node, and why these parts: Benchmark scores are the most common evidence people cite about how capable AI is and how fast it is improving, in model launches, in forecasts (AI 2027, METR's assessment of Anthropic) and in company safety frameworks, so learners need to know what a score is and isn't. The kinds of benchmark are there so learners can place a benchmark they hear about and see what it leaves out; a few well-known names are given only so learners recognise them, and questions should test the kinds, not the names or scores. The ways a score can mislead carry most of the node, because both overreading and dismissing results are common; we kept the scope note's four limits and added errors in the benchmark, different test conditions and training aimed at the benchmark, since each has caused well-known disputes over scores (OpenAI dropping SWE-bench Verified over flawed tests and contamination; private Arena testing). The misreadings run in both directions so the node doesn't read as "benchmarks are unreliable". The saturation ability ties the node to safety: when benchmarks saturate, they stop bounding what the strongest models can do, which is what safety frameworks rely on. We left out human-preference leaderboards such as LMArena as a kind of benchmark (not fixed tasks scored automatically; mentioned in the notes for readings), dangerous-capability tests and elicitation (AI evaluations), and how to read METR's graph (AI time horizons). %%

## Self-check
How well could you read a benchmark result, such as a score in a model announcement, and say what it does and doesn't show?
- I follow benchmarks closely: I could say how a given one is built, which weaknesses apply to a result, and how to make a fairer comparison. → mastered
- I know the main kinds of benchmark and some of their weaknesses, but I'd struggle to apply them to a particular result. → check
- I've seen benchmark scores in announcements, but I couldn't say what makes one trustworthy. → prime
- I haven't paid much attention to benchmarks. → learn

## Requires

## Helpful first

## Lenses
Benchmark scores are the evidence people cite most often about how capable AI is. Start with this section of the AI Safety Atlas, by Markov Grey and Charbel-Raphaël Segerie, for what a benchmark is, some well-known examples, and the limits the authors see. Its examples stop in early 2025. The collapsed boxes of example benchmarks are optional.

- [[../Lenses/AI Safety Atlas (Google Docs)/Atlas - Evaluations - Benchmarks|Benchmarks (AI Safety Atlas)]]

Next, a METR researcher, writing for himself in April 2026, asks what happens to safety decisions once frontier models max out the hardest benchmarks. Read all of it; the later part weighs what might take benchmarks' place.

- [[../Lenses/lawrencec-were-actually-running-out-of-benchmarks-to-upper-bound-ai-capabilities|We're actually running out of benchmarks to upper bound AI capabilities (LessWrong)]]

If you'd like a worked case of a widely used benchmark going wrong, read OpenAI's explanation of why it stopped reporting scores on a coding benchmark. Read "Too narrow and too wide tests" and "Contamination".

- Optional: [Why we no longer evaluate SWE-bench Verified (OpenAI)](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/)

The cards below cover limits these readings say little about: test setups that change scores, selective reporting, and the gap between benchmark tasks and real work.

- Going further: [Why benchmarking is hard (Epoch AI)](https://epoch.ai/gradient-updates/why-benchmarking-is-hard): two Epoch researchers on how the setup around a model, such as its prompts, agent software and API provider, affects its score on the same benchmark (December 2025). Read "Main takeaways" and "Scaffolds continue to have an outsized impact"; the rest is more technical.
- Going further: [The Leaderboard Illusion (arXiv)](https://arxiv.org/abs/2504.20879): a 2025 study of private testing and the publishing of scores on Chatbot Arena, a leaderboard ranked by human votes rather than fixed tasks. Read the abstract and section 1, "Introduction".
- Going further: [The real reason AI benchmarks haven't reflected economic impacts (Epoch AI)](https://epoch.ai/gradient-updates/the-real-reason-ai-benchmarks-havent-reflected-economic-impacts): Anson Ho and Jean-Stanislas Denain on why benchmarks have rarely been built to resemble real work (March 2025).
