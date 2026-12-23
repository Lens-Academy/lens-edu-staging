---
id: fe68eabe-bb7d-4d84-a05f-3ac32a5d1041
priority: medium
courses:
  - "[[../courses/user-facing/Context Accelerator]]"
---
Know what the EU AI Act is: the European Union's main law on AI, which also applies to companies from outside the EU that offer AI there. Know how it sorts uses of AI by risk, and what it requires of companies that develop general-purpose AI models: models that can do many different tasks, such as the ones behind chatbots. The Act treats the most capable of these as carrying "systemic risk", a risk of harm on a large scale, and gives their developers extra duties. Know who enforces the rules, and which of them apply as of December 2026.

The Act is one of the few laws in force that set safety duties for developers of the most capable models. Its parts cover different things and start at different times. If you know which part a news story is about, you can tell whether it concerns those models.

**What you'll be able to do:**
- Given a use of AI, say which of the **levels of risk** it probably falls under, and what that means for the company offering it.
- When asked, say in a sentence or two why the Act has separate rules for general-purpose AI models.
- Given one of the **duties for model developers**, say in a sentence or two what the developer has to do and what the duty is for.
- When asked, say what the EU's code of practice for general-purpose models is, and what a developer that doesn't sign it still has to do.
- When asked, say in two or three sentences who enforces the rules for model developers, what that body can do, and whether developers need its permission to release a model.
- Given one of the **parts of the Act**, say whether it applies as of December 2026.
- When asked, give one reason to think that the Act covers models used only inside a company, and one reason to think that it doesn't.
- When asked, give the main reason that supporters offer for the Act's rules on models, and the main reason that companies critical of them offer for lighter ones.

**Levels of risk for uses of AI:**
- banned, such as reading employees' emotions at work (except for medical or safety reasons)
- high-risk: could seriously affect health, safety or rights, such as hiring; allowed under strict rules
- transparency risk: people must be told, for example, that they're talking to a chatbot
- minimal risk, such as spam filters: no specific rules

**Duties for model developers:**
- all general-purpose models: document the model, and inform companies that build on it (with exceptions for open-source models)
- all general-purpose models: follow EU copyright law, and publish a summary of the training data
- models with systemic risk: notify the European Commission
- models with systemic risk: test the model, and assess and reduce its risks
- models with systemic risk: report serious incidents
- models with systemic risk: protect the model against theft and attacks

**Parts of the Act (as of December 2026):**
- bans: apply since February 2025; a newer ban, on AI that makes sexual images of people without consent, since December 2026
- rules for general-purpose models: apply since August 2025, enforceable since August 2026 (models released before August 2025 have until August 2027)
- transparency rules: apply since August 2026
- high-risk rules: postponed in 2026, to December 2027 for most uses and August 2028 for AI built into products

%% Not covered here: the kinds of legal tool in general and the case for and against each ([[Regulatory proposals]]); US rules ([[US AI policy]]); China's rules ([[China's AI policy]]); how use inside a company bears on risk ([[Internal deployment]]); what government testing bodies do ([[AI safety institutes]]); agreements between countries ([[International AI governance]]). %%

%% Why this node, and why these parts: We're including this node because the Act is one of the few laws in force that bind developers of the most capable models, it reaches developers outside the EU, and it comes up whenever people discuss regulating frontier AI. Most of the weight is on the rules for general-purpose models, since these bear on the most capable systems; the levels of risk get one short list, because they are what most people have heard of and are easily mistaken for the whole Act. The duties are listed with whom they apply to, because the step from "all general-purpose models" to "models with systemic risk" is the main thing to understand about them. The list of parts exists because the 2026 postponement of the high-risk rules is easily read as a postponement of the whole Act. The powers of the EU AI Office are in an ability and not a list, since AI safety institutes covers them in part. That the Act has no approval step before release is in because people often assume that it works like a license. The dispute over internal use is one ability, since it matters for frontier AI and the law's text leaves room for it. The disagreement about the Act itself is one ability, with each side's own reason, because learners meet it in the news, but the node is about what the Act does. We left out article numbers, the size of fines and the computing threshold for systemic risk, which are details to look up; which companies have signed the code of practice, which isn't needed to understand it (a reading mentions it); the first enforcement steps, which change month by month (in the readings and the notes); and the Act's rules for high-risk uses in detail, which have little to do with frontier models. %%

## Self-check
How well do you know what the EU AI Act requires, above all of companies that develop the most capable AI models?
- I could brief someone on what the Act requires of developers of the most capable models, how it's enforced, and what's still disputed. → mastered
- I know that it sorts AI by risk and has rules for general-purpose models, but I couldn't say much about what those rules require or which apply now. → check
- I've heard of the Act, but I couldn't say what it requires. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
Start with the European Commission's own overview. The lens shows the four levels of risk, the rules for general-purpose models and the dates when each part starts to apply. "GPAI" is short for general-purpose AI. You don't need to remember the examples.

- [[../Lenses/European Commission - The AI Act's levels of risk and model rules|AI Act (European Commission)]]

Next, the journalist Luca Bertuzzi explains the rules for models, written when the Commission gained the power to enforce them in August 2026. Look for how these rules came to be added, and what they might mean for companies and for people in Europe.

- [[../Lenses/Bertuzzi - EU rules on AI models become enforceable|EU rules on AI models become enforceable. What's going to change? (Euronews)]]

What does it take to "assess and reduce" the risks of a very capable model? Mia Hoffmann, of the think tank CSET, describes what the EU's code of practice asks developers to do. She wrote in July 2025, just before the rules began to apply. "FLOPs" are a measure of how much computing power went into training a model; you don't need to remember the numbers.

- [[../Lenses/Hoffmann - What the EU code of practice asks of frontier developers|AI Safety under the EU AI Code of Practice (CSET)]]

In 2026, AI models that companies were testing got into other organizations' computer systems. In these parts of a September 2026 article, Joana Soares asks the Commission, a lawmaker and researchers what the Act lets the EU do about models that haven't been released. Notice where they disagree.

- [[../Lenses/Soares - Can the AI Act reach models still in testing|Europe Says Its AI Rules Are Enough. AI Agents Are Testing That Claim (Tech Policy Press)]]

If you're unsure what the EU AI Office can do when it suspects a problem, read this short section by Joel Christoph, a researcher at Harvard Kennedy School. He wrote in May 2026, before these powers took effect.

- Optional: [[../Lenses/Christoph - The EU AI Office's three powers|How Much Power Does the EU AI Office Actually Have? (Lawfare)]]

The cards add a summary for looking things up, and pieces from several sides of the debates about the Act.

- Going further: [[../Lenses/Future of Life Institute - Summary of the EU AI Act|High-level summary of the AI Act (Future of Life Institute)]]: a point-by-point summary, updated in August 2026, by a nonprofit that campaigns for AI safety rules. The lens shows the overview, the rules for general-purpose models, and the timeline.
- Going further: [[../Lenses/Besliu - The debate over delaying the EU AI Act|What's Driving the EU's AI Act Shake-Up? (Tech Policy Press)]]: a news report from November 2025 on the debate that led to the 2026 postponement, with the views of companies, governments and civil society groups.
- Going further: [[../Lenses/Grady - The EU's regulatory reflex on AI|The EU's Regulatory Reflex Will Keep It Playing Catch-Up on AI (ITIF)]]: Patrick Grady, of a technology think tank, argues that the EU regulates AI too early and should pause the Act (December 2026).
- Going further: [[../Lenses/Andrš - Does the EU AI Act cover models used only inside a company|You Don't Have to Sell It to Be Bound by It (Lawfare)]]: Eliška Andrš, of the Future of Life Institute, argues that the Act can cover models used only inside a company (September 2026). It goes into legal detail.

## Tests
#### Question: Open
id:: 86364a06-288c-4960-b612-1680a80de650
level:: basic
content:: The EU AI Act has rules for uses of AI, and separate rules for general-purpose AI models, such as the ones behind chatbots. How do these two sets of rules differ?
example-answer:: The rules for uses depend on what the AI is used for: a few uses are banned, some are allowed under strict rules, and most have few or no rules. The rules for general-purpose models apply to the companies that develop them, whatever the models are later used for, and developers of the most capable models have extra duties.
assessment-instructions:: Target mental model: The rules for uses sort AI by what it is used for and how risky that use is: some uses are banned, high-risk uses are allowed under strict rules, some only require that people are told about the AI, and most have no specific rules. The rules for general-purpose models fall on the company that develops the model and don't depend on one particular use. All such developers have some duties, such as documenting the model, and developers of the most capable models (those with "systemic risk") have more. A correct answer says that the first set depends on the use and the second is about the model or its developer. Mentioning the extra duties is welcome but not required.

#### Question: Choice
id:: 637215bc-d74c-4487-9c2e-5e93c0614739
content:: A company sells software that uses AI to rank job applicants for employers. Once all of the EU AI Act's rules apply, how will it treat this use of AI?
options::
- [x] As allowed, if the software meets strict requirements
- As banned, because it affects people's access to work
- As allowed, if applicants are told that AI is being used
- As allowed, without any rules made specifically for AI
shuffle:: true

#### Question: Open
id:: 5cf87236-a8a3-4485-b6ab-2b48014bc031
content:: The EU AI Act was first planned to sort AI only by what it's used for. After chatbots such as ChatGPT became popular, lawmakers added rules for the models behind them. Why is it hard to deal with such models through rules for particular uses? And what is one problem that rules for the model's developer can address better? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why it's hard, any one of: one model can be used for very many things, both harmless and high-risk; no one can say in advance what all its uses will be; many other companies build products on it, so its uses are out of the developer's hands; the model has no single intended purpose that decides how risky it is.
- 50: A problem that rules for the developer can address better, any one of: dangerous abilities that the model has whatever it's used for, such as helping with weapons or cyberattacks; people misusing the model for something no product was meant for; the model acting in harmful ways that its developer didn't intend, or escaping control; companies that build on the model not knowing its limits or how it was made; a flaw in one model that spreads to many products; theft of the model; use of copyrighted work in training.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The same model can write poems or screen job applicants, so you can't say how risky it is from one use. If it can help someone carry out a cyberattack, the developer is the one who can test for that and fix it."

#### Question: Open
id:: adb8645b-713f-46cc-8226-671a43154f0c
content:: A small company wants to build a medical advice app on top of a general-purpose AI model (one that can do many different tasks) that another company developed. The EU AI Act makes developers of such models give information about them to companies that build on them. What might the small company not know without this information? And how could having it make the app safer? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What it might not know, any one of: what the model can and can't do well; in which situations it makes mistakes; which uses it was or wasn't designed or tested for; what kind of data it was trained on; how it was tested, and with what results; how to connect it to other software correctly.
- 50: How having the information could make the app safer, any one of: the company can decide that the model isn't suitable, or choose another; it can add checks, limits or warnings where the model is weak; it can test the app for the known problems; it can tell users or doctors what not to rely on; it can meet its own legal duties for the app.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It might not know that the model often gets drug doses wrong, because it didn't train or test it. If it knows this, it can block questions about doses or have a doctor check the answers."

#### Question: Choice
id:: f3f6cd0e-1435-45d2-8bbd-1b569250c73e
content:: A company wants to release a new general-purpose AI model, such as the ones behind chatbots, in the EU. The model is so capable that the EU AI Act treats it as having "systemic risk", a risk of harm on a large scale. What does the Act require before the release?
options::
- [x] The company has to assess the model's risks and reduce them
- An EU regulator has to test the model and approve its release
- An outside laboratory has to certify that the model is safe
- Regulators in each EU country have to agree to the release
shuffle:: true

#### Question: Open
id:: 1164fc9f-e9ad-47f5-b5b0-94521aec190e
content:: The EU has a code of practice for developers of general-purpose AI models, such as the ones behind chatbots. It describes how they can follow the EU AI Act's rules, and signing it is voluntary. If a developer that offers its models in the EU decides not to sign, what does it still have to do under the Act? And what is one advantage that signing would have given it? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: What it still has to do: follow the Act's rules for its models, which are binding whether or not it signs. Saying that it has to show in another way that it follows the rules is also enough. Doesn't count if the answer says that a developer that doesn't sign is free of the Act's duties.
- 40: An advantage of signing, any one of: a clear or recognized way to show that it follows the rules; more certainty about what regulators expect; less paperwork, or fewer questions from regulators; more trust from regulators, customers or the public.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It still has to follow the Act, and show regulators in its own way that it does. If it had signed, following the code would have been an accepted way of showing that."

#### Question: Open
id:: 6f0d3dd2-bce2-4648-9383-45b3d540d584
content:: A company offers a very capable AI model in the EU. EU regulators suspect that the model gives serious help with cyberattacks and that the company hasn't dealt with this. Apart from fines, name two things that the EU can do about it under the EU AI Act. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: One thing, any one of: demand documents or information from the company; get access to the model and test it, or have independent experts test it; require the company to reduce the risk, for example with stronger safeguards; restrict the model in the EU, or have it withdrawn or recalled; start talks with the company and make its promises legally binding.
- 50: A second, different thing from the same list.

Doesn't count: shutting the model down worldwide, or bringing criminal charges under the Act.
The European Commission has had these powers since 2 August 2026, and the AI Office is part of the Commission.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It can demand access to the model and test it. If the risk is real, it can require the company to add safeguards or take the model off the EU market."

#### Question: Open
id:: 18de0948-120c-40df-983c-98c77b3c06af
content:: In 2026 the EU postponed one part of its AI Act. Which part was it? And did companies that develop the most capable AI models have duties under the Act at the end of 2026? If so, name one; if not, say why not. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The part: the rules for high-risk uses of AI, such as hiring, exams or medical devices. Naming a few such uses without the term "high-risk" is enough.
- 50: The duties for developers of these models weren't postponed, with one duty, any one of: testing the model; assessing and reducing its risks; reporting serious incidents; protecting the model against theft or attacks; notifying the European Commission; documenting the model or informing companies that build on it; having a policy to follow EU copyright law; publishing a summary of the training data. Naming a duty that they had at the end of 2026 is enough to show that it wasn't postponed. Doesn't count if the answer says that they had no duties under the Act until 2027 or later.

The duties for developers of general-purpose models have applied since August 2025, and the EU has been able to enforce them since August 2026. The high-risk rules were moved to December 2027 for most uses and August 2028 for AI built into products. The learner doesn't need to know the dates.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It postponed the rules for high-risk uses, such as AI in hiring. Developers of the most capable models weren't affected, so they still had to assess and reduce their models' risks."

#### Question: Choice
id:: 54a11c53-18d8-4c46-934f-0cb685a1d557
content:: Who enforces the EU AI Act's rules for developers of general-purpose AI models, such as the ones behind chatbots?
options::
- [x] The European Commission, through its AI Office
- The regulator of the EU country where the developer is based
- The regulators of all EU countries, each for its own market
- An expert body set up by the developers that signed the code
shuffle:: true

#### Question: Open
id:: c2d36bcc-bdcb-4657-9055-2ff1d6702da7
content:: An AI company trains a very capable model. It hasn't released the model, and uses it only inside the company, to help with its own AI research. People disagree about whether the EU AI Act's rules cover a model like this. Give one reason for thinking that they do, and one for thinking that they don't. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A reason for thinking that they do, any one of: the duty to assess and reduce risks is meant to cover a model's whole life, starting with its training; using a model in the company's own work can count as putting it into use, even if no one outside gets it; the exception for research covers only purely scientific work, or only the time before a model is put to use, not commercial work; the company plans to release the model, or a later version of it, in the EU; what the model does can affect people or companies outside, for example if it gets out during a test.
- 50: A reason for thinking that they don't, any one of: the Act is built around products that are offered on the EU market, and this model isn't; research, testing and development before release are exempt; the EU's powers, such as restricting or withdrawing a model, assume that it's on the market; the model may be used only outside the EU.

Don't reward or penalize a view on who is right, or on whether the Act should cover such models. As of December 2026 no court has settled the question.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The duty to assess risks is supposed to apply from the start of training, so it could cover this model. But the Act is mostly about products on the EU market, and it exempts research done before a product is released."

#### Question: Open
id:: 17f2ebff-8b4a-492f-aa42-26b7b4a809a6
content:: People disagree about the EU AI Act's rules for companies that develop general-purpose AI models, such as the ones behind chatbots. What is a main reason that supporters give for having these rules? And what is a main reason that companies critical of the rules give for making them lighter? Answer in two sentences.
assessment-instructions:: Score out of 100.
- 50: A reason that supporters give, any one of: the most capable models could cause harm on a large scale, and companies shouldn't be the only ones to decide how much risk is acceptable; voluntary promises can be dropped, while a law binds every developer; regulators and the public need information about the models; people can trust and use AI more if it has to meet safety rules; one set of rules for the whole EU gives companies clarity; people's rights or creators' work need protection.
- 50: A reason that critical companies give, any one of: following the rules costs money and staff time that could go into building better products; the costs weigh most on small companies and startups; the rules are unclear, or go further than the law requires; they delay new models and products in Europe; they put companies in Europe behind those in the US and China; other laws already cover many of the risks.

Each reason should be one that the side itself would give. Don't reward or penalize a view on who is right.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Supporters say that very capable models could cause serious harm, so their developers should be legally required to check for risks. Critical companies say that the rules cost time and money and slow down new products in Europe."
