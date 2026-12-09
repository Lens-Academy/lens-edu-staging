---
id: 832f8406-e37d-4535-b782-9b6505578cb9
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand how competition between AI companies, and between countries, can push each of them to move faster and cut corners on safety, even when all of them would rather be careful. Know the alignment tax, the cost of doing it safely, and the simple game theory people use to explain racing and to argue about how hard it is to escape. See racing as one case of a wider pattern, sometimes called Moloch, in which competition produces outcomes nobody wants.

Much of AI strategy depends on whether a race is under way and how hard it is to get out of. Understanding the dynamics helps you judge plans that rely on one actor slowing down alone, or on safety being adopted just because it's wise.

**What you'll be able to do:**
- Given one of the **ways competition can cut into safety**, or a news story that shows one, say in a sentence or two how competitive pressure produces it.
- Given a safety practice, say which of the **forms of alignment tax** it carries, and why a lower tax makes the practice more likely to survive competition.
- Given one of the **game-theory ideas**, say in a sentence or two what it is and how it applies to a race between AI developers or between countries.
- Given a description of a race, say which of the **game-theory ideas** fits it best and what would have to change for the actors to slow down.
- Given one of the **arguments about escaping the race**, or a remark that alludes to one, say what it claims and give one consideration on the other side.
- Given one of the ideas in **the wider pattern**, or a remark that alludes to it, say in a sentence or two what it claims and how an AI race is a case of it.

**Ways competition can cut into safety:**
- shorter safety testing before release
- releasing or deploying earlier than planned
- less spending on safety research relative to capabilities
- weakening or reinterpreting safety commitments when rivals don't match them
- governments easing rules to keep their own companies ahead

**Forms of alignment tax:**
- slower development
- extra cost in compute, money or staff
- a less capable or less useful product
- delayed or withheld releases

**Game-theory ideas:**
- the prisoner's dilemma
- arms races
- races to the bottom
- winner-takes-all prizes and first-mover advantage
- coordination games (the stag hunt), where each would slow down if sure the others would
- the "Racing to the precipice" model

**Arguments about escaping the race:**
- that slowing down alone just hands the lead to a less careful rival
- that safety-focused developers need to stay at the frontier to shape how others behave (a "race to the top")
- that talk of a race can make racing self-fulfilling
- that because a catastrophe would hurt the winner too, the situation is closer to a coordination game than a prisoner's dilemma

**The wider pattern:**
- multipolar traps, where competition among many actors produces outcomes none of them want ("Moloch")
- selection pressure: competition favours the people, firms and AI systems that trade away safety or human control for advantage

%% Not covered here: why companies and governments build AI at all ([[Why AI gets built]]); proposals to pause and the arguments over them ([[Pause debate]]); whether slowing down would hand the lead to China ([[China and slowing down]]). %%

%% Why this node, and why these parts: We're including this node because racing is the main reason many people expect safety to lose out even when everyone involved sees the risk, and it underlies the pause and China debates that require it. The list of ways competition cuts into safety makes the pressure concrete rather than abstract. The alignment tax is in because it turns "safety is costly" into something a learner can reason with: lowering the tax is one of the main ways people hope to make safety survive a race. The game theory is in because "it's a prisoner's dilemma" is the standard explanation, and learners should be able to say when that fits and when a coordination game fits better, which is where the hope of escaping the race comes from. The arguments about escaping the race are in because whether one actor can usefully slow down is the strategic question the dynamics feed into; we kept them to the race itself and left pausing to Pause debate. Moloch and selection pressure are lines, as the scope note asks, so learners recognise the wider frame when it comes up. We left out the motives for building AI (Why AI gets built), the state of the US–China competition (Module 5), and the full gradual-disempowerment story (Gradual disempowerment). %%

## Self-check
How well could you explain why AI developers or countries might race even when they all see the danger?
- I could explain it with the game theory, say what it would take for them to slow down, and argue both sides of whether that's possible. → mastered
- I know the basic idea of a race to the bottom, but not the game theory or the arguments about escaping it. → check
- I've heard people talk about an AI race, but I couldn't say why it happens. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
Many people building frontier AI say they would rather be careful. This node asks why competition can push them faster anyway, and what it would take to get out. In the Atlas section below, read only "Race Dynamics" and "Collective Action Problems". Notice how one company's shortcut changes what its rivals do, and why promises to stay careful are hard to make credible.

- [[../Lenses/AI Safety Atlas - Risks - Risk Amplifiers|Risk Amplifiers (AI Safety Atlas)]]

If the alignment tax, the cost of doing it safely, is new to you, read Paul Christiano's talk from where he introduces the term until he turns to his own work on reducing it. Look for the two ways of dealing with the tax that he separates.

- Optional: [Current Work in AI Alignment (Paul Christiano, EA Global)](https://www.effectivealtruism.org/articles/paul-christiano-current-work-in-ai-alignment)

Racing is often described as a prisoner's dilemma. Read section 3 of Joe Carlsmith's essay, "AI development isn't necessarily a prisoner's dilemma". Notice what changes when a catastrophe would hurt the winner too, and how expectations about the other side shape the outcome.

- [[../Lenses/carlsmith-on-restraining-ai-development-for-the-sake-of-safety|On restraining AI development for the sake of safety (Joe Carlsmith)]]

Racing is also one case of a wider pattern. If you haven't met Scott Alexander's name for it, Moloch, read his essay. Look for the principle he says unites his examples.

- Optional: [[../Lenses/Meditations on Moloch|Meditations on Moloch (Scott Alexander)]]

The cards below go deeper into the game theory, into competition selecting among AI systems themselves, and into one frontier company's case for staying at the frontier while calling for slower progress.

- Going further: [Let's think about slowing down AI (Katja Grace)](https://www.alignmentforum.org/posts/uFNgRumrDTpBfQGrs/let-s-think-about-slowing-down-ai): simple payoff tables for an arms race, a "suicide race" and a "safety-or-suicide race", and why it is unclear whether racing pays. Read "The arms race model and its alternatives", up to "Being friends with risk-takers".
- Going further: [Racing to the precipice (Armstrong, Bostrom and Shulman)](https://www.futureofhumanityinstitute.org/s/2013-1.pdf): the classic model of teams skimping on safety to finish first, which finds that more teams, more enmity and, less obviously, more information about capabilities can raise the risk. The abstract states the results; the rest is mathematical.
- Going further: [An Overview of Catastrophic AI Risks (Hendrycks, Mazeika and Woodside)](https://arxiv.org/abs/2306.12001): why actors may accept a risk of extinction rather than lose (section 3.1.4), companies cutting corners under competition, from the Ford Pinto to Boeing (3.2.1), and how competition could select for AIs that deceive or resist being switched off (3.3).
- Going further: [[../Lenses/darioamodei-dario-amodei-we-must-pace-the-frontier|We Must Pace the Frontier (Dario Amodei)]]: Anthropic's CEO on its "race to the top" strategy and, in September 2026, a plan to slow capability progress, starting with a step Anthropic takes alone. Read the opening, up to "Why Pace?", and "Pacing Within Democracies", where he says the US lead over China limits how far democracies can slow down.
