---
id: a7477934-cfa5-409b-9672-642400c153ad
priority: medium
courses:
  - "[[../courses/user-facing/Context Accelerator]]"
---
Understand expected value: a way to compare choices when you don't know how they will turn out. You weigh each possible outcome by how likely it is, and add up the results. Know why expected value can favor a project that will probably fail, when there are reasons to look beyond the numbers, and which mistakes are common.

People in AI safety often use expected value to explain why they fund a project, take a job or worry about a risk. If you know how it works, you can follow their reasoning and question the numbers behind it. It can also help with your own decisions, even if you never write a number down.

**What you'll be able to do:**
- When asked, say in a sentence or two what the expected value of a choice is.
- Given two choices with simple probabilities and outcomes, say which has the higher expected value, and why.
- When asked, say why someone who funds many projects may back some that will probably fail.
- Given a choice, say whether one of the **reasons to look beyond the numbers** applies, and why.
- Given one of the **common mistakes**, or a case in which someone makes it, say in a sentence or two what goes wrong, and what the person could do instead.
- Given a decision, say when it would be worth finding out more before making it.

**Reasons to look beyond the numbers:**
- you couldn't afford the bad outcome, even if it's unlikely
- the choice would break a promise, deceive people or harm someone

**Common mistakes:**
- treating guesses as if they were measurements
- leaving out bad outcomes, or anything that is hard to put a number on
- forgetting that the reasoning behind an estimate may be wrong
- expecting the option with the highest estimate to turn out as good as its estimate
- letting a tiny, guessed chance of a huge payoff decide everything
- judging a decision only by how it turned out

%% Not covered here: the model of an ideal agent that maximizes expected utility ([[Utility maximization]]); what a probability means ([[Subjective probability]]); whether AI risk is a case of tiny chances and huge stakes ([[Small probabilities, huge stakes]]); what would have happened without you ([[Counterfactual impact]]); comparing problems ([[ITN framework]]); why the most optimistic of many people may act when they shouldn't ([[Unilateralist's curse]]). %%

%% Why this node, and why these parts: Expected value is the everyday tool behind many decisions in AI safety, from grants to career changes, and other nodes in this module lean on it. The comparison of two choices comes first, because everything else depends on it, with round numbers only. Backing projects that will probably fail gets its own ability, because it's the conclusion that surprises people most and the one that funders use most. The reasons to look beyond the numbers are there so that learners don't take a simple sum for a rule that they must obey: one is about risk that a person can't carry, the other about limits on what they are willing to do. The label doesn't call them reasons to reject expected value, because its supporters would say that a fuller estimate can include the first. The mistakes are ones that both fans and critics of expected value would call mistakes; the one about tiny chances says "guessed", because philosophers disagree about tiny chances that are really known. Finding out more first is one ability without a list, since Getting into the field applies it to careers. Left out: the arguments for expected value as a theory, risk aversion and diminishing returns by name, the St Petersburg paradox, formulas for correcting estimates, and named debates such as sequence vs. cluster thinking, because a newcomer can use the tool well without them. %%

## Self-check
How well could you use expected value to compare two choices when you don't know how either will turn out?
- I could work through a real decision with it, explain it to a newcomer, and say when I wouldn't trust the answer. → mastered
- I could compare two simple bets, but I couldn't say much about where this kind of reasoning goes wrong. → check
- I've heard the term, but I couldn't work out an example. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[Subjective probability]]
- [[Utility maximization]]

## Lenses
You already weigh how likely something is against how much it matters, for example when you decide whether to take an umbrella. Expected value makes this explicit. Start with these parts of an introduction by Benjamin Todd of 80,000 Hours, a career-advice group focused mainly on AI risk. {--{"author":"Steven's AI","timestamp":1798498969152}@@Look for--}{++{"author":"Steven's AI","timestamp":1798498969152}@@Pay attention to++} when he thinks it helps to work with numbers, and when it doesn't.

- [[../Lenses/Todd - What expected value is and how to use it|Expected value: what it is and how to use it (80,000 Hours)]]

Now an example about AI. How much is it worth spending to make a catastrophe less likely? A lot, argues Charles Jones, a Stanford {--{"author":"Steven's AI","timestamp":1798498978720}@@economist who has since gone on leave to work at Anthropic.--}{++{"author":"Steven's AI","timestamp":1798498978720}@@economist.++} This part of a January 2026 article from his business school shows how he reasons. {--{"author":"Steven's AI","timestamp":1798498978720}@@Look for --}{++{"author":"Steven's AI","timestamp":1798498978720}@@Pay attention to ++}the simple sum that he starts from, and {--{"author":"Steven's AI","timestamp":1798498978720}@@for--}{++{"author":"Steven's AI","timestamp":1798498978720}@@to++} what his result depends on.

- [[../Lenses/Gilson - Weighing a small risk of a very bad outcome|What's the price tag for preventing an AI apocalypse? The reasoning (Stanford Graduate School of Business)]]

Expected value can also favor a project that will probably fail. Suppose one project is certain to help 10 research teams. Another costs the same, and has a one in five chance of helping 100 teams. On average the second helps 20, though it will probably help none. {--{"author":"Steven's AI","timestamp":1798498989662}@@Look for why --}Coefficient Giving, the largest philanthropic funder of AI safety {--{"author":"Steven's AI","timestamp":1798498989662}@@work and the largest donor to 80,000 Hours,--}{++{"author":"Steven's AI","timestamp":1798498989662}@@work, explains why it++} backs projects like the second one. "Hits" are the few that succeed in a big way.

- [[../Lenses/Coefficient Giving - Why fund projects that may fail|Hits-Based Giving: why fund projects that may fail (Coefficient Giving)]]

What happens when the numbers are rough guesses? The blogger titotal explains a problem that comes up whenever you rank options and pick the top one. In this post, "interventions" are charity projects. Follow the example with projects A and B.

- [[../Lenses/titotal - The optimiser's curse explained simply|The best cause will disappoint you: the optimiser's curse explained simply (titotal)]]

If a choice turns out badly, was it a bad choice? Annie Duke played poker professionally and writes about decision-making. In this part of a 2017 interview, she would bet on a coin flip that pays $2 if she's right and costs $1 if she's wrong. {--{"author":"Steven's AI","timestamp":1798498990429}@@Look for--}{++{"author":"Steven's AI","timestamp":1798498990429}@@Pay attention to++} what {++{"author":"Steven's AI","timestamp":1798498990429}@@she says ++}losing ten times in a row would tell her about that decision, and {--{"author":"Steven's AI","timestamp":1798498990429}@@for--}{++{"author":"Steven's AI","timestamp":1798498990429}@@to++} when results do tell you something. Her last example is a risky play that lost a football final.

- [[../Lenses/Duke - Judging a decision by its result|The Resulting Fallacy Is Ruining Your Decisions (Nautilus)]]

Last, sometimes the best choice is to find out more before you decide. When is that worth the trouble? The writer Gwern Branwen answers in one paragraph.

- [[../Lenses/Gwern - What information is worth|What information is worth (LessWrong)]]

## Tests
#### Question: Open
id:: a2135a47-34bb-4b12-b7be-4b1edc659e9f
level:: basic
content:: What is the expected value of a choice?
example-answer:: It's what the choice is worth on average, given everything that could happen. You take each possible outcome, good or bad, multiply how good or bad it is by how likely it is, and add up the results. For example, a one in ten chance of winning $100 has an expected value of $10.
assessment-instructions:: Target mental model: The expected value of a choice is the average of its possible outcomes, with each outcome weighted by how likely it is. It takes into account both how good or bad each outcome would be and how probable it is. It isn't the most likely outcome or the best one, and it may be a result that can't happen in any single case. A correct answer says that outcomes are weighed by their probabilities, in any words or through an example. It doesn't need a formula.

#### Question: Choice
id:: 11f90a29-dca8-450f-8a33-7899914ec629
content:: A group campaigning for an AI safety law can run one of two campaigns. The quiet one is certain to win over 10 lawmakers. The loud one has a 50% chance of winning over 40 lawmakers, and a 50% chance of losing 30 who already support the law. Counting only the change in the number of supporters, how do the expected values compare?
options::
- [x] The quiet campaign's is higher, 10 against 5
- The loud campaign's is higher, 20 against 10
- The loud campaign's is higher, 40 against 10
- The two are equal, at 10 each
shuffle:: true

#### Question: Choice
id:: a9b93dae-309f-4505-8aaa-b4b4c2dedf9c
content:: A foundation funds 20 unrelated AI safety projects. It thinks that each one has a 10% chance of succeeding. Five years later, 2 have succeeded and 18 have failed. How does this compare with what the foundation should have expected?
options::
- [x] It is about what the foundation should have expected
- It is worse, since most of the projects failed
- It is better, since each project was likely to fail
- It is worse, since half of the projects should have succeeded
shuffle:: true

#### Question: Open
id:: da8d89b8-f87c-434b-a9d4-45c25679edeb
content:: A new AI safety organization has a one in ten chance of achieving a lot, and will otherwise close within a year. A large foundation gives it money, as one of 50 such grants. An engineer with two children and no savings is offered a job there. Why might the risk of failure matter less to the foundation than to the engineer? And what could make it reasonable for the engineer to take the job anyway? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why it matters less to the foundation, any one of: it spreads the risk over many grants, so a few successes can make up for the failures, while the engineer has one job at a time; the foundation can easily afford to lose one grant, while losing an income could be very hard on the engineer and the children.
- 50: What could make it reasonable, any one of: something that makes the failure bearable, such as a partner's income, a promise of several months' pay, or a good chance of finding another job quickly; the engineer would gain skills or contacts even if the organization closed; the possible success matters enough to the engineer, who knows the risk and can live with it; the other jobs on offer are risky too, or much worse.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The foundation has 49 other grants, so one failure hardly matters, but the engineer could be left with no income. It could still be reasonable if engineers find new jobs quickly."

#### Question: Open
id:: e4a46f51-1140-4f7a-ba8b-274e2f457f5d
content:: Two teams ask a funder for the same amount of money. One says that its project has a 3% chance of preventing a serious AI accident. The other says 2%. Both numbers are the teams' own guesses. How much should the difference between 3% and 2% count in the funder's decision? And what is one thing the funder could do to choose better? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The difference should count for little or nothing, because the numbers are rough guesses: either could easily be several times too high or too low, or the teams may have guessed in different ways or have reason to sound hopeful.
- 50: Something the funder could do, any one of: ask how each team arrived at its number; make its own estimates, or ask independent experts for theirs; try a range of numbers and see whether the choice changes; compare with how similar projects have done; look at other things, such as the teams' track records, how each project is supposed to work, or what harm it could do; pay for a small first step to learn more.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Hardly at all, since guesses like these could easily be off by more than that. The funder could ask people outside both teams to make their own estimates."

#### Question: Open
id:: 01d2d6ce-9c09-497f-a12f-39d4de4ae4ab
content:: An AI company calculates that there is a one in a million chance that a new model will get out of its test environment. You think there's about a 1% chance that the calculation missed something important. Taking this into account, should you think that the model is more likely to get out than one in a million, less likely, or about as likely? Explain why. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: More likely, or probably much more likely.
- 60: Why: if the calculation missed something important, the real chance could be far higher than one in a million, and a 1% chance of that outweighs the tiny number that the calculation gives. An answer may show this with numbers: if the chance is one in a hundred when the calculation is wrong, that adds about one in ten thousand. Accept any clear statement that the chance of a mistake is much larger than the calculated risk, so it matters more to the overall estimate.

Also give full marks to an answer that says that it depends on how likely the model is to get out if the calculation is wrong, and explains that the overall chance goes up unless that is tiny too.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "More likely. If the calculation is wrong, the real chance could be something like one in a hundred, and even a 1% chance of that is far more than one in a million."

#### Question: Open
id:: 3c7ba628-bd62-408a-81d1-1ed2c2ccb44e
content:: A funder estimates how much good each of 100 proposed projects would do. Its estimates are rough, but they are too low as often as they are too high. It funds the project with the highest estimate. Would you expect that project to do as much good as estimated, more, or less? Explain why. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: Less than estimated, or probably less.
- 60: Why: a project can come out on top because it is good or because its estimate was too high, so the highest of many rough estimates is likely to be one that was too high. Accept any clear statement that picking the top estimate also picks out errors in its favor, including a comparison such as the winning bid in an auction. It doesn't count if the only reason given is that people tend to be too optimistic, since these estimates are too low as often as too high.

The learner doesn't need the name "optimizer's curse". It's fine to add that the project may still be the best choice.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Probably less. With 100 rough estimates, the one at the top is likely to have been helped there by a mistake in its favor."

#### Question: Open
id:: 0972748a-e370-4e04-8314-8d5c3a600b8e
content:: A nonprofit plans to spend $100,000 on ads for its free online course about AI. It could first pay $5,000 to test which of two messages works better. When would the test be worth the money, and when would it be a waste? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: When it is worth it: the result could change what the nonprofit does, such as which message it uses or whether it runs the ads at all, and this could improve the results by more than the $5,000 would achieve otherwise. Saying that the result could change the decision is enough.
- 50: When it is a waste, any one of: the nonprofit would use the same message whatever the test showed; it already knows which message works better; the two messages are likely to work about equally well; the test is too small or unreliable to show which is better; the result would come too late.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It's worth it if the nonprofit is unsure and will use whichever message does better. It's a waste if the director has already decided on one and won't change her mind."

#### Question: Open
id:: e8084d2d-d1f6-460c-a9c6-52eb6f9f8c72
content:: An AI company's tests suggest a 5% chance that a new model will cause serious harm if it is released now. Fixing the problem would take a month. The company releases the model at once, and nothing goes wrong. A manager says: "So releasing it was the right decision." What does the good result tell you about the decision? And what is one thing you would want to know to judge the decision? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The good result says little about whether the decision was right: with a 5% chance of harm, things would go well 19 times out of 20, whether or not the risk was worth taking. Accept also that it is weak evidence that the risk was lower than the tests suggested.
- 50: Something that helps to judge the decision by what could be known when it was made, any one of: how bad the harm could have been; what a month's delay would have cost, or what good the model did in that month; how reliable the tests were; whether the fix would have worked; whether there were cheaper ways to lower the risk; what the people who decided knew and considered; who would have been harmed, and whether they had a say.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Not much, because a 95% chance of no harm means that even a reckless release would usually go fine. I'd want to know how bad the harm could have been, compared with the cost of waiting a month."

#### Question: Open
id:: 6d343721-0796-4e58-99a2-9225a7187f6c
content:: A campaigner estimates that exaggerating the risks of AI would win more support for safety laws than telling the truth, and so has the higher expected value. Give one bad outcome that this estimate may have left out. Then suppose that the estimate is right, and give one reason someone could still have for not exaggerating. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A bad outcome that may have been left out, any one of: people find out, and stop trusting the campaigner or others who warn about AI; opponents use the exaggeration to dismiss the real risks; laws get written for the wrong problems; people become too frightened or hopeless to act; later warnings are ignored; other campaigners start to exaggerate too.
- 50: A reason that would hold even if the estimate is right, any one of: deceiving people is wrong, or treats them unfairly; people have a right to decide on the basis of accurate information; the campaigner has promised to be honest, or works for an organization that has; the person doesn't want to be someone who deceives others; expected value isn't the only thing that matters in a decision. It doesn't count if it is only another bad effect on support for the laws, since the question supposes that these are already included.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "People might find out and stop believing any warnings about AI. Even if that never happened, she might refuse because she thinks it's wrong to deceive people."
