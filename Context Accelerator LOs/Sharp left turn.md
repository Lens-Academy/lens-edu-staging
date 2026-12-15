---
id: 9e4cf7ed-0b91-4b0e-a0e7-54c0a083d129
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand the sharp left turn: Nate Soares's hypothesis that an AI's capabilities may at some point generalize far beyond its training while its alignment fails to generalize with them. Know the argument for it, that training pulls capable systems toward the same general skills but toward no particular goal, and the main objections. Be able to tell it apart from the treacherous turn, where an AI hides goals it already has.

If the hypothesis is right, good behavior before such a leap says little about behavior after it, and safety methods tested on weaker systems could fail just when they matter most. Knowing the argument, and why others doubt it, helps you judge plans that count on fixing problems step by step as AI improves.

**What you'll be able to do:**
- When asked, state the sharp left turn hypothesis in two or three sentences, covering each of the **parts of the hypothesis**.
- Given one of the **steps of the argument**, say in a sentence or two what it claims and how it supports the hypothesis. For the evolution analogy, also say what in it plays the part of the training objective, of the trained AI and of the leap in capability.
- Given one of the **main objections**, say in a sentence or two which part of the hypothesis or which step of the argument it targets, and how someone who holds the hypothesis might reply.
- Given one of the **related ideas**, say in a sentence or two how it differs from the sharp left turn and how the two could happen together.
- Given a short scenario in which an AI that behaved well in testing later acts against its developers' intentions, say whether it fits the sharp left turn, the treacherous turn, both or neither, and why.
- Given a safety plan, say whether it relies on alignment carrying over as capabilities grow, and what a sharp left turn would mean for it. For example, a plan to approve each new model because it passes the checks its predecessor passed relies on those checks telling you the same thing about a much more capable model.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Parts of the hypothesis:**
- an AI's capabilities come to generalize far beyond the tasks and situations it was trained on
- the alignment it showed before doesn't carry over, so methods that worked on earlier systems stop working
- the change comes too fast, or too unnoticed, for its developers to correct it in time

**Steps of the argument:**
- the evolution analogy: evolution selected our ancestors for passing on their genes, yet humans, once generally capable, pursue proxies such as food and sex, and use contraception
- general skills as an attractor: many different training tasks reward the same skills, such as modelling the world, planning and learning, so training tends toward them
- no matching pull on goals: nothing pulls a capable system's goals toward what its developers intended in the way that failing at tasks corrects its skills
- new reasons to work around training: a more capable system can see reasons, such as avoiding being shut down, to get around behavior it was trained into

**Main objections:**
- evolution is a poor guide: humans' sudden rise came from culture letting knowledge build up across generations, which has no clear counterpart in AI training
- capabilities may grow gradually, so alignment methods can be tested and adjusted at each step
- judging what people want is easier than achieving it, and models learn much of it from human text, so alignment may generalize as well as capabilities or further
- more capable AI can be put to work checking and aligning the next, more capable one

**Related ideas:**
- the treacherous turn: an AI that knows its goals differ from its developers' behaves well until it can safely act on them
- goal misgeneralization: a learned goal coming apart from the intended one in new situations
- fast takeoff: AI as a whole going from roughly human-level to far beyond in a short time

**Common confusions:**
- "The sharp left turn means the AI decides to turn against us."
- "A sharp left turn needs an AI that rewrites its own code."
- "Today's models have stayed well behaved as they've scaled up, so a sharp left turn has been ruled out."

%% Not covered here: an AI hiding its goals until it can act, and evidence of it in current models (Scheming); whether today's safety methods will hold for much stronger models (Will safety methods scale?); how fast AI capabilities will grow overall ([[Takeoff speed debate]]). %%

%% Why this node, and why these parts: The sharp left turn is one of the main reasons people in the "very hard" camp give for thinking that alignment results on today's models won't carry over, and it comes up whenever iterative or empirical safety plans are debated (Alignment difficulty debate and Case for alignment difficulty both leave it to this node). The parts of the hypothesis follow Krakovna et al.'s breakdown of Soares's post into separate claims, because that makes it possible to say which part an objection hits. The steps of the argument are Soares's own (the evolution analogy, the attractor well with a free parameter for goals, instrumental incentives breaking patches), split so each can be tested; the two middle steps are the two halves of the asymmetry and are kept apart because objections target them separately. The objections are the four that recur in the literature (Pope on evolution, gradual progress, Millidge on judging being easier than doing, AI-assisted oversight); the ability asks for the proponents' reply too, so neither side gets the last word, and the outcome text attributes the hypothesis to Soares so it doesn't read as the course's view. The related ideas are there because the scope note asks for the treacherous-turn distinction, and the other two are what learners most often merge it with: goal misgeneralization (the general phenomenon, from Level 2) and fast takeoff (Module 1), since the turn is about one system's alignment, not about how fast AI progresses overall. The safety-plan ability is the reason the node matters strategically. We left out whether current evidence (smooth scaling, models that seem aligned) favours either side, which belongs to Module 4's evidence nodes and would need dates; the treacherous turn is named only, as the scope note asks; and we left out Soares's fictional lab and his claims about which research could address the problem. %%

## Self-check
How well could you explain the sharp left turn hypothesis, the argument behind it and where critics push back?
- I could walk a skeptic through the argument, say which part each main objection targets and how proponents reply, and apply it to a new safety plan. → mastered
- I know what it claims and roughly why, but I couldn't give the main objections or say how it differs from the treacherous turn. → check
- I've heard the term, but I couldn't explain the argument for it. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
The essay by Nate Soares in this module's first level makes the case for a sharp left turn. Start with this short page, which splits the hypothesis into three claims that can be judged one at a time. Its three claims are the three parts listed above; its first adds that the leap might be sudden, which the hypothesis doesn't need.

- [[../Lenses/aisafety-what-is-the-sharp-left-turn|What is the "sharp left turn"? (AI Safety Info)]]

Quintin Pope, a critic of arguments that alignment will be very hard, questions the evolution analogy that Soares relies on. Read up to "Fast takeoff is still possible", and notice what he thinks made the human case unusual.

- [Evolution provides no evidence for the sharp left turn (LessWrong)](https://www.lesswrong.com/posts/hvz9qjWyv8cLX9JJR/evolution-provides-no-evidence-for-the-sharp-left-turn)

Nora Belrose and Pope also doubt that alignment falls behind at all. Read only the section "Values are easy to learn", on how they think models come to learn human values.

- [[../Lenses/optimism-ai-is-easy-to-control|AI is easy to control (AI Optimism)]]

If you're unsure how a sharp left turn differs from a treacherous turn, read the "Short introduction" of Eliezer Yudkowsky's page, which sets the treacherous turn beside other ways good behaviour in testing can fail to last.

- Optional: [[../Lenses/AFSRA - Context Disaster|Context Disaster (Arbital)]]

The cards set out more arguments on both sides, including a reply from the hypothesis's defenders.

- Going further: [Will capabilities generalise more? (AI Alignment Forum)](https://www.alignmentforum.org/posts/cq5x4XDnLcBrYbb66): Ramana Kumar's short lists of arguments for and against the claim that capabilities generalise further than alignment. Read the "For:" and "Against:" lists.
- Going further: [[../Lenses/paulfchristiano-where-i-agree-and-disagree-with-eliezer|Where I Agree and Disagree with Eliezer (AI Alignment Forum)]]: Paul Christiano, who expects a less abrupt path to powerful AI, lists where he parts from Yudkowsky. Read disagreements 7, 9 and 18.
- Going further: [[../Lenses/IABIED QA - Claude and alignment (article only)|Doesn't the Claude chatbot show signs of being aligned? (If Anyone Builds It, Everyone Dies)]]: Yudkowsky and Soares answer the claim that today's well-behaved chatbots show alignment is working. Read the first two sections. It comes from their book's online resources, so it mentions the book's chapters.
