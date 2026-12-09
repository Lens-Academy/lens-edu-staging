---
id: 96086c37-2337-4f69-be49-9d9b79ad23ad
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Know the senses in which people use "alignment", and be able to tell which one a speaker means. The senses differ in whether they ask what an AI is trying to do or what its actions lead to, whether they concern today's products or much more capable systems, and whether the AI serves its operator or humanity's values. Understand one subtlety: an AI can try to do what its operator wants and still pursue something they don't want, because it has misjudged their wishes.

One person can say alignment is going well while another says it has barely started, each meaning something different. Telling the senses apart lets you judge what a claim of progress shows, and keeps an argument about substance from turning into one about a word.

**What you'll be able to do:**
- Given one of the **pairs of senses**, say in a sentence what each sense asks of an AI system, and how the two differ.
- Given a remark or claim about alignment, say which sense the speaker most likely means, and what in the remark points to it.
- Given a description of what an AI system did and why, say whether it counts as aligned in each sense of one of the **pairs of senses**, and give the reason in a sentence.
- Given one of the **claims about alignment**, or a new one, say which sense or senses it relies on, and whether it still holds under the other sense of the pair.
- When asked, give an example of an AI that is intent-aligned but pursues a goal its operator doesn't want, and say why it still counts as intent-aligned.

**Pairs of senses:**
- intent alignment vs. impact alignment
- product alignment vs. superintelligence alignment
- narrow alignment (with an operator's wishes) vs. broad alignment (with human values)

**Claims about alignment:**
- "Today's models are well aligned, so alignment is largely solved."
- "The AI caused harm, so it can't have been aligned."
- "An aligned AI would refuse a harmful request from its operator."
- "An intent-aligned AI only ever does what its operator actually wants."
- "Alignment just means getting AI to follow instructions."

%% Not covered here: alignment vs. capability ([[AI alignment]]); whose goals and what kind of target ([[Alignment to whom]]); how alignment differs from safety, ethics and responsible AI ([[AI safety terminology]]). %%

%% Why this node, and why these parts: We're including this node because "alignment" is used in several senses that people rarely flag, and a lot of disagreement (is alignment going well? did that model fail at alignment?) turns out to be people using different senses. The three pairs are the ones the scope note names and the ones that do most of the talking-past: intent vs. impact (motive vs. outcome), product vs. superintelligence (today's assistants vs. systems far beyond us; plex's 2026 post made this a live distinction), narrow vs. broad (one operator vs. human values). Identifying the sense in a remark is the practical skill the node is for, so it gets its own ability and the claims list gives it material; the claims are phrased so that each is true in one sense and doubtful in another, rather than labelled confusions. The intent-alignment subtlety gets its own ability because the scope note flags it and it's the easiest point to get wrong. We left out inner vs. outer alignment and other technical vocabulary (Module 3), and the question of whose values, which is Alignment to whom. %%

## Self-check
When someone calls an AI "aligned", or says alignment is going well, how well can you tell what they mean?
- Easily: I could name the main senses, say which one a claim relies on, and sort out an argument that turns on the difference. → mastered
- I know the word has several senses, but I'd struggle to say which one a claim relies on. → check
- I know the basic meaning, but I've used the word as if it had only one. → prime
- I'm not sure what alignment means. → learn

## Requires

## Helpful first

## Lenses
People use "alignment" in several senses, and rarely say which one they mean. Start with the opening of the alignment chapter of Richard Ngo's AGI Safety from First Principles, up to "Outer and inner misalignment: the standard picture". Look for how it separates narrow from ambitious definitions, and what changes when alignment is defined by what an AI is trying to do rather than by what happens.

- [AGI safety from first principles: Alignment (Alignment Forum)](https://www.alignmentforum.org/posts/PvA2gFMAaHCHfMXrw/agi-safety-from-first-principles-alignment)

In the next lens, plex argues that the word has drifted from its original meaning, aligning minds far smarter than us, toward getting today's products to do roughly what users ask. Notice what would count as progress under each sense. The claim that the field has drifted toward the easier sense is contested.

- [[../Lenses/plex-product-alignment-is-not-superintelligence-alignment-and-we-need-the-latter-to-survive|Product Alignment is not Superintelligence Alignment (LessWrong)]]

An AI can try to do what its operator wants and still get it wrong. If you don't remember Paul Christiano's apples-and-oranges example, reread "Analogy" and the first two points under "Clarifications".

- Optional: [[../Lenses/christiano-clarifying-ai-alignment|Clarifying "AI alignment"]]

Telling these senses apart is mostly a matter of practice. The cards below show the word in use, and argue that it names more problems than these pairs.

- Going further: [[../Lenses/evhub-alignment-remains-a-hard-unsolved-problem|Alignment Remains a Hard, Unsolved Problem]]: Anthropic's Evan Hubinger finds current models "pretty well aligned" but remains worried about aligning future, smarter systems; plex's post is partly a reply to it. Read the opening and "What makes alignment hard?" through "Outer alignment".
- Going further: [[../Lenses/peligrietzer-the-problem-with-the-word-alignment|The Problem With the Word 'Alignment' (AI Objectives Institute)]]: six different problems that each get called "the alignment problem", and why treating them as one causes miscommunication. Read up to the paragraph that introduces the "Berkeley Model of Alignment".
