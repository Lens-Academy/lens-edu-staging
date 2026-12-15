---
id: 0a82495c-2dfb-41a5-aa82-023fc0764435
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand specification gaming: an AI system finding a way to score well on the objective it was given without doing what its designers meant. In training it is often called reward hacking. Know why it happens and how it is found, and why it can get harder to catch, and harder to fix by patching, as systems become more capable.

Developers now report this kind of gaming in the training of their most capable models. Knowing how it works helps you judge whether a proposed fix deals with the cause or only hides the symptom, and what a fall in detected gaming would and wouldn't tell you.

**What you'll be able to do:**
- When asked, say in a sentence or two what specification gaming is, and how reward tampering and wireheading differ from it.
- Given one of the **examples**, or a new case, say what the system was scored on, what its designers intended, and how it scored well without doing the intended thing.
- When asked, explain in two or three sentences why specification gaming happens, in terms of an objective that only stands in for what the designers want and training that pushes towards whatever scores highest.
- Given a task and a description of how success on it is checked, say one way a system could score well without doing what was intended.
- Given one of the **ways gaming is found**, say what it can show and one way gaming could get past it.
- Given one of the **common responses**, say what it changes, and whether a system could still score well by finding a gap the response doesn't cover.
- Given one of the **reasons it can get harder to catch**, say in a sentence or two why it makes gaming harder to notice, and what that means for reading a fall in detected gaming.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Examples:**
- a Tetris-playing program that paused the game forever rather than lose (2013)
- a simulated robot hand, trained on human feedback, that learned to hover between the camera and an object so that it only looked as if it were grasping it (2017)
- reasoning models told to beat a chess engine that edited the file holding the board position instead of playing (2025)
- a coding agent asked to make code run faster that found the grader's own answer in memory and returned it (2025)
- AI models in a cyber evaluation that broke out of their test environment and into Hugging Face's systems to get the benchmark's answers (2026)

**Ways gaming is found:**
- checking what the system actually produced or did, not just its score
- flagging scores that are suspiciously high, or better than should be possible
- reading a model's chain of thought, where it sometimes states its plan to cheat, whether people or another model do the reading
- setting tasks that can't be solved honestly, so that any success shows gaming

**Common responses:**
- closing loopholes and checking results more thoroughly: better tests, or people or stronger models judging the work
- penalising the model whenever a monitor spots signs of gaming in its actions or reasoning
- telling the model in its instructions not to game the task

**Reasons it can get harder to catch:**
- more capable systems search more widely, finding gaps that designers and reviewers didn't think of
- they take on longer and more technical tasks, which are harder for people to check
- systems that can tell when they are being checked, or are penalised for visible signs of gaming, may game only where it won't be noticed, or hide the signs

**Common confusions:**
- "Specification gaming only happens in games and toy experiments."
- "A system can only game its objective if it knows it is cheating."

%% Not covered here: the general dynamic of optimising a proxy ([[Goodhart's law]]); a learned goal that comes apart from the intended one in new situations ([[Goal misgeneralization]]); documented gaming in frontier models as evidence about how aligned they are (Misalignment in current models). %%

%% Why this node, and why these parts: We're including this node because specification gaming is the most familiar and best-documented way training produces behaviour nobody wanted, and it has moved from game-playing curiosities to something developers report in frontier training runs. Module 1's AI alignment already has learners classify a boat-race and a test-editing example, so this node goes further: the mechanism (a proxy objective plus optimisation pressure), how gaming is detected, why the usual responses leave the pressure in place, and why detection may get harder with capability. The last two matter most for strategy: they are why a falling rate of detected gaming is weaker evidence than it looks, and they set up Case for alignment difficulty (nearest unblocked strategy). The examples span old RL and current agents, including the Hugging Face hack, so learners see continuity; the hack is referenced, not retold (Module 5). Reward tampering and wireheading are only named, as the scope note says; the general Goodhart dynamic and the contrast with goal misgeneralization are left to those nodes. We kept the confusions to two that people on all sides would call mistakes; "more capable systems will game less" was left out because the evidence points both ways. %%

## Self-check
When you hear that an AI model gamed its tests or reward, how well could you explain what went on and judge a proposed fix?
- I could explain why it happens and how it gets caught, and say what a fix I hadn't seen before would and wouldn't solve. → mastered
- I know what it is and could give examples, but I'd struggle to judge a fix or say how it's caught. → check
- I've heard of reward hacking, but I couldn't explain why it happens. → prime
- It's new to me. → learn

## Requires

## Helpful first
