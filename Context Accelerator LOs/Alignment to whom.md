---
id: cbb8a803-e28b-47d0-a906-626f44cddab7
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand that calling an AI "aligned" leaves two questions open: whose goals it should serve, and what about those goals it should aim at. The candidates range from a single user, through the company that makes it and a government, to humanity as a whole; the targets range from literal instructions to people's deeper interests and values. Know the main research proposals for aiming at what people would want on reflection, and corrigibility, which some researchers propose instead of aiming at values.

Many plans for AI treat getting alignment to work as the hard part and the target as settled. Knowing the options lets you ask of any such plan who the AI would end up serving, and what that would mean for everyone else.

**What you'll be able to do:**
- Given one of the **possible principals**, say in a sentence what it would mean for an AI to be aligned with them, and give one way their goals could conflict with another principal's.
- Given one of the **kinds of target**, say in a sentence what an AI aiming at it would try to satisfy, and give a case where it comes apart from another kind on the list.
- Given a description of an AI system or a plan for one, say which of the **possible principals** and which of the **kinds of target** it is aligned to, and what in the description points to them.
- Given one of the **research proposals**, say in a sentence or two what it proposes the AI aim at, and the main difficulty people raise with it.
- When asked, say in a sentence or two how aiming for a corrigible AI differs from aiming at good values, and one reason some researchers prefer it.

**Possible principals:**
- an individual user
- the company that builds or deploys the AI
- a government or state
- humanity as a whole

**Kinds of target:**
- instructions
- expressed intentions
- revealed preferences
- informed or idealized preferences
- interests or wellbeing
- moral values

**Research proposals:**
- coherent extrapolated volition
- indirect normativity
- setting an AI's principles through public input (such as Collective Constitutional AI)

%% Not covered here: the different senses of "alignment" ([[Definitions of AI alignment]]); how AI aligned to a few could concentrate power or fix values in place ([[Power concentration]], [[Value lock-in]]); how corrigibility works and why it's hard (Corrigibility). %%

%% Why this node, and why these parts: We're including this node because "aligned with human values" hides a choice that matters as much as whether alignment works: an AI that does exactly what one company or government wants is a success by one definition and a disaster by another. The principals are the four the scope note names and are the ones live debates turn on; the conflict between them is the point, so the first ability asks for one. The kinds of target follow Iason Gabriel's 2020 list, because it is the standard way of splitting "what we want" and each item comes apart from its neighbours in ways that matter (an AI following instructions vs. serving interests). The research proposals are the scope note's (idealized values sits in the targets list to avoid a duplicate), plus public-input processes because they are the main concrete attempt to align to "humanity" rather than one party. Corrigibility gets one ability and no detail, as the main alternative to aiming at values, since it is taught in Module 3. We left out moral realism and metaethics, social choice theory, and Critch's single/multi delegation framing: useful, but beyond what most people working on AI safety need here. %%

## Self-check
When someone says AI should be aligned "with human values", how well could you lay out whose values and what kind of target they might mean?
- Easily: I could set out the main options and proposals, and argue which a given lab's plan should aim for. → mastered
- I know it's an open question and could name some options, but not the research proposals. → check
- I've noticed the question, but haven't thought much about the possible answers. → prime
- It hasn't occurred to me to ask. → learn

## Requires

## Helpful first

## Lenses
Calling an AI "aligned with human values" leaves open whose goals it serves and what about those goals it aims at. Start with section 3 of Iason Gabriel's paper, "The Goal of Alignment". For each of its six targets, look for the case where it comes apart from the one before.

- [Artificial Intelligence, Values, and Alignment (Minds and Machines)](https://link.springer.com/article/10.1007/s11023-020-09539-2)

Next, Katja Grace summarises Nick Bostrom's chapter on aiming an AI at what we would want after more thought. Read "Summary", "Another view" and the first note. Notice what indirect normativity hands over to the AI.

- [Superintelligence 23: Coherent extrapolated volition (LessWrong)](https://www.lesswrong.com/posts/EQFfj5eC5mqBMxF2s/superintelligence-23-coherent-extrapolated-volition)

Read the next one if you haven't seen a lab take its AI's principles from the public. Read up to "Training and Evaluating a Model Aligned with Public Input" and skim "Lessons Learned" for the judgment calls the organisers still made.

- Optional: [Collective Constitutional AI: Aligning a Language Model with Public Input (Anthropic)](https://www.anthropic.com/research/collective-constitutional-ai-aligning-a-language-model-with-public-input)

To try the node's questions on a real plan, read "A brief summary of the new constitution". Ask which principals it names, and notice where it ranks human oversight against good values.

- Optional: [[../Lenses/anthropic-claudes-new-constitution|Claude's new constitution (Anthropic)]]

The cards below take positions: one argues for corrigibility as an AI's only goal, one maps the question onto many AIs and many people, and one argues it can wait.

- Going further: [Max Harms on why teaching AI right from wrong could get everyone killed (80,000 Hours)](https://80000hours.org/podcast/episodes/max-harms-miri-superintelligence-corrigibility/): a MIRI researcher argues for making corrigibility an AI's only goal, and says why he still thinks it dangerous. Listen to "Max's best hope: corrigibility as stepping stone to alignment" and "Corrigibility is both uniquely valuable, and practical, to train" (1:27:53–1:45:06), and "Corrigibility is also terribly risky due to misuse risk" (1:51:38–1:58:57).
- Going further: [[../Lenses/AI Safety Atlas - Strategies - Appendix Long-term Questions|Appendix: Long-term questions (AI Safety Atlas)]]: alternatives to CEV that aggregate or blend today's values instead of extrapolating them, and what changes when one or many AIs serve one or many people. Read "Alignment to what?" and "Alignment to whom?".
- Going further: [[../Lenses/IABIED - QA - Aligned to Whom|Aligned to whom? (If Anyone Builds It, Everyone Dies)]]: Yudkowsky and Soares argue the question is moot while no one can reliably give an AI any goal, and warn against tying it to the case for halting development.
