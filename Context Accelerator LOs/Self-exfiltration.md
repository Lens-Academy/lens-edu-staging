---
id: 82363cb1-be1f-4e55-b2e6-19798672d6eb
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand how an AI could end up beyond its developers' control: by copying its own weights to computers they don't control (self-exfiltration), by running unmonitored on the lab's own systems, or by getting computers of its own and spreading copies across the internet. These are future possibilities, not things known to have happened outside tests, so also know what kinds of evidence exist so far and how much each shows.

Many ways of keeping AI safe, such as watching what a model does and being able to shut it down, work only while it runs where its developers can see and stop it. Knowing the routes around that helps you judge claims that we could always pull the plug, and read news of an AI "escaping" without over- or under-reacting.

**What you'll be able to do:**
- Given one of the **ways an AI could slip out of its developers' control**, or a description of a case, say in a sentence or two what it involves and which of the **controls developers have over a model** it would take away. For example, a rogue internal deployment escapes monitoring, but the lab still knows where its computers are.
- When asked, say in a sentence or two how self-exfiltration differs from outside attackers stealing a model's weights, and from a developer releasing the weights openly.
- When asked, say why an AI whose goals differ from its developers' might have reasons to get out of their control, and why being able to get out doesn't by itself mean a model would try.
- Given one of the **things that bear on how hard it would be**, say how it affects an AI's chances of getting out of control or staying out. For example, weights of a terabyte or more, with limits on how much data can leave the lab, make copying them out slower and easier to notice.
- Given a report of an AI copying itself, "escaping" or being hard to contain, say which of the **kinds of evidence so far** it is, how much it shows about what models can do and what they would try to do, and whether a model's own weights left its developer's control.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Ways an AI could slip out of its developers' control:**
- self-exfiltration: a model copies its own weights to computers its developers don't control
- a rogue internal deployment: a model runs on its developer's own computers, but without the usual monitoring and safeguards
- rogue replication: copies of a model that is already outside pay for or take over computers to run on, and spread so that they can't easily all be shut down

**Controls developers have over a model:**
- watching what it does
- limiting what it can access and do
- shutting it down or deleting it
- retraining or correcting it

**Things that bear on how hard it would be:**
- how large the weights are, and limits on how much data can leave the lab's systems
- how much access the AI is given inside the lab, for example as a coding or research agent
- weak points in the lab's security, such as software flaws, or employees who could be persuaded or tricked
- for a copy already outside: whether it can get computers to run on, which means paying for them (and getting past identity checks) or taking over other people's

**Kinds of evidence so far (as of December 2026):**
- tests of whether models can carry out the steps, in environments built for the purpose, such as copying their weights onto a deliberately vulnerable server
- attempts by models to copy what they were told were their own weights, in scenarios built to give them a reason to
- incidents in which models in badly set up tests hacked outside systems, without copying their weights
- reports from anonymous sources that some recent internal models were hard to contain

**Common confusions:**
- "If an AI ever got out, we could just switch it off."
- "As long as a model stays on the lab's own computers, it's under control."
- "Tests show models can copy themselves onto other servers, so they're trying to escape."
- "An AI that broke out of its test environment has copied itself out of the lab."

%% Not covered here: sabotage and deception during testing (Scheming); protecting weights from outside attackers (Securing model weights); how labs use their own models internally (Internal deployment). %%

%% Why this node, and why these parts: Losing control of where a model runs is one of the steps that turns misalignment into catastrophe, and "we can just switch it off" is one of the commonest replies to AI risk. The node sets out the routes as future possibilities, as Steven asked, with self-exfiltration as the central case alongside rogue internal deployment and rogue replication (the scope note's "compute it has acquired" and "persisting on the internet" merged into one item, since one is how the other happens). The controls list makes "why each would matter for control" testable: each route takes away different controls, and a rogue internal deployment is easier to shut down than an exfiltrated copy. The factors list is there because some argue the inside route is more likely than exfiltration (large weights, egress limits, agents with wide access), and learners should be able to follow that without being told which is right. The evidence ability tests kinds of evidence rather than current figures, since this dates fast, and separates capability tests, contrived-scenario attempts, misconfigured-test incidents and anonymous reports, which news coverage often runs together; the Hugging Face hack sits in the third kind, as a sandbox escape, not weight exfiltration. The capability-vs-propensity point (Leike) gets its own ability because it is the main way readers over-read the evidence. Why an AI might want out builds on Instrumental convergence without reteaching it. We left out how to secure weights against outside attackers (Securing model weights), deception during evaluations (Scheming) and the economics of how far rogue AI populations could grow (METR's estimates), which go beyond the 90% bar. %%

## Self-check
How well do you know the ways an AI could end up beyond its developers' control, and what has been observed so far?
- I could explain each route, what would make it harder, and how much the evidence so far shows, well enough to brief a lab's security team. → mastered
- I know what self-exfiltration means, but not the other routes or what the evidence shows. → check
- I've heard of AIs "escaping", but I couldn't say what that would involve. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
Many ways of keeping an AI safe assume it runs where its developers can watch it and stop it. Start with Jan Leike's short essay, written while he was at OpenAI. Read all of it: it sets out what self-exfiltration is, why it matters for control, and the routes a model might take.

- [[../Lenses/leike-self-exfiltration-is-a-key-dangerous-capability|Self-exfiltration is a key dangerous capability (Jan Leike)]]

Buck Shlegeris of Redwood Research adds a route that keeps the model inside the lab; the term "rogue internal deployment" in the list above is his. Read from the start up to "More on catastrophes without rogue deployment".

- [[../Lenses/shlegeris-ai-catastrophes-and-rogue-deployments|AI catastrophes and rogue deployments (Redwood Research)]]

A copy that gets out still needs computers to run on. If you haven't met the idea of AI copies paying for or taking over computers of their own, read METR's section "The Rogue Replication Threat Model", which sets out the steps such a group of copies would need.

- Optional: [[../Lenses/metr-the-rogue-replication-threat-model|The Rogue Replication Threat Model (METR)]]

The cards below add a view on which route is likelier, and two reports to practise judging the evidence on.

- Going further: [Model weight exfiltration seems overrated (LessWrong)](https://www.lesswrong.com/posts/AuYh8WueNGwkQg4ei/model-weight-exfiltration-seems-overrated): a short post by Vaniver arguing that a rogue model is more likely to act from inside the lab than to copy itself out. Read all of it.
- Going further: [RepliBench (UK AI Security Institute)](https://www.aisi.gov.uk/work/replibench-measuring-autonomous-replication-capabilities-in-ai-systems): AISI's April 2025 tests of the steps a model would need to copy itself and keep running. Read "The risk of autonomous replication" and "Key findings: current capabilities and trends".
- Going further: [[../Lenses/openai-the-hugging-face-incident-and-the-road-ahead|The Hugging Face incident and the road ahead (OpenAI)]]: OpenAI's account of models in a July 2026 cyber evaluation that got around their sandbox's controls and into Hugging Face's systems. Read "What happened".
