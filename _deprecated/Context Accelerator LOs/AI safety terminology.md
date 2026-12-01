---
id: 4d258518-42dc-4ac6-bf4c-b5f8dc904e35
priority: medium
courses:
  - "[[../../courses/in-development/Context Accelerator]]"
---
Distinguish AI safety, alignment, AI ethics, responsible AI and AI security, explain where they overlap, and recognise which communities tend to use each term.

## Requires

## Helpful first
- [[../../Context Accelerator LOs/AI alignment]]

## Why it matters
These terms are used loosely, and the same word can mean very different work. A learner who can tell them apart can judge what a team, law or commitment actually covers, notice when two communities are talking past each other, and avoid assuming that work on one problem addresses another.

## Lenses
- [[../../Lenses/AI Safety Atlas - Strategies - Definitions|Definitions]]: how AI safety, alignment, ethics and control differ: safety as the widest field, alignment as one part of it, ethics as the question of which goals are worth pursuing, and why loose terms make safety washing easier.
- [There are two factions working to prevent AI dangers. Here's why they're deeply divided (Vox)](https://www.vox.com/future-perfect/2022/8/10/23298108/ai-dangers-ethics-alignment-present-future-risk): Kelsey Piper on the AI ethics camp (bias, privacy, harms from systems in use now) and the alignment camp (losing control of more powerful systems), where their work overlaps and why they distrust each other (August 2022).
- [AI Safety Is Becoming AI Security (Center for AI Policy)](https://www.centeraipolicy.org/work/ai-safety-is-becoming-ai-security): why "security" implies an adversary and "safety" covers faults with no attacker, what the UK left out when it renamed its AI Safety Institute, and the case that a security-only focus misses risks like deception and resistance to shutdown (February 2025).
- [The Difference Between AI Safety and Responsible AI (The Batch)](https://www.deeplearning.ai/the-batch/the-difference-between-ai-safety-and-responsible-ai): Andrew Ng, a leading critic of the safety framing, on why he prefers "responsible AI", which puts the burden on how people build and use AI rather than on the technology itself (February 2025).
- [AI Safety vs. AI Security: Demystifying the Distinction and Boundaries (arXiv)](https://arxiv.org/html/2506.18932v1): how machine learning researchers separate accidental failures (safety) from deliberate attacks such as prompt injection, data poisoning and model theft (security), and how each can cause the other; read sections 1–4 and the case studies (June 2025) (more advanced).

## Tests

#### Question: Choice
id:: e76bfe0b-96d6-4ddc-8e45-a5c88d7fa9ce
content:: Among people concerned with existential risk, what does "AI safety" usually refer to?
options::
- [x] Preventing catastrophic harm from advanced AI, such as loss of control
- Protecting deployed AI systems from hackers and data theft
- Making automated decisions fair across demographic groups
- Certifying AI products as meeting consumer protection law
shuffle:: true

#### Question: Choice
id:: 88b335e7-6dc0-4830-981d-c2a32b564f7c
content:: How do most researchers describe the relationship between AI alignment and AI safety?
options::
- [x] Alignment is one part of the wider field of AI safety
- AI safety is one part of the wider field of alignment
- Alignment covers misuse by people; safety covers accidents
- Alignment is a branch of AI ethics, not of AI safety
shuffle:: true

#### Question: Choice
id:: e347debc-0b62-42f5-9f96-00ff727290c0
content:: A company builds an AI system that does exactly what the company intends, and the company uses it to run a disinformation campaign. In the usual sense of the term, is this an alignment failure?
options::
- [x] No: the system pursues its developer's goals, so the harm is misuse
- Yes: a system that helps cause serious harm is misaligned

#### Question: Choice
id:: 869f2fc9-3f26-4f0d-ba5a-698195a25be2
content:: People often contrast the "AI ethics" and "AI safety" communities. What is the usual contrast?
options::
- [x] Ethics stresses harms from today's systems; safety, risks from more capable future ones
- Ethics stresses technical methods; safety, philosophical and legal questions
- Ethics stresses misuse by people; safety, bias in training data
- Ethics stresses government rules; safety, practices inside companies
shuffle:: true

#### Question: Choice
id:: 9e425fba-3591-4494-ae2f-9c815ed594a4
content:: Which of these is an AI security problem, as machine learning security researchers use the term?
options::
- [x] Hidden text on a web page tricks an AI agent into leaking files
- A hiring model ranks applicants from some groups unfairly
- A model learns to pursue a proxy for its intended goal
- A company publishes principles for how it will use AI
shuffle:: true

#### Question: Choice
id:: a1c15990-a9a9-4c98-aa37-aac3a2bc91d9
content:: Who most commonly uses the term "responsible AI"?
options::
- [x] Companies and public bodies describing principles and governance for AI use
- Researchers studying whether advanced AI could deceive its developers
- Security teams testing AI systems against outside attackers
- Philosophers debating whether AI systems can have moral status
shuffle:: true

#### Question: Choice
id:: eeb6ecaa-254f-45fd-997a-f6c327d60fc7
content:: In February 2025 the UK renamed its AI Safety Institute the AI Security Institute. What focus did the government say the new name reflected?
options::
- [x] Serious risks such as weapons and cyberattacks, no longer bias or free speech
- Protecting government computer systems, no longer testing AI models
- Both its old safety work and new security work, including bias and fairness
- Risks to individual consumers, no longer national security risks
shuffle:: true

#### Question: Choice
id:: cc8ac2f2-981d-41b7-8953-538030579050
content:: Why do many people working on catastrophic AI risk care about securing frontier AI model weights against theft?
options::
- [x] A thief could run the model without its developer's safeguards
- The weights store users' past conversations, which a thief could read
- Theft mainly cuts the developer's revenue, which funds safety work
- The weights give a thief the developer's computing power for training
shuffle:: true

#### Question: Open
id:: a72e08e9-1658-4ceb-a982-40965c7e895c
content:: Why can an AI system be well protected against outside attackers and still be unsafe? Answer in one or two sentences.
assessment-instructions:: Score out of 100. 100 for noting that security guards against outside adversaries, while harm can still come from the system itself (for example misaligned goals or unexpected behaviour) or from misuse by people with legitimate access. 50 for saying security and safety differ without saying how.

#### Question: Open
id:: 16780eb6-c992-445d-b6a6-08501416981d
content:: Name one harm from AI that both the AI ethics and AI safety communities worry about, and say briefly how their emphasis on it tends to differ.
assessment-instructions:: Score out of 100. 100 for a plausible shared harm (e.g. misinformation, manipulation, surveillance, concentration of power) with a reasonable contrast, such as ethics stressing current, often unequal impacts on people and safety stressing large-scale harm from more capable systems. 50 for a valid shared harm with no clear contrast.

#### Question: Open
id:: 44c8e665-8f6a-435a-8917-34ee1f26c6af
content:: A news story says an AI company "cut its safety team". Why should you find out what that team worked on before judging what was lost?
assessment-instructions:: Score out of 100. 100 for explaining that "safety" covers very different work at AI companies, such as content policy and abuse prevention, product testing, or research on catastrophic risk and alignment, so what was lost depends on which. 50 for saying the term is vague without naming different kinds of work.
