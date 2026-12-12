---
id: 'd87e75bc-adf0-45d9-b58a-6da11fa9859b'
title: "Prepare for Meeting 1: the cases"
duration_minutes: 20
tldr: "The six excerpts for the Week 1 meeting. Read them and pick the one your team will question together."
summary_for_tutor: "The six case excerpts for the Week 1 group meeting, each with why it was chosen and its difficulty in stars. In the meeting, teams write the questions a reader would need to understand their excerpt; they do not answer them. If the learner asks for help choosing, ask what they want to practise and how much difficulty they want, and do not explain the excerpts: working out what they don't understand is the meeting's task."
tags:
  - wip
---
%% Example built 12 Dec for Olga's to-do (11 Dec, priority 2). Case texts and "Why this case" paragraphs copied from the Cases tab of [[../meetings/Context Accelerator/Meeting 1]]; course locations from its facilitator notes. Cases 3 and 5 are quoted in Text segments because their sources could not be imported (ELK Google Doc is bot-walled, SB 1047 pages came back empty). %%

#### Text
content::
In the Week 1 meeting, your team works on one of the six short excerpts below: together you write the questions a reader would need to ask to understand it. Read them now, pick the one you would like to work on, and tell your group in Slack before the meeting. The meeting practises how to read a difficult text, not the topic itself, so you don't need to understand your excerpt beforehand.

The stars show how hard each case is. Case 6 is meant to stay partly unclear, even at the end of the meeting.

#### Text
content::
\## Case 1. AI awareness case ★☆☆☆☆

**Why this case:** This relatively straightforward excerpt is a good starting point if you want to see how the meeting's way of questioning a text works. The text contains few non-obvious logical transitions, and readers familiar with different perspectives on AI development and risks should generally be able to follow the author's reasoning without a structured analysis.

You have read this excerpt already, in 1.4 AI timelines. %% No link: on staging, both a wikilink and a /courses/... link to the AI timelines lens resolved to the archived variant module c-acc-var-d-m1-block2. %%

#### Article
source:: [[../articles/thezvi-quickly-theres-no-time]]
from:: There are good reasons to care about all of these timelines.
to:: Dead, on the other hand, is dead.

#### Text
content::
\## Case 2. Conceptual AI safety case ★★☆☆☆

**Why this case:** This excerpt illustrates how familiarity with a general concept (Goodhart's law) can create an illusion of understanding. The authors explicitly identify ambiguous terminology and the failure to distinguish between different mechanisms as reasons why Goodhart effects are often poorly understood.

The whole paper comes later in the course, in Week 3: [[../Lenses/C-Acc L1 M3 - Categorizing variants of Goodhart's law|Categorizing variants of Goodhart's law]].

#### Article
source:: [[../articles/manheim-categorizing-variants-of-goodharts-law]]
from:: The discussion of causal relationships is important for a different class of situations
to:: This further reduces the usefulness of selection using the metric for acheiving the original goal.

#### Text
content::
\## Case 3. Technical alignment case ★★★☆☆

**Why this case:** Eliciting Latent Knowledge (ELK) is recognised as a difficult problem to understand within the AI safety community. One source of difficulty is that readers may understand the illustrative examples of ontology mismatch without understanding why they constitute an alignment problem.

> The paradigmatic example of an ontology mismatch is a deep change in our understanding of the physical world. For example, you might imagine humans who think about the world in terms of rigid bodies and Newtonian fluids and "complicated stuff we don't quite understand," while an AI thinks of the world in terms of atoms and the void. Or we might imagine humans who think in terms of the standard model of physics, while an AI understands reality as vibrations of strings. We think that this kind of deep physical mismatch is a useful mental picture, and it can be a fruitful source of simplified examples, but we don't think it's very likely.
>
> We can also imagine a mismatch where AI systems use higher-level abstractions that humans lack, and are able to make predictions about observables without ever thinking about lower-level abstractions that are important to humans. For example we might imagine an AI making long-term predictions based on alien principles about memes and sociology that don't even reference the preferences or beliefs of individual humans. Of course it is possible to translate those principles into predictions about individual humans, and indeed this AI ought to make good predictions about what individual humans say, but if the underlying ontology is very different we are at risk of learning the human simulator instead of the "real" mapping.
>
> Overall we are by far most worried about deeply "messy" mismatches that can't be cleanly described as higher- or lower-level abstractions, or even what a human would recognize as "abstractions" at all.

Paul Christiano, Ajeya Cotra and Mark Xu (2021), [*Eliciting latent knowledge: How to tell if your eyes deceive you*](https://docs.google.com/document/d/1WwsnJQstPq91_Yh-Ch2XRL8H_EpsnjrC1dwZXR37PC8/edit)

#### Text
content::
\## Case 4. Deconfusion case ★★★☆☆

**Why this case:** This excerpt presents a counterintuitive claim whose justification relies on distinctions between training objectives, preferences and the evaluation of actions. Understanding the argument requires reconstructing several causal links that the author leaves implicit.

#### Article
source:: [[../articles/janus-simulators]]
from:: Say you’re told that an agent
to:: related to the text prediction objective.[^note-janus-14]

#### Text
content::
\## Case 5. AI governance & policy case ★★★★☆

**Why this case:** This excerpt introduces a different kind of difficulty in understanding texts. Understanding a policy document requires distinguishing between the meaning of its provisions, their practical implications and the assumptions behind them.

> (b) Before using a covered model or covered model derivative for a purpose not exclusively related to the training or reasonable evaluation of the covered model or compliance with state or federal law or before making a covered model or covered model derivative available for commercial or public, or foreseeably public, use, the developer of a covered model shall do all of the following:
>
> (1) Assess whether the covered model is reasonably capable of causing or materially enabling a critical harm.
>
> (2) Record, as and when reasonably possible, and retain for as long as the covered model is made available for commercial, public, or foreseeably public use plus five years information on the specific tests and test results used in the assessment pursuant to paragraph (1) that provides sufficient detail for third parties to replicate the testing procedure.
>
> (3) Take reasonable care to implement appropriate safeguards to prevent the covered model and covered model derivatives from causing or materially enabling a critical harm.
>
> (4) Take reasonable care to ensure, to the extent reasonably possible, that the covered model's actions and the actions of covered model derivatives, as well as critical harms resulting from their actions, can be accurately and reliably attributed to them.

California Senate Bill 1047 (2024), enrolled text, [LegiScan](https://legiscan.com/CA/text/SB1047/2023)

#### Text
content::
\## Case 6. Conceptual AI safety case ★★★★★

**Why this case:** The Sharp Left Turn is an example of an AI safety concept whose difficulty is widely acknowledged within the research community. The author describes a pattern of learning and optimisation that is expected to occur across very different systems and underlie several alignment failure modes. Understanding this pattern requires working with unfamiliar abstractions and reasoning about their interdependencies.

You should not expect to fully understand the proposed mechanism, before or after the meeting. The whole post comes later in the course, in Week 3: [[../Lenses/C-Acc L1 M3 - Sharp left turn|Sharp left turn]].

#### Article
source:: [[../articles/soares-a-central-ai-alignment-problem-capabilities-generalization-and-the-sharp-left-turn]]
from:: Why does alignment fail while capabilities generalize
to:: there's no analogously-strong attractor well pulling the AGI's objectives towards your preferred objectives.
