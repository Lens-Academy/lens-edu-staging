---
id: 4e3106f5-2efb-405f-9d83-cc83a1cf61bf
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand the proposals to make AI safe by limiting it rather than by giving it the right goals: cutting it off from the world, letting it only answer questions, giving it no goals of its own, or making it short-sighted or content with "good enough". Know the main arguments that such limits won't hold against a superintelligence, and how AI control takes up the idea for less capable systems.

The idea keeps coming back, from "just keep it in a box" to recent designs for AI with no goals. Knowing the standard objections lets you ask of any new proposal what would stop a capable system, or the people using it, from getting round the limit, and whether the limit has to hold indefinitely or only for a while.

**What you'll be able to do:**
- When asked, say in two or three sentences how restricting an AI differs from aligning it, and why the approach appeals: it doesn't depend on first solving the problem of giving an AI the right goals. Some writers put this as controlling what an AI can do rather than what it wants.
- Given one of the **ways to restrict AI**, or a proposal that uses one, say in a sentence or two what it limits and how that is meant to make the AI safer.
- Given one of the **objections to restricting AI**, or a remark that alludes to one, say in a sentence or two what it claims, and give one reply that supporters of restriction make.
- Given one of the **ways to restrict AI**, or a new proposal of the same kind, say which of the **objections to restricting AI** bear on it most, and what would have to hold for the limit to keep the AI safe as it grows more capable. For example, a model with no internet access stays contained only if nothing it writes leads the people reading it to give it more access.
- When asked, say in two or three sentences how AI control takes up the idea of restricting AI, how it differs from the older proposals, and why its proponents think it can be useful even though they don't expect it to work against superintelligence.

**Ways to restrict AI:**
- boxing: cutting the AI off from the outside world, so it can affect things only through a narrow channel that people watch
- question-answering oracles: letting the AI only answer questions, leaving people to decide what to do with the answers
- giving the AI no goals of its own: tool AI, and Yoshua Bengio's "Scientist AI" (2025), built to explain and predict rather than act, as a recent version
- myopia: making the AI care only about the immediate result of what it does now, not about longer-term consequences
- satisficing and mild optimization: having the AI aim for an outcome that is good enough, or choose among good-enough options, rather than push for the very best
- low impact: penalising the AI for side effects, so it changes no more of the world than its task needs

**Objections to restricting AI:**
- a capable enough system finds flaws in its restrictions, or persuades the people guarding it to loosen them
- an oracle's answers are actions: people act on what it says, so a system that chooses its answers can steer the world through them
- competition: a restricted AI is less useful than an unrestricted one, so developers have reasons to loosen the limits, and those who keep them can be outpaced by those who don't
- limits built into what an AI wants, such as myopia or satisficing, are hard to check from outside, and may not survive the AI changing itself or building successors

%% Not covered here: whether AI development is heading towards agents, and the case for tool AI ([[Will AI be agentic?]]); control protocols and how they are tested ([[AI control]]); an AI accepting correction or shutdown ([[Corrigibility]]). %%

%% Why this node, and why these parts: "Just keep it in a box" or "just have it answer questions" is one of the first replies people give to AI risk, and the idea keeps returning in new forms (tool AI, Scientist AI, and AI control, which is the same family aimed at weaker systems). The node gives the family as a whole, the standard objections, and where control fits, so learners can place a new proposal and ask what would have to hold for it. The ways list is the scope note's six methods, each named by what it limits (contact with the world, outputs, goals, time horizon, strength of optimization, side effects) so the items don't overlap: tool AI and Scientist AI share one item because both remove goals, while oracles restrict what the AI outputs. Low impact (impact measures) is not in the scope note; we added it after checking the list for missing items, since it is the best-known member of the family not otherwise named. The objections are the scope note's three (escape or persuasion, answers as actions, competition) plus one we added because myopia and satisficing would otherwise have no objection that bears on them: limits on what an AI wants are hard to verify and may not last (Armstrong's point that satisficers want to become maximizers). Every objection is paired with a reply in the abilities so the node doesn't read as settling the question; the replies (layered safeguards, limits that only need to hold for a while, using a goal-free system as a check on agents) are left to readings and questions. AI control gets one ability, not a list, because its own node teaches the techniques. We left out a common-confusions list (Will AI be agentic? already has the tool-AI confusions), the AI-box experiment as a story (an example in readings, not a list item), stunting, tripwires and kill switches from Bostrom's list (below the inclusion bar here, or covered by AI control and Corrigibility), and the formal details of quantilizers and impact measures. %%

## Self-check
How well could you explain the proposals to keep AI safe by limiting it instead of aligning it, and whether those limits would hold?
- I could explain the main proposals and objections to a skeptic, and quickly see which objections a new proposal answers and which it leaves open. → mastered
- I know some of the proposals, such as boxing or oracles, but not the arguments over whether they would hold. → check
- I've heard ideas like "just keep it in a box", but I haven't looked at the arguments about them. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
"Just keep it in a box" is one of the oldest replies to AI risk. Start with Eliezer Yudkowsky and Nate Soares, in a Q&A from the online resources for their 2025 book. Read it for the standard objections to boxing; most of them apply to the other ways in the list above too.

- [[../Lenses/IABIED - QA - Keep AI in a Box|Can developers just keep the AI in a box? (If Anyone Builds It, Everyone Dies)]]

Next, the other side. Alignment researcher Steven Byrnes argues for AI that only answers questions, and replies to the competition objection. He wrote it in 2019 and has since added a note that it no longer reflects his thinking, but his replies are still ones people make.

- [In defense of Oracle ("Tool") AI research (Steven Byrnes, LessWrong)](https://www.lesswrong.com/posts/AKtn6reGFm5NBCgnd/in-defense-of-oracle-tool-ai-research)

If satisficing is new to you, Robert Miles explains it and a problem with it. Watch from 6:44 ("It seems like whatever we try to maximize") to 9:31 ("we'll talk about some of those in the next video").

- Optional: [AI That Doesn't Try Too Hard: Maximizers and Satisficers (Robert Miles, YouTube)](https://www.youtube.com/watch?v=Ao4jwLwT36M)

Last, AI control. Ryan Greenblatt and Buck Shlegeris of Redwood Research make the case for it. Read the opening, up to the heading "The control property", and notice how they set it apart from earlier proposals and which AIs they expect it to work for.

- [[../Lenses/shlegeris-the-case-for-ensuring-that-powerful-ais-are-controlled|The case for ensuring that powerful AIs are controlled (Redwood Research)]]

The cards take three of the ways further, and add a recent design for AI without goals of its own.

- Going further: [[../Lenses/U2 - The Parable of Predict-O-Matic|The Parable of Predict-O-Matic (Abram Demski, Alignment Forum)]]: a 2019 story about a machine built only to make predictions, in a world that acts on them. Read parts 1 and 2.
- Going further: [MONA: Managed Myopia with Approval Feedback (Google DeepMind, Alignment Forum)](https://www.alignmentforum.org/posts/zWySWKuXnhMDhgwc3/mona-managed-myopia-with-approval-feedback-2): Sebastian Farquhar, David Lindner and Rohin Shah's January 2025 post on a way of training AI agents not to plan for the long term. Read up to "Experimental evidence".
- Going further: [[../Lenses/lesswrong-low-impact|Low impact (LessWrong wiki)]]: the idea of an AI that avoids large side effects of any kind, rather than a list of bad ones. Read the opening, up to "Introduction: Formalizing low impact seems nontrivial".
- Going further: [[../Lenses/bengio-safety-from-honesty-in-a-disinterested-ai-predictor|Safety from Honesty in a Disinterested AI Predictor (Yoshua Bengio and others)]]: a technical 2026 paper on Scientist AI, an AI trained to predict rather than to act. Read only the Introduction, up to "Sketch of the Scientist AI".
