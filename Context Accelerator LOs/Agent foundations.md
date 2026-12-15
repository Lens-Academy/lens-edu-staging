---
id: 13987850-ce8e-4aed-8dd6-105a1f24d58f
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand what agent foundations research is: an attempt to work out the mathematics of agency, such as how an agent should make decisions and how it can reason about a world it is part of. Know why some researchers think alignment can't succeed without this groundwork, and the main criticism, that it has little contact with the AI systems actually being built. MIRI, whose research agenda gave the field its name, stopped its own agent foundations research in 2024; a small number of researchers continue it.

Agent foundations is a bet that a young, still vague science will supply concepts alignment needs. Knowing what the bet involves helps you weigh theoretical safety work against empirical work on today's models, and judge what progress to expect from it.

**What you'll be able to do:**
- When asked, say in a sentence or two what agent foundations research tries to do, and how it differs from empirical alignment research on current models (and, despite the name, from building AI agents as products).
- Given one of the **research questions**, or a remark that alludes to one, say in a sentence or two what it asks and why someone might think the answer matters for aligning advanced AI.
- Given one of the **reasons given for the research**, or a remark that alludes to one, say in a sentence or two what it claims.
- Given one of the **criticisms**, say in a sentence or two what it claims, and how a supporter of the research might reply.
- When asked, say in two or three sentences why agent foundations is hard to state precisely and hard to judge, and why its supporters think it can still be useful as a young science. Give one comparison they draw with the early history of another science or field of engineering.

**Research questions:**
- decision theory: how an agent should choose, including when other agents can predict or copy its choices
- embedded agency: how an agent can reason and plan when it is part of the world it reasons about, rather than standing outside it
- abstractions: how high-level concepts, such as "tree" or "goal", arise from low-level detail, and whether different minds tend to arrive at the same ones
- learning-theoretic approaches: what can be proved about what an agent learns and how it behaves, using the mathematics of learning theory

**Reasons given for the research:**
- that we lack the concepts to say precisely what we want an AI to do or value
- that we lack the concepts to check what goals a trained AI has, so tests and interpretability may look for the wrong thing
- that without theory we can't tell which results on today's systems will hold for much more capable ones, and a failure there may allow no second try

**Criticisms:**
- that its idealized agents have little in common with the systems actually being built, so its results may not apply to them
- that agency and intelligence may have no simple mathematical core to find (the "realism about rationality" critique)
- that it may not produce usable results in time, given how fast AI is advancing

%% Not covered here: whether alignment as a whole is pre-paradigmatic, and deconfusion as an idea ([[Pre-paradigmatic alignment]]); arguments built on idealized agents and how far they fit today's systems ([[Classic arguments and LLMs]]); MIRI's work on accepting correction ([[Corrigibility]]); where theoretical work sits among the other agendas ([[Safety research agendas]]). %%

%% Why this node, and why these parts: Agent foundations is the main example of theoretical alignment research, and learners meet it as "MIRI's old agenda", in debates over whether theory or experiments on current models deserve the field's talent and money, and in the claim that alignment needs concepts we don't have yet. The node is small on purpose, as the scope note asks: what the field studies, why some think it's needed, and why many doubt it, at the level of ideas rather than results. The research questions are the four the scope note names; each gets one line so learners can recognise them, not work in them (logical induction, Cartesian frames, infra-Bayesianism and the like are left to readings). The reasons are the three that supporters give most (specifying goals, checking goals, knowing what generalizes when there's no second try); they are kept apart from the "young science" point, which gets its own ability because the scope note makes it the centre of the node: the field is vague, and the question is whether vague early work can still pay off. The criticisms are the scope note's main one plus two others people make as often: that there may be no clean theory to find (Ngo's "realism about rationality") and that it won't arrive in time, which is the reason MIRI itself gave in 2024. MIRI's 2024 shift is one dated sentence because it is how many people now hear about the field; who works on it now (Resolution's new team, Wentworth, Kosoy) is left to readings, as names and team changes date fast. Left out: technical content of any result, corrigibility as a MIRI problem (Corrigibility), and the classic arguments' idealized agent (Utility maximization, Classic arguments and LLMs). %%

## Self-check
How well could you explain what agent foundations research studies, and why researchers disagree about whether it's worth doing?
- I could explain its main research questions, make the best case for and against it, and say what progress in it would look like. → mastered
- I know roughly what it studies, but not the main arguments for and against it. → check
- I've heard the term, but I couldn't say what the research is about. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
Agent foundations research tries to work out the mathematics of agency. Start with John Wentworth, one of its researchers, on why some think alignment needs it. Look for which concepts he wants exact definitions of, and why.

- [[../Lenses/johnswentworth-why-agent-foundations-an-overly-abstract-explanation|Why Agent Foundations? An Overly Abstract Explanation (LessWrong)]]

If the research questions in the list above are new to you, read the opening section of Scott Garrabrant and Abram Demski's "Embedded Agency"; skip the formula in "1.1. Dualistic agents". Its four subproblems aren't the four questions above: there, decision theory is part of embedded agency.

- Optional: [[../Lenses/Embedded agents|Embedded Agency, section 1 (Garrabrant and Demski)]]

Richard Ngo wrote the next essay in 2018 as a sceptic of the field; he has since become an agent foundations researcher himself. Read it for where his doubt comes from.

- [[../Lenses/Realism about rationality|Realism about rationality (Alignment Forum)]]

Last, Alex Altair, another agent foundations researcher, on what kind of research it is and why it doesn't use experiments. Read it as one supporter's answer to the charge that the field is out of touch with the AI systems being built.

- [[../Lenses/AF not really math not really science|Agent foundations: not really math, not really science (LessWrong)]]

The cards below add the field's best-known analogy, a funder's critique, two research programmes up close, and a 2026 announcement of a new team.

- Going further: [[../Lenses/yudkowsky-the-rocket-alignment-problem|The Rocket Alignment Problem (MIRI)]]: Eliezer Yudkowsky's 2018 dialogue, the best-known comparison MIRI used to explain why it worked on theory first. Read it all.
- Going further: [My current thoughts on MIRI's "highly reliable agent design" work (EA Forum)](https://forum.effectivealtruism.org/posts/SEL9PW8jozrvLnkb4/my-current-thoughts-on-miri-s-highly-reliable-agent-design): Daniel Dewey, then at Open Philanthropy, on why in 2017 he doubted MIRI's agent foundations work, which he calls "HRAD". Read section "3a. Low credence that HRAD will be applicable (25%?)".
- Going further: [Interview with Vanessa Kosoy on the Value of Theoretical Research for AI (LessWrong)](https://www.lesswrong.com/posts/QPxrH5ex6MpYoLwer/interview-with-vanessa-kosoy-on-the-value-of-theoretical): a long interview transcript with the researcher who created the learning-theoretic agenda. Read her answers to "What are those things?" and "Why work on theory in advance?".
- Going further: [[../Lenses/lawrencec-natural-abstractions-key-claims-theorems-and-critiques|Natural Abstractions: Key Claims, Theorems, and Critiques (LessWrong)]]: three researchers set out John Wentworth's work on abstractions, then critique how it is done. Read the "Introduction" (up to "Related work") and "Methodological critiques".
- Going further: [Resolution has a new Agent Foundations team (LessWrong)](https://www.lesswrong.com/posts/qTNm8qzqhhpno58fZ/resolution-has-a-new-agent-foundations-team): a short announcement from September 2026 of a new team continuing this research, and what it plans to work on.
