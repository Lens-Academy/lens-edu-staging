---
id: 11e548a0-c9fb-434e-b826-0d9dd0542da4
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand what interpretability research tries to do: look inside an AI model to see how it arrives at what it does, rather than judging it only by its behavior. Know the basic ideas it works with and roughly how far it had got by December 2026. Understand how it could help catch a model whose real goals differ from what it shows, and why researchers disagree about how much safety can rest on it.

Many plans for making advanced AI safe assume that we'll eventually be able to check what a model is doing, instead of trusting how it behaves in tests. Knowing what interpretability can and can't do yet helps you judge how much weight such plans can bear, and read news of breakthroughs without over- or underrating them.

**What you'll be able to do:**
- Given one of the **basic ideas**, say in a sentence what it is and what it lets researchers do with a model.
- When asked, say in two or three sentences why looking inside a model could catch misalignment that testing its behavior can miss, and which half of the alignment problem, inner or outer, it mainly works on. For example, a model that behaves well because it can tell it's being watched would pass behavioral tests.
- Given one of the **safety uses**, say what interpretability would look for in that use and what kind of problem it would help catch.
- Given a claim about what interpretability can do today (for example, "researchers can now read an AI's goals"), say whether it overstates or understates the field as of December 2026, drawing on **where the field stood in December 2026** and the **limits**.
- Given one of the **limits**, say in a sentence or two what it is and how it restricts what interpretability can show or be trusted for.
- Given one of the **views on how far to rely on interpretability**, or a remark that alludes to one, say what it claims and one argument or piece of evidence its holders point to.

**Basic ideas:**
- features
- circuits
- probes
- steering
- methods that translate a model's internal activity into plain language

**Safety uses:**
- auditing a model before release for hidden goals or unwanted traits
- monitoring a model in use for misaligned reasoning it doesn't state, such as deception or noticing that it is being tested
- checking whether what a model says about itself, such as its reasons for an answer, matches what happens inside it
- tracing the cause of a bad behavior so it can be fixed

**Where the field stood in December 2026:**
- features for many concepts found in large production models, and behavior changed by steering them
- the steps behind some specific behaviors traced, though only part of what the model computes
- in tests where researchers had trained a hidden objective into a model, auditors using interpretability tools sometimes found it
- tools used in labs' pre-release audits and in monitoring, where they have flagged things models didn't say, but not yet reliable enough to be the main defence
- the leading teams moving from trying to fully reverse-engineer models toward narrower, practical uses

**Limits:**
- far from reading a model's goals or explaining most of what it computes
- methods that work on today's models may not work on much larger or more capable ones
- finding nothing doesn't show that nothing is there
- explanations from the tools can be wrong, or include invented details
- a model trained against the tools could learn to hide from them
- methods that look strong in demonstrations can do worse than simpler methods on practical tasks
- what is learned about how models work can also be used to make them more capable

**Views on how far to rely on interpretability:**
- that it is needed to know whether advanced models are safe, and could become a reliable check, an "MRI for AI", within years
- that it won't reliably find deception in much more capable systems, but is worth having as one safeguard among several
- that it is unlikely to help in time with the most capable systems, and does more for capabilities and for companies' reputations than for safety

%% Not covered here: whether interpretability already has a paradigm ([[Pre-paradigmatic alignment]]); reading a model's chain of thought ([[Chain-of-thought monitoring]]); auditing for hidden objectives as a kind of test ([[AI evaluations]]); persona features found inside models ([[Emergent misalignment]], [[Personas and simulators]]); how features and sparse autoencoders work in technical detail. %%

%% Why this node, and why these parts: Interpretability is one of the largest safety agendas and the one most often offered as the eventual answer to "how would we know a model is safe?", so learners need to know what it is, what it has actually delivered and how much a plan can lean on it. The basic ideas are names only, at the level of intuition (the scope note rules out technical detail; Level 1 already tells the sparse-autoencoder and Golden Gate Claude story); we added methods that turn activations into plain language because they are now one of the main tools used in audits. The safety uses carry the theory of change and tie it to the inner half of the alignment problem; the ability on behavioral testing says why looking inside matters at all. The state of the field is a dated list because the honest answer to "how far has it got?" changed a lot in 2025–26 (real use in audits, alongside a retreat from full reverse-engineering); questions should test kinds of achievement, not dates or percentages. The limits get the most weight, since overrating interpretability is the more common mistake among newcomers and the hype-then-disappointment pattern (sparse autoencoders) is worth recognising; dual use is included as a limit because critics make it a main objection. The disagreement is set out as three positions (Amodei's "MRI for AI", Nanda's "not reliable, but one layer among several", Leahy's skeptical view), unnamed in the list and sourced in the notes file, so no side reads as the course's. We left out the pragmatic-vs-ambitious research debate as a view of its own (it appears as a fact in the state list, and overlaps the second view), technical obstacles such as superposition, and specific results on persona features and introspection beyond the "checking self-reports" use. %%

## Self-check
How well could you explain what interpretability can and can't yet tell us about whether an AI model is safe?
- I could explain its main methods and recent results, and argue both sides of how much safety plans should rely on it. → mastered
- I know what it tries to do and its main methods, but I'd struggle to say how far it has got or where it falls short. → check
- I've heard of it, but I couldn't say how it would help catch a misaligned model. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
Interpretability tries to see how a model reaches its outputs by looking inside it. This module's first level told the Golden Gate Claude story; these readings go further.

Dario Amodei, Anthropic's CEO, puts the most hopeful view. Read the opening, "The Dangers of Ignorance" and "A Brief History of Mechanistic Interpretability". The lens calls the history optional, but read it here: it introduces several of the basic ideas above.

- [[../Lenses/darioamodei-dario-amodei-the-urgency-of-interpretability|The Urgency of Interpretability (Dario Amodei)]]

Jack Lindsey's December 2026 update on the priorities of Anthropic's interpretability team shows where the field stood then. Notice what the team has stopped trying to do, and how far it trusts its tools.

- [Interpretability team priorities update (Anthropic)](https://transformer-circuits.pub/2026/priorities-update/)

Neel Nanda, who leads Google DeepMind's mechanistic interpretability team, replies to Amodei with the middle view. His reasons overlap with the limits above but aren't the same list.

- [[../Lenses/Interpretability Will Not Reliably Find Deceptive AI|Interpretability Will Not Reliably Find Deceptive AI (Neel Nanda)]]

If the skeptical view is new to you, watch Connor Leahy put it to interpretability researchers in March 2023.

- Optional: [[../Lenses/MI for AGI Safety|Mechanistic Interpretability for AGI Safety (Connor Leahy)]]

The cards go further into the newest tools and into why one team changed course.

- Going further: [Natural Language Autoencoders: Turning Claude's thoughts into text (Anthropic)](https://anthropic.com/research/natural-language-autoencoders): Anthropic's May 2026 write-up of a tool that turns a model's internal activity into readable text, with its use in audits and its known flaws. Read it all.
- Going further: [[../Lenses/nanda-a-pragmatic-vision-for-interpretability|A Pragmatic Vision for Interpretability (Google DeepMind)]]: the Google DeepMind team on why it turned away from fully reverse-engineering models, and what it learned from sparse autoencoders. Read the "Executive Summary", "Why Pivot?" and "Case Study: Sparse Autoencoders".
