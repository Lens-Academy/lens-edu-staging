---
id: 7f7bac72-afae-46c6-98d3-bb5f96f87601
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand what people mean by prosaic alignment: work that assumes advanced AI will come from scaling up today's methods, and so tries to align today's models with today's training methods. Know the methods people refer to by name, what each is meant to fix, and why each mainly shapes behavior in situations like those trained on, rather than settling what a model aims at. Know how this approach differs from work meant to apply however advanced AI is built.

Much of the alignment work at AI companies is of this kind, and claims that a model is aligned usually rest on it. Knowing what the methods leave open helps you judge such claims, and see when a disagreement over research priorities is really about whether today's methods will still matter.

**What you'll be able to do:**
- When asked, say in two or three sentences what prosaic alignment assumes about how advanced AI will be built, and what kind of research follows from that assumption.
- Given a short description of a research project, say whether it is prosaic or meant to apply however advanced AI is built, and, separately, whether it is empirical or theoretical. For example, mathematical work on how to get a trained neural network to report what it knows is prosaic but theoretical.
- Given a finding about how a model behaves, such as "it refused harmful requests in over 99% of tests", say whether it is evidence of local alignment (the model behaves as intended at its current level of capability) or of global alignment (that behavior will keep holding as AI becomes far more capable), and why.
- Given one of the **named methods**, or a remark that alludes to one, say in a sentence or two what the model is trained on and what problem the method is meant to fix. Some of the methods are also used to train a model to accept human oversight and correction, for example by putting that first among the principles it is trained on.
- Given a report that one of the **named methods** fixed a problem in a model, say what the result shows, and which of the **limits** bear on what it leaves open. For example, a model trained with deliberative alignment that schemes far less in tests may partly have learned to recognize the tests.
- Given one of the **arguments about focusing on prosaic alignment**, or a remark that alludes to one, say in a sentence or two what it claims and one reply that people give to it.

**Named methods:**
- reinforcement learning from AI feedback (RLAIF), including constitutional AI
- deliberative alignment
- adversarial training
- character training
- honesty training
- alignment pretraining

**Limits:**
- training shapes behavior in situations like those it covers, without showing which goals produce that behavior or how it carries over to very different situations
- training against a bad behavior can remove the visible signs of it, such as the reasoning that reveals it, rather than the behavior itself
- whether a method worked is judged by behavior in tests, which a model that recognizes tests may pass without behaving the same way in use
- a method trains in only what its principles, raters or reward get right; their errors and gaps are trained in too

**Arguments about focusing on prosaic alignment:**
- that advanced AI may well come from current methods, and soon, so work on them is likely to matter in time
- that work on real models gets feedback from experiments, which theoretical work lacks
- that methods and lessons from today's models may carry over even if advanced AI is built differently
- that if advanced AI needs new ideas, methods tuned to today's models may not apply to it
- that much of this work also makes models more useful, and so speeds up AI development

%% Not covered here: how supervised fine-tuning, RLHF and AI feedback work as training steps ([[Post-training]]); filtering hazardous data and refusal training against misuse ([[Preventing misuse]]); supervising AI on tasks humans can't check ([[Scalable oversight]]); whether the methods will hold for much more capable systems ([[Will safety methods scale?]]); anti-scheming training and inoculation prompting as results in their own right ([[Scheming]]; [[Emergent misalignment]]). %%

%% Why this node, and why these parts: "Prosaic" is how people sort agendas by one of the field's main disagreements, and the named methods are what AI companies actually do when they say they align a model, so learners need both the label and a sober sense of what the methods buy. The definition and the two neighbouring distinctions are abilities rather than lists, because each is one idea and the point is to keep them apart: prosaic is about which systems the work assumes, empirical vs. theoretical about how it is done, local vs. global about how far a claim of alignment reaches (we use the sense in Lens's imported "Local versus global alignment" outcome, not "one lab vs. everyone"). The named methods are the scope note's six, a line each in the readings; Post-training already teaches the mechanisms, so the ability asks what each is for. We left RLHF out of the list (Post-training covers it and its limits) and left anti-scheming training, inoculation prompting, refusal training, unlearning and data filtering to Scheming, Emergent misalignment and Preventing misuse; debate and weak-to-strong methods are Scalable oversight. Training corrigibility in is one sentence inside the methods ability, as the scope note asks; Corrigibility already tests the approach and its difficulty. The limits carry "how little each guarantees"; they apply the behaviour-vs-goals point from Case for alignment difficulty to the methods rather than reteaching it, and each is a different way a reported success can mislead. The ability on reported fixes asks which limits bear, not that the method failed, so it doesn't build in a verdict. The arguments list sets out why people disagree about putting effort here (Christiano's original case, the feedback argument, transfer either way, and the capabilities worry), in terms their holders would accept, with replies asked for so no side has the last word; we left out the argument that success on today's models breeds false confidence about superintelligence, since the local vs. global ability carries it and whether methods scale is Will safety methods scale?. %%

## Self-check
How well could you explain the alignment methods AI companies use today, and what each does and doesn't secure?
- I follow this research: I could explain each method, what it leaves open, and the case for and against prioritising this kind of work. → mastered
- I know what prosaic alignment is and some of the methods, but I couldn't say what each leaves open. → check
- I've heard names like constitutional AI, but I couldn't say what they have in common. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
Prosaic alignment tries to align today's models with today's training methods, betting that advanced AI will grow out of them. Paul Christiano named the idea in 2016, before today's language models. Read "1. Prosaic AGI" for what he assumes, and "3. Priorities" for why he thinks the bet is worth making.

- [Prosaic AI Alignment (Paul Christiano, AI Alignment Forum)](https://www.alignmentforum.org/posts/YTq4X6inEudiHkHDF/prosaic-ai-alignment)

Next, one of the methods in the list above, described by the company that uses it. Read it for what character training trains in, and why Anthropic counts a model's character as part of alignment.

- [[../Lenses/Anthropic - Claude's character|Claude's Character (Anthropic)]]

If deliberative alignment is new to you, read OpenAI's short post on it.

- Optional: [[../Lenses/openai-deliberative-alignment-reasoning-enables-safer-language-models|Deliberative Alignment (OpenAI)]]

Whether methods like these are enough is disputed. In this 2026 debate, held after the Hugging Face hack, Oliver Habryka (Lightcone) and Adam Gleave (FAR.AI) take opposite sides. Watch from 16:12 ("Then I want to make a broader point") to 29:02 ("if the safety cases fail"), and notice where each thinks today's methods stop working.

- [Are Current AI Safety Techniques Enough? (FAR.AI)](https://www.youtube.com/watch?v=znH5lGr3Qxc&t=972s)

The cards below add a post on local versus global alignment, an Anthropic researcher's view of how aligned current models are, and two more of the named methods up close.

- Going further: [[../Lenses/plex-product-alignment-is-not-superintelligence-alignment-and-we-need-the-latter-to-survive|Product Alignment is not Superintelligence Alignment (LessWrong)]]: a short, one-sided post arguing that getting today's AI products to behave as intended (what the summary above calls local alignment) is a different problem from alignment that keeps holding for superintelligence (global alignment). Read it all.
- Going further: [[../Lenses/evhub-alignment-remains-a-hard-unsolved-problem|Alignment Remains a Hard, Unsolved Problem (LessWrong)]]: Evan Hubinger of Anthropic on why he finds current models fairly well aligned and still worries about future ones. The lens shows the opening and "What makes alignment hard?" through "Outer alignment".
- Going further: [[../Lenses/hubinger-sleeper-agents-training-deceptive-llms-that-persist-through-safety-training|Sleeper Agents (Hubinger et al.)]]: a January 2024 Anthropic paper that planted hidden bad behavior in models, then tested whether safety training, adversarial training included, removes it. Read the "Abstract" and, in the "Introduction", the paragraph on adversarial training.
- Going further: [[../Lenses/tice-alignment-pretraining-ai-discourse-causes-self-fulfilling-mis-alignment|Alignment Pretraining (Tice et al.)]]: a January 2026 paper that pretrains models from scratch with more or less text about AI behaving well or badly, to see how that shapes their alignment. Read the "Introduction".
