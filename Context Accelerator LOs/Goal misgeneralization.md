---
id: c9ef214c-23bc-45a0-98f2-69f128748d66
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand how an AI system can learn a goal that matches the intended one throughout training, yet pursue something different once its situation changes, even when training rewarded exactly the right thing. This is goal misgeneralization. Know what distributional shift is, how this failure differs from gaming a flawed objective and from simply lacking the skill, and why good behavior in more tests can't rule it out.

It's a large part of why many researchers think that getting the reward right isn't enough to get an AI that wants what its developers intended. It helps you judge what a system's good behavior during development does and doesn't tell you about how it will act once it's deployed and has new options.

**What you'll be able to do:**
- When asked, say in two or three sentences what goal misgeneralization is, and why it can happen even when the training objective rewards exactly what the developers wanted.
- When asked, say in a sentence what distributional shift is, and why goal misgeneralization only shows up after one.
- Given one of the **demonstrations**, say in a sentence or two what the system seems to have learned, what was intended, and what about its training made the two look the same.
- Given a description of an AI system's failure, say whether it is better described as goal misgeneralization or as one of the **failures to tell it apart from**, and give the reason in a sentence. For example, a robot that keeps bumping into furniture after being moved to a new building has lost its competence, rather than competently pursuing a different goal.
- Given one of the **ways deployment can differ from training**, say in a sentence or two how it could bring out a difference between the goal a system learned and the intended one.
- Given one of the **limits of testing**, say in a sentence or two why it means a system that behaves well in many tests could still have learned a goal different from the intended one.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Demonstrations:**
- a platform-game agent trained with the coin always at the end of the level (CoinRun)
- a maze agent trained with the cheese always in the same corner
- an agent that learned to visit places in the right order by following a partner who knew the order
- a language model (Gopher) shown examples of asking for the values of unknown variables before working out an expression

**Failures to tell it apart from:**
- specification gaming: scoring well on an objective that rewards the wrong thing
- capability failure: no longer being able to act competently in the new situation

**Ways deployment can differ from training:**
- new inputs, tasks and conditions, including a world that has changed since training
- new options, as the system becomes more capable or is given more access and resources
- less oversight: no longer being trained, corrected or closely watched

**Limits of testing:**
- many different goals fit the same behavior in training and in tests
- tests can't cover every situation, and some, such as the system holding real power, can't be safely staged
- a system that can tell when it's being tested could act differently then
- the learned goal can't be read directly from the model's weights

**Common confusions:**
- "If the reward was right, the AI will end up wanting the right thing."
- "It went wrong in a new situation, so it just wasn't capable enough."
- "Goal misgeneralization means the AI is deliberately deceiving us."

%% Not covered here: the inner/outer alignment vocabulary and mesa-optimization ([[Inner and outer alignment]]); whether capabilities generalize much further than alignment ([[Sharp left turn]]); models hiding their goals or behaving differently when tested (Scheming). %%

%% Why this node, and why these parts: Goal misgeneralization is the second half of "how alignment fails": even with a correct objective, training picks some goal that fits the training data, and nothing guarantees it's the intended one. It carries much of the case that behavioral training doesn't pin down goals (Case for alignment difficulty builds on it), and it's the standard example of inner misalignment for the Level 3 node. The demonstrations are there because they are the concrete cases people cite and they make an abstract point vivid; we kept the research cases (Langosco et al., Shah et al.) and left out hypotheticals, which the abilities on deployment differences cover. The distinction from specification gaming and capability failure is in the scope note and is the commonest muddle; we kept it to two named failures and dropped the debate over where the line between gaming and misgeneralization falls, which is too fine to test fairly here. "How deployment can differ from training" connects the toy cases to advanced AI, where the shifts that matter are new options and less oversight. The limits-of-testing list answers the scope note's "why more testing doesn't settle it"; the item on test-awareness is named only, since scheming and evaluation awareness belong to Module 4. We left out mitigations (more varied training data, interpretability, adversarial training), which belong to Module 4's methods nodes, and the inner/outer vocabulary, which is Inner and outer alignment. %%

## Self-check
If an AI behaves as intended in training but pursues something else once deployed, how well could you explain how that happens even when its reward was right?
- I could explain it to a skeptic with examples, tell it apart from similar failures, and discuss what research might reduce it. → mastered
- I know the basic idea, but I couldn't reliably tell it apart from reward hacking or say why more testing falls short. → check
- I've heard the term, but I couldn't explain how it differs from a badly chosen reward. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
A training signal can reward exactly the right thing and still produce a system that wants something else. Start with this video from Rational Animations. Watch for what it means by distributional shift, and the different ways it says a system can fail once its situation changes.

- [[../Lenses/rational-animations-goal-misgeneralization-how-a-tiny-change-could-end-everything|Goal Misgeneralization: How a Tiny Change Could End Everything (Rational Animations)]]

Next, Robert Miles goes through the experiments behind the CoinRun result and some others like it. Watch up to 11:03 ("So there's a problem"). Look for why he thinks training couldn't tell the intended goal from the learned one, and what looking inside the model did and didn't show.

- [[../Lenses/robert-miles-ai-safety-we-were-right-real-inner-misalignment|We Were Right! Real Inner Misalignment (Robert Miles)]]

The paper by Shah and colleagues in this module's first level lists its language-model example only in a table. If you'd like to see that example, read this short post by the same authors.

- Optional: [[../Lenses/shah-how-undesired-goals-can-arise-with-correct-rewards|How undesired goals can arise with correct rewards (Google DeepMind)]]

The cards below go further into why training can settle on an unintended goal, and what that means for judging a system by how it behaves.

- Going further: [[../Lenses/AI Safety Atlas - Goal Misgeneralization - Learning Dynamics|Learning Dynamics (AI Safety Atlas)]]: a textbook section on training as a search among many possible algorithms. Read the opening, up to "Loss Landscapes".
- Going further: [Why AI alignment could be hard with modern deep learning (Cold Takes)](https://www.cold-takes.com/why-ai-alignment-could-be-hard-with-modern-deep-learning/): Ajeya Cotra compares training to a child hiring someone through work trials. Read "Analogy: the young businessperson" and "Models often get good performance in unexpected ways".
