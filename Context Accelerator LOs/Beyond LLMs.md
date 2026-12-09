---
id: 6f3432a4-9c3a-4174-8ec6-a21476e5bbe6
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand that the AI systems that matter most for risk may not be built mainly from large language models, and which risk arguments depend on that. Some researchers expect new architectures, more brain-like ways of learning, or far more efficient methods to take over. Steven Byrnes's work on brain-like AGI is one worked example of how the risk picture changes if they do.

Much current safety and governance work assumes future AI will look like today's LLMs. Knowing which parts rest on that assumption helps you judge how robust a plan is, and keeps you from treating "LLMs won't get there" as the end of the risk argument.

**What you'll be able to do:**
- Given one of the **alternative routes**, or a remark that alludes to one, say in a sentence what it is.
- Given one of the **points in the debate**, say in a sentence or two what it claims and whether it supports expecting LLMs to stay the main route.
- Given one of the **route-dependent risk arguments**, say in a sentence or two how it could change if future AI weren't built mainly from LLMs.
- When asked, say in two or three sentences what Steven Byrnes expects brain-like AGI to be like, and why on his view that makes the risk worse rather than better.
- Given the claim that LLMs are a dead end and so AI risk is overblown, or a remark that makes the same move, say in a sentence or two why it doesn't follow.

**Alternative routes:**
- new architectures that replace the transformer
- brain-like AGI: learning algorithms modelled on the human brain's
- AI that learns mainly from its own experience and keeps learning, as in reinforcement learning
- world models: AI that learns by predicting the world, not text
- far more efficient methods that need much less data and compute

**Points in the debate:**
- that LLMs learn mainly by imitating human text, which may cap them near human level
- that humans learn from far less data than LLMs do
- that LLMs stop learning once training ends
- that today's systems already add reinforcement learning, tools and memory to LLMs, so "LLM-based" keeps widening
- that LLM-based AI could itself help invent the next approach

**Route-dependent risk arguments:**
- that AI trained on human text picks up human concepts and values
- that we can read AI reasoning in plain language (chain-of-thought monitoring)
- that frontier AI needs huge amounts of compute, which can be tracked and governed
- that scaling trends give warning before big jumps in capability
- that safety research on today's models will carry over to future AI

%% Not covered here: what LLMs are and how they came to lead ([[Large language models]]); whether "it just predicts the next token" means it can't be capable ([[AI capabilities skepticism]]); whether missing abilities such as continual learning mean AGI is far off ([[Arguments for long timelines]]). %%

%% Why this node, and why these parts: Most of the course, and most safety and governance work, quietly assumes the AI that matters will be an LLM-based system, and a serious minority (Byrnes, LeCun, Sutton among others) think it won't be. Learners should know the assumption is there and what hangs on it, without a technical tour. The alternative routes are named only to recognition level, so learners can follow the conversation. The points in the debate give both sides at the level of intuitions, including the reply that "LLM-based" is a moving target, because the node shouldn't read as endorsing either side. The route-dependent arguments are the heart of the node: they are the places where a different route would change the risk picture or the plan (alignment by imitation, chain-of-thought monitoring, compute governance, warning time, transfer of safety research). Byrnes is the worked example the scope note asks for, and he's useful precisely because he argues a new paradigm would be worse, not safer, which sets up the one clear-cut confusion: that LLMs being a dead end would make AI risk go away. We left out architecture detail, the timelines side of the argument (Arguments for long timelines), and the general misalignment arguments that hold whatever the route (Module 3). %%

## Self-check
How well could you explain why some researchers expect future AI not to be built mainly from LLMs, and what that would change for AI risk?
- I could argue both sides, say which risk arguments would change, and judge how far a given safety plan depends on LLMs. → mastered
- I know some expect a different approach, but I couldn't say which risk arguments it would change. → check
- I've heard that LLMs might not get us to general AI, but I couldn't name the alternatives. → prime
- I've mostly assumed future AI will be bigger LLMs, or never thought about it. → learn

## Requires

## Helpful first

## Lenses
Most safety and governance work quietly assumes that the AI that matters will be built mainly from LLMs. Steven Byrnes, who works on the safety of brain-like AI, expects a different kind of AI instead, and he knows this is a minority view. In this trimmed version of his post, look for what he expects, how little compute he thinks it will need, and what that means for slowing AI down, regulating it and getting warning.

- [[../Lenses/Foom and Doom 1 - Brain in a Box in a Basement|Foom & Doom 1: Brain in a box in a basement (Steven Byrnes)]]

In the next lens, a dialogue, Byrnes explains why he expects such AI to be more dangerous than LLMs, not safer. Notice the contrast he draws between learning by imitating humans and learning by pursuing goals, and the either-or near the end.

- [[../Lenses/byrnes-why-we-should-expect-ruthless-sociopath-asi|Why we should expect ruthless sociopath ASI (Steven Byrnes)]]

Byrnes speaks for one side. Richard Sutton, a pioneer of reinforcement learning, also thinks LLMs are a dead end, for reasons of his own. In the next piece, Dwarkesh Patel sets out Sutton's case and then argues back; notice which of Sutton's points he grants. Read it if you haven't met the reply that imitating human text and learning from experience can work together.

- Optional: [Some thoughts on the Sutton interview (Dwarkesh Patel)](https://www.dwarkesh.com/p/thoughts-on-sutton)

The cards below each take one route-dependent risk argument, or one proposed alternative to LLMs, further.

- Going further: [[../Lenses/byrnes-sympathy-for-both-sides-of-the-egregious-misalignment-debate|Sympathy for both sides of the egregious misalignment debate (Steven Byrnes)]]: a short post on why good alignment results on today's LLMs may say little about superintelligence, if superintelligence comes from a different kind of AI.
- Going further: [[../Lenses/korbak-chain-of-thought-monitorability-a-new-and-fragile-opportunity-for-ai-safety|Chain of Thought Monitorability: A New and Fragile Opportunity for AI Safety]]: researchers from many labs on reading a model's written reasoning, and what could take that chance away. Read the abstract and "Chain of Thought Monitorability May be Fragile"; its last part, "Novel architectures", is about models that could reason without words.
- Going further: ["The Era of Experience" has an unsolved technical alignment problem (LessWrong)](https://www.lesswrong.com/posts/TCGgiJAinGgcMEByt/the-era-of-experience-has-an-unsolved-technical-alignment): Byrnes on David Silver and Richard Sutton's proposal that future AI will learn mainly from its own experience, and why he thinks their plan for steering it would fail. Read the introduction, section 1 and section 2.2.
