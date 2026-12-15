---
id: 9b7fcf63-57a4-4934-a978-5dbb113bfb7e
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Know the range of views on how hard it will be to give advanced AI the goals we intend. Some people expect today's methods to carry over with modest changes; others think success needs fundamental advances we don't yet have. Understand the few questions these views turn on, and how people on each side read the same evidence from today's models.

How hard alignment is drives much of the disagreement about how likely catastrophe is and what to do about it. Knowing where someone stands on it, and why, helps you see what their proposals assume, and judge how much a new finding about AI behavior should change your own view.

**What you'll be able to do:**
- Given one of the **views on difficulty**, or a remark that alludes to one, say in a sentence or two what it holds and the main reasons its holders give.
- Given one of the **cruxes**, say in a sentence what question it asks, and which answer tends to go with expecting alignment to be easier and which with expecting it to be harder.
- Given a short statement of someone's view on how hard alignment is, say which of the **cruxes** it depends on and what answer it assumes to each.
- Given one of the **kinds of evidence people cite**, say which of the **cruxes** it bears on, and how someone who expects alignment to be easier and someone who expects it to be harder might each read it. For example, people who expect it to be easier often read today's well-behaved chatbots as a sign that training gives models the goals it aims at; people who expect it to be harder often reply that good behavior from today's systems says little about much more capable ones.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Views on difficulty:**
- that alignment is likely to be easy: models largely learn what we train them to do, so today's methods, or modest extensions of them, will probably work for advanced AI
- that alignment is hard but tractable: it can be solved with serious effort, such as better ways to oversee and understand models and learning from weaker systems before stronger ones, but could fail if rushed
- that alignment is very hard: today's methods won't carry over to much more capable systems, and without fundamental advances misalignment is the likely outcome

**Cruxes:**
- whether training a model to behave well also gives it the goals that behavior suggests, including in situations unlike its training
- whether we get to learn by trial and error: whether serious failures show up in systems weak enough to study and fix before a failure would be catastrophic
- whether we can check that a model is aligned, by testing its behavior or by inspecting its internals
- whether advanced AI will be a strongly goal-directed optimizer, as the classic arguments assume, or stay more like today's models
- whether AI systems can safely do much of the alignment work themselves
- how close to exactly right a model's goals need to be: whether goals that are roughly right, or a willingness to be corrected, would be enough

**Kinds of evidence people cite:**
- today's chatbots mostly following their developers' rules and intentions across very large numbers of conversations
- models that can discuss and apply human values in detail
- reward hacking during the training of frontier models
- models deceiving their developers or resisting oversight or shutdown in constructed tests (alignment faking, scheming, shutdown resistance)
- emergent misalignment: narrow training that makes a model's behavior broadly worse
- progress in reading what models represent internally (interpretability)

**Common confusions:**
- "Today's chatbots behave well, so alignment is solved."
- "People who think alignment is very hard think it can't be solved at all."
- "If alignment turns out to be easy, AI poses little risk."

%% Not covered here: the case that alignment is hard, set out in full ([[Case for alignment difficulty]]); how the classic arguments apply to systems trained like today's ([[Classic arguments and LLMs]]); the findings themselves (Misalignment in current models, Aligned behavior so far); the camps and strategies that follow from different answers ([[Schools of thought]]). %%

%% Why this node, and why these parts: We're including this node because Schools of thought names alignment difficulty as one of the main cruxes behind the spread in risk estimates, and people's view of it shapes which strategies they back, yet newcomers often hear only one end of the range. The three views are a coarse version of the easy-to-very-hard spectrum people actually use (Anthropic's optimistic, intermediate and pessimistic scenarios; Olah's difficulty scale), described in terms their holders would accept. The cruxes are the questions the debate actually turns on; we kept them to separate questions, so that one answer can't count for two, and left the sharp left turn and value fragility to their own nodes, appearing here only inside the first and last crux. The evidence list is there because both sides point at the same findings and read them differently; learners need to know which findings are in play and what they bear on, not the findings in detail, which belong to Module 4. We left out how strategy follows from each view (Schools of thought covers the camps), and the question of how much time and care developers will take, which bears on whether alignment succeeds but isn't about how hard it is. %%

## Self-check
When people disagree about how hard alignment will be, how well can you say what the disagreement turns on?
- I could make each main view's case to someone who holds another, and say how each side would read a new finding about today's models. → mastered
- I know the main views, but not what they split on or how they read the evidence. → check
- I know people disagree, but I couldn't say what the main views hold. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
People who study alignment closely disagree about how hard it will be, often while agreeing about what today's models do. The three core readings come from different points on that range. Start with the case that it will be easy, from Nora Belrose and Quintin Pope (2023). They argue that we can read and change everything inside a neural network, that values are common in training data and simple enough for models to learn early, and that each generation of AI can help control the next. By "control" they mean steering AI in general, not the research field called AI control.

- [[../Lenses/optimism-ai-is-easy-to-control|AI is easy to control (AI Optimism)]]

Evan Hubinger, an alignment researcher at Anthropic, thinks most current models are pretty well aligned, yet expects the hard part to be still ahead. He argues that the problems met so far are the easy versions: the misaligned behavior found in tests was easy to spot, nobody yet has to oversee a model smarter than they are, and models aren't yet trained much on long-horizon tasks in the real world. Read up to "What should we be doing?".

- [Alignment remains a hard, unsolved problem (AI Alignment Forum)](https://www.alignmentforum.org/posts/epjuxGnSPof3GnMSL/alignment-remains-a-hard-unsolved-problem)

Eliezer Yudkowsky and Nate Soares reply to the claim that today's chatbots show alignment is working. They argue that what a model says about its values isn't what it prefers, that its behavior is inconsistent across contexts, and that nobody can yet look inside a model to check. The piece comes from the online resources for their book, so it sometimes refers to the book's chapters.

- [[../Lenses/IABIED - QA - Claude Shows Alignment|Doesn't the Claude chatbot show signs of being aligned? (If Anyone Builds It, Everyone Dies)]]

If it's hard to see how careful people end up so far apart, read Steven Byrnes's short, openly caricatured account of both ends. He argues that each side is right about what it studies, and reconciles them with his own view that LLMs won't scale to superintelligence.

- Optional: [[../Lenses/byrnes-sympathy-for-both-sides-of-the-egregious-misalignment-debate|Sympathy for both sides of the egregious misalignment debate (LessWrong)]]

The cards below map the range in more detail and follow one long-running debate point by point.

- Going further: [[../Lenses/paulfchristiano-where-i-agree-and-disagree-with-eliezer|Where I Agree and Disagree with Eliezer (AI Alignment Forum)]]: Paul Christiano lists where he parts from Yudkowsky. Disagreements 1, 7, 11 and 19 cover learning from trial and error, AI speeding up alignment research, how little we know about the difficulty, and whether checking AI work is easier than doing it.
- Going further: [[../Lenses/anthropic-core-views-on-ai-safety-when-why-what-and-how|Core Views on AI Safety (Anthropic)]]: read only "Taking a portfolio approach to AI safety", which splits the range into optimistic, intermediate and pessimistic scenarios and says what Anthropic would do in each. Its pessimistic scenario, in which alignment is essentially unsolvable, goes further than the very-hard view in the list above.
- Going further: [Ten Levels of AI Alignment Difficulty (LessWrong)](https://www.lesswrong.com/posts/EjgfreeibTXRx9Ham/ten-levels-of-ai-alignment-difficulty): Sammy Martin turns Chris Olah's easy-to-impossible scale into ten levels, each named by the technique that would be enough, from alignment by default to a new paradigm beyond deep learning, and then impossible. Read from the start through the table in "The Scale".
