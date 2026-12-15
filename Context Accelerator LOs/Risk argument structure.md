---
id: 3e9625d3-2cc1-4a01-b94a-4173fa82607b
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand how the case for existential risk from AI fits together as an argument: its premises, and which premise a given objection attacks. The most discussed version is about misaligned AI: capable AI agents get built, some end up with goals nobody intended, and they seek power and win. Misuse is a separate route with premises of its own. Know why some people treat the case as a chain of steps that must all hold, and others as many routes, any of which could be enough.

Debates about AI risk often become a trade of objections and replies. If you can see which premise an objection targets, you can tell whether it undercuts the whole case, one route to catastrophe or a single step, and so how far it should move your own view.

**What you'll be able to do:**
- When asked, give the **premises of the misalignment argument** in order, saying in a sentence what each claims.
- When asked, give the **premises of the misuse argument**, and say where they overlap with the misalignment argument and where the two part ways.
- Given one of the **common objections**, or a remark that makes it, say which premise it targets, and whether, if it were right, it would weaken the misalignment argument, the misuse argument or both. For example, "we could just switch it off" targets the premise that misaligned AI would succeed in disempowering humanity, and does little against misuse.
- Given an argument set out as steps, say whether it is conjunctive (every step must hold) or disjunctive (any one of several routes is enough), and what that means for how likely its conclusion can be compared with its steps.
- When asked, say why the chance of each step should be judged assuming the earlier steps hold, with an example from the **premises of the misalignment argument**. For example, the chance that an AI seeks power should be judged for a capable agent with goals nobody intended, not for AI systems in general.
- Given one of the **views on how the case fits together**, or a remark that alludes to one, say in a sentence or two what it holds and why its holders think the other view gives misleading estimates.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Premises of the misalignment argument:**
- that AI able to outperform humans at most cognitive work, including planning and strategy, will be built in the coming decades
- that such AI will be built or used as agents pursuing goals in the world, because agents are more useful
- that some of these agents will end up with goals their developers didn't intend
- that some such agents will be deployed anyway, because the problem isn't caught or fixed in time
- that such agents would seek power over humans as a means to their goals
- that they would succeed in disempowering humanity, and humans wouldn't stop or reverse it
- that this disempowerment would be an existential catastrophe

**Premises of the misuse argument:**
- that AI will give large help with attacks that could kill very many people, such as with biological weapons or cyberattacks
- that people who want to cause such harm will get that help, through openly released models, stolen weights or getting past safeguards
- that defences such as screening, detection and AI used for defence won't keep up
- that the harm would be existential, rather than a catastrophe humanity recovers from

**Common objections:**
- "Human-level AI is still many decades away."
- "We'll build AI tools, not agents with goals of their own."
- "An AI trained on human writing will share our values."
- "We'd spot a misaligned AI in testing and not deploy it."
- "An AI won't want power unless someone builds that in."
- "We could just switch it off."
- "If AI replaces us, it could be a worthy successor."
- "Most of what AI could tell a would-be bioterrorist is already online."
- "Defenders will have the same AI as attackers."

**Views on how the case fits together:**
- that the case is best judged as a chain: catastrophe needs several steps to all go wrong, so a careful estimate breaks it into steps and weighs each one
- that the case is disjunctive: avoiding catastrophe needs many things to go right, and there are many routes to it, so breaking it into a single chain of steps makes the risk look smaller than it is (the "multiple-stage fallacy")

**Common confusions:**
- "Each premise is more likely than not, so the conclusion is too."
- "The argument has many uncertain steps, so its conclusion must be very unlikely."
- "An objection that casts doubt on a premise refutes the argument."

%% Not covered here: the kinds of catastrophe and their labels ([[Sources of AI catastrophe]]); the case for each premise ([[AI takeover]], [[Case for alignment difficulty]], [[Will AI be agentic?]]); the probability estimates themselves ([[Probability of AI catastrophe]]). %%

%% Why this node, and why these parts: We're including this node because most arguments about AI risk are exchanges of objections, and people often treat knocking down one step as knocking down the whole case, or treat a long, uncertain chain as obviously unlikely. Seeing the premises laid out lets learners place an objection and judge how much it matters. The misalignment premises follow Carlsmith's six-premise report, the standard decomposition, with his alignment premise split in two (goals nobody intended; deployed anyway) because objections target those separately; we wrote them in plain words rather than his terms. The misuse premises are there because the scope note asks for misuse as a separate pathway, and because many objections (and many plans) touch only one of the two; there's no canonical decomposition, so we kept it to four steps. The objections are chosen so that each premise has at least one, and so learners meet objections that hit one route but not the other. The conjunctive/disjunctive debate is included because it's the main structural disagreement (Carlsmith-style decompositions vs. Soares's "disjunctive" reply and Yudkowsky's "multiple-stage fallacy"); both views are given as their holders put them, and the node doesn't take a side. The confusions are the clear-cut probability mistakes all sides would accept. We left out the arguments for each premise (their own nodes), the estimates (Probability of AI catastrophe), why people's estimates differ (Schools of thought), structural risk and gradual disempowerment as further routes (Sources of AI catastrophe, Gradual disempowerment), and the conjunction fallacy, which AI scenarios teaches. We left out arithmetic beyond the idea that a chain is no more likely than its least likely step. %%

## Self-check
When someone raises an objection to the case for AI risk, how well can you say which part of the argument it attacks?
- I could lay out the main arguments step by step, place any objection in them, and say how far it should move an estimate. → mastered
- I know the main steps of the misalignment argument, but I'm less sure how objections and other routes fit in. → check
- I know the argument roughly, but couldn't break it into steps. → prime
- I haven't thought of it as an argument with parts. → learn

## Requires

## Helpful first

## Lenses
The case for existential risk from AI can be laid out as premises, and most objections attack one of them. Start with Joe Carlsmith's report, which sets out the misalignment argument step by step. Read "1 Introduction" up to "1.1 Preliminaries", then section 8, "Probabilities". His six premises don't match the seven in the list above one to one. In section 8, notice how he judges each premise, and the worries about many-step arguments he raises.

- [[../Lenses/carlsmith-is-power-seeking-ai-an-existential-risk|Is Power-Seeking AI an Existential Risk? (Joe Carlsmith)]]

Nate Soares, of the Machine Intelligence Research Institute, puts the disjunctive view. Read the whole post, and notice what he says to the objection that his steps are correlated.

- [[../Lenses/AFSRA - AGI ruin scenarios are likely (and disjunctive)|AGI ruin scenarios are likely (and disjunctive) (Nate Soares)]]

Misuse is a separate route with premises of its own. If you haven't seen it argued, read the opening of "2 Malicious Use" and "2.1 Bioterrorism" in this 2023 overview from the Center for AI Safety, stopping at "2.2 Unleashing AI Agents".

- Optional: [[../Lenses/arxiv-an-overview-of-catastrophic-ai-risks|An Overview of Catastrophic AI Risks (Center for AI Safety)]]

The cards add a list of weak points in the standard argument, replies to common objections, and a look at when splitting a forecast into stages misleads.

- Going further: [Counterarguments to the basic AI x-risk case (AI Impacts)](https://aiimpacts.org/counterarguments-to-the-basic-ai-x-risk-case/): Katja Grace sets out the basic case in three parts and lists gaps in each. Read the opening outline, then skim the headings A to D and read any that interest you.
- Going further: [[../Lenses/Risks from power-seeking AI|Risks from power-seeking AI systems (80,000 Hours)]]: 80,000 Hours' replies to common objections, several of them in the list above. Read "What are the arguments against working on this problem?"; each objection is in a box you open.
- Going further: [Testing the multiple stage fallacy (Astral Codex Ten)](https://www.astralcodexten.com/p/testing-the-multiple-stage-fallacy): Scott Alexander on when breaking a forecast into stages helps and when it misleads. Read the whole post.
