---
id: d7dd77f8-4276-42c6-bd69-75c2ac7dd67d
priority: medium
courses:
  - "[[../courses/user-facing/Context Accelerator]]"
---
Know what the AI ethics community is: a loose network of researchers, advocates and organizations that study harms from AI and other automated systems, mostly systems already in use, and try to reduce them. Know its main concerns, how its members work, and some well-known findings and results in this area. Know what it has in common with the AI safety community, what the two disagree about, and {--{"author":"Steven's AI","timestamp":1798494307114}@@one case where--}{++{"author":"Steven's AI","timestamp":1798494307114}@@an example of them working together: a 2024 open letter, signed by++} people from {--{"author":"Steven's AI","timestamp":1798494307114}@@both asked for the same thing.--}{++{"author":"Steven's AI","timestamp":1798494307114}@@both, asking AI companies to protect outside researchers who test their models.++}

Some practices proposed by people in this community are now common among AI developers. The community and the AI safety field often deal with the same companies and laws, so it's useful for people in each to know what the other works on.

**What you'll be able to do:**
- When asked, say in a sentence or two what the AI ethics community is and what kinds of harm it works on.
- Given an AI system and how it's used, name one or two of the **main concerns** it could raise, and say why.
- Given one of the **methods**, say in a sentence or two what it involves and what it can show or change.
- Given one of the **findings and results**, say in a sentence or two what was found or done, and why it matters.
- Given one of the points about **AI ethics and AI safety**, explain it in two or three sentences.

**Main concerns:**
- bias and discrimination: systems that work worse for some groups, or treat them unfairly
- surveillance and privacy: tracking people, or using their data without consent
- labor: data workers' conditions, and AI that monitors or replaces workers
- misinformation and deepfakes: false or abusive AI-made content
- accountability: who answers for harm, and how people can challenge decisions
- concentrated power: a few companies controlling AI
- environmental costs: data centers' energy and water use

**Methods:**
- audits: testing systems for errors and unequal results, often from outside
- documentation: standard descriptions of a dataset's or model's uses and limits
- participatory research: giving affected people a say in research and design
- policy work: campaigning for rules, often for particular uses of AI

**Findings and results:**
- Gender Shades (2018): face-analysis systems misjudged gender most often for darker-skinned women; by 2019, the gaps had narrowed
- a health care algorithm (2019): it predicted patients' costs, not their needs, and so underrated Black patients' needs
- model cards (proposed in 2018): a kind of documentation now common among AI developers

**AI ethics and AI safety:**
- shared ground: support for transparency, independent testing and company accountability
- priorities: AI ethics mostly puts present harms first; AI safety mostly puts possible future catastrophes first
- reasons for the difference: many in AI ethics find the risk of an AI catastrophe too speculative; many in AI safety think that the risk is real
- cooperation: people from both communities signed a 2024 letter asking AI companies to protect outside testers from bans and lawsuits

%% Not covered here: whether attention to existential risk distracts from present harms ([[Present harms vs. x-risk]]); what "AI ethics" and "responsible AI" mean as labels ([[AI safety terminology]]); the claim that talk of AI risk is hype ([[AI risk as hype]]). %%

%% Why this node, and why these parts: Learners who come to AI through AI safety may hear about the AI ethics community mainly through its arguments with AI safety, and not know what it does. So three of the four lists are about its own work: what it is concerned about, how it works, and results that people in it often cite. The results include things that changed, not only problems found. The relationship is one short list with shared ground first, then each side's priorities and its own reason for them, and one real example of cooperation. The health care study was done by health and economics researchers, so the text doesn't call it the community's own. The argument about distraction belongs to Present harms vs. x-risk. The course is made by people in AI safety, so the text gives each side's view as that side would put it, and doesn't rank present and future harms. Few names: Gender Shades is the only study named, because people refer to it by name, and no person or organization is on a list. Left out: Timnit Gebru's departure from Google and the "stochastic parrots" paper (the first is a dispute about an employer, the second is in AI capabilities skepticism), and the TESCREAL critique. %%

## Self-check
How well do you know what the AI ethics community works on and how?
- I could describe its concerns, its methods and several of its results to someone who works in it, and say how it relates to AI safety. → mastered
- I know what kinds of harm it works on, but not much about its methods or results. → check
- I've heard of AI ethics, but I couldn't say what people in it do. → prime
- I didn't know there was such a community. → learn

## Requires

## Helpful first
- [[AI safety terminology]]
- [[Existential risk]]

## Lenses
Start with one well-known finding. This article from the University of California, Berkeley, describes a 2019 study by health and economics researchers, who tested software that hospitals use to choose patients for extra care. {--{"author":"Steven's AI","timestamp":1798494322769}@@Look for--}{++{"author":"Steven's AI","timestamp":1798494322769}@@Pay attention to++} how the bias got into the software, and {++{"author":"Steven's AI","timestamp":1798494322769}@@to ++}what could be done about it.

- [[../Lenses/Manke - Racial bias in a health care algorithm|Widely used health care prediction algorithm biased against black people (UC Berkeley)]]

Next, an audit: testing systems from outside. This 2018 article from MIT's news office is about the study known as Gender Shades, led by Joy Buolamwini, which tested software that guesses a person's gender from a photo. The lens shows the results and how the test was set up. {--{"author":"Steven's AI","timestamp":1798494323440}@@Notice--}{++{"author":"Steven's AI","timestamp":1798494323440}@@Pay attention to++} why earlier tests could miss the problem.

- [[../Lenses/Hardesty - Gender Shades and how it was tested|Study finds gender and skin-type bias in commercial AI systems (MIT News)]]

Another method is documentation. In this 2023 guide for people who manage privacy and AI in organizations, a lawyer explains model cards. The lens shows what they're for and what they usually contain.

- [[../Lenses/Desai - What model cards are and contain|5 things to know about AI model cards (IAPP)]]

These parts of a 2022 essay are about labor. The authors are a former Amazon driver and two researchers, and they argue that AI ethics should pay more attention to the workers behind AI. The last part covers how researchers can work together with these workers.

- [[../Lenses/Williams, Miceli and Gebru - Labor behind AI|The Exploited Labor Behind Artificial Intelligence (Noema)]]

Last, the relationship with AI safety. Zachary Arnold and Helen Toner, of a policy research center at Georgetown University, wrote this in 2024. They call the two groups "ethicists" and "doomers", labels that many people in these groups wouldn't choose. The lens shows how they describe the groups, and three policies that could suit both.

- [[../Lenses/Arnold and Toner - Two camps and their common ground|AI Regulation's Champions Can Seize Common Ground (Lawfare)]]

If you'd like to see a case of cooperation, this is the text of a 2024 open letter. Its signers include researchers who study bias and accountability, and people from organizations that work on AI safety.

- Optional: [[../Lenses/Open letter - A safe harbor for independent AI evaluation|A Safe Harbor for Independent AI Evaluation]]

The cards below go further into methods, and into how research in the two fields compares.

- Going further: [Actionable Auditing (MIT Media Lab)](https://www.media.mit.edu/projects/actionable-auditing-coordinated-bias-disclosure-study/overview): a one-page summary of the 2019 follow-up to Gender Shades, on what changed and what better accuracy doesn't solve.
- Going further: [[../Lenses/Miller - Raji's proposal for third-party AI audits|Third-Party Auditor Access for AI Accountability (Stanford HAI)]]: Deborah Raji, who worked on that follow-up, on why outside audits are difficult and what laws could help. From 2021.
- Going further: [[../Lenses/DAIR - Research philosophy|Research Philosophy (DAIR)]]: how the Distributed AI Research Institute wants to work with the communities it studies.
- Going further: [Bridging the Gap in the Responsible AI Divides (arXiv)](https://arxiv.org/abs/2603.14495): two researchers compare about 3,500 papers from AI ethics and AI safety, to find what the fields share. An academic paper from March 2026; read the introduction.

## Tests
#### Question: Open
id:: 5bdeb071-5cb1-4c1d-afbe-36ecd79936d4
level:: basic
content:: What does the AI ethics community work on, and how do people in it try to reduce harm from AI? Give two examples of its concerns and one of its methods.
example-answer:: The AI ethics community works on harms from AI, mostly from systems that are already in use. Two of its concerns are bias against some groups of people and the use of AI for surveillance. One of its methods is auditing: testing a system to see whether it makes more mistakes for some groups than for others.
assessment-instructions:: Target mental model: The AI ethics community is made up of researchers, advocates and organizations that work on harms from AI and automated systems, mostly systems already in use. Its concerns include bias and discrimination, surveillance and privacy, the treatment of workers, misinformation and deepfakes, accountability, concentrated power and environmental costs. Its methods include audits, documenting datasets and models, research together with the people affected, and work on laws and rules. A correct answer gives any two concerns and any one method, in any words.

#### Question: Open
id:: 0f7747c1-18b1-462a-8365-7f21d9da2103
content:: Hospitals used an algorithm to choose patients for a program of extra care. It didn't use patients' race. It gave higher scores to patients who were expected to cost more to treat. A study found that Black patients were sicker than white patients with the same score. How could this happen, and how could the algorithm be improved? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: How it could happen: cost isn't the same as need. Less money was spent on Black patients than on equally sick white patients, so the algorithm rated them as needing less. Reasons for the lower spending, such as worse access to care or lower trust in doctors, are welcome but not required.
- 50: How to improve it, any one of: have it predict something closer to health needs, such as the number of chronic illnesses or avoidable costs; correct the scores for the difference; test it regularly for gaps between groups and change it when they appear.

An answer that says only that the data was biased, without connecting this to cost or spending, gets 25 for the first part.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Less was spent on Black patients who were just as sick, so predicting costs made them look healthier than they were. The algorithm could predict illness instead of cost."

#### Question: Open
id:: 08ec6a64-8598-4775-b1ef-fc8e01cdeaed
content:: A company reports that its face-analysis software is right 97% of the time. Outside researchers find that it's wrong about one time in three for darker-skinned women. How can both be true? And what {--{"author":"Steven's AI","timestamp":1798494317998}@@should--}{++{"author":"Steven's AI","timestamp":1798494317998}@@could++} the company report in future, so that people would see such a problem? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: How both can be true, any one of: the company's test photos included few darker-skinned women, so mistakes on them hardly changed the overall figure; an average can hide a high error rate in a small group; the company tested on different photos, which were less varied or easier.
- 50: What to report, any one of: error rates for each group, including combinations such as darker-skinned women; results on a test set in which all groups are well represented; who was in the test set, and how many of each group; the groups or uses for which the software works less well.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The test photos were probably mostly of lighter-skinned people and men, so the average looked good. The company {--{"author":"Steven's AI","timestamp":1798494318765}@@should--}{++{"author":"Steven's AI","timestamp":1798494318765}@@could++} report the error rate for each group separately."

{--{"author":"Steven's AI","timestamp":1798494319567}@@#### Question: Choice
id:: ac48bb78-7602-4d2e-8e84-111b14e2e960
content:: Researchers published the error rates of three companies' face-analysis software, which worked much better for some groups of people than for others. When they later tested the companies' new versions, what did they find?
options::
- [x] The gaps between groups had become smaller
- The gaps between groups had stayed the same
- The gaps had closed, but overall errors had risen
- The companies had taken the software off the market
shuffle:: true

--}#### Question: Open
id:: 5a394796-9c53-46ff-8773-10409abdc765
content:: A city's police want to use face recognition on street cameras. Tests show that the software is equally accurate for all groups of people. Name two concerns that AI ethics researchers might still raise, and {++{"author":"Steven's AI","timestamp":1798494320350}@@for each, ++}say briefly why {--{"author":"Steven's AI","timestamp":1798494320350}@@each matters.--}{++{"author":"Steven's AI","timestamp":1798494320350}@@they would see it as a problem.++} Answer in two or three sentences.
assessment-instructions:: Score out of 100. Each concern must come with a reason; give 25 for one that is only named (such as "privacy").
- 50: One concern, any one of: surveillance or privacy (people can be tracked wherever they go, without having agreed to it); a chilling effect or misuse (it could be used to identify protesters or critics, or people may stay away from meetings); unequal use (cameras or searches may be concentrated in some neighborhoods, even if the software is equally accurate); mistakes (even a low error rate can lead to wrongful arrests when many faces are scanned); accountability (it may be unclear who is responsible for a mistake, or how to challenge it); whose data was used to build the system, and whether they agreed; the people affected had no say in the decision.
- 50: A second, different concern from the same list.

Don't reward or penalize a view on whether the police should use it.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The police could follow people's movements all day, although nobody agreed to that. They could also use it to find out who attended a protest, which might scare people away from protesting."

#### Question: Open
id:: cd079f15-2365-4f8a-beae-707c325546f0
content:: A company sells software that ranks job applicants. It says that its own tests found no bias. {--{"author":"Steven's AI","timestamp":1798494321143}@@What--}{++{"author":"Steven's AI","timestamp":1798494321143}@@In what ways++} could an audit by outside researchers {--{"author":"Steven's AI","timestamp":1798494321143}@@add?--}{++{"author":"Steven's AI","timestamp":1798494321143}@@be more useful than the company's own tests?++} And what would the researchers need in order to do it well? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What it adds, any one of: outside researchers have less reason to play down problems; they can publish what they find, so that applicants, employers or regulators can act on it; they may test for groups or problems that the company didn't consider; they can check whether the company's tests were done well; they can look at how the software works in real use, and not only before it was sold.
- 50: What they need, any one of: access to the software, or a way to run many test applications through it; real applications and rankings, or realistic made-up ones; information about which groups applicants belong to, so that results can be compared; freedom to publish what they find, or protection from being sued or blocked; money and time that don't depend on what they find; a clear standard for what counts as unfair.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Outside researchers have no product to sell, so people may trust their results more, and they may check things that the company missed. They would need access to the software and to data on who was ranked where."

#### Question: Choice
id:: 739745ed-8371-48d1-a4d6-691b0c883643
content:: AI developers often publish a "model card" with a new model. The idea came from AI ethics researchers. What is a model card for?
options::
- [x] To describe the model's uses, limits and test results
- To certify that the model meets legal requirements
- To list the people and companies that built the model
- To teach users how to write good prompts for the model
shuffle:: true

#### Question: Open
id:: 41b0ba86-4151-4960-927f-9ae88abd78d3
content:: Researchers want to study an app that a delivery company uses to track its drivers and score their work. They ask drivers to help decide what the study should look at. What could the researchers learn from the drivers that they might otherwise miss? And what could they do so that the drivers benefit from the study too? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What they could learn, any one of: how the app affects drivers' work in practice, such as pressure to take risks or skip breaks; mistakes or unfair scores that the company's data doesn't show; ways in which drivers work around the app; which problems matter most to the drivers; what happens to drivers with low scores.
- 50: How the drivers could benefit, any one of: pay them for their time; share the results with them in a form they can use; give them credit, or a say in what is published; study questions that they want answered, such as how scores are calculated; use the results to help them ask the company or lawmakers for changes; protect them from being identified by the company.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Drivers might say that the app's targets push them to speed, which the company's data wouldn't show. The researchers could pay them and give them the results, so they can ask for better conditions."

#### Question: Open
id:: 01279220-d3de-4d09-9ea7-7463d1b1436d
content:: AI companies pay many people, often through contractors in poorer countries, to label training data and to review harmful images and text. What problems can this work cause for the people who do it? Give two. Answer in one or two sentences.
assessment-instructions:: Score out of 100.
- 50: One problem, any one of: low pay; psychological harm from looking at violent or abusive material, or too little support for it; close monitoring, or strict time limits; insecure work, such as short contracts or losing the job without warning; little power to complain or organize; the work is hidden, so the public and users don't know about it, or the workers get no credit.
- 50: A second, different problem from the same list.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Many of these workers are paid very little. Those who review violent material can be traumatized by it, and often get little help."

#### Question: Open
id:: 80a7285b-4e76-4fbc-8398-8003cd07e673
content:: In 2024, people from both AI ethics and AI safety signed an open letter to AI companies. It asked them not to sue or ban outside researchers who test their models in good faith. Some of the companies already had programs in which researchers could apply for access. Why could such a program not be enough? And how could testing a model for problems get a researcher banned? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why a program might not be enough, any one of: the company chooses who gets in, and could leave out critics; it may limit what can be tested or published; it may be slow or have few places; researchers outside it still risk being banned or sued; the company can end it.
- 50: How testing could get a researcher banned: it can mean trying to make the model do things that the company's rules forbid, such as produce biased, harmful or dangerous content, so it can look like misuse.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The company decides who gets in, so it could turn down its critics. Testing often means trying to get harmful answers out of a model, which breaks the company's rules."
{--{"author":"Steven's AI","timestamp":1798494321966}@@
#### Question: Open
id:: 81ac6358-1d9f-4686-95ad-c9e821a74a11
content:: A foundation is thinking about funding two projects. One checks whether AI tools used in hiring and lending discriminate. The other studies how to keep control of AI systems much more capable than today's. Give the best reason you can for funding each one. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A reason for the first, any one of: people are being harmed now; the harm can be measured, and there are known ways to find and reduce it; it often falls on people who already face discrimination, or who can't easily challenge a decision; results can be used right away by courts, regulators or companies; what is learned about holding companies responsible will also help with later systems.
- 50: A reason for the second, any one of: if it goes wrong, the harm could be far larger, affect everyone or be impossible to undo; the work may take a long time, so it has to start before such systems exist; few people work on it; AI is improving fast, so there may be little time.

A reason that only criticizes the other project gets 25. Don't reward or penalize a view on which project is better.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The first helps people who are being turned down for jobs and loans now, and we know how to test for it. The second could prevent a disaster that affects everyone, and it may be too late to start once such systems exist."--}
