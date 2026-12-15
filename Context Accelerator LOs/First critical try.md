---
id: e6d36e6b-28f4-4d88-8205-cbfb3b42c413
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand the argument that aligning a powerful enough AI has to work the first time it really matters. Once an AI could escape correction, a failed attempt may leave no chance to learn and try again, so for that step we can't count on the trial and error people usually use to solve hard problems. Know what the argument does and doesn't claim, where people who accept it still disagree, and the question it raises about institutions: whether they can tell plans that will work from plans that only look good, without failures to learn from.

Many safety plans count on catching and fixing problems as they appear. This argument helps you ask of any plan which step would have to work without a second chance, and whether anyone could judge in advance that it will.

**What you'll be able to do:**
- When asked, say in two or three sentences what the first-critical-try argument claims: what makes an attempt "critical", and why trial and error can't be relied on for it.
- Given one of the **common misreadings**, or a new claim that makes the same mistake, say in a sentence or two what the argument actually claims instead.
- Given one of the **points of disagreement**, say in a sentence or two what the question is and how different answers to it change how much can be learned by trial and error before the critical attempt. For example, if AI becomes able to escape correction only gradually, there is more time to study systems just below that level.
- Given a short description of a safety plan, say whether it relies on noticing and fixing failures after they happen, and if so, which step would have to work the first time.
- Given one of the **difficulties in judging untested plans**, say how it could affect a company or government deciding whether an alignment plan is good enough, and what might make it less of a problem.
- When asked, say in a sentence or two what the replication crisis was, and why it is used as an example of what can go wrong in a field without hard feedback.

**Common misreadings:**
- "It says we only get one attempt at building AI at all."
- "It says nothing about alignment can be learned before the critical attempt."
- "It assumes today's models are already misaligned."
- "It predicts that the critical attempt will fail."

**Points of disagreement:**
- how suddenly AI becomes capable enough to escape correction: in a jump, or gradually, with time to study systems just below that level
- how much of what is learned from weaker systems will still hold for the first one that could escape correction
- whether a failed attempt would be caught before it became catastrophic, through warning signs or through safeguards that don't rely on the AI being aligned, such as monitoring and limits on what it can do

**Difficulties in judging untested plans:**
- in fields such as aviation, many safety rules were written after accidents showed what was needed
- without failures to settle them, disagreements between experts can last indefinitely
- pressure to publish, ship or reassure can reward plans that look convincing over plans that work

%% Not covered here: why aligning advanced AI is hard in the first place ([[Case for alignment difficulty]]); whether methods tested on today's models will hold for much stronger ones (Will safety methods scale?); how fast AI goes from human level to far beyond ([[Takeoff speed debate]]). %%

%% Why this node, and why these parts: We're including this node because "we may not get a second try" is one of the main reasons people think alignment is harder than ordinary engineering problems, and Steven's original note asked for exactly this: the label, its misreadings, the basic disagreements, and what it means for relying on trial and error. The argument is accepted by people who disagree on much else (Christiano agrees with it while rejecting the stronger claim that nothing can be learned beforehand), so the misreadings list does most of the work of stating it precisely; each misreading is one that both Yudkowsky and Christiano would call a mistake. The points of disagreement are the questions that decide how much trial and error is still available before the critical attempt; we kept them to pace, transfer and catching failures, and left AI helping with alignment research to the Alignment difficulty debate, where it is a crux. The institutional side came from merging Civilizational adequacy into this node; Christiano himself says the gap between "right on the first critical try" and "can't learn anything beforehand" matters far more for the institutional problem than for the scientific one. The plan ability is the practical payoff: spotting which step of a plan has no second chance. The replication crisis is the scope note's example and gets one ability, not a list. We left out analogies such as space probes and nuclear reactors, which would add questions without adding much, and the detail of whether methods transfer, which belongs to Will safety methods scale? %%

## Self-check
How well could you explain the "first critical try" argument for AI alignment, and where people who accept it disagree?
- I could explain it to a skeptic and correct the usual misreadings, and I've used it to judge which steps of real safety plans get no second chance. → mastered
- I know what it claims, but I couldn't say where people disagree or what it means for judging plans. → check
- I've heard the phrase, but I couldn't say exactly what it claims. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
Most hard problems are solved by trial and error. The first-critical-try argument is about a step in building AI where that may not work. Start with Eliezer Yudkowsky, who coined the phrase, and Nate Soares. Read it all, footnotes included, and notice what they think tests on weaker AI can and can't show.

- [[../Lenses/IABIED - QA - Before and After|A Closer Look at Before and After (If Anyone Builds It, Everyone Dies)]]

Paul Christiano gives a different view. Read his Disagreement 1 for where he stands on the argument itself, then skim 3, 9, 10 and 16, on how much can be learned before the critical attempt.

- [[../Lenses/paulfchristiano-where-i-agree-and-disagree-with-eliezer|Where I Agree and Disagree with Eliezer (AI Alignment Forum)]]

Some safety plans count on catching a misbehaving AI before it causes a catastrophe. To see one such plan, read the opening of this post by Ryan Greenblatt and Buck Shlegeris, up to "What's 'catching'?".

- Optional: [[../Lenses/shlegeris-catching-ais-red-handed|Catching AIs Red-Handed (LessWrong)]]

The argument also raises a question for institutions: how to judge plans without failures to learn from. If the replication crisis in psychology is new to you, read this textbook section, up to "Key Takeaways".

- Optional: [From the "Replicability Crisis" to Open Science Practices (Research Methods in Psychology)](https://opentextbc.ca/researchmethods/chapter/from-the-replicability-crisis-to-open-science-practices/)

The cards go back to where the phrase comes from, and to ways trial and error can fail before the critical attempt.

- Going further: [[../Lenses/AFSRA - AGI Ruin, A List of Lethalities|AGI Ruin: A List of Lethalities (Eliezer Yudkowsky)]]: the 2022 list that introduced the phrase "first critical try". Read point -1 in the Preamble, point 3 in Section A, and "Section B.1: The distributional leap" (points 10 to 15).
- Going further: [Worlds Where Iterative Design Fails (AI Alignment Forum)](https://www.alignmentforum.org/posts/xFotXGEotcKouifky/worlds-where-iterative-design-fails): John Wentworth on how trial and error can break down for AI well before any critical attempt. Read the introduction and "Basics: Hiding Problems".
