---
id: 2dff1941-c58c-4779-befa-0a01e405526f
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Have a picture of the main families of technical AI safety research, and of the problem each is trying to solve: a model that ends up with the wrong goals, supervisors who can't check a model's work, not knowing what a model can do, or people using a model to cause harm. Know the basic split between work that tries to make a model safe and work that aims to keep things safe even if it isn't, with testing and looking inside models informing both.

Most technical safety papers and projects fall within one or more of these families. Placing one on the map tells you which problem it is betting on, and what would still be left to solve if it succeeded.

**What you'll be able to do:**
- Given one of the **research families**, or a remark that alludes to one, say in a sentence what it works on and which of the **problems** it mainly addresses.
- Given a short description of a research project, say which of the **research families** it belongs to, or which ones it draws on if it spans more than one.
- Given one of the **research families**, say which of the **three aims** it mainly serves, and what would still be needed even if it worked fully. For example, evaluations that reliably found a dangerous capability would not by themselves make the model safe.
- When asked, say in two or three sentences why researchers work both on making models safe and on staying safe with models that may not be, rather than relying on either alone.
- Given a way AI could go wrong, such as a model hiding misaligned goals during testing, say what work in two or more of the **research families** would try to do about it.

**Research families:**
- alignment training
- scalable oversight
- interpretability
- evaluations
- AI control
- misuse safeguards
- foundational research, such as agent foundations, ARC's work on mathematical explanations of model behavior, and the science of deep learning

**Problems:**
- a model that ends up with goals other than the ones intended
- supervisors who can't check a model's work on hard tasks, so training rewards answers that only look good
- not knowing what a model can do, or how it will behave once deployed
- people using a model to cause harm

**Three aims:**
- making the model safe, so that it doesn't try to cause harm
- finding out whether a model is safe, and what it can do
- staying safe even if the model isn't, by limiting what the model, or someone using it, can do

%% Not covered here: each family in detail ([[Prosaic alignment]], [[Scalable oversight]], [[Interpretability]], [[AI evaluations]], [[AI control]], [[Preventing misuse]], [[Agent foundations]]); kinds of safety work beyond technical research (Types of safety work); end-to-end plans for getting through the transition ([[Endgame strategies]]); why work drifts toward problems whose progress is easy to measure ([[Legible vs. illegible problems]]). %%

%% Why this node, and why these parts: This is the map for the rest of cluster 2.1 and much of 2.2: learners meet the agenda names constantly, and need to know which problem each is for before the detail makes sense. Level 1 teaches what an agenda is, how hard the field is to classify, how to read maps of it and how expectations shape priorities; this node gives the map itself, kept to names and the problem each targets, since every family has its own node and this could easily become a catalogue. The families follow the scope note; ARC's agenda and the science of deep learning are folded into one "foundational research" item with agent foundations, as the scope note allows them a line at most. The problems list is the scope note's, except that "using a model that may be misaligned" is carried by the third aim rather than listed as a problem (it would overlap "a model with the wrong goals"), and "not knowing what a model can do" is added so that evaluations have a problem to point at. The split between making a model safe and staying safe if it isn't is the scope note's core; we wrote it as three aims, adding "finding out whether it is safe" (the Singapore Consensus's development, assessment and control), because evaluations and much of interpretability serve both sides, and forcing them into one side would teach something false. The "what would still be needed" ability and the "responses to one failure" ability (Level 1's four responses to scheming, taken further) are there because the point of a map is seeing that no family is enough alone. We left out weight security (Securing model weights), chain-of-thought monitoring and AI-assisted alignment as families of their own (they sit inside control, interpretability or a Level 3 node), governance and field-building (Types of safety work), and any claim about which family is largest or most promising. %%

## Self-check
How well could you map the main kinds of technical AI safety research and say what problem each is trying to solve?
- I could place almost any safety paper or project on the map, and explain how the main kinds of work depend on each other. → mastered
- I know the main kinds of research, but couldn't always say which problem each targets or how they fit together. → check
- I've heard names like interpretability or AI control, but I couldn't say how they differ. → prime
- It's new to me. → learn

## Requires

## Helpful first
