---
id: 3cfce38a-c59f-4eaa-99da-0c44ac02e0af
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand the model of a rational agent that many arguments about AI risk use: an agent that ranks outcomes and, when unsure where its actions lead, picks the action with the highest expected utility. Keep its two parts apart: a utility function gives each outcome a number, higher for preferred outcomes; expected utility weights each possible outcome's utility by its probability. A utility function can rank outcomes by many things at once, not just one goal.

Classic arguments about AI risk often reason about what an ideal agent of this kind would do, and critics often reply that real systems aren't like that. Knowing what the model itself says helps you see when a conclusion follows from it and when it rests on extra assumptions, such as what the agent values.

**What you'll be able to do:**
- When asked, say in a sentence or two what a utility function is and what expected utility is, and how the two ideas differ.
- Given a simple choice between options whose outcomes are uncertain, with the agent's utilities and the probabilities, say which option an expected utility maximizer would pick, and why.
- When asked, say why ranking outcomes that are certain needs only the order of their utilities, while choosing between gambles also depends on how far apart the utilities are. For example, whether an agent prefers its second-best outcome for certain to a coin flip between its best and its worst depends on how much better the best is, compared with how much worse the worst is.
- When asked, say how the model represents an agent's final goals (in its utility function) and its instrumental goals (as actions it expects to raise its expected utility, given its beliefs), and why a change in what the agent believes can change what it pursues without any change to its utility function.
- Given a claim about what a utility-maximizing AI would do, say which of the **questions the model leaves open** the claim depends on. For example, the claim that such an AI would turn the world into paperclips depends on what its utility function ranks, not on the model itself.
- Given one of the **uses in safety arguments**, say in a sentence or two what the argument claims and which feature of the model it relies on.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Questions the model leaves open:**
- what the agent values: which features of outcomes its utility function depends on, and how it trades them off against each other
- whether its utility keeps growing with more of what it values, or levels off
- what the agent believes about where its actions lead
- how well the agent can work out which action has the highest expected utility
- whether a real system behaves like the model at all

**Uses in safety arguments:**
- that an agent would pursue subgoals such as gaining resources, because they raise expected utility for almost any utility function
- that an agent would give up anything its utility function doesn't depend on, for even a small gain in what it does depend on
- that an agent whose utility keeps growing with more of something has no point at which it stops pursuing more
- that more capable agents will act more like expected utility maximizers, because an agent with inconsistent preferences can be exploited (coherence arguments)

**Common confusions:**
- "Utility means money, pleasure or usefulness, so maximizing utility means getting as much of that as possible."
- "A utility maximizer pursues a single goal, such as making paperclips."
- "Saying that a system maximizes some utility function tells you a lot about what it will do."

%% Not covered here: expected value as a decision tool for people (Expected value); whether today's AI systems behave like utility maximizers, and how far the classic arguments apply to them ([[Classic arguments and LLMs]]); why the convergent subgoals help with almost any goal ([[Instrumental convergence]]). %%

%% Why this node, and why these parts: Much of the classic case for AI risk (Omohundro, Bostrom, early MIRI) is stated in terms of an expected utility maximizer, and both sides of today's debate about whether it applies to LLMs assume learners know what that model is; without it, "it's a utility maximizer" either sounds like a technical proof of danger or like obvious nonsense. The scope note asks to keep utility functions and expected utility distinct, so the definitions, a simple worked choice and the order-vs-gaps point carry that; the gaps point is also why risk attitudes live inside the utility function, which clears up the money confusion. The final/instrumental ability ties the model to Terminal and instrumental goals, which is how the model shows up in the instrumental convergence argument. "Questions the model leaves open" is the core of the node's usefulness: it lets learners separate what follows from the model from what depends on the utility function, the agent's beliefs or whether a system fits the model, so the list is written as open questions rather than objections. "Uses in safety arguments" names the four places the model does work in risk arguments, each at the level of the claim; coherence arguments get one item, as the scope note allows, and objections to them are left to readings and Classic arguments and LLMs. The confusions are ones proponents and critics would both call mistakes; the third is the "any behaviour fits some utility function" point (Shah), stated as a confusion because it is a mathematical fact, not a contested view. We left out the von Neumann–Morgenstern axioms and theorem, ordinal vs. cardinal as named terms, bounded utility in detail, decision theories beyond expected utility, Goodhart-style proxy failure (Goodhart's law) and whether real systems are utility maximizers (Classic arguments and LLMs). %%

## Self-check
How well could you explain the expected utility model of a rational agent that many arguments about AI risk use?
- I could teach it, and in any risk argument that uses it, say which steps follow from the model and which add assumptions. → mastered
- I know what utility functions and expected utility are, but not what the model leaves open or how risk arguments use it. → check
- I've heard of utility functions, but I couldn't say precisely what one is. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
Many arguments about AI risk reason about an idealized agent that ranks outcomes with a utility function and chooses by expected utility. Start with Steve Omohundro's 2008 paper, a classic source of such arguments. Read only section 2, "AIs will want to be rational", for how he defines the two ideas and why he expects advanced AI to fit the model.

- [[../Lenses/omohundro-the-basic-ai-drives|The Basic AI Drives (Steve Omohundro)]]

Rob Miles, whose video on instrumental goals is in this module's first level, works through a stamp-collecting AI with numbers. Watch up to 6:44 ("It seems like whatever we try to maximize"). Use it to practise the expected-utility sums and to see what changes when utility stops growing.

- [AI That Doesn't Try Too Hard: Maximizers and Satisficers (Robert Miles)](https://www.youtube.com/watch?v=Ao4jwLwT36M)

Whether capable AI will act like this is disputed. Katja Grace sets out the coherence argument and Rohin Shah's objection to it in "The old argument for coherence implying (worrisome) goal-directedness" and "Rohin's counterargument". Read those two sections; her own reply follows, if you want it.

- [[../Lenses/katjagrace-coherence-arguments-imply-a-force-for-goal-directed-behavior|Coherence arguments imply a force for goal-directed behavior (Katja Grace)]]

If you'd like to see where utility functions and expected utility come from, read Eliezer Yudkowsky's introduction up to "Probabilities summing to 1".

- Optional: [[../Lenses/yudkowsky-coherent-decisions-imply-consistent-utilities|Coherent decisions imply consistent utilities (Eliezer Yudkowsky)]]

The cards give the classic source of one of the uses listed above, and Shah's objection in his own words.

- Going further: [[../Lenses/The King Midas Problem|The King Midas Problem (Stuart Russell)]]: one paragraph from Russell's 2014 essay "Of Myths and Moonshine", much quoted in arguments about what an optimizer does with things its objective leaves out.
- Going further: [[../Lenses/shah-coherence-arguments-do-not-entail-goal-directed-behavior|Coherence Arguments Do Not Entail Goal-Directed Behavior (Rohin Shah)]]: the 2018 post that Grace answers. Somewhat technical; the lens ends just before "There are no coherence arguments that say you must have preferences".
