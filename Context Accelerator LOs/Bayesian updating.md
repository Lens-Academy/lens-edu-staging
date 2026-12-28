---
id: 4ba557a2-90ee-4afd-b63e-9e52f0ca5286
priority: medium
courses:
  - "[[../courses/user-facing/Context Accelerator]]"
---
Understand the idea behind Bayesian updating, a way of deciding how {--{"author":"Steven's AI","timestamp":1798499563964}@@far--}{++{"author":"Steven's AI","timestamp":1798499563964}@@much++} new evidence should change your mind. The idea is to ask how much more likely you'd be to see the evidence if a claim were true than if it were false, and then to shift your confidence to match. Know why it also matters how likely the claim seemed before you saw the evidence.

News about AI often sounds as if it should change your mind: a striking demo, a passed safety test, a company's announcement. If you ask how strong the evidence is, and how likely the claim was before, you can work out which news tells you a lot and which tells you little. You don't need any calculations.

**What you'll be able to do:**
- When asked, say in a sentence or two what makes something strong or weak evidence for a claim.
- Given a claim and a piece of evidence, say whether the evidence should change your confidence a lot, a little or not at all, and in which direction.
- Given a claim, say what you could observe that would be strong evidence for it or against it.
- Given a claim that seemed very unlikely beforehand, say why it takes stronger evidence to make it believable.
- Given one of the **common mistakes**, or a new example of it, say in a sentence or two what is wrong with it.

**Key ideas:**
- prior: how likely you thought the claim was before the new evidence
- strength of evidence ("likelihood ratio"): how much more likely you'd be to see it if the claim is true than if it's false
- evidence that's equally likely either way: it shouldn't change your mind
- missing evidence: not finding something that you'd expect to find is evidence too
- expected evidence: if you're sure that future news will make you more confident, be more confident now

**Common mistakes:**
- "This fits my view, so it supports my view."
- "It isn't proof, so it isn't evidence."
- "The test is right 90% of the time, so a positive result is 90% certain."
- {--{"author":"Steven's AI","timestamp":1798499535861}@@"If the AI passes the test, it's hiding something. If it fails, it's dangerous."--}{++{"author":"Steven's AI","timestamp":1798499535861}@@"Whichever way it turns out, it will confirm what I already think."++}

%% Not covered here: what a probability is ([[Subjective probability]]); checking how good someone's estimates are ([[Calibration]]); reading AI safety studies ([[Interpreting safety findings]]); wanting to see what's true ([[Scout mindset]]). %%

%% Why this node, and why these parts: Learners keep meeting news about AI that is presented as important evidence, and people in the field talk about "priors" and "updating". The core is one question, how much more likely the evidence is if the claim is true than if it's false, because it does most of the work without any calculation. Priors are included because strong-looking evidence for an unlikely claim can still leave it unlikely; the example with a test that is right 90% of the time is the usual case. Missing evidence and expected evidence are one line each: they follow from the same question, and both come up in arguments about AI. The mistakes are ones that people on any side would accept as mistakes. The last one is {--{"author":"Steven's AI","timestamp":1798499544421}@@about someone who worries about AI, and the questions have a matching case about--}{++{"author":"Steven's AI","timestamp":1798499544421}@@stated in general terms; one question applies it to++} someone who doubts {--{"author":"Steven's AI","timestamp":1798499544421}@@it.--}{++{"author":"Steven's AI","timestamp":1798499544421}@@AI.++} Left out: the formula, and the passage on ratios in the first reading (the second reading has a worked example with counts out of 100); several reports that share one source (Calibration, Keeping up with the field); how base rates are chosen (Inside vs. outside view); and why people resist evidence (Scout mindset). %%

## Self-check
How well do you know Bayesian updating, a way of deciding how {--{"author":"Steven's AI","timestamp":1798499564602}@@far--}{++{"author":"Steven's AI","timestamp":1798499564602}@@much++} new evidence should change your mind?
- I could teach it to someone else, and I use it when I read the news. → mastered
- I could explain the basic idea, but I'd struggle to apply it to a real piece of news. → check
- I've heard people talk about "priors" or "updating", but I couldn't explain what they mean. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[Subjective probability]]
- [[Inside vs. outside view]]
- [[Finding cruxes]]

## Lenses
When does something count as evidence, and how strong is it? Spencer Greenberg and Travis M. answer both with a single question. They write for Clearer Thinking, a website that Greenberg founded and that makes free tools for better reasoning. {--{"author":"Steven's AI","timestamp":1798499565305}@@Look for--}{++{"author":"Steven's AI","timestamp":1798499565305}@@Pay attention to++} the questions that people often ask instead, and {++{"author":"Steven's AI","timestamp":1798499565305}@@to ++}why those don't work.

- [[../Lenses/Greenberg - The Question of Evidence|How to sort evidence from B.S. (Clearer Thinking)]]

Why does it matter how likely the claim seemed before? This short example, from a guide that Eliezer Yudkowsky and Nate Soares wrote for beginners, follows 100 students who take a medical test. You don't need to work anything out: the pictures show the counts. {--{"author":"Steven's AI","timestamp":1798499566215}@@Look for--}{++{"author":"Steven's AI","timestamp":1798499566215}@@Pay attention to++} why most of the students who test positive aren't sick.

- [[../Lenses/Yudkowsky and Soares - Bayes in pictures|Frequency diagrams: A first look at Bayes (LessWrong)]]

How much should you learn from one dramatic event? The blogger Scott Alexander starts with the question of whether COVID came from a lab. He then compares two crises in effective altruism, a movement that he belongs to: the collapse of the cryptocurrency exchange FTX in 2022, and the OpenAI board's brief firing of its CEO in 2023. {--{"author":"Steven's AI","timestamp":1798499566843}@@Look for--}{++{"author":"Steven's AI","timestamp":1798499566843}@@Pay attention to++} why a report of a UFO needs more support than a report of a yellow car. At the {--{"author":"Steven's AI","timestamp":1798499566843}@@end, compare his--}{++{"author":"Steven's AI","timestamp":1798499566843}@@end he gives some++} exceptions {--{"author":"Steven's AI","timestamp":1798499566843}@@with--}{++{"author":"Steven's AI","timestamp":1798499566843}@@to++} his main advice.

- [[../Lenses/Alexander - How much to learn from a dramatic event|Against Learning From Dramatic Events (Astral Codex Ten)]]

Next, two examples about AI. In the first, recorded in January 2026, Robert Wiblin of 80,000 Hours, a career-advice group focused mainly on AI risk, explains why many people came to expect AGI later than they had thought. Soon afterwards, new AI models led many to expect AGI sooner again. {--{"author":"Steven's AI","timestamp":1798499567545}@@Look for--}{++{"author":"Steven's AI","timestamp":1798499567545}@@Pay attention to++} what people had expected to see in 2025, and {++{"author":"Steven's AI","timestamp":1798499567545}@@to ++}what they saw instead.

- [[../Lenses/Wiblin - Why AGI timelines got longer in 2025|What the hell happened with AGI timelines in 2025? (80,000 Hours)]]

The second is the opening of a 2023 essay by the philosopher Joe Carlsmith, who is worried about AI risk {--{"author":"Steven's AI","timestamp":1798499568169}@@himself and now works at Anthropic, an AI company. --}{++{"author":"Steven's AI","timestamp":1798499568169}@@himself. ++}"Doom" is his word for an existential catastrophe caused by misaligned AI. {--{"author":"Steven's AI","timestamp":1798499568169}@@Look for--}{++{"author":"Steven's AI","timestamp":1798499568169}@@Pay attention to++} when he thinks it makes sense to become more worried after trying a new AI model, and when he thinks it doesn't.

- [[../Lenses/Carlsmith - Predictable updating about AI risk (opening)|Predictable updating about AI risk (LessWrong)]]

The card below is about evidence that you expected to find and didn't.

- Going further: [[../Lenses/Yudkowsky - Absence of Evidence Is Evidence of Absence (article only)|Absence of Evidence Is Evidence of Absence (LessWrong)]]: a short essay from 2007 by Eliezer Yudkowsky. It starts from an argument made in 1942, just before the United States interned Japanese Americans. It uses some symbols, which you can skip.

## Tests
#### Question: Open
id:: ac9dd754-d289-4281-b15a-d188ff865e99
level:: basic
content:: What makes something strong evidence for a claim, and what makes it weak evidence?
example-answer:: Something is strong evidence for a claim if you'd be much more likely to see it if the claim were true than if it were false. It's weak evidence if you'd be only slightly more likely to see it if the claim were true. If you'd be just as likely to see it either way, it isn't evidence for the claim at all.
assessment-instructions:: Target mental model: The strength of evidence depends on comparing two cases: how likely you'd be to see it if the claim were true, and how likely you'd be to see it if the claim were false. The bigger the difference, the stronger the evidence. If it's only slightly more likely when the claim is true, it's weak evidence. A correct answer makes this comparison in any words. Saying only that strong evidence fits the claim, or comes from a reliable source, isn't enough.

#### Question: Choice
id:: 8f2065f1-bd44-477e-a25b-f9e939a83c07
content:: You want to know whether AI progress has sped up this year. Which of these should change your mind the least?
options::
- [x] A company calls its newest model its most capable one so far
- Independent tests find that this year's models improved less than last year's
- Models pass a hard test years before most forecasters expected it
- Several companies cancel new models because they gained too little
shuffle:: true

#### Question: Choice
id:: f6406513-a1b1-4d84-b576-fdffdd0643a3
content:: Which of these is the strongest evidence that someone is unusually good at predicting what will happen in AI?
options::
- [x] She predicted four events that most other forecasters thought unlikely
- She predicted twenty events that most other forecasters also expected
- She can explain clearly why the main events of the past year happened
- She has made more predictions about AI than most other forecasters
shuffle:: true

#### Question: Choice
id:: b7dd5832-9e19-4dd6-87d5-81ecc8803fdd
content:: You hear a rumor that a company trained a huge AI model at one of its data centers last month. {--{"author":"Steven's AI","timestamp":1798499552091}@@Training--}{++{"author":"Steven's AI","timestamp":1798499552091}@@Suppose you know that training++} like that would{--{"author":"Steven's AI","timestamp":1798499552091}@@ almost certainly--} have made the site's power use jump. You see reliable records, and there was no jump. What should this do to your confidence in the rumor?
options::
- [x] Lower it a lot, since you'd expect to see a jump if the rumor were true
- Leave it the same, since finding nothing tells you nothing about a rumor
- Raise it a little, since a company would want to hide a project like this
- Lower it slightly, since you've found no direct proof against the rumor
shuffle:: true

#### Question: Open
id:: 649f1831-b08b-43ec-bba3-b90fb567a95c
content:: An AI company's new model passes a safety test. Nearly every earlier model passed the same test, including several that turned out to be unsafe. How much more confident should this make you that the new model is safe, and why? Then describe a test result that would tell you more. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Says only a little more confident, or hardly at all, because an unsafe model would probably have passed too. Doesn't count if the answer says that passing shows the model is unsafe.
- 50: A result that would tell you more: any result that would be much more likely from a safe model than from an unsafe one, or the other way round. For example, passing a test that the unsafe models failed, or failing this test, which nearly every model passes. A general description is enough. Doesn't count if the answer only asks for more tests, or a harder test, without saying or implying that safe and unsafe models would do differently on it.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Only slightly, because unsafe models pass this test too. It would tell me much more if the model passed a test that the unsafe ones had failed."

#### Question: Open
id:: 5a60f881-fd4e-4ca7-a8f3-d523a8a398f3
content:: A company's monitoring tool checks every request that people send to its {--{"author":"Steven's AI","timestamp":1798499562759}@@AI. It gives--}{++{"author":"Steven's AI","timestamp":1798499562759}@@AI, and flags++} the {--{"author":"Steven's AI","timestamp":1798499562759}@@right answer--}{++{"author":"Steven's AI","timestamp":1798499562759}@@ones that it judges dangerous. It flags++} 90% of the {--{"author":"Steven's AI","timestamp":1798499562759}@@time, for dangerous requests and for--}{++{"author":"Steven's AI","timestamp":1798499562759}@@dangerous requests, and wrongly flags 10% of the++} harmless ones. Even so, most of the requests that it flags{--{"author":"Steven's AI","timestamp":1798499562759}@@ as dangerous--} turn out to be harmless. How is that possible? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Says that harmless requests are far more common than dangerous ones, so the small share of them that gets flagged by mistake outnumbers the dangerous requests that are caught. An answer that says only that dangerous requests are rare, without connecting this to the number of false alarms, gets 70. An answer that says only that the tool makes mistakes 10% of the time gets 20.

The learner doesn't need to use numbers or the word "prior".
If the answer is correct by a route this element doesn't list, give it full marks.
A passing answer could be: "Nearly all requests are harmless, so wrongly flagging one in ten of them produces more flags than all the dangerous requests put together."

#### Question: Open
id:: 34956238-0287-40b7-b3b8-a058bf9ccfb7
content:: Leo thinks that AI is overhyped. Before a new model is tested on a set of hard problems, he says: "If it does badly, that shows AI is overhyped. If it does well, it must have seen the answers in training, so that shows it too." What can Leo learn from the test if he reasons like this? And what would he need to do differently to learn something from it? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Says that he can't learn anything about whether AI is overhyped, because he reaches the same conclusion whatever happens. Accept also: a good and a bad result can't both be evidence for his view.
- 50: What he'd need to do, any one of: accept that a good result should make him at least a little less confident; decide before the test which result would count against his view; check whether the model had seen the answers, or use new problems, so that a good result would mean something.

An answer may add that models do sometimes see test answers in training. Don't reward or penalize a view on whether AI is overhyped.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Nothing, because he'll say he was right either way. He could make sure that the problems are new, and agree in advance that a good score would count against his view."

#### Question: Open
id:: a3e5049a-6e66-4e1c-8154-0ea542b026e3
content:: A friend who {--{"author":"Steven's AI","timestamp":1798499563476}@@is usually right about the news--}{++{"author":"Steven's AI","timestamp":1798499563476}@@sometimes passes on rumors without checking them++} tells you two things: an AI company has released a new chatbot, and an AI has taken control of a country's power grid. You've heard nothing else about either. Why does it make sense to believe the first and to doubt the second, although both come from the same friend? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Says that the second claim was much less likely before the friend said anything, so the same evidence leaves it much less likely. Accept any wording of this, such as: new chatbots come out all the time, and an AI taking over a power grid would be a first; or it's more likely that the friend is mistaken this time than that it happened. Accept also: if the second were true, you'd expect to have heard it from many other sources. An answer that says only that the second claim is more serious, or matters more, gets 20.

If the answer is correct by a route this element doesn't list, give it full marks.
A passing answer could be: "New chatbots come out all the time, so my friend's word is enough. An AI taking over a power grid is so unlikely to begin with that my friend being mistaken is still the better explanation."

#### Question: Open
id:: 6afab536-36b6-41c1-bde0-3bad481e248b
content:: Mia says: "I think there's about a 40% chance that AI will cause a catastrophe. But I'm sure that when I see next year's safety research, I'll think it's far less likely than that." If she means both sentences, what should she change about her 40% now, and why? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Says that she should lower her estimate now. Accept also: if she really thinks that 40% is right, she should stop being sure that she'll end up much lower.
- 50: Explains why: if she already knows which way the evidence will move her, she already has the reason to move. Accept also: she's treating evidence that she fully expects as if it were a surprise; or a 40% estimate should already take into account what she expects next year's research to show.

Don't reward or penalize a view on whether 40% is too high or too low.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "She should lower it now. If she's sure that next year's research will reassure her, she already knows enough to be less worried, and waiting to see it adds nothing."
