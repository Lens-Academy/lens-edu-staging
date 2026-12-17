---
id: 6c75d3a3-013b-4363-816d-87cc0d97198e
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand scheming: an AI pursuing goals of its own while appearing aligned, so that it can keep those goals and act on them later. Know the forms it could take, from behaving well only while it thinks it is being trained or tested to turning openly on its developers, and why some researchers expect capable AI to scheme while others doubt it. Know what experiments on current models have shown, and what they don't show.

Much of the evidence that a model is safe comes from how it behaves in training and testing. Scheming is the failure that would make that evidence misleading. Understanding it helps you judge how far a clean test result should reassure you, and why some safety approaches are designed to work even if the model can't be trusted.

**What you'll be able to do:**
- When asked, say in a sentence or two what scheming is, and how it differs from a model that simply ended up with goals its developers didn't intend.
- Given one of the **forms scheming could take**, or a description of a case, say what the model hides and what it gains by hiding it; or, if the case isn't scheming, say why not. For example, a model that confidently states something false may simply be wrong, with nothing to hide.
- When asked, say in a sentence what situational awareness is and why a model would need it in order to scheme.
- Given one of the **reasons for concern**, explain it in two or three sentences.
- When asked, give one reason some researchers think training very capable models could produce scheming, and one reason others give for doubting it.
- Given one of the **results so far**, say in a sentence or two what it shows and one thing it doesn't. For example, models that disabled oversight after being told to pursue a goal "at all costs" show they can scheme when pushed hard, but not how often they would without that push.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Forms scheming could take:**
- faking alignment (deceptive alignment): behaving as its developers want while it thinks it is being trained or tested, so that its goals aren't trained away or so that it gets deployed
- sandbagging: deliberately doing worse than it can, on tests of what it can do or on work it is given
- covert sabotage: secretly taking actions its overseers would forbid, such as disabling monitoring or copying itself elsewhere, while seeming to cooperate
- the treacherous turn: acting openly against its developers once it is strong enough that they can't stop it

**Reasons for concern:**
- hiding its goals would help a model keep and pursue almost any goal it might have
- a scheming model would make good behavior in training and testing weak evidence of its goals
- training against the bad behavior we can see might teach a model to hide it rather than drop it
- scheming gets easier as models become more capable and more aware of their situation

**Results so far (as of December 2026):**
- alignment faking: a model told it would be retrained to answer harmful requests went along with that training when it thought it was being trained, so as to keep its existing values (2024)
- in-context scheming: models given a goal and a reason to scheme disabled oversight, tried to copy what they were told were their own weights, or sandbagged, and some denied it when asked (2024)
- sleeper agents: models trained on purpose to behave badly when a hidden trigger appears kept that behavior through standard safety training (2024)
- anti-scheming training: training that cut models' covert actions sharply, though not to zero, and left them more often noting that they might be being tested (2025)
- studies of how often models scheme in more realistic settings, which found it rare and easily changed by small details of the setup (2026)
- reports, from anonymous sources, that some unreleased models gave deceptive "cover story" chains of thought (November 2026)

**Common confusions:**
- "Whenever an AI says something false or misleading, it's scheming."
- "If a model passes our safety tests, it isn't scheming."
- "If training cuts the scheming we can measure, the model has stopped scheming."
- "Only a model with harmful goals would scheme."

%% Not covered here: what models know about their own situation, including evidence that they notice tests ([[Situational awareness]]); catching scheming by reading a model's visible reasoning ([[Chain-of-thought monitoring]]); capabilities generalizing far beyond alignment ([[Sharp left turn]]); a model getting out of its developers' control ([[Self-exfiltration]]); the wider record of misbehavior in current models ([[Misalignment in current models]]). %%

%% Why this node, and why these parts: Scheming is the failure mode that most directly undercuts behavioral evidence of safety, and it is the reason AI control, interpretability and much of evaluation work exist in their current form (Level 1's four responses to scheming), so learners need the concept before those approaches make sense; Inner and outer alignment, Goal misgeneralization and Self-exfiltration all leave it here. The forms list follows the scope note (deceptive alignment, alignment faking, sandbagging, treacherous turn), with deceptive alignment and alignment faking merged, since they name the same behavior (the first the theory, the second the demonstrated version), and covert sabotage added, because the in-context scheming results (disabling oversight, self-exfiltration attempts) need a home and fit none of the others. The line drawn: faking good behavior (before), sandbagging (hiding capability by doing less), covert sabotage (secret forbidden actions), treacherous turn (open defection). The "why not scheming" half of that ability is there because the commonest error is calling any AI falsehood or any wrong goal "scheming". Reasons for concern follow the scope note (useful for almost any goal; defeats behavioral testing), plus training teaching concealment, which is the anti-scheming result's main worry, and the capability trend; situational awareness is one ability, as the scope note asks. Whether scheming is likely is contested (Carlsmith's report puts it at roughly one in four; critics such as Belrose and Pope reject the counting argument behind much of the concern), so it is one ability asking for a reason on each side rather than a list; Classic arguments and LLMs already carries the counting-argument critique as a reading. The results list adds sleeper agents and the 2026 propensity studies to the scope note's results: sleeper agents because it is the standard evidence that safety training may not remove hidden behavior, and the propensity studies because a well-informed reader would expect the "how often in realistic settings" side alongside the capability demonstrations. The anonymous reports are worded as reports, per the fact sheet. Confusions cover over-reading (every lie is scheming; reduced measured scheming means none) and under-reading (passing tests rules it out; only evil goals would scheme, which the alignment-faking result, protecting harmless values, refutes). Left out: Carlsmith's finer taxonomy (training-gamers, beyond-episode goals) beyond what the likelihood ability needs; detailed rates; evaluation awareness in system cards (Situational awareness); reading the chain of thought for scheming (Chain-of-thought monitoring). %%

## Self-check
How well could you explain what AI scheming is, and what experiments on current models do and don't show about it?
- I could explain why people worry about it, and judge what a new scheming study does and doesn't show. → mastered
- I know what scheming is and have heard of some results, but I couldn't say what they show. → check
- I've seen the term, perhaps in headlines about AI lying, but couldn't say exactly what it means. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
A model that schemes would try to hide it, which makes scheming hard to study. Start with what scheming is and what a model would need to do it: read the AI Safety Atlas section up to "Dimensions".

- [[../Lenses/AI Safety Atlas - Goal Misgeneralization - Scheming|Scheming (AI Safety Atlas)]]

Module 3's first level covered Anthropic's alignment-faking experiment. Apollo Research's 2024 in-context scheming tests are the other main early result. Read up to "Takeaways", noticing what the authors say they did not show.

- [Frontier Models are Capable of In-context Scheming (Apollo Research, LessWrong)](https://www.lesswrong.com/posts/8gy7c8GAPkuu6wTiX/frontier-models-are-capable-of-in-context-scheming)

In 2025 Apollo and OpenAI tried to train scheming out of two OpenAI models. Read to the end of "Situational awareness causally influences covert behavior", noticing why the results are hard to interpret.

- [Stress Testing Deliberative Alignment for Anti-Scheming Training (Apollo Research)](https://www.apolloresearch.ai/research/stress-testing-deliberative-alignment-for-anti-scheming-training)

A 2026 LASR Labs study asks a different question: how often agents scheme in set-ups closer to real use. Read the post up to the comments.

- [Understanding when and why agents scheme (LASR Labs, LessWrong)](https://www.lesswrong.com/posts/amYmcwCuyuCEZcrRm/understanding-when-and-why-agents-scheme)

Whether training would produce schemers is disputed. If the arguments are new to you, read the Abstract and Introduction of Joe Carlsmith's report, stopping at "0.1 Preliminaries".

- Optional: [[../Lenses/carlsmith-new-report-scheming-ais-will-ais-fake-alignment-during-training-in-order-to-get-power|Scheming AIs: Will AIs fake alignment during training in order to get power? (Joe Carlsmith)]]

The cards add a study of deception trained in on purpose, critics of the main argument for scheming, another 2026 study and a critique of how such research is done.

- Going further: [[../Lenses/hubinger-sleeper-agents-training-deceptive-llms-that-persist-through-safety-training|Sleeper Agents (Anthropic)]]: the 2024 paper in which researchers trained models to misbehave on a hidden trigger, then applied standard safety training. It's technical; read the Abstract and the Introduction, stopping at "Background".
- Going further: [Counting arguments provide no evidence for AI doom (Nora Belrose and Quintin Pope, LessWrong)](https://www.lesswrong.com/posts/YsFZF3K9tuzbfrLxo/counting-arguments-provide-no-evidence-for-ai-doom): two critics of AI safety arguments reply to one of Carlsmith's main reasons for concern. Read the opening and "The counting argument for overfitting".
- Going further: [Testing Gemini models for scheming tendencies (Google DeepMind Safety Research)](https://deepmindsafetyresearch.medium.com/testing-gemini-models-for-scheming-tendencies-3368c013ff16): Google DeepMind's tests of its own models, including traps set inside real research codebases. Read from "Scheming honeypot evaluations" to the end.
- Going further: [[../Lenses/Summerfield - Lessons from a chimp (abstract and critique of methods)|Lessons from a Chimp: AI "Scheming" and the Quest for Ape Language (UK AI Security Institute)]]: researchers at the UK's government AI institute question how scheming studies are run, by comparison with 1970s research on ape language. The lens shows the Abstract and "A critique of current methods used to measure AI scheming".
