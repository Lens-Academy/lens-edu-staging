---
id: 77b20cd7-b7dd-4d7f-b986-43862a04eff7
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand why AI capabilities are often called "jagged": the same system can be superhuman at some tasks and fail at others that look much easier. Know the main explanations people give for this unevenness, how much hallucinations have improved, and the kinds of task frontier systems still struggle with as of December 2026.

A single impressive result and a single silly mistake are both easy to over-read. Knowing why abilities are uneven helps you judge what a particular success or failure tells you about a system, without taking its weak spots as a sign that it's weak everywhere, or its strengths as a sign that it's strong everywhere.

**What you'll be able to do:**
- Given one of the **explanations for unevenness**, say in a sentence or two what it claims and name a kind of task it helps account for.
- Given a task, say whether frontier systems are likely to be strong or weak at it as of December 2026, using the **explanations for unevenness** and the **remaining weak spots** as reference points.
- Given one of the **points about hallucinations**, say in a sentence or two what it amounts to.
- Given one of the **mistaken inferences**, or a remark that makes the same mistake, say in a sentence what is wrong with it.
- When asked, say why a list of what AI can't do needs a date, and why a weak spot today isn't strong evidence that it will last.

**Explanations for unevenness:**
- how much of the task appears in the training data
- whether answers can be checked automatically and used as a training signal (verifiability)
- what is hard for humans differs from what is hard for AI (Moravec's paradox)
- how models take in their input, as tokens rather than letters or a visual scene
- small error rates adding up over long tasks

**Points about hallucinations:**
- what counts as a hallucination
- why training and testing can reward a confident guess over "I don't know"
- that they have become less common in frontier models but haven't gone away
- the kinds of question where they remain common
- why checking sources still matters when using AI output

**Remaining weak spots (as of December 2026):**
- judgment tasks without quick, clear feedback
- choosing which research questions to pursue, as opposed to doing the engineering
- learning from experience on the job over weeks or months
- some simple visual tasks, such as reading an analogue clock
- common-sense reasoning about everyday physical situations
- staying reliable through long tasks without a person checking the work

**Mistaken inferences:**
- "It got this easy thing wrong, so it can't really be good at hard things."
- "It solved a hard problem, so it can surely handle everyday tasks reliably."
- "It still makes things up, so it's no use for serious work."
- "AI is bad at this today, so this will stay a human job."

%% Not covered here: what frontier systems can do now ([[Current AI capabilities]]); skeptical views that current AI is overhyped ([[AI capabilities skepticism]]); measuring how long a task AI can complete ([[AI time horizons]]). %%

%% Why this node, and why these parts: We're including this node because people's picture of AI is often set by one striking success or one silly failure, and both mislead: failures get used to dismiss risk, and successes to assume general competence. The explanations are there because knowing why abilities are uneven lets learners predict where the next gains and gaps are, instead of memorising a list that will date within months; verifiability matters most for risk, since coding and maths, the fastest-moving areas, are the checkable ones. Hallucinations get their own list because the scope note names them and "it makes things up" is the most common everyday reason people discount AI; we cover how they've changed, not rates, which vary wildly by test. The weak spots are dated and tested as kinds of task, not scores. The mistaken inferences are the clear-cut errors on both sides; the contested skeptical views belong to AI capabilities skepticism. We left out benchmark methodology (Benchmarks) and METR's task-length measure (AI time horizons). %%

## Self-check
When an AI aces something hard but fumbles something that looks easy, how well could you explain why?
- I could give the main reasons AI abilities are uneven, and predict where a new system is likely to be strong or weak. → mastered
- I know AI is uneven and could give a reason or two, but I couldn't predict where. → check
- I've noticed it happening, but I couldn't say why. → prime
- I haven't really thought about it. → learn

## Requires

## Helpful first

## Lenses
The same AI system can solve olympiad maths and then fumble something a child could do. This node asks why, and what a single success or failure tells you. Start with this talk by Helen Toner, and read "What is 'jaggedness'?" and "Why might AI keep being jagged?". Look for why some tasks give a clear training signal and others don't, and what else she thinks separates the strong areas from the weak ones.

- [Taking Jaggedness Seriously (Helen Toner, Rising Tide)](https://helentoner.substack.com/p/taking-jaggedness-seriously)

Making things up is the failure people cite most often. In this short piece by OpenAI researchers, notice how the comparison with a multiple-choice exam explains guessing, and which kinds of fact it says can't be learned from patterns at all.

- [Why language models hallucinate (OpenAI)](https://openai.com/index/why-language-models-hallucinate/)

Some failures come from what a model is given to work with rather than from how capable it is. If you've wondered why a model that writes working code can miscount the letters in a word, read this post from "Example 4: LLMs" up to "Wrapping Up". Notice what the model sees compared with what you see.

- Optional: [Seeing Through the Eyes of the Algorithm (LessWrong)](https://www.lesswrong.com/posts/onDd6mJyadDzM9CZC/seeing-through-the-eyes-of-the-algorithm)

The cards below take up explanations these readings only touch on: evolution and Moravec's paradox, errors piling up over long tasks, and learning on the job. The last gives a different account of hallucinations.

- Going further: [Moravec's Paradox (Ege Erdil, Epoch AI)](https://epoch.ai/gradient-updates/moravec-s-paradox): why skills that are old in evolutionary terms, like perception and movement, may be the hardest to automate, and which jobs this picture predicts will be automated first. The middle sections, on the brain's compute, are more technical; read the introduction and "Which tasks will be automated next according to this picture?".
- Going further: [Is there a half-life for the success rates of AI agents? (Toby Ord)](https://www.tobyord.com/writing/half-life): if an agent has the same small chance of failing at every step, its chance of finishing falls off exponentially as tasks get longer. Read the opening summary, and the update at the end, which reports evidence that this simple model doesn't fully hold.
- Going further: [[../Lenses/dwarkesh-patel-why-i-dont-think-agi-is-right-around-the-corner|Why I don't think AGI is right around the corner (Dwarkesh Patel)]]: why a model that does well within one session still can't get better at a job over weeks the way a new employee does (July 2025). Watch the opening, up to where he turns to forecasts about AI agents doing your taxes.
- Going further: [[../Lenses/IABIED - QA - Hallucinations Show Weakness|Don't hallucinations show that modern AIs are weak? (If Anyone Builds It, Everyone Dies)]]: Eliezer Yudkowsky and Nate Soares on hallucination as a model imitating a confident expert, and why fixing hallucinations wouldn't close the gap between what AIs are trained to do and what users want.
