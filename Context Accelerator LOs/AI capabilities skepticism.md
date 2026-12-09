---
id: c4ff5102-e01b-4365-a59f-e8f746f6adf2
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand the main reasons some people give for thinking current AI is overhyped, such as "it just predicts the next token" or "it's a bubble", put the way their holders would put them. Know what is fair in each, where the common versions go too far, and how much each would weaken the case for concern about future AI if it were true.

Many people's first answer to talk of AI risk is that the technology is overhyped, and some of their points are good ones. If you can separate the fair point from the overreach, and see which points would leave the risk picture unchanged even if true, you can take such replies seriously without either waving them away or being thrown by them.

**What you'll be able to do:**
- Given one of the **skeptical views**, or a remark that alludes to it, say in a sentence or two what it claims, in terms its holders would accept.
- Given one of the **skeptical views**, say what is fair in it and where common versions go too far.
- Given one of the **skeptical views**, say whether, if it were right, it would weaken the case for concern about risks from future AI, and why.
- Given one of the **common confusions**, or a new remark that makes the same mistake, say in a sentence or two what is wrong with it.

**Skeptical views:**
- that AI "just" predicts the next token
- that models don't understand what they say (the "stochastic parrots" critique)
- that models match patterns from their training data rather than reason
- that models are too unreliable to trust with real work
- that benchmark scores overstate real-world ability
- that companies overstate what their models can do
- that AI is an investment bubble
- that language models are a dead end on the way to general intelligence

**Common confusions:**
- "It was only trained to predict the next token, so it can't really be capable."
- "It got this simple thing wrong, so it can't really be capable."
- "The companies are hyping it, so the abilities must be fake."
- "It's a bubble, so the technology won't matter."
- "If it doesn't really understand anything, it can't be dangerous."

%% Not covered here: why abilities are uneven and how hallucinations have changed ([[Jagged capabilities]]); whether future AI will be built mainly from language models ([[Beyond LLMs]]); the claim that talk of AI risk is itself company hype (AI risk as hype). %%

%% Why this node, and why these parts: We're including this node because "it's all hype" is one of the most common first responses to AI risk, from the public, journalists, policymakers and some researchers, and learners need to answer it fairly rather than dismiss it. The skeptical views are the ones people actually hear, each named as its holders would name it, because several have real substance (benchmarks do overstate usefulness, companies do hype, a bubble is possible). The ability on whether each view would bear on risk is the core of the node: most of these views are about current AI or the market, while the risk case is about future systems, so separating "is today's AI overhyped?" from "could future AI be dangerous?" is the main thing learners should take away; some views (a dead end, if true) would mainly push timelines out rather than remove the risk. The confusions are there because they are inferences people on all sides would call mistakes, and they come up constantly. We left out uneven abilities and hallucinations (Jagged capabilities), the normal-technology view (AI as normal technology), whether scaling has stalled (Scaling laws), how pretraining works (Pretraining), and the claim that risk talk is itself marketing (AI risk as hype). %%

## Self-check
How well do you know the common arguments that current AI is overhyped?
- I could discuss any of them with someone who holds it: grant what's fair, show where it goes too far, and say what it would mean for AI risk. → mastered
- I know the main ones and what they claim, but I'd struggle to say what's fair in each or how they bear on risk. → check
- I've heard a few, but I couldn't say what each one claims. → prime
- I haven't paid much attention to them. → learn

## Requires

## Helpful first

## Lenses
The Level 1 reading on the three AI pills was blunt about people who dismiss AI. This node looks more closely at what they say. Start with this essay by tech journalist Casey Newton, written in late 2024. He sorts skeptics into two camps, "AI is fake and sucks" and "AI is real and dangerous". Notice which question each camp is answering.

- [The phony comforts of AI skepticism (Platformer)](https://platformer.news/ai-skeptics-gary-marcus-curve-conference)

Within days, Gary Marcus, a cognitive scientist and leading critic of language models, replied. Notice which parts of Newton's description he rejects, what he still claims about language models, and what he says about whether AI could be dangerous.

- [Hard-forked! Casey Newton's distorted portrait of Gary Marcus and AI skepticism (Gary Marcus)](https://garymarcus.substack.com/p/hard-forked-casey-newtons-distorted)

If you haven't met the argument that "it just predicts the next token" puts no limit on what a model can do, watch this short video. Look for the difference Robert Miles draws between the task and the system doing it.

- Optional: [[../Lenses/robert-miles-ai-safety-just-predicting-tokens|Just Predicting Tokens (Robert Miles)]]

Several of the other views have debates of their own. The cards below take up four: next-token prediction and understanding, reasoning versus pattern matching, benchmarks, and the bubble.

- Going further: [When "technically true" becomes "actually misleading" (The Argument)](https://www.theargumentmag.com/p/when-technically-true-becomes-actually): Kelsey Piper argues that calling chatbots next-word guessers or stochastic parrots fit early base models but misleads about today's assistants, which instruction tuning and reinforcement learning shape. She grants that they are not the same kind of entity as people.
- Going further: [Is AI Reasoning Right for the Wrong Reasons? (Quanta)](https://quantamagazine.org/is-ai-reasoning-right-for-the-wrong-reasons-20260731): researchers including Melanie Mitchell, Subbarao Kambhampati and OpenAI's Sébastien Bubeck disagree about whether reasoning models reason or lean on learned patterns, with Apple's "Illusion of Thinking" paper among the evidence. The essay concludes that the results are real but the models' written reasoning says little about how they get them.
- Going further: [[../Lenses/metr-measuring-the-impact-of-early-2025-ai-on-experienced-open-source-developer-productivity|Measuring the Impact of Early-2025 AI on Developer Productivity (METR)]]: in a 2025 trial, experienced developers took longer with AI tools while believing they were faster, and METR discusses why benchmark scores and real-world use can come apart. The page itself says the results are out of date, so read it for the kind of gap, not the figure. Read "Motivation", "Core Result" and "Discussion".
- Going further: [I Tried to Prove AI Was a Bubble (CFA Institute)](https://rpc.cfainstitute.org/blogs/enterprising-investor/2026/i-tried-to-prove-ai-was-a-bubble): an investment analyst tests the bubble view against past manias and finds rising financing risk but no broad bubble, noting that market excesses can coexist with a lasting technology. Read the opening, up to "1. AI Is Not Another Sector Trade", and the sections from "Where I Think AI Is Today" to the end.
