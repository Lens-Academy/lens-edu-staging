---
id: c8b714f5-130f-4192-957c-e5a8725da59b
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand the problem of scalable oversight: how to keep training and checking AI systems on tasks where people can no longer tell a good answer from a bad one. Know the main proposals, which use AI to help people judge AI, and the idea each one relies on. Above all, understand why many researchers doubt that these proposals will keep working once AI is far more capable than the people overseeing it.

Some leading AI companies' safety plans count on people, helped by AI, being able to supervise models more capable than themselves. If you know what each approach relies on and where it could break, you can judge claims that oversight has been shown to work, and see what would have to go right for those plans to succeed.

**What you'll be able to do:**
- When asked, say in two or three sentences what the scalable oversight problem is, and why training on human judgments runs into it, for example by rewarding answers that only look right to the raters. Also say which half of the alignment problem, inner or outer, oversight mainly works on, and what even perfect oversight would leave open.
- Given one of the **approaches**, or a description of a set-up that uses one, say in a sentence or two what the overseer does and why that should be easier than judging the answer directly.
- When asked, say how researchers can test an oversight method today, before any AI is far beyond its overseers, and what such a test can't show. For example, people without the relevant expertise can supervise a model on questions whose answers experts already know, or a small model can stand in for the human supervising a larger one.
- Given one of the **reasons the approaches may not scale**, say in a sentence or two what the worry is, which of the **approaches** it bears on most, and what a researcher working on them might reply.
- Given a reported result in favour of one of the **approaches**, say what the result supports and which of the **reasons the approaches may not scale** it leaves open. For example, experiments in which debate helped non-expert judges pick the right answer more often say little about whether a much stronger dishonest debater could still win.

**Approaches:**
- debate: two AI systems argue opposite sides of a question, and a person judges which side is right
- amplification and task decomposition: breaking a hard task into smaller parts that a person, helped by copies of the AI, can check one at a time
- AI critiques: a model points out flaws in another model's answer to help a human rater
- weak-to-strong generalization: training a strong model on the labels of a weaker supervisor, in the hope that it ends up better than its supervisor

**Reasons the approaches may not scale:**
- errors compound: small mistakes in checking each part, or in each round of amplification, can add up
- a dishonest debater can win, by persuading the judge or by building an argument too long or tangled for anyone to find its flaw
- AI helpers may share the flaws of the model they check, or collude with it
- some hard tasks may not split into parts that people can check
- a strong model trained on a weak supervisor's labels may learn to copy the supervisor's mistakes
- on tasks beyond any human, there is no known answer against which to check, in use, whether oversight is working
- today's experiments use overseers only a little weaker than the model, and models that aren't trying to deceive them, so their results may not hold for far stronger systems

%% Not covered here: having AI do alignment research itself ([[AI-assisted alignment research]]); watching a possibly misaligned model with trusted models ([[AI control]]); AI feedback against written principles as an alignment method ([[Prosaic alignment]]); whether safety methods scale in general ([[Will safety methods scale?]]). %%

%% Why this node, and why these parts: Post-training ends on the limit that RLHF rewards what looks right to raters, a gap that grows on tasks they can't check; this node takes that limit as a research problem, because nearly every plan to align systems smarter than us needs some answer to it, and some labs name it as a main pillar of their approach. The first ability ties the problem to what learners already know (Post-training, Sycophancy) and to the outer half of alignment, so they don't mistake better oversight for a full solution. The approaches are the three the scope note names plus AI critiques, which a well-informed reader would expect, since critique models are the form of AI-assisted oversight already used in labs' training; each is taught at the level of the idea it relies on, not its mechanics. The testing ability covers sandwiching and small-model stand-ins without naming them, because learners need to know what current evidence can and can't show before weighing it. The reasons the approaches may not scale get the most weight, as Luc asked: seven, each a separate worry, with a reply ability so the list doesn't read as a verdict; the last ability makes learners read results against them. We left out process supervision (rewarding each reasoning step), which is more a training method than an answer to the oversight gap; eliciting latent knowledge, which belongs to ARC's agenda in Safety research agendas; constitutional AI, which Prosaic alignment owns; and the formal theory of debate (complexity classes), which is below the inclusion bar. %%

## Self-check
How well could you explain how people might supervise AI on tasks they can't check themselves, and why that might stop working?
- I could explain the main proposals and the experiments testing them, and argue both sides of whether they'll hold for superhuman AI. → mastered
- I know the main proposals and roughly how they work, but couldn't say much about where they might break. → check
- I've heard of scalable oversight or AI debate, but couldn't say what the proposals involve. → prime
- I hadn't thought about how anyone would check AI work they couldn't do themselves. → learn

## Requires

## Helpful first

## Lenses
Training on people's ratings works only while they can tell good answers from bad. These readings cover proposals for keeping it that way as AI overtakes its overseers, and the doubts about them.

Adam Jones's introduction for BlueDot Impact sets out the problem, the main proposals and the weak points of each. Skip the part on constitutional AI, which comes up elsewhere in this module.

- [Can we scale human feedback for complex AI tasks? (BlueDot Impact)](https://blog.bluedot.org/p/scalable-oversight-intro)

This Rational Animations video adds AI critiques, then turns to how oversight methods can be tested today. Watch to 13:45 ("If you'd like to get involved").

- [[../Lenses/rational-animations-how-to-align-ai-put-it-in-a-sandwich|How to Align AI: Put It in a Sandwich (Rational Animations)]]

Eliezer Yudkowsky and Nate Soares, leading critics of current alignment plans, put the skeptical side on schemes in which AIs check other AIs. It's short; read it all.

- [[../Lenses/IABIED - QA - AIs Debate Compete Oversee|What if we made AIs debate, compete with, or oversee each other? (If Anyone Builds It, Everyone Dies)]]

If weak-to-strong generalization is new to you, a second Rational Animations video walks through OpenAI's experiments. Watch to 16:22 ("If you'd like to help humanity").

- Optional: [[../Lenses/rational-animations-the-dumbest-ai-taught-the-smartest-ai-heres-how-that-went|The Dumbest AI Taught the Smartest AI (Rational Animations)]]

For more on amplification, read only the last part of this AI Safety Atlas section, "Iterated Distillation and Amplification (IDA)".

- Optional: [[../Lenses/AI Safety Atlas - Scalable Oversight - Iterated Amplification|Iterated Amplification (AI Safety Atlas)]]

The cards go further into debate, critique models, and how to measure whether oversight holds up.

- Going further: [[../Lenses/AI Safety Atlas - Scalable Oversight - Debate|Debate (AI Safety Atlas)]]: a textbook section on AI safety via debate. Read "Judges", on experiments with human and model judges, and "Truth", to the end, on ways a dishonest debater might still win.
- Going further: [Finding GPT-4's mistakes with GPT-4 (OpenAI)](https://openai.com/index/finding-gpt4s-mistakes-with-gpt-4/): OpenAI's June 2024 write-up of CriticGPT, a model that points out bugs in code for human raters. Read it all, including "Limitations".
- Going further: [[../Lenses/radhakrishnan-scalable-oversight-and-weak-to-strong-generalization-compatible-approaches-to-the-same-problem|Scalable Oversight and Weak-to-Strong Generalization (Radhakrishnan et al.)]]: researchers at Anthropic and Redwood Research on treating the two as one research direction and on how to test them, with and without a model that is trying to deceive. Read "Two approaches to addressing weak supervision" and "Upshot".
- Going further: [[../Lenses/engels-scaling-laws-for-scalable-oversight|Scaling Laws for Scalable Oversight (Engels et al.)]]: a technical paper that models oversight as a game between a weaker overseer and a stronger model, and estimates how often oversight succeeds as the gap grows. Read the Abstract and Introduction.
