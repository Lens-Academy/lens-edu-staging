---
id: fff33b51-f41c-4402-bc8e-8b10dd722201
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand what it means for an AI to be corrigible: to let the people overseeing it correct, retrain or shut it down, without resisting, misleading them or undermining their means of doing so. Know why many researchers expect a capable AI pursuing almost any goal not to be corrigible by default, and what makes building corrigibility in hard. Be able to say how corrigibility differs from alignment, and how it relates to building AI only for limited tasks.

Many plans for safe AI count on being able to fix or stop a system after it goes wrong. Knowing what corrigibility requires helps you judge whether a plan really keeps that option open, and how much weight it puts on it.

**What you'll be able to do:**
- Given a short description of how an AI behaves when its overseers try to stop or change it, say which of the **parts of corrigibility** it meets and which it fails.
- Given one of the **parts of corrigibility**, say in a sentence or two whether an AI pursuing an ordinary goal would by default have a reason to fail at it, and why.
- When asked, say in two or three sentences why some researchers expect corrigibility not to arise by default in a capable, goal-directed AI, and give one reason others offer for expecting it to be easier to get.
- Given one of the **proposed approaches**, say in a sentence or two how it is meant to make an AI accept correction, and name one difficulty people raise with it.
- When asked, say in two or three sentences how corrigibility differs from alignment, with an example of an AI that has one but not the other.
- When asked, give one reason to want an AI to stay corrigible even if its values seem good, and one risk of an AI that is fully corrigible.
- When asked, say in two or three sentences what a task AI is, why some argue corrigibility is easier to get in one, and one reason it could still have a reason to resist being stopped.
- Given one of the **common misreadings**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Parts of corrigibility:**
- not acting to stop its overseers from shutting it down, pausing it or changing its goals, whether during an attempt or in advance
- not deceiving or manipulating its overseers, including about whether they should correct it
- keeping the means of correction working: reporting faults it finds, and making any successors or helper systems it builds correctable too
- not trying to bring about its own shutdown or correction when its overseers haven't chosen it

**Proposed approaches:**
- balancing what the AI gets from being shut down against what it gets from carrying on, so it neither resists nor seeks shutdown (utility indifference)
- making the AI uncertain about what its overseers want, so it treats their decision to stop it as information (the off-switch game)
- training the AI to put not undermining human oversight ahead of its other aims, or to make corrigibility its only aim

**Common misreadings:**
- "A corrigible AI does whatever anyone tells it."
- "If an AI says it would accept being shut down, that shows it is corrigible."
- "A corrigible AI wants to be shut down."

%% Not covered here: corrigibility as a target compared with aiming at good values, and whose correction counts ([[Alignment to whom]]); keeping AI safe without relying on its cooperation (AI control); observed shutdown resistance in current models (Misalignment in current models). %%

%% Why this node, and why these parts: Corrigibility is what "we can always switch it off" quietly assumes, and instrumental convergence is the main reason to doubt it holds for a capable goal-directed AI, so the node joins the two. The parts of corrigibility follow the 2015 MIRI paper's criteria (tolerate correction, don't manipulate, preserve the means of correction including in successors, don't cause your own shutdown); we teach them as a list because "corrigible" is often used loosely to mean "obedient" or "switch-off-able", and the parts are what let a learner check a described system or plan. The fourth part is there because the naive fix (reward shutdown) breaks it, which is the clearest intuition for why the problem is hard. The proposed approaches are the three that people most often name, kept at the level of "how it's meant to work, and one known difficulty", so the node shows that corrigibility is an open research problem without needing the maths; we left out newer formal proposals (such as incomplete-preference approaches) as below the inclusion bar. The relation to alignment gets two abilities: the logical difference (one without the other), and the tension (a backstop for imperfect values vs. an AI only as good as its overseers). The second overlaps the corrigibility ability in Alignment to whom, which is set at the level of "corrigibility vs. values as a target"; here the learner should handle both sides. Task AI is in the scope note; we kept it to one ability (what it is, why bounded tasks weaken the convergent pressure, why that isn't a guarantee), since tool AI is Will AI be agentic? and limits on AI are Restricting AI (Module 4). The misreadings are ones both proponents and critics of the corrigibility agenda would call mistakes. We left out evidence about current models (Module 4), the formal shutdown-problem results, and whether full corrigibility is desirable in principle, which turns on unsettled questions about whose oversight counts. %%

## Self-check
How well could you explain what it would take for an advanced AI to let people correct or shut it down, and why that might not happen by default?
- I could explain it to a skeptic, name the difficulties the main proposed approaches face, and check whether a given plan relies on it. → mastered
- I know why a goal-directed AI might resist being shut down, but not what corrigibility requires in full or how people propose to get it. → check
- I've heard the term "corrigibility", but I couldn't say much beyond "it lets you switch it off". → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
"We can always switch it off" assumes the AI will let us. The readings below ask what that would take, and why it is hard to build in.

In this video, Rob Miles (who also made the video on instrumental goals in this module's first level) tries one fix after another for a robot with a stop button. Watch for how each fix fails.

- [[../Lenses/computerphile-ai-stop-button-problem|AI "Stop Button" Problem (Computerphile)]]

Anthropic's constitution for Claude is one lab's attempt to train corrigibility in. Read "How we think about corrigibility" for what Anthropic means by the word, and why it asks Claude to put it above its other values.

- [[../Lenses/anthropic-claudes-constitution|Claude's Constitution (Anthropic)]]

Stuart Russell proposes a different route: an AI that is unsure what people want. If this idea is new to you, read his short magazine piece, and look at what he thinks that uncertainty does for the off switch.

- Optional: [Should We Fear Supersmart Robots? (Scientific American)](https://aima.eecs.berkeley.edu/~russell/papers/sciam16-supersmart.pdf)

How hard corrigibility is to get is still debated. The cards give the paper that named the problem, a more hopeful view, a case for making corrigibility an AI's only aim, and the idea of AI built only for limited tasks.

- Going further: [[../Lenses/soares-corrigibility|Corrigibility (Soares, Fallenstein, Yudkowsky and Armstrong)]]: the 2015 MIRI paper that introduced the term and set out what a corrigible agent should do. Its four criteria overlap with the parts listed above but aren't the same. Read the Abstract and section 1, up to the end of "1.2 The Shutdown Problem"; the later sections are mathematical.
- Going further: [Corrigibility (Paul Christiano)](https://www.lesswrong.com/posts/fkLYhTQteAu5SinAc/corrigibility): a leading alignment researcher on why he is less pessimistic about corrigibility than MIRI. Read "2. Corrigible agents become more corrigible/aligned" and the closing "Postscript".
- Going further: [[../Lenses/wiblin-max-harms-on-why-teaching-ai-right-from-wrong-could-get-everyone-killed|Max Harms on corrigibility as an AI's only goal (80,000 Hours)]]: a MIRI researcher's case for training corrigibility as an AI's only aim, and the danger he sees in it. The lens shows the transcript sections it names at the top.
- Going further: [Task-directed AGI (LessWrong wiki)](https://www.lesswrong.com/w/task-directed-agi): Eliezer Yudkowsky's short wiki entry on an AI that carries out limited tasks given by people, as opposed to one pursuing its own long-term goals. Read up to "Subproblems".
