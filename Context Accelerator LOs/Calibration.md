---
id: 217108b8-f473-4c4e-a4df-8bf0de194a67
priority: medium
courses:
  - "[[../courses/user-facing/Context Accelerator]]"
---
Understand what it means for someone's probability estimates to be well calibrated: of all the things they call 70% likely, about 70% turn out to be true. Know how a record of past estimates shows whether someone tends to be too sure or not sure enough, and why such a record tells you less about one-off, long-run questions, such as whether AI will cause a catastrophe. Be able to tell what you know from what you've only heard.

When someone gives a probability for something about AI, it helps to ask how their past estimates turned out, and on what kind of question. The answers help you decide how much weight to give the number, and you can ask the same about your own estimates.

**What you'll be able to do:**
- When asked, say in a sentence or two what it means to be well calibrated, and how you would check whether someone is.
- Given how often someone's estimates came true at a certain level of confidence, say whether they were overconfident, underconfident or well calibrated, and how they should adjust.
- Given two well-calibrated forecasters, say whose forecasts are more useful, and why.
- When asked, say why a good scoring method gives forecasters a reason to state the probability they really believe.
- Given a forecaster's record and a new question, use the **limits of a track record** to say how much the record tells you about their answer.
- Given a claim that someone has heard, use the **questions to ask about a claim** to say how sure they should be of it, or what they should find out.

**Key ideas:**
- calibration: how well stated probabilities match how often things turn out true
- overconfidence, the more common mistake: being right less often than you expect
- underconfidence: being right more often than you expect
- discrimination, or resolution: giving higher probabilities to what happens than to what doesn't
- scoring methods, such as the Brier score, which reward both calibration and discrimination

**Limits of a track record:**
- it may contain too few estimates to show a pattern
- it may cover different kinds of question from the new one
- it leaves out estimates that can't be checked for decades

**Questions to ask about a claim:**
- Where does it come from, and how did that source find out?
- Do the people repeating it have separate evidence, or one shared source?
- Could I explain the evidence or reasoning behind it?

%% Not covered here: what a probability is ([[Subjective probability]]); how to change an estimate when new evidence arrives ([[Bayesian updating]]); what forecasters and experts say about AI ([[Timeline forecasts]], [[Probability of AI catastrophe]], [[Expert opinion on AI]]). %%

%% Why this node, and why these parts: Learners meet probabilities about AI from forecasters, researchers and company leaders, and need some way to judge how much weight a number deserves. Calibration is the basic idea for that, and it applies to their own estimates too. Overconfidence comes first among the mistakes because it's the usual one in studies, but underconfidence is included so that "be less sure" isn't taken as the rule. Discrimination is one item and one ability, because a forecaster who always gives the base rate is calibrated and yet not much use. Scoring methods are taught only as an idea: a good one makes honesty the best policy. The limits of a track record are the part that matters most for AI risk, where the question is one-off and decades long; they say why a record tells you less, not that it tells you nothing. Knowing vs. having heard is included because many confident claims about AI are repeated from one source. Left out: formulas and named scoring rules beyond one example, how to make forecasts, forecasting platforms (Level 1 of Module 5 covers Metaculus), which forecasters are better or whose AI forecasts are right, and the misreading "it didn't happen, so the forecast was wrong" (Subjective probability). %%

## Self-check
How well do you understand what it means for someone's probability estimates to be well calibrated?
- I could explain it and its limits to someone else, and I've kept score of my own predictions. → mastered
- I could explain the basic idea, but not how far a good record can be trusted on new questions. → check
- I've come across the word, but I couldn't explain it. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
If someone says they're 90% sure, how often are they right? Start with these two short extracts by Luke Muehlhauser, written in 2016 for Open Philanthropy (now Coefficient Giving), a funder that relies on such estimates when it makes grants. They explain what calibration is, what most people get wrong and how practice helps. In the second extract, look for what a good forecaster needs besides calibration.

- [[../Lenses/Muehlhauser - What calibration is and how to train it|Calibration training (Open Philanthropy)]]

What does a record of estimates look like? Katja Grace, who runs surveys of AI researchers, wrote down predictions over four years, many of them about daily life, and checked how a thousand of them turned out. Read up to "Example predictions". Compare her first graph, mostly about other events, with her third, mostly about her own behavior. Blue bars show how often things happened, and the pink steps show perfect calibration.

- [[../Lenses/Grace - Calibration of a thousand predictions|Calibration of a thousand predictions (LessWrong)]]

Next, a case that involves AI. In 2022, the Forecasting Research Institute asked specialists and "superforecasters", people with very good forecasting records, about risks to humanity. In this post from 2025, the institute checks the answers that can already be checked. Look for what it says about using short-run results to judge long-run estimates.

- [[../Lenses/Forecasting Research Institute - Short-run accuracy and long-run risk|What did forecasters get right and wrong? (Forecasting Research Institute)]]

Much of what we believe comes from other people, so it's easy to be surer of a claim than the evidence behind it allows. In these extracts, a writer called DaystarEld, who teaches classes on this, describes how to trace a belief to its source. The essay compares false beliefs to viruses, which is why it talks about "coughing" ideas.

- [[../Lenses/DaystarEld - Where beliefs come from|Information Hygiene: where beliefs come from (LessWrong)]]

If you'd like to test your own calibration, try this quiz by Michael Mauboussin, who writes about decision-making. You say whether each statement is true and how sure you are, and it compares the two. There are 50 statements, but you can skip any. Some are about American geography and sports.

- Optional: [Do you know what you know? (The Success Equation)](https://confidence.success-equation.com/)

The card below goes further into why estimates of AI risk are hard to check.

- Going further: [[../Lenses/Narayanan and Kapoor - Measuring forecast skill on rare events|Forecast skill on unique or rare events (AI as Normal Technology)]]: Arvind Narayanan and Sayash Kapoor, who think that estimates of extinction risk from AI are too unreliable to guide policy, argue that a forecaster's record can't show whose estimate to trust. The lens shows one section, and some of it is technical.

## Tests
#### Question: Open
id:: 48b2f97a-d2a8-4ef4-9f6d-433026e074ca
level:: basic
content:: What does it mean for someone's probability estimates to be well calibrated, and how could you check whether they are?
example-answer:: Someone is well calibrated if their stated confidence matches how often they're right: of the things they call 70% likely, about 70% turn out to be true. To check, you collect many of their estimates, wait until the answers are known, and compare how often the things they gave each probability turned out to be true.
assessment-instructions:: Target mental model: Someone's estimates are well calibrated if the probabilities they state match how often things turn out true: about 70% of the things they call 70% likely are true, about 90% of the things they call 90% likely, and so on. You check this by gathering many of their estimates with known answers and comparing, for each level of confidence, the stated probability with the share that came true. One estimate, or a handful, isn't enough to check it.

#### Question: Choice
id:: 9b84b72e-0fcd-44d5-a4e4-19046f4dac6e
content:: An analyst made 200 predictions and said she was 90% sure of each. 140 of them came true. Next year she'll predict similar things. What should she say when she feels as sure as she did this year?
options::
- [x] About 70%, because that's how often she was right
- About 90%, because most of her predictions came true
- About 50%, because any single prediction can fail
- About 99%, because she has had a year of practice
shuffle:: true

#### Question: Choice
id:: f54ff9ef-9244-4bf2-bba8-4b5a6e5335ee
content:: In studies, people are asked to estimate quantities, such as the length of a river, by giving a range that they're 90% sure contains the true number. How often do their ranges contain it?
options::
- [x] Much less than 90% of the time, because people make the ranges too narrow
- About 90% of the time, because people's errors in each direction cancel out
- Nearly 100% of the time, because people make the ranges too wide to be safe
shuffle:: true

#### Question: Open
id:: 1d60e2a6-3118-47ae-a2ea-a0987404137d
content:: In one city it rains on 30% of days. Forecaster A gives a 30% chance of rain every day. Forecaster B gives 90% on some days and 10% on the others. It rains on 90% of the days when B says 90%, and on 10% of the days when B says 10%. For each forecaster, say whether the forecasts are well calibrated. Then say whose forecasts are more useful, and why. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Says that both are well calibrated. A reason isn't needed; if one is given, it should be that it rains about as often as each of them says. Doesn't count if it says that A is badly calibrated because the forecast never changes.
- 50: Says that B's forecasts are more useful, with a reason, any one of: they tell rainy days from dry ones; they help people decide what to do on a particular day; A's forecast says no more than the city's average. The learner doesn't need the word "discrimination" or "resolution".

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Both are, since it rains as often as each of them says. B is more useful, because B's forecasts tell you which days are likely to be wet, and A's are the same every day."

#### Question: Open
id:: 9e9ddf1c-1c24-4307-b1c5-444e7252762d
content:: A website scores forecasters by how far each probability was from what happened, and big misses count much more than small ones. On a long series of questions, a forecaster believes that each event is 70% likely, and she's right about that. She says 99% every time, hoping for a better score. Will her average score be better or worse than if she had said 70%, and why? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: Says that her average score will be worse.
- 60: Explains why: about 30% of the events won't happen, and on those she was almost certain and badly wrong, so the large penalties outweigh the small gains on the events that do happen. Accept also: this kind of score is best on average when you state what you really believe, if the answer connects this to the events that don't happen.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Worse. About three in ten events won't happen, and each time she'll have been nearly certain and get a big penalty, which costs more than she gains on the other seven."

#### Question: Open
id:: ec288644-19a2-4fe6-ab48-33737f8bb8f4
content:: Ana has checked hundreds of her past estimates. When she gave world events an 80% chance, about 80% of them happened. When she gave herself an 80% chance of finishing a task on time, she did so about 50% of the time. She now feels 80% sure that she'll finish a report by Friday. What probability should she state, and what does her record show about calling a person "well calibrated"? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Says that she should state a much lower probability, around 50%, because that's how often she was right about her own tasks. Accept any figure from about 45% to 60%, or "about even".
- 50: Says that people can be well calibrated on one kind of question and not on another, so it matters what kind of question a record is about.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "About 50%, since that's how often she finishes on time when she feels this sure. Her record shows that someone can be well calibrated about some things and overconfident about others."

#### Question: Open
id:: a5a4c47d-3168-45cc-81e3-aa0a54da53e7
content:: Over several years, an AI policy analyst has said "60% likely" about hundreds of events, and about 95% of them happened. He says: "My numbers have been too low. When I say 60%, my readers should expect the event to happen." How far is he right, and what could go wrong for readers who took his 60% at face value? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Says that he's right, or largely right: things he calls 60% likely happen far more often than that, so he has been underconfident. The learner doesn't need the word "underconfident". Adding that this holds only for similar events, or that he should start giving higher numbers, is fine.
- 50: What could go wrong, any one of: readers would treat events that were nearly certain as close to a coin flip; they would prepare too little for them or act too late; they would give his forecasts too little weight.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "He's right: he has been underconfident, since those events nearly always happened. Readers who took 60% literally might not have prepared for things that were almost sure to come."

#### Question: Open
id:: 3b4475ce-b60d-44d9-b8ad-73f121855022
content:: A forecaster has made hundreds of predictions about elections, prices and conflicts, each settled within a year, and she is very well calibrated on them. She now says that there's a 2% chance that AI causes human extinction by 2100. Give two reasons why her record tells you less about this estimate than about her next election forecast. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: One reason, any one of: human extinction from AI is unlike anything in her record, so her skill may not carry over; the question runs for decades, and her record only covers questions settled within a year; no one can check an estimate like this for a very long time, so neither she nor anyone else has had feedback on such estimates; it's a single event, so even the outcome wouldn't show whether 2% was a good estimate; small probabilities like 2% take a great many cases to check.
- 50: A second, different reason from the same list.

Give no credit for a reason that says only that the future is uncertain. An answer may add that her record still counts for something. Don't reward or penalize a view on whether 2% is too high or too low.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Nothing like AI causing extinction is in her record, so her skill may not carry over. Her record also only covers questions settled within a year, not ones that take decades."

#### Question: Choice
id:: ebbbdc19-9c8a-4e42-b3d8-b36862c478ed
content:: In a forecasting tournament held in 2022, people answered short-run questions and also estimated long-run risks to humanity. By 2025, some of the short-run answers could be checked. How did the people who had been more accurate compare with the others in their estimates of long-run risks?
options::
- [x] Their estimates were about as high as the others' on average
- Their estimates were clearly higher than the others' on average
- Their estimates were clearly lower than the others' on average
shuffle:: true

#### Question: Open
id:: 46a37c47-1dc6-4280-9373-e26afac583c0
content:: In 2022, a group of skilled forecasters estimated how well AI would do on four tests by certain dates. On average, they gave only about a 10% chance to the results that AI then achieved. Give one reason to see this as evidence that they expected too little of AI, and one reason why it doesn't settle how well calibrated they are. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A reason to see it as evidence, any one of: if their estimates were well calibrated, results that they gave about 10% should come about only around one time in ten, so seeing it on all four tests would be surprising; the misses were all in the same direction.
- 50: A reason why it doesn't settle the matter, any one of: four results are too few to show a pattern; things given a 10% chance do happen sometimes; the four tests are related, since one burst of AI progress could raise all the scores, so they count for less than four separate cases; it says little about how well calibrated they are on other kinds of question.

Facts: the group is the superforecasters in the Existential Risk Persuasion Tournament (2022); the Forecasting Research Institute reported the results in September 2025. Domain experts in the same tournament gave about 25% on average. The learner doesn't need to know any of this.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Things you call 10% likely shouldn't keep happening, and here all four did. But four results are few, and they're linked, because the same progress in AI raised all the scores."

#### Question: Open
id:: 718cbc0d-2cc2-495b-b85e-71439dbc9366
content:: In one week, four colleagues tell you that a new AI model tried to deceive its testers. You then learn that all four read it in the same newsletter. How much surer should you be than if only one of them had told you, and what could you do to find out whether the claim is true? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Says hardly any surer, or no surer, because all four are repeating one source and add no separate evidence. Accept "slightly surer", for example because four people are unlikely to have misread it in the same way.
- 50: A step that gets closer to the evidence, any one of: find out where the newsletter got it and read the original report; look at what the testers did and what the model did; look for a separate source that examined the model itself; ask someone who worked on the tests. Doesn't count if the step is only to ask more people whether they've heard it.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Hardly any surer, because it's really one source. I'd find the testers' own report and see what the model did."

#### Question: Choice
id:: ef58369a-42f2-48ad-8475-8fb8d8dc5d94
content:: Four people say that a new AI model failed an important safety test. Who has the best grounds for saying "I know" and not "I've heard"?
options::
- [x] Someone who read the testers' report and can explain what the model did
- Someone who read about it in several newspapers that cite one company post
- Someone who was told about it by a safety researcher who is rarely wrong
- Someone who has followed the company for years and finds it in character
shuffle:: true
