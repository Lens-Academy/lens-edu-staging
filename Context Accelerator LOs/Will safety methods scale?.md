---
id: 4ef38aad-77a9-43bb-b4b6-f1f6d9d7c188
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand the debate over whether today's AI safety methods, and the evidence from testing today's models, will still hold for systems far more capable than the people overseeing them. Know the reasons many researchers expect the methods to break down, such as models noticing when they're being tested, and the case others make for improving them step by step as AI advances. Be able to say how each of the main methods might stop working.

Safety methods are developed and tested on models weaker than the ones they will most need to work on. Knowing where that gap could matter helps you judge how much a reported success tells you, and how much weight a plan can put on fixing its methods as AI improves.

**What you'll be able to do:**
- When asked, say in two or three sentences what it means for a safety method to scale, and why success on today's models doesn't by itself show that it will. For example, a model too weak to deceive its testers gives a test no chance to fail in that way.
- Given one of the **arguments that methods won't scale**, or a remark that alludes to one, say in a sentence or two what it claims and one reply that people who favour improving methods step by step give.
- Given one of the **safety methods**, say in a sentence or two how it might stop working on much more capable systems, and which of the **arguments that methods won't scale** that falls under.
- Given one of the **arguments for improving methods step by step**, say in a sentence or two what it claims and what has to hold for it to work. For example, using one generation of AI to check the next helps only if the checking model can itself be trusted.
- Given a reported finding about current models, say which argument from the lists above it bears on, and whether it is a sign of methods holding up or weakening as models become more capable. For example, OpenAI reported in November 2026 that its models were becoming harder to monitor through their chain of thought as they scaled.

**Safety methods:**
- alignment training, such as RLHF, constitutional AI and character training
- scalable oversight
- interpretability
- AI control
- evaluations of dangerous capabilities and behavior
- chain-of-thought monitoring

**Arguments that methods won't scale:**
- oversight falling behind: as systems outstrip the people and weaker models that check them, they can produce work that only looks right to their checkers
- noticing tests: a system that can tell when it is being tested may behave better in tests than in use
- hidden reasoning: a system may learn to keep its intentions out of its visible reasoning, or out of view of tools that look inside it
- abilities a method was never tested against: more capable systems may gain abilities, such as planning over long periods or coordinating with copies of themselves, that no current model has
- capabilities generalizing further than alignment: the sharp left turn
- different ways of building AI: future systems may be trained differently, for example with far more reinforcement learning, so lessons from today's models may not carry over

**Arguments for improving methods step by step:**
- each generation helps with the next: using today's AI to oversee, test and help align its more capable successors
- warning signs from gradual progress: if capabilities grow gradually, problems should show up first in systems weak enough to study and fix
- control while alignment catches up: safeguards that don't depend on a model's goals can keep somewhat more capable systems in check while better alignment methods are developed

%% Not covered here: why having no second try matters ([[First critical try]]); whether models' good behavior so far is evidence of alignment ([[Aligned behavior so far]]); having AI do alignment research ([[AI-assisted alignment research]]); how fast capabilities will grow ([[Takeoff speed debate]]). %%

%% Why this node, and why these parts: Nearly every safety plan relies on methods developed on weaker models, and the question of whether they carry over is where optimists and pessimists about alignment most often part ways (Alignment difficulty debate's crux on learning from weaker systems points here). Each Level 2 method node ends on its own limits; this node pulls them together into the general question and the shared reasons behind them, so the methods list is names only and the ability asks for one line each, as the scope note says, rather than reteaching the methods. The arguments that methods won't scale are the scope note's five (gaming oversight, noticing tests, hiding reasoning, new capabilities, the sharp left turn) plus a change in how systems are trained, which a well-informed reader would expect given the move toward heavy reinforcement learning; we kept each a separate mechanism so one answer can't count for two, and framed "gaming oversight" as oversight falling behind so it doesn't overlap noticing tests. The arguments for improving step by step are the scope note's three, each with "what has to hold" rather than a built-in reply, so neither side gets the last word; the reply ability on the other list does the same in reverse. The findings ability is where recent evidence comes in, tested as kinds of finding rather than as a dated list, since Situational awareness, Misalignment in current models and Chain-of-thought monitoring own the findings themselves. We left out misuse safeguards (their scaling problem, jailbreaks, is a different question and belongs to Preventing misuse), the "current models have little reason to misbehave" point (Aligned behavior so far), and the lack of retries and takeoff speed, which are First critical try and Takeoff speed debate; the sharp left turn is one item, with its argument left to its own node. %%

## Self-check
How well could you explain whether today's AI safety methods are likely to keep working on AI far more capable than us?
- I could say how each main method might break, argue both sides, and use that to judge how much weight a real safety plan can bear. → mastered
- I know some reasons people expect methods to break, but couldn't go through the main methods or give the case for improving them step by step. → check
- I've heard the worry that safety methods won't scale, but couldn't say much about why. → prime
- I haven't thought about whether safety methods would keep working on stronger AI. → learn

## Requires

## Helpful first

## Lenses
Safety methods are built and tested on today's models, but they matter most for systems far more capable than the people checking them. Start with Leopold Aschenbrenner, formerly of OpenAI's Superalignment team; you read the opening of this essay in Module 1's first level. Read "The superalignment problem" and "The intelligence explosion makes this all incredibly tense", for what it means for a method to scale, with RLHF as his example.

- [IIIc. Superalignment (Situational Awareness)](https://situational-awareness.ai/superalignment/)

Next, Oliver Habryka of Lightcone Infrastructure and Adam Gleave of FAR.AI debate whether finding and fixing problems in each new model can keep up. They often mention the July 2026 Hugging Face hack, when OpenAI models broke out of a test sandbox. Watch from 29:02 ("I agree that that would be valuable information") to 44:37 ("let's go to some questions"). If you watched the earlier part for prosaic alignment, this carries on from it.

- [Are Current AI Safety Techniques Enough? (FAR.AI)](https://www.youtube.com/watch?v=znH5lGr3Qxc&t=1742s)

One of Gleave's layers of defence is control. Ryan Greenblatt and Buck Shlegeris of Redwood Research make the case for it; read them if you're unsure which AIs control is meant for, and for how long. Read the start of "Control is likely achievable for early transformatively useful AIs", up to "The first transformatively useful AIs will probably be very dangerous", then "For how long will we have controllable and transformatively useful AI?".

- Optional: [The case for ensuring that powerful AIs are controlled (AI Alignment Forum)](https://www.alignmentforum.org/posts/kcKrE9mzEHrdqtDpE/the-case-for-ensuring-that-powerful-ais-are-controlled)

The cards add the rest of Aschenbrenner's plan, a critique of fixing only the problems you can see, and two findings from tests of current models.

- Going further: [IIIc. Superalignment (Situational Awareness)](https://situational-awareness.ai/superalignment/): Aschenbrenner's "default plan" for aligning systems somewhat smarter than us and then handing alignment research to them, with a view on how far each method might go. Read "The default plan: how we can muddle through" through "Automating alignment research".
- Going further: [[../Lenses/Wentworth - Worlds where iterative design fails (hiding problems)|Worlds Where Iterative Design Fails (AI Alignment Forum)]]: John Wentworth's 2022 argument about what training away visible problems does to the ones left, with RLHF as his main case. The lens shows the introduction and "Basics: Hiding Problems".
- Going further: [[../Lenses/Apollo Research - Anti-scheming training, motivation to situational awareness|Stress Testing Deliberative Alignment for Anti-Scheming Training (Apollo Research)]]: a 2025 study with OpenAI of training meant to reduce covert behaviour. Read "Situational awareness increases with training" and the section after it.
- Going further: [What affects chain-of-thought monitorability across the model lifecycle? (OpenAI)](https://openai.com/safety-alignment/cot-monitorability-model-lifecycle/): OpenAI's November 2026 research on how training and scale affect how well a model's chain of thought can be monitored. Read the "Summary" and "Looking ahead".
