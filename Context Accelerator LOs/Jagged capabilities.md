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

## Tests
#### Question: Open
id:: 6d9edba1-dd82-40f1-b291-46b1c69be977
level:: basic
content:: AI capabilities are often described as "jagged". What does that mean, and what is one reason it happens?
example-answer:: It means the same AI system can be superhuman at some tasks, such as competition maths or coding, while failing at others that look much easier to people, so its ability can't be summed up as one level. One reason is that AI improves fastest where answers can be checked automatically and used to train it, which is true of maths and code but not of many everyday judgment tasks.
assessment-instructions:: Target mental model: Calling AI capabilities jagged means one system's abilities are very uneven: it can match or beat experts at some tasks while failing at others that look much easier to humans, so how hard a task is for people is a poor guide to how hard it is for AI. This happens because AI ability depends on other things, any one of which is a correct reason: how much of the task appears in the training data; whether answers can be checked automatically and used as a training signal; skills that feel effortless to humans, such as perception and movement, having been refined by evolution and being harder to automate than they look (Moravec's paradox); the model taking in its input as tokens rather than letters or a visual scene; or small errors adding up over long tasks.

#### Question: Open
id:: 7d23f188-816d-42a1-b467-b27b4198adda
content:: Language models sometimes give a confident, made-up answer when they don't know. Why can the way models are trained and tested encourage this over saying "I don't know", and what change to how answers are scored would push the other way? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 60: Why: most training and tests score answers only as right or wrong, so "I don't know" earns nothing while a guess is sometimes right, and a model that guesses scores higher on average, like a student guessing on a multiple-choice exam with no penalty for wrong answers. Any wording of "guessing earns more credit on average than admitting uncertainty" counts. Also accept that training text and human raters favour confident, expert-sounding answers over admissions of ignorance.
- 40: The change: score a confident wrong answer worse than "I don't know", or give some credit for admitting uncertainty (any one of: penalise wrong answers; reward saying it's unsure when it is; only reward answers above a confidence threshold). Doesn't count if it says only "train it on more accurate data".

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Tests usually give a point for a right answer and nothing for 'I don't know', so guessing scores better on average, like guessing on a multiple-choice exam. Marking wrong answers down more than abstentions would reward admitting uncertainty instead."

#### Question: Choice
id:: 441d73a4-4928-4c14-80eb-dca40ce1742a
content:: An AI agent carries out a task of 100 steps. At each step it has a 1% chance, independent of the other steps, of making an error that ruins the whole task. Roughly what is its chance of finishing without such an error?
options::
- [x] About 37%
- About 99%
- About 63%
- Almost none
shuffle:: true

#### Question: Open
id:: 63d3c8d8-a187-4dd3-ba6a-1799a08d11f1
content:: Language models that could write working software have miscounted the letter "r" in "strawberry". What about how they take in text explains this kind of mistake, and why does asking the model to first write the word out with a space between each letter often fix it? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 60: The model takes in text as tokens: chunks of characters, often whole words or parts of words, each turned into a number, not individual letters, so it doesn't directly see how many r's the word contains. Doesn't count if it explains the mistake only as the model being bad at counting, careless or unintelligent.
- 40: Spaced out, each letter typically becomes its own token, so the individual letters are now in what the model sees and it can count them. Accept "now it can see the separate letters".

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It reads text as tokens, chunks of words, not letters, so it never sees the separate r's. With spaces, each letter becomes its own token, so it can count them."

#### Question: Open
id:: 964b6878-b114-423b-a2ce-c45707597ca0
content:: Frontier AI systems now solve hard maths problems, yet general-purpose robots still struggle to tidy an unfamiliar, messy kitchen reliably. Give two reasons why tasks that are effortless for people, such as seeing and handling everyday objects, can be harder to automate than tasks that experts find hard. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A first reason, and 50: a second, different reason, from any of these:
    - Evolution: perception and movement were refined over hundreds of millions of years, so humans do them without effort and underrate how complex they are, while abstract reasoning is recent in evolutionary terms and feels hard to us though it may be simpler to automate (Moravec's paradox).
    - Training data: there is vast text, code and maths to learn from, but little recorded data of physical actions and their results.
    - Feedback: a maths answer or proof can be checked automatically and used to train the model, while attempts in the physical world are slow, costly and hard to score.
    - The physical world is varied and unpredictable, so small errors in seeing and moving add up and are hard to recover from.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Seeing and handling objects took evolution hundreds of millions of years to perfect, so they feel effortless to us but are very complex, while abstract maths is recent and only feels hard. Also, there's a huge amount of text and maths to train on and proofs can be checked automatically, but there's little data on physical actions and no quick way to score them."

#### Question: Choice
id:: 70f51ea3-9d73-45d9-ace9-e278dc03a5dc
content:: Code-writing models have often been much better at Python than at rarely used programming languages whose programs are just as easy to test automatically. Which explanation for uneven AI abilities best accounts for this?
options::
- [x] How much of the task appears in the training data
- Whether answers can be checked and used as a training signal
- What is hard for humans differs from what is hard for AI
- How models take in their input, as tokens rather than letters
shuffle:: true

#### Question: Open
id:: 8eccd921-8678-4bc2-8484-1c494a0f9479
content:: A colleague says: "AI keeps improving fastest at tasks like coding and maths, where answers can be checked automatically, so we should expect it to keep pulling ahead there faster than at tasks like giving policy advice." How far is that right, and why? And why does it matter for AI risk which tasks improve fastest? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: Says it is right or mostly right, with the reason: an answer that can be checked automatically gives a cheap, reliable signal that can be used to train the model at huge scale (for example through reinforcement learning), so checkable tasks get far more effective training, while whether policy advice was good is slow and hard to judge. Qualifications (skills can carry over to harder-to-check tasks; developers find ways to score them, such as rubrics or AI graders) are fine but not needed. Doesn't count if it says the claim is wrong, or explains the gains only by computers being "logical".
- 40: Why it matters: coding (and maths) are central to building AI, so fast progress there can speed up AI research itself; or dangerous abilities whose results can be checked, such as finding software vulnerabilities, may grow fast too. Either route counts.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Mostly right: when answers can be checked automatically, the checks can be used to train the model on huge numbers of attempts, which isn't possible when good advice is hard to recognise. It matters because coding is much of the work of building AI, so AI could speed up its own development."

#### Question: Choice
id:: a2d39624-9ee1-4780-8b47-cfb02ee6928c
content:: As of December 2026, at which of these did frontier AI systems do clearly worse than skilled humans?
options::
- [x] Judgment tasks without quick, clear feedback
- New visual puzzles built to be hard for AI
- Proofs of competition-level maths problems
- Well-specified coding tasks of about an hour
shuffle:: true

#### Question: Open
id:: 8a69c1d7-61aa-4e18-8bee-239268b3a0bc
content:: A frontier AI system that performs at gold-medal level at the International Mathematical Olympiad is put in charge of an office's routine purchasing for several weeks, with nobody checking its work. Give two reasons to expect it to be less reliable at the purchasing job than its maths results suggest, even though the job looks easier. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A first reason, and 50: a second, different reason, from any of these:
    - Over weeks the job takes many steps, small errors add up, and with nobody checking they aren't caught.
    - Maths answers can be checked automatically and used to train the model, which is a large part of why it is strong there; purchasing decisions give no quick, clear feedback on whether they were right.
    - This office's suppliers, systems and preferences appear little or not at all in its training data.
    - It doesn't learn from experience on the job over the weeks, as a new employee would.
    - The job needs judgment calls (which supplier, whether to query an odd invoice), a weak spot for AI.
    Doesn't count if it says AI can't do everyday tasks at all.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Over several weeks it takes thousands of steps, and small errors add up with nobody catching them. And maths answers can be checked automatically, which is how it was trained to be good at them, while purchasing decisions don't give quick, clear feedback."

#### Question: Open
id:: 458df3f8-210f-4141-8420-43b38155a147
content:: A company uses a frontier AI agent as an assistant on one of its teams for three months. As of December 2026, how would the agent typically differ from a capable new human hire by the end of that time, and why? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: The human will have got better at this particular job through experience (learning the company's ways, people and preferences, and from what went wrong), while the agent doesn't learn from experience on the job in that way: its underlying model isn't updated by its work, so it improves only through what is written into its instructions, notes or memory, or through a new model version, which helps only partly. Accept an answer that mentions memory features if it says they don't match how a person learns. Doesn't count if it says the agent will have learned from its months of work the way a person does.

As of December 2026, learning from experience on the job over weeks or months (continual learning) is widely regarded as one of the main remaining weaknesses of frontier AI systems.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The new hire will have learned the company's quirks and got better at the job; the agent mostly won't have, because its model doesn't learn from its work, only from whatever notes or instructions it's given."

#### Question: Open
id:: d652cf52-c98e-4f79-87ab-f1c9492bf01d
content:: A manager says their team won't use AI for any serious work because "it still makes things up". As of December 2026, how far is that a good reason? In your answer, name two kinds of question on which frontier models are most likely to make things up. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Partly: frontier models make things up less often than earlier models did but haven't stopped, so their output needs checking where errors matter; that calls for checking sources and output, not refusing to use AI, so "no use for serious work" doesn't follow. Also accept that work whose output can be checked (code with tests, references that can be looked up) suits AI despite hallucinations. Doesn't count if it says hallucinations are solved or no longer worth checking for, or that the manager is simply right.
- 50: Two kinds of question, 25 each, from: obscure or little-known facts (minor people, small organisations, rare events); citations, references, quotes or links; questions with a false premise (asking about something that doesn't exist); precise details such as dates, figures or names; recent events, when the model has no search.

As of December 2026, hallucinations are less common in frontier models than in earlier ones, but measured rates vary enormously by test and remain high on hard questions about obscure facts.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Only partly: frontier models make things up less than they used to but still do, so serious work needs checking rather than avoiding AI altogether. They're most likely to invent details about obscure people or facts, and citations."

#### Question: Choice
id:: 9ec33b5c-075d-4e2a-9ac2-4ff66cb5a245
content:: In a September 2025 test of reading the time from pictures of analogue clocks (ClockBench), the best AI model was right about 13% of the time, against about 90% for people. By December 2026, roughly what did the best model score on the same test?
options::
- [x] About 88%
- About 15%
- About 35%
- About 60%
shuffle:: true
