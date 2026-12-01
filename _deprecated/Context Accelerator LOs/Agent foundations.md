---
id: c185f6a7-055e-4e3f-9d59-7a3043255fe0
priority: low
courses:
  - "[[../../courses/in-development/Context Accelerator]]"
---
Describe what agent foundations research studies, why its supporters think alignment needs this kind of theory first, and why critics doubt it will pay off in time.

## Requires
- [[../../Context Accelerator LOs/Pre-paradigmatic alignment]]

## Helpful first

## Why it matters
Agent foundations gave the field several ideas it still uses, and its central claim, that we don't yet understand agency well enough to align it, lies behind some of the deepest pessimism about current safety plans. Knowing the case for and against it helps you weigh that pessimism and judge how much theory alignment may need.

## Lenses
- [[../../Lenses/lesswrong-agent-foundations|Agent Foundations]]: the LessWrong wiki's short list of the questions agent foundations asks, from embedded agency and self-improving agents to what goals are and corrigibility.
- [[../../Lenses/yudkowsky-the-rocket-alignment-problem|The Rocket Alignment Problem]]: Yudkowsky's dialogue on why MIRI works on simplified maths problems, arguing that aiming at a narrow target needs basic theory before engineering, from the approach's leading proponent (2018).
- [[../../Lenses/AF not really math not really science|Agent Foundations: not really math, not really science]]: a researcher on why the field uses maths rather than experiments on today's models, and why it studies agents in general rather than one kind of AI (2025).
- [My current thoughts on MIRI's "highly reliable agent design" work (EA Forum)](https://forum.effectivealtruism.org/posts/SEL9PW8jozrvLnkb4/my-current-thoughts-on-miri-s-highly-reliable-agent-design): Daniel Dewey, then at Open Philanthropy, on why he doubted agent foundations would apply to real AI systems; read sections 3a to 3c (July 2017).
- [MIRI 2024 Mission and Strategy Update (MIRI)](https://intelligence.org/2024/01/04/miri-2024-mission-and-strategy-update/): MIRI's history from agent foundations onwards, and why it now thinks alignment research is very unlikely to succeed in time and is putting policy and communications first (January 2024).
- [[../../Lenses/soares-agent-foundations-for-aligning-machine-intelligence-with-human-interests-a-technical-research-agenda|Agent Foundations]] (Noah's CG list 🟡)
- [[../../Lenses/lawrencec-natural-abstractions-key-claims-theorems-and-critiques|Natural Abstractions]] (Noah's CG list 🟡)
- [[../../Lenses/kosoy-the-learning-theoretic-agenda-status-2023-zwshvqiqcvxpszect|Learning-Theoretic Agenda]] (Noah's CG list 🟢)
- [[../../Lenses/demski-embedded-agency|Embedded Agency]] (Noah's CG list)
- [[../../Lenses/lesswrong-finite-factored-sets|Finite Factored Sets]] (Noah's CG list)
- [[../../Lenses/garrabrant-logical-induction|Logical Induction]] (Noah's CG list)

## Tests
#### Question: Choice
id:: 7d21d2e4-5880-4eae-aaa5-4363c3eab326
content:: Which of these research questions is typical of agent foundations?
options::
- [x] How can an AI reason reliably about smarter future versions of itself?
- Which training data makes a language model less likely to lie?
- How much compute will the largest training run use by 2030?
- Which prompts make a model reveal dangerous technical knowledge?
shuffle:: true

#### Question: Choice
id:: 01bd7fe5-9b5c-48e8-b50c-d8d97d0371f3
content:: Why do agent foundations researchers think their kind of theory may be needed before alignment can succeed?
options::
- [x] Without clear concepts of agency and goals, we can't say precisely what an aligned AI is
- Current AI systems are too small for alignment experiments on them to tell us anything
- Theory is much cheaper than experiments, so it is the most cost-effective place to start
- Its results can already be applied directly to make today's chatbots safer
shuffle:: true

#### Question: Choice
id:: b6df5213-b825-4531-bb70-83d0dd8eea0f
content:: What is a common criticism of agent foundations research?
options::
- [x] Its results have rarely applied to the deep learning systems actually being built
- It depends too heavily on costly experiments with frontier AI models
- It focuses on misuse by bad actors and neglects the risk of misaligned AI
- It treats AI risk as a near-term problem rather than a long-term one
shuffle:: true

#### Question: Choice
id:: 9ad0afe7-ff1c-4fe2-b059-6a4cb79154fc
content:: Does agent foundations research mainly assume that AGI will be built by scaling up today's deep learning methods?
options::
- [x] No; it looks for results that would hold for capable agents in general
- Yes; it studies how those methods give a model its goals during training

#### Question: Choice
id:: 092a058b-a553-4c50-aefc-c0f6442b7ee5
content:: The Machine Intelligence Research Institute (MIRI), the organization most associated with agent foundations, scaled back that research around 2023–2024. What reason did it give?
options::
- [x] It judged that alignment research was unlikely to succeed before powerful AI arrives
- It concluded that deep learning would not lead to AGI in the foreseeable future
- It decided that interpretability experiments on large models were a better path
- It found that the field's main mathematical problems had largely been solved
shuffle:: true

#### Question: Open
id:: 2ea39dd8-190c-4b77-859a-b14ebb9feb93
content:: A critic says: "Agent foundations is too vague, and after more than a decade it still has no usable theory of agency." Give one reply a supporter of agent foundations might make.
assessment-instructions:: Score out of 100. 100 for any one of: young sciences often need a long time to find the right concepts (e.g. early physics or information theory); finding the right questions is itself progress; few researchers have worked on it; the payoff would be large if it succeeds; it has already produced useful concepts. 50 for saying it is useful without giving a reason.

#### Question: Open
id:: 08a4494b-a19c-4911-a7f4-56daf84ff7a0
content:: Give one way agent foundations research has been useful to alignment researchers who don't work on it.
assessment-instructions:: Score out of 100. 100 for any one of: it introduced concepts now widely used (e.g. corrigibility, embedded agency, inner alignment); it explained why some problems are hard (e.g. why a capable agent might resist shutdown); it trained researchers who moved to other agendas; it shaped how the field frames alignment. 50 for a general claim that theory helps, with no example.
