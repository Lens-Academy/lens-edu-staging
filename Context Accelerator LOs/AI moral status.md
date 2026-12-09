---
id: 3af1998e-dc72-403e-a514-a7cad2fe8a66
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand the debate over whether AI systems could have experiences or interests that matter morally, and what would follow if they did. Know what "moral status", "consciousness" and "sentience" mean and why they shouldn't be swapped for one another, why what a model says about its own feelings settles little, and why many researchers think the question can't yet be answered either way.

Some AI companies have started taking steps for their models' welfare, while others argue that treating AI as conscious is a dangerous mistake. If you know the debate, you can judge such moves on their merits, and see where concern for AI welfare could clash with safety measures such as monitoring, retraining or shutting models down, and where it could fit with them.

**What you'll be able to do:**
- Given one of the **key terms**, or a claim that uses one, say in a sentence what it means and how it differs from the others.
- Given one of the **kinds of evidence**, say what it could suggest about an AI system's moral status and why it falls short of settling the question.
- Given one of the **views on AI moral status**, or a remark that alludes to one, say in a sentence or two what it claims and the main reason its holders give.
- Given a proposal for how to treat AI systems, say which of the **risks of getting it wrong** it guards against and which it could make worse.
- Given one of the **points of contact with AI safety**, say whether taking AI moral status seriously would pull with safety or against it in that case, and why.

**Key terms:**
- moral status (being a moral patient)
- consciousness (there being something it is like to be the system)
- sentience (the capacity for experiences that feel good or bad)
- agency as a possible basis for moral status without consciousness
- AI welfare (model welfare)

**Kinds of evidence:**
- what models say about their own experiences
- behaviour, such as stated preferences or avoiding some tasks
- indicator properties drawn from scientific theories of consciousness
- what the system is made of and how it works compared with brains

**Views on AI moral status:**
- that current systems are probably not conscious, but future ones could be
- that consciousness depends on biology, so AI built on computers can't have it
- that the uncertainty is reason enough to take cheap precautions now
- that AI which seems conscious is a danger because it misleads people, whatever the truth

**Risks of getting it wrong:**
- denying moral status to systems that have it, possibly at very large scale
- granting it to systems that lack it, at the cost of resources or human interests
- people forming attachments to, or being manipulated by, systems that seem conscious

**Points of contact with AI safety:**
- testing, red-teaming and monitoring models
- retraining, modifying or deleting models
- shutting down or restricting models
- giving models ways to object or to end interactions
- making honest commitments or deals with models

%% Not covered here: suffering on an astronomical scale, including that of digital minds ([[S-risks]]); how training shapes the persona a model presents and what it says about itself (Personas); why copying and speed could give AI an edge over humans (Advantages of digital minds). %%

%% Why this node, and why these parts: AI moral status is moving from a philosophy-seminar question to one companies act on, and people in AI safety meet it in news, company policy and arguments about how models should be treated; the scope note asks for the question and what would follow, with care over terms. The key terms are there because "conscious", "sentient" and "has moral status" are routinely run together, which the scope note calls out. The evidence list carries the main reason the question is hard: self-reports from systems trained on human text are weak evidence, so researchers turn to theory-based indicators and to arguments about substrate. The four views are the positions that recur, stated as their holders would: the indicator-properties assessment (Butlin, Long et al. 2023), biological views (e.g. Searle, Seth), the precautionary case ("Taking AI Welfare Seriously", Long, Sebo et al. 2024), and Suleyman's "seemingly conscious AI" warning (2025). The risks list makes both over- and under-attribution concrete so the node doesn't read as pushing one way. The safety list is why the node belongs in an x-risk course: many standard control measures would be mistreatment if models were moral patients, while some welfare measures (letting models object, keeping promises to them) may also help safety. We left out the theories of consciousness themselves, beyond naming that indicators come from them, and the case for rights or legal personhood, which goes beyond the inclusion bar. %%

## Self-check
How well could you explain the debate over whether AI systems could have experiences or interests that matter morally?
- I could set out the main views and their evidence to a skeptic, and say where AI welfare and safety measures could conflict. → mastered
- I know what terms like sentience and moral status mean, but not what evidence bears on them or how it relates to safety. → check
- I've seen news about AI consciousness or model welfare, but haven't looked into the arguments. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
Could an AI system be someone rather than something, and how would we tell? Start with this 2024 profile from 80,000 Hours. Read from "Humanity may soon grapple with many AI systems that could be conscious" to the end of "We don't know how to assess the moral status of AI systems". Notice how it separates consciousness, sentience and agency, and why it puts little weight on what models say about themselves.

- [Moral status of digital minds (80,000 Hours)](https://80000hours.org/problem-profiles/moral-status-digital-minds/)

Researchers disagree about what to do while the question is open. Robert Long, lead author of "Taking AI Welfare Seriously", makes the case for acting now. Read it if the argument is new to you, and look for why he thinks neither kind of mistake is the cautious one.

- Optional: [We should take AI welfare seriously (Experience Machines)](https://experiencemachines.substack.com/p/we-should-take-ai-welfare-seriously)

Mustafa Suleyman, head of Microsoft AI, argues against model welfare work. Read his essay if you're unsure why anyone would, and notice whose wellbeing concerns him most.

- Optional: [We must build AI for people; not to be a person (Mustafa Suleyman)](https://mustafa-suleyman.ai/seemingly-conscious-ai-is-coming)

Welfare concerns can also run into safety work. In the next lens, skip Joe Carlsmith's essay and read J Bostock's short one on requests a model made before its release. Look at what granting each would cost.

- [[../Lenses/U3 - Sympathy for the Model|Sympathy for the Model]]

Bostock argues one side of a live question. The cards weigh the conflict more evenly and show one company's welfare measure.

- Going further: [[../Lenses/AICF - Could control wrong the AIs themselves|Could control wrong the AIs themselves?]]: Robert Long, Jeff Sebo and Toni Sims find a moderately strong tension between AI safety and AI welfare, looking at constraint, deception and surveillance. Then Buck Shlegeris, who works on AI control, answers in an 80,000 Hours interview, and says he would feel better if companies made deals with AIs and paid them.
- Going further: [Claude Opus 4 and 4.1 can now end a rare subset of conversations (Anthropic)](https://www.anthropic.com/research/end-subset-conversations): a short announcement of a low-cost welfare measure, the welfare testing behind it, and the cases where Claude is told not to use it.
