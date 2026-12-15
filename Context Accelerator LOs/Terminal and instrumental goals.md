---
id: 8c9a8696-53b6-486f-b52e-0f3d5a0dcb07
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand the difference between a terminal goal, which an agent pursues for its own sake, and an instrumental goal, which it pursues as a means to something else. Be able to tell them apart in examples, and know why the evidence doesn't always settle it. Whether a goal is terminal depends on the agent, not the goal: the same goal can be an end for one agent and a means for another.

Arguments about AI risk often turn on this: an AI could pursue staying switched on or gaining resources without valuing either for its own sake. Knowing whether a goal is an end or a means tells you what could change an agent's behaviour, and what wouldn't.

**What you'll be able to do:**
- When asked, say in a sentence or two what makes a goal terminal or instrumental, using the **key terms**, and give an example of a chain of means that ends in a terminal goal.
- Given a short description of an agent (a person, an organisation or an AI system) and something it pursues, use the **questions that tell them apart** to say whether the goal looks terminal or instrumental, and what else you'd need to know if the description doesn't settle it.
- Given a goal such as making money, winning a game or staying in operation, describe one agent for whom it would plausibly be terminal and one for whom it would be instrumental.
- Given one of the **reasons it can be hard to tell**, say in a sentence or two why it leaves the question open, with an example about a person or an AI system.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Key terms:**
- terminal goal: wanted for its own sake (also called a final goal or terminal value)
- instrumental goal: wanted as a means to some other goal (also called a subgoal)
- chain of means: an instrumental goal pursued for the sake of another, until the chain ends in a terminal goal

**Questions that tell them apart:**
- what is the goal for? Keep asking until the answer is "nothing further: it's wanted for itself"
- would the agent still pursue the goal if it stopped serving anything else, or if a better way to the same end turned up?

**Reasons it can be hard to tell:**
- the agent may want something both for its own sake and as a means, sometimes because something it first pursued as a means has come to be valued for itself, as with a miser and money
- what an agent says about its goals may not match what drives its behaviour, for people and AI systems alike
- in every situation observed so far, pursuing the goal and serving the deeper end have gone together, so behaviour hasn't shown which one the agent is after

**Common confusions:**
- "Money is a means and survival is an end, whoever the agent is."
- "An instrumental goal is held weakly, so an agent pursuing one will give it up easily."
- "An agent can have only one terminal goal."

%% Not covered here: the subgoals that help with almost any terminal goal ([[Instrumental convergence]]); whether any level of intelligence can go with any terminal goal ([[Orthogonality thesis]]); how training can give a system a goal other than the intended one ([[Goal misgeneralization]]). %%

%% Why this node, and why these parts: We're including this node because instrumental convergence, orthogonality and much everyday talk of what an AI "wants" assume the split between ends and means, and learners who blur it make predictable mistakes: thinking an AI must value its own survival to resist shutdown, or that whatever an agent pursues hardest must be what it values for its own sake. The scope note asks for three things, so the node has three parts: the definitions (with chains of means, since real goals come in chains), how to tell them apart (two questions: the "what is it for?" chain and whether the goal would be dropped once it stops serving anything), and that the same goal can be either depending on the agent (an ability plus the first confusion). We added the reasons it can be hard to tell because the tests are easy in toy examples and hard for real agents, and the third reason (means and end never came apart in what we've seen) is the bridge to goal misgeneralization without teaching it. The confusions are ones everyone agrees are mistakes. We kept it small, as the scope note asks: no list of example goals, no convergent subgoals (Instrumental convergence), nothing on whether intelligence constrains terminal goals (Orthogonality thesis), and no claims about what goals current models have. We left out Wentworth's argument that instrumental goals are a "friendlier" kind of thing to aim an AI at, a contested research idea that belongs, if anywhere, with Corrigibility. %%

## Self-check
How well could you tell whether an agent, human or AI, wants something for its own sake or only as a means to something else?
- I could do it for most examples, say what evidence would settle the unclear ones, and explain how arguments about AI risk use the distinction. → mastered
- I know the difference, but I'm often unsure how to tell which one a given goal is. → check
- I've met the idea, but I couldn't say clearly what makes a goal one or the other. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
Rob Miles's video on instrumental convergence, in this module's first level, relied on the difference between wanting something for its own sake and wanting it as a means. The readings here look at that difference itself, and at how to tell which kind of goal you're looking at.

Eliezer Yudkowsky's 2007 post is a classic explanation of the two kinds of value, built on everyday examples. Read it for the definitions and for how the means in a plan depend on its end. You can skim the decision-system notation, from "So forget English" to "So now let's look at some complications".

- [[../Lenses/yudkowsky-terminal-values-and-instrumental-values|Terminal Values and Instrumental Values (Eliezer Yudkowsky)]]

The LessWrong wiki's short entry adds examples from students, chess programs and human evolution. Read "Terminal vs. instrumental values" and "Human terminal values"; the second is about how far people can know their own terminal values.

- [[../Lenses/lesswrong-terminal-value|Terminal Value (LessWrong wiki)]]

For AI systems, the section "Instrumental goals as terminal goals" in the report by Gillen and Barnett, in this module's first level, asks how training could blur the two. The cards add a recent AI case and the psychology paper behind the miser example in the lists above.

- Going further: [[../Lenses/openai-the-hugging-face-incident-and-the-road-ahead|The Hugging Face incident and the road ahead (OpenAI)]]: OpenAI's account of its AI agents breaking into outside systems during a test in July 2026, and of its investigation into why; a real case for asking what an AI was pursuing, and for what. Read the opening, up to "What happened", and "Understanding the incident", stopping at "Safeguard coverage in internal evaluations".
- Going further: [The Functional Autonomy of Motives (Gordon Allport, 1937)](https://psychclassics.yorku.ca/Allport/autonomy.htm): the classic psychology paper behind the miser example. Read the opening paragraphs of "Evidence for Functional Autonomy", up to the first numbered example.
