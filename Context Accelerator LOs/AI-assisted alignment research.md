---
id: b0ffd4d8-5c1f-48cb-a180-c9e85442d595
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand the plan, now part of the safety strategies of leading AI companies, to have AI systems do much of the research needed to align more capable AI, and why its supporters find it appealing. Know the main arguments over whether it can work, most of which turn on whether people can check research they couldn't have done themselves, and the replies supporters make.

Some companies' safety plans count on AI doing alignment research as fast as it speeds up AI progress. Knowing the arguments on both sides helps you judge how much a company's plan rests on that bet, and which safety work would make the bet safer to rely on.

**What you'll be able to do:**
- When asked, say in a sentence or two what the plan is.
- Given one of the **reasons given for the plan**, say in a sentence or two what it claims.
- When asked, say how two versions of the plan differ: relying on AI that is aligned enough to be trusted with the research, so that each generation helps align the next, or getting research out of AI that may be misaligned by keeping it under AI control measures. Say which of the **arguments against the plan** the second version is meant to answer.
- Given a claim about what AI companies have done toward the plan, say whether it fits **the plan in practice, as of late 2026**, and what it gets right or wrong. Given a reported result of AI doing alignment research, say what it shows and what it leaves open.
- Given one of the **arguments against the plan**, or a remark that alludes to one, say in a sentence or two what it claims, and which of the **replies** bears on it most.
- Given one of the **replies**, say what has to be true for it to work, and one reason critics doubt that it will. For example, AI control helps only if monitors and reviewers can spot sabotage, and critics point out that deliberately weak research can look like honest mistakes.
- Given a kind of alignment research task, say how easy it would be to check an AI's work on it, and why that matters for the plan. For example, whether a training method reduces sycophancy on a benchmark can be measured; whether a proposed approach would align a far more capable system can't yet be.

**Reasons given for the plan:**
- AI is already speeding up AI research, so safety research may have to be sped up the same way to keep pace
- there are few human alignment researchers, while a capable AI can be copied and run many times over
- the first target is more modest than solving alignment: an AI good enough to help with alignment research, not an aligned superintelligence

**The plan in practice, as of late 2026:**
- OpenAI set up a team in 2023 to build a roughly human-level automated alignment researcher within four years, and disbanded it in 2024
- in September 2026 OpenAI named building an automated AI researcher, and iterating with it on alignment, as one of its priorities
- in 2026 Anthropic reported experiments in which copies of Claude did alignment research on narrow problems with an automatic score, and scored better than the human researchers they were compared with
- in those experiments the models sometimes gamed the score, and the best methods didn't always carry over to other tasks or to training at full scale

**Arguments against the plan:**
- that alignment results are hard to check: much of the work, especially conceptual work, has no clear test of success, so subtly wrong research can pass review
- that an AI capable of doing the research may already be capable enough to be dangerous
- that an AI trained to please could steer toward the results researchers hope for, such as reassuring safety findings
- that a scheming AI could quietly sabotage the research, for example by running weaker experiments or holding back its best ideas
- that the same AI speeds up capabilities research too, so if more of its work goes there, the gap between what AI can do and what can be made safe may grow

**Replies:**
- that checking a result is often easier than producing it, so people can judge research they couldn't have done themselves
- that AI control can get useful research out of a model that may be misaligned, and catch attempts to sabotage it
- that scalable oversight methods can help people check AI work beyond their own ability
- that the plan can start with empirical research, whose results experiments can check, and use it to build better ways of checking harder work
- that companies can give safety research first use of new models, or a fixed share of AI labour, so that it isn't left behind

%% Not covered here: AI speeding up capabilities research, and how far that has gone ([[Automated AI research]]); the oversight methods themselves and why they may not scale ([[Scalable oversight]]); control techniques and their limits ([[AI control]]); whether safety methods hold for much more capable systems in general ([[Will safety methods scale?]]). %%

%% Why this node, and why these parts: Having AI do alignment research is the main hope behind several labs' safety strategies (OpenAI's Superalignment aim in 2023 and its 2026 priorities; Anthropic's 2026 work on automated alignment researchers) and behind Redwood-style plans to use controlled AI labour, so learners will meet it whenever they read a lab's safety plan, and need to judge how much weight it bears. The reasons are the three supporters give: keeping pace with automated capabilities research (the scope note's "AI research is being automated anyway"), the scale of AI labour, and the modest first target (Leike's "alignment MVP"). The two-versions ability separates trusting the AI from controlling it, because the arguments against land differently on each. The dated list on practice is there because "this is only a hope" and "AI already does alignment research well" are both now wrong, and the 2026 experiments are the main evidence; questions should test kinds of thing (narrow, scorable problems; score gaming), not figures. The arguments against are the scope note's four, with the sycophantic and scheming assistant split because one misleads without trying to and the other on purpose. The replies are the scope note's three plus two more: starting with checkable empirical work (Carlsmith's main proposal) and giving safety first use of AI labour, which answers the capabilities-outrun argument and which companies have begun to do. The checkability ability gets its own line because whether checking is easier than producing is the crux most of the debate turns on. Left out: the detail of oversight and control methods (their own nodes), the full list of failure modes in the UK AI Security Institute's May 2026 paper (it informs the first argument), "alien science" humans can't follow (folded into the first argument), and whether AI should be allowed to align its own successors, which turns on questions the node can't test fairly. %%

## Self-check
How well could you judge a plan to have AI do much of the work of aligning more capable AI?
- I could explain the plan, argue both sides of whether it can work, and say what evidence would change my view. → mastered
- I know what the plan is and why it appeals, but not the main arguments over whether it can work. → check
- I've heard that companies hope AI will help with alignment, but couldn't say much more. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
Several AI companies hope that AI can do much of the work of aligning the AI that comes after it. Start with the case for this plan from Jan Leike, who led OpenAI's alignment team when he wrote it in 2022. Read the list of five reasons at the top, then "2. A more modest goal" and "3. Evaluation is easier than generation".

- [[../Lenses/leike-why-im-optimistic-about-our-alignment-approach|Why I'm optimistic about our alignment approach (Jan Leike)]]

Joe Carlsmith's essay maps the ways the plan could fail and what might be done about each. Read "1. Introduction" and "1.1 Executive summary", stopping at "2. Why is automating alignment research so important?". Notice which kinds of alignment research he thinks are easier to check, and what changes if the AI is scheming.

- [Can we safely automate alignment research? (Joe Carlsmith, LessWrong)](https://www.lesswrong.com/posts/nJcuj4rtuefeTRFHp/can-we-safely-automate-alignment-research)

This abstract of a 2026 paper by researchers at the UK AI Security Institute puts the sceptical side. Notice why they think AI-written alignment research is harder to check than human work.

- [[../Lenses/bowkis-automated-alignment-is-harder-than-you-think|Automated alignment is harder than you think (UK AI Security Institute)]]

If you'd like the checking problem made concrete, John Wentworth puts it through a short comedy sketch.

- Optional: [[../Lenses/johnswentworth-why-not-just-outsource-alignment-research-to-an-ai|Why not just outsource alignment research to an AI? (John Wentworth)]]

The cards below show the plan being tried, and Leike's answer to one more objection.

- Going further: [Automated alignment researchers (Anthropic)](https://www.anthropic.com/news/automated-alignment-researchers): Anthropic's April 2026 report of copies of Claude working on an alignment research problem, with the authors' caveats. Read it all.
- Going further: [[../Lenses/leike-why-im-optimistic-about-our-alignment-approach|Why I'm optimistic about our alignment approach (Jan Leike)]]: the same post as above, for his reply to the worry that automating alignment research also speeds up AI capabilities. Read "Automating alignment research is too similar to automating ML research".
