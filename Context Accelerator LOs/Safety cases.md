---
id: 435f5c6f-21e2-4a70-b347-c4e1cc0c79b4
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand what a safety case is: a structured argument, backed by evidence, that an AI system is safe enough to train, deploy or use in a stated setting. The idea is borrowed from industries such as nuclear power, aviation and offshore oil. Know the three main kinds of argument a safety case for advanced AI can rest on, why each gets harder to make as models grow more capable, and who writes and checks these cases.

AI companies now point to safety cases, or documents like them, when deciding whether to release a more capable model or keep training it. Knowing what each kind of argument needs shows you what a claim that a model is safe enough really rests on, and where today's evidence will stop being enough.

**What you'll be able to do:**
- When asked, say in two or three sentences what a safety case is: a top-level claim that a system is safe enough for a stated use, broken down into smaller claims that each rest on evidence. Say how it differs from a passed test and from a company's safety framework. For example, a framework says what a company will do once a model crosses a capability threshold; a safety case is the argument, for one model in one setting, that the risk that remains is acceptable.
- Given one of the **kinds of safety argument**, say in a sentence or two what it claims and what evidence it rests on.
- Given a description of an argument that a model is safe enough, say which of the **kinds of safety argument** it uses, and name a weak point in its evidence. For example, "the model failed our bioweapons tests" is an inability argument, and it is only as strong as the testers' effort to draw out what the model can do.
- Given one of the **kinds of safety argument**, say why it gets harder to make as models become more capable, and which kind a developer would need instead once it can no longer be made. For example, once tests show a model could give real help with a cyberattack, an inability argument for that risk no longer works, and the case has to show that the model would be stopped or wouldn't try.
- Given one of the roles under **who writes and checks a safety case**, say what it adds and how independent it is of the company that wants to go ahead.
- Given one of the **limits of safety cases**, or a remark that alludes to one, say in a sentence or two what it is and one change that would reduce it. For example, a regulator able to reject the case would answer the worry that a company can go ahead without a strong one.
- Given a claim about how companies or governments use safety cases (for example, "a frontier model can't be released until a regulator accepts its safety case"), say whether it fits **safety cases in practice, as of December 2026**, and what it gets right or wrong.

**Kinds of safety argument:**
- inability: the model can't do the dangerous thing, even when testers try hard to draw the ability out
- control: even if the model tried to cause harm, the safeguards around it would stop it or catch it in time
- trustworthiness: the model could cause harm and isn't fully contained, but wouldn't try, because its goals are acceptable (sometimes called an alignment or propensity argument)

**Who writes and checks a safety case:**
- the developer's own safety team, which writes the case
- reviewers inside the company but outside that team, such as a red team that writes objections or a safety officer who can block a release
- outside reviewers given access, such as independent evaluators or auditors
- a regulator that must accept the case before the system can be used, as for offshore oil platforms in the UK

**Limits of safety cases:**
- written to win approval: its authors want the answer to be "safe", so it can turn into paperwork that misses the real dangers
- no agreed bar: there is no shared view of how much risk is acceptable, or of how strong the evidence has to be
- going out of date: it holds only for the model and setting it describes, so it has to be redone when the model is updated, given new tools or used in new ways
- no one to say no: unless a reviewer or regulator can reject it, a company can go ahead even when it can't make a strong case

**Safety cases in practice, as of December 2026:**
- Google DeepMind's framework calls for a safety case review before it releases a model that has reached one of its critical capability levels, and before large internal deployments of models that could speed up AI research
- Anthropic publishes risk reports, which estimate how much risk its models pose rather than arguing that the risk is below a level set in advance; in February 2026 it dropped its promise to make an "affirmative case" once a model reached a set capability threshold
- OpenAI said in September 2026 that structured safety documentation should be required before a frontier reinforcement learning run continues, and called full safety cases an aim for the future
- the EU's code of practice for general-purpose AI models asks the companies that sign it to give the EU's AI Office, before release, a report justifying why the model's risks are acceptable
- no government has to approve a safety case before a frontier model is trained or released

%% Not covered here: companies' if-then commitments ([[Frontier safety frameworks]]); the layers of safeguards themselves ([[Defense in depth]]); how the tests work ([[AI evaluations]]); how control measures work ([[AI control]]); why good behavior in tests may not show a model's goals ([[Scheming]], [[Situational awareness]]); government testers ([[AI safety institutes]]). %%

%% Why this node, and why these parts: Safety cases are the main proposal for what should stand between "the model passed our tests" and "we may release or keep training it": an argument, with evidence, that the remaining risk is acceptable, written before acting and open to challenge. Company frameworks (Google DeepMind's, OpenAI's training-run proposal) and the EU's code of practice lean on this idea, and much of the research agenda on control and evaluations is framed as building pieces of one, so learners need to know what such a case claims and what it can rest on. The three kinds of argument are the scope note's (from Clymer et al., 2024) and carry most of the questions, because the node's main lesson is that the cheap argument (inability) runs out as capabilities grow, and the arguments that replace it need evidence (strong control, or knowledge of a model's goals) that is harder to get; we left out the fourth kind in that paper, deference to trusted AI advisers, which only applies to systems far beyond today's. Who checks is a list of roles because independence is the main thing to ask of any safety case, and because other industries' regulators accepting or rejecting cases is the contrast with frontier AI. We added a short limits list, not in the scope note, because the record from other industries (the RAF Nimrod case, 2009) and the debate over AI cases both turn on these points, and without them the node would read as endorsing safety cases as sufficient; the items are ones supporters of safety cases also accept. The dated practice list is there because what companies actually produce varies (reviews within a framework, risk reports that deliberately avoid claiming a set bar, documentation before training runs) and "regulators approve AI safety cases" is a likely confusion; questions test kinds of practice, not dates. We left out the notations for drawing safety cases (such as Goal Structuring Notation), the detailed sketches of particular cases, and the prediction that companies won't be able to make strong cases for the most capable systems, which is contested and belongs in readings. %%

## Self-check
How well could you say what an AI safety case argues, and what it would take to make one for a more capable model?
- I could sketch a safety case for a real model, say which kind of argument each part relies on, and argue where it is weakest. → mastered
- I know safety cases argue that a model is safe enough, but I couldn't say what kinds of argument they rest on or why they get harder to make. → check
- I've heard of safety cases, but I couldn't say how one differs from passing a set of tests. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
Before a company trains or releases a more capable model, someone has to argue that the remaining risk is acceptable. This GovAI paper covers what a safety case is, where the idea comes from and who checks one. Read the "Executive summary", "What is a safety case?" and "How do safety cases relate to existing frontier AI safety frameworks?".

- [Safety cases for frontier AI (GovAI)](https://arxiv.org/abs/2410.21572)

Clymer and colleagues sort the arguments a case can rest on. Read "Safety argument categories" in the Executive Summary, up to "Safety argument examples": notice what each kind depends on as AI grows more capable. Their fourth kind, deference to AI advisers, is left out above. Then read "Recommendations for Institutions Using Safety Cases", on reviewing cases.

- [[../Lenses/clymer-safety-cases-how-to-justify-the-safety-of-advanced-ai-systems|Safety Cases: How to Justify the Safety of Advanced AI Systems (Clymer et al.)]]

Ryan Greenblatt, of Redwood Research, doubts companies will make strong cases in time. For this sceptical view, read the opening and "Companies likely won't unilaterally slow down if they are unable to make high-assurance safety cases". He wrote in January 2025, about AI that outdoes top human experts arriving by the end of 2028.

- Optional: [AI companies are unlikely to make high-assurance safety cases if timelines are short (LessWrong)](https://www.lesswrong.com/posts/neTbrpBziAsTH5Bn7/ai-companies-are-unlikely-to-make-high-assurance-safety)

The cards show one company's proposal and a critique from safety engineers.

- Going further: [Towards safety cases for frontier AI training (OpenAI)](https://openai.com/index/towards-safety-cases-for-frontier-ai-training): OpenAI's September 2026 proposal for what should be documented and reviewed before a frontier training run continues. Read the introduction and "Operational guidelines".
- Going further: [Clear, Compelling Arguments: Rethinking the Foundations of Frontier AI Safety Cases (University of York)](https://arxiv.org/abs/2603.08760): safety-assurance researchers on what AI safety-case work could learn from established safety industries. It is technical; read the "Introduction".
