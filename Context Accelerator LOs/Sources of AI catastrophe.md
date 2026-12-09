---
id: bb91e155-3265-48b1-b004-c9a4db484055
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Have a picture of the main places an AI catastrophe could come from. An AI could competently pursue goals nobody intended; people could give an AI harmful goals; competition and other pressures could push many actors toward an outcome none of them wanted; or an AI could make a serious mistake because it isn't capable enough. Know how the familiar labels misalignment, misuse, structural risk and accident map onto these, and why mistakes count even for existential risk.

Most safety proposals address one of these sources and leave the others open. Telling which source a worry or a plan is about helps you see what it covers and what it misses, and notice when two people who both say they're worried about AI are worried about different things.

**What you'll be able to do:**
- When asked, name the four **sources of catastrophe** and say in a sentence what each one is.
- Given a short scenario of AI causing serious harm, or a remark that alludes to one, say which of the **sources of catastrophe** it fits best and give the reason in a sentence, or say which sources combine in it.
- Given one of the **common labels**, say which of the **sources of catastrophe** it usually refers to, and where the fit is loose.
- When asked, say in a sentence or two why mistakes from lack of capability are counted as a possible source of existential risk, and give an example of a setting where they could be.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Sources of catastrophe:**
- AI competently pursuing goals nobody intended
- people giving AI harmful goals
- structural dynamics, such as competition, that push many actors toward outcomes none of them want
- mistakes from AI that isn't capable enough for the job it's given

**Common labels:**
- misalignment
- misuse
- accident
- structural risk

**Common confusions:**
- "If AI is aligned and nobody misuses it, there's nothing left to worry about."
- "AI mistakes are just bugs, so they can't be catastrophic."
- "Every AI catastrophe has exactly one source."

%% Not covered here: concrete stories of how a catastrophe would unfold and where it could be stopped ([[Threat models]]); how competition pushes companies and countries toward speed over safety ([[AI race dynamics]]); a small group using AI to seize power ([[Power concentration]]). %%

%% Why this node, and why these parts: We're including this node because people use "AI risk" for very different worries, and a simple split by where the harm comes from lets learners sort them, see which a given plan addresses, and stop talking past each other; Threat models builds on it. The four sources are the core, so the node asks learners to name them and to classify scenarios, including mixed ones, since real stories often combine sources and we don't want the split overlearned. The common labels are there because they're the words learners will meet, and they don't line up neatly: "accident" in particular is used both for misaligned behaviour and for capability mistakes. Mistakes get their own ability because it's the source people most often dismiss for existential risk, and the scope note asks for the reason (AI built into high-stakes systems such as nuclear command and control). The confusions are the ways people narrow the picture. We left out why misaligned goals arise (Module 3), the detail of race dynamics and power grabs (their own nodes), and full taxonomies such as Hendrycks et al.'s four categories, which would add terms without adding a skill. %%

## Self-check
When you hear a story of how AI could cause a catastrophe, how easily can you say where the harm comes from?
- Easily, even for mixed cases, and I could say which kinds of safety work would and wouldn't help. → mastered
- I know terms like misuse and misalignment, but I'm not sure how all the kinds fit together. → check
- I know AI could go wrong in different ways, but I couldn't sort them. → prime
- I haven't really thought about it. → learn

## Requires

## Helpful first

## Lenses
People who say they're worried about AI often mean different things. Start with the "Risk areas" section of Google DeepMind's safety approach, whose four areas match this node's four sources closely. Look at what each definition turns on: who intends the harm, and whether the AI knows it is causing it. Notice too why the authors rate severe harm from mistakes as less likely than from misuse or misalignment.

- [An Approach to Technical AGI Safety and Security (Google DeepMind, Alignment Forum)](https://www.alignmentforum.org/posts/3ki4mt4BA6eTx56Tc/deepmind-an-approach-to-technical-agi-safety-and-security)

Next, Remco Zwetsloot and Allan Dafoe add structural risk to the older split into misuse and accidents. Read up to the heading "AI's Effect on Structure". Notice what kind of failure they call an accident, and what they say both older views leave out.

- [Thinking About Risks From AI: Accidents, Misuse and Structure (Lawfare)](https://www.lawfaremedia.org/article/thinking-about-risks-ai-accidents-misuse-and-structure)

If you can't see how an AI that isn't good enough could feed into a catastrophe, read this short piece on AI in nuclear early warning. Notice why a system might misread a nuclear crisis, and why its human overseers might not catch the error.

- Optional: [What happens if AI goes nuclear? (Chatham House)](https://www.chathamhouse.org/publications/the-world-today/2025-06/what-happens-if-ai-goes-nuclear)

Read the next post if you tend to look for one culprit in each story. Notice why the outcome in Katja Grace's example needs both the business owner and the AI.

- Optional: [Misalignment and misuse: whose values are manifest? (AI Impacts)](https://aiimpacts.org/misalignment-and-misuse-whose-values-are-manifest/)

The common labels don't line up neatly with the four sources. The cards add a critique of the labels and two other ways of dividing the risks.

- Going further: [Why I hate the "accident vs. misuse" AI x-risk dichotomy (Alignment Forum)](https://www.alignmentforum.org/posts/6bpW2kyeKaBtuJuEk/why-i-hate-the-accident-vs-misuse-ai-x-risk-dichotomy-quick): a short post by David Krueger, who thinks most AI existential risk is structural, on what the words "accident" and "misuse" wrongly suggest.
- Going further: [[../Lenses/safety-ai-risks-that-could-lead-to-catastrophe-cais|An Overview of Catastrophic AI Risks (CAIS)]]: the Center for AI Safety's different four-way split into malicious use, AI race, organizational risks and rogue AIs. Read the summary of the four categories at the top, and "Military AI Arms Race" in section 3, where automated retaliation and "flash wars" mix competition with automated systems behaving unexpectedly.
- Going further: [[../Lenses/AI Safety Atlas - Risks - Risk Decomposition|Risk Decomposition (AI Safety Atlas)]]: sorts risks by cause (misuse, misalignment and systemic) and by severity, and notes that many documented risks don't fit cleanly into one category.
