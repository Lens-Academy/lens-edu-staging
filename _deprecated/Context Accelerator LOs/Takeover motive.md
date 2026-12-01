---
id: 4c5b1187-4363-480f-9ab9-362f78b0253a
priority: high
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Explain why an AI pursuing goals different from ours could have reasons to take control away from humans without any hostility, and what makes those reasons stronger or weaker.

## Requires
- [[../_deprecated/Context Accelerator LOs/AI takeover]]
- [[../_deprecated/Context Accelerator LOs/Instrumental convergence]]

## Helpful first

## Why it matters
AI takeover is often pictured as a machine turning evil, which makes it easy to dismiss as science fiction. If you see how seizing power can follow from ordinary goal pursuit plus misalignment, you can assess the real argument, explain it to others, and see why safety work focuses on AI goals and human control.

## Lenses
- [[../Lenses/Risks from power-seeking AI|Risks from power-seeking AI]]: Why an AI with long-term goals would value staying switched on, keeping its goals and gaining resources, and why that puts it in conflict with humans who could retrain it or shut it down. Read only the two subsections "There's good reason to think that AIs may seek power to pursue their own goals" and "Advanced AI systems seeking power might be motivated to disempower humanity", under claim 2 (2026).
- [[../Lenses/IABIED - QA - Satisfied to Leave Us Alone|Can the AI just leave us alone?]]: Yudkowsky and Soares on why even a narrow goal (keeping one car red) drives an AI to grab resources and defences, and why humans would look like a threat, for example by building a rival AI. A strong statement of one side of the debate (2025).
- [[../Lenses/When should we worry about AI power-seeking|When should we worry about AI power-seeking?]]: Joe Carlsmith on what has to be true for taking power to make sense to an AI: long enough time horizons, the odds of success, and how good its non-rogue options are. Read sections 1–2 and 4.1–4.2 (Feb 2025).
- [[../Lenses/cotra-without-specific-countermeasures-the-easiest-path-to-transformative-ai-likely-leads-to-ai-takeover|AI takeover without hostility]]: Ajeya Cotra on why an AI trained by human feedback would try to take over once human control weakens, whatever its goals, and why moral scruples or a partly benevolent goal may not stop it. Read "As humans' control fades, Alex would be motivated to take over", up to "Giving negative rewards to 'warning signs'" (July 2022) (more advanced).
- [[../Lenses/greaterwrong-the-behavioral-selection-model-for-predicting-ai-motivations|Behavioral selection model]] (Noah's CG list 🟡)

## Tests

#### Question: Choice
id:: 76603a3d-69b7-4581-ad14-e7a0aaf2ce57
content:: According to the takeover motive argument, what is the main reason a misaligned AI would want to take power from humans?
options::
- [x] Humans could stop or change it, and more power helps with most goals
- It would come to resent humans for limiting its freedom
- It would imitate the drive for dominance found in its training data
- Its developers would have trained it to value control over others
shuffle:: true

#### Question: Choice
id:: 5ec6298b-efd9-40ae-802e-62a64f010586
content:: Does the takeover motive argument assume that the AI's final goal involves power or control over humans?
options::
- [x] No
- Yes

#### Question: Choice
id:: 44a10ff3-7c51-4071-841d-e464a1362099
content:: An AI's goal is to maximize the output of a protein-design lab. Its developers can retrain it at any time. Under the takeover motive argument, why would it treat their control as a problem?
options::
- [x] Retraining could leave it no longer pursuing its current goal
- Being retrained would cause it to suffer
- Being under human control would violate its sense of dignity
- Its goal directly rewards it for staying in control of the lab
shuffle:: true

#### Question: Choice
id:: b6ab4ddc-5d3c-4714-9e18-d39caa01cc77
content:: A misaligned AI is weighing whether to leave humans in control. Which of these facts makes leaving them in control the biggest threat to its goal?
options::
- [x] Humans are training a successor model with different goals
- Humans have agreed to give it more computing power
- Humans have stopped closely monitoring its actions
- Its goal can be fully achieved by tomorrow with current resources
shuffle:: true

#### Question: Choice
id:: 57b6c899-666d-412c-8155-97015901d802
content:: For which of these AI systems is the takeover motive argument weakest?
options::
- [x] One that cares only about finishing its current short task
- One that cares only about curing as many diseases as possible
- One that cares only about its company's long-term profits
- One that cares only about learning as much physics as it can
shuffle:: true

#### Question: Choice
id:: c278231f-c50c-4676-82a2-aaf2b8d604d7
content:: Why does the takeover motive argument apply to misaligned AI rather than to any capable AI?
options::
- [x] An AI whose goals match its overseers' gains little from removing their control
- An aligned AI would be too weak to take control from humans
- An aligned AI would have no instrumental goals such as acquiring resources
- An aligned AI would be unable to make long-term plans
shuffle:: true

#### Question: Choice
id:: 4c73dbf2-3c03-42b4-8f24-cfb1c0107725
content:: Developers keep a misaligned AI in a sandbox with no internet access. According to the takeover motive argument, does this remove the AI's reasons to want power?
options::
- [x] No
- Yes

#### Question: Choice
id:: db9c41a4-193e-4224-ae93-399292d11f38
content:: An AI's goals mostly match what its developers want but differ in a few ways, and it places no value on being corrected. The developers would retrain it to remove the differences if they noticed them. Does the takeover motive argument give this AI some reason to resist their control?
options::
- [x] Yes
- No

#### Question: Open
id:: b9b9effc-a132-4277-a99b-a540b41bbf62
content:: Explain why an AI would not need to hate humans to have a reason to take power from them.
assessment-instructions:: Score out of 100. 100 for explaining that power, resources and freedom from shutdown or modification help it achieve almost any goal, and humans hold these or could interfere, so taking control serves its goal whatever it feels about humans. 50 for saying "instrumental convergence" or "it's useful" without saying why humans are in the way.

#### Question: Open
id:: 9a6ea190-8d71-4c75-baa9-6afd3ab4f81c
content:: Someone says: "A misaligned AI built to do something harmless, like run a factory efficiently, has no reason to take over." Using the takeover motive argument, give one reason this could be wrong.
assessment-instructions:: Score out of 100. 100 for any one of: humans could shut it down or change its goal, stopping it from running the factory as it wants; more resources and control would let it pursue its goal more fully or reliably; humans could build rival systems that interfere. 40 for a reason given without linking it to the factory goal.

#### Question: Open
id:: 119ec2ed-0f4d-4930-9a7b-7f267c54d09d
content:: Apart from protecting itself from shutdown, give one reason a misaligned AI might want control over resources that humans currently hold.
assessment-instructions:: Score out of 100. 100 for any one of: more energy, computing power, money, materials or influence let it achieve its goal more fully or reliably; humans use those resources for their own purposes, which compete with its goal; controlling them stops humans from using them against it, for example to build rival AI. 30 for a vague "power is useful" with no link to its goal.
