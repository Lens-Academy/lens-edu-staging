---
id: 452ecb1e-d00a-45e0-aeb8-1486194f8cd1
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand what it means to release a model's weights openly, and why people disagree about whether the most capable models should be released that way. Anyone who downloads open weights can run, fine-tune and change the model on their own computers, and the developer can't take it back. The disagreement turns on misuse, on who ends up holding power, and on what openness does for research and access; how far open models trail the frontier bears on each of these.

Every open release of a capable model is a decision that can't be reversed, and companies, governments and researchers take different sides on it. Knowing the strongest arguments on each side, and what each depends on, helps you weigh calls to restrict open release or to protect it.

**What you'll be able to do:**
- Given one of the **kinds of release**, or a description of how a model was released, say what people outside the developer can and can't do with the model.
- Given a safeguard a developer uses against misuse, such as refusal training, filters on what users send and receive, watching how the model is used, or withdrawing a model, say whether it still works once the weights are public, and why.
- Given one of the **arguments for releasing weights openly** or **arguments for keeping weights closed**, or a remark that alludes to one, say in a sentence or two what it claims.
- Given one of those arguments, say what it depends on, or the main reply to it. For example, the argument that a release adds little to what's already available depends on how capable the model is compared with the models and information already out there.
- When asked, say roughly how far the best open-weight models trail the best closed models (a few months, as of 2026), why the gap is larger if you count models that haven't been released, and how the size of the gap bears on the arguments above.

**Kinds of release:**
- closed: the model is used only through the developer's own apps or API
- open weights: the weights can be downloaded, usually with code to run them, but not the training data or the code used to train the model
- fully open source: the weights, the training code, and enough information about the training data to rebuild the model

**Arguments for releasing weights openly:**
- that most models add little risk beyond what is already available, from other models or the internet
- that it keeps control of AI from resting with a few companies or governments
- that outside researchers can study the model's internals, test it and do safety research on it
- that others can build on, adapt and run the model cheaply and privately, which speeds innovation and widens access

**Arguments for keeping weights closed:**
- that anyone can remove the model's safeguards by fine-tuning it, cheaply and with little data
- that a release can't be undone: if a danger is found later, the model can't be withdrawn or fixed
- that the developer can watch how a closed model is used, and governments can hold a few developers to account
- that it hands frontier capabilities to rival states and companies, undercutting export controls and any agreement to slow down

%% Not covered here: the safeguards themselves, and staged or vetted access ([[Preventing misuse]]); theft of closed weights ([[Securing model weights]]); the Chinese companies behind many leading open models (Chinese AI developers); the bio and cyber risks behind the misuse worry (AI and biorisk, AI and cybersecurity). %%

%% Why this node, and why these parts: We're including this node because whether to release frontier weights is one of the few AI decisions a single developer makes that can't be reversed, it splits people who agree on much else about AI risk, and learners will meet it in policy and in arguments about China and power concentration. The kinds of release are there because "open source" is used loosely, and learners need to know what a release actually hands over (Machine learning already teaches that weights are the model; this builds on it). The safeguard ability carries the core misuse point: training-based safeguards can be fine-tuned away and deployment-based ones (filters, monitoring, withdrawal) simply don't exist for a downloaded copy; the list of safeguards itself belongs to Preventing misuse, so the ability names a few inline rather than repeating it. The two argument lists cover the scope note's misuse, power concentration, and innovation and research themes, split by which side they support; the "depends on" ability is where the cruxes live, especially how capable a model is relative to what's already out (the marginal-risk framing). The gap ability is there because the size of the gap bears on most arguments on both sides, and it is stated as "a few months" so questions don't hinge on a figure that will move. We left out licence terms, the argument that defenders benefit from the same open models (it makes the open list overlap), research on safeguards that survive fine-tuning (a line in Preventing misuse, via data filtering), and which companies release openly, which belongs to the company nodes. We also left out a separate ability on the middle position (open below some capability level, closed above), since the "depends on" ability already reaches it. %%

## Self-check
How well could you lay out the debate over releasing AI models' weights openly?
- I could argue either side to someone who holds the other, and say which facts would change my mind. → mastered
- I know what open weights are and the main arguments on each side, but not what each argument rests on. → check
- I know what open weights are, but I couldn't lay out the arguments. → prime
- I've heard the term, but I couldn't say what it means. → learn

## Requires

## Helpful first

## Lenses
Releasing a capable model's weights is one of the few AI decisions a developer can't take back. Start with the AI Safety Atlas, which lists the arguments on each side. Read only two folded boxes: "Ensuring a positive offense-defense balance in an open-source world", and "The impossible challenge of creating tamper-resistant safeguards", which is on whether safeguards can survive fine-tuning.

- [[../Lenses/AI Safety Atlas (Google Docs)/Atlas - Strategies - Misuse Prevention Strategies|Misuse Prevention Strategies (AI Safety Atlas)]]

Next, the case for caution, from a 2023 report by Elizabeth Seger and colleagues, written before today's open models. Read the Executive Summary and the Introduction, and notice which models they think should stay closed, and what could change that.

- [[../Lenses/seger-open-sourcing-highly-capable-foundation-models-an-evaluation-of-risks-benefits-and-alternative-methods-for-pursuing-open-source-objectives|Open-Sourcing Highly Capable Foundation Models (Seger et al.)]]

For the other side, Arvind Narayanan and Sayash Kapoor argue against limiting who can have capable AI. Read only the section "Nonproliferation is infeasible to enforce and leads to single points of failure", and notice which costs of restriction they count besides misuse.

- [[../Lenses/kapoor-ai-as-normal-technology|AI as Normal Technology (Narayanan and Kapoor)]]

How far open models trail the frontier bears on most of these arguments. If you'd like to see how the gap is measured, read this short Epoch AI page.

- Optional: [Open models lag state-of-the-art closed models by 4 months (Epoch AI)](https://epoch.ai/data-insights/open-closed-eci-gap)

The cards below add the evidence behind two of the arguments, and a view from between the two sides.

- Going further: [On the Societal Impact of Open Foundation Models (Kapoor et al.)](https://arxiv.org/abs/2403.07918): a 2024 paper by Kapoor and 24 co-authors that sets out a way to judge how much risk an open model adds beyond what is already available. Read sections 3 to 5.
- Going further: [LoRA Fine-tuning Efficiently Undoes Safety Training in Llama 2-Chat 70B (Lermen et al.)](https://arxiv.org/abs/2310.20624): the 2023 experiment on an open-weight model that the Atlas box on tamper-resistant safeguards cites. The abstract is enough.
- Going further: [Twitter thread on open-source AI (Richard Ngo)](https://www.lesswrong.com/posts/xWDyJw4y9vE6HE25y/twitter-thread-on-open-source-ai): twelve short points from 2024 in which an AI safety researcher looks for a position between the two sides. Read it all.
