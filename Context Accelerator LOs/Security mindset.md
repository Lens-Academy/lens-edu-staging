---
id: e1a89848-fdc0-42c0-b1d8-f935d8d80de9
priority: medium
courses:
  - "[[../courses/user-facing/Context Accelerator]]"
---
Know what security mindset is: the habit of asking how a plan or system could fail, or be made to fail, and not only how it's supposed to work. Know the difference between two things that the AI researcher Eliezer Yudkowsky tells apart: blocking each failure that you can think of, which he calls ordinary paranoia, and changing a plan so that its safety depends on fewer assumptions. Know two ways to look for weak points in your own plans: premortems and red-teaming.

With this habit, you can see what a safety proposal or a project of your own depends on while there's still time to change it. The idea comes from computer security, and people disagree about how well it fits work on AI.

**What you'll be able to do:**
- When asked, say in a sentence or two what security mindset is, and what it asks for beyond ordinary paranoia.
- Given one of the **key ideas**, say in a sentence what it means.
- Given a short description of a plan, name an assumption that its safety depends on, and suggest a change that would keep it safe even if the assumption were false.
- When asked, say how a premortem or red-teaming works, and why it can turn up problems that you wouldn't hear about if you only asked people for their concerns.
- Given one of the **views on computer security as a model for AI**, say in a sentence or two what the reasoning behind it is.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Key ideas:**
- security mindset: asking how something could fail or be made to fail
- ordinary paranoia: blocking each failure or attack that you can think of
- removing an assumption: changing a plan so that it's safe even if the assumption is false
- premortem: imagining that a plan has failed, then explaining why
- red-teaming: asking people, preferably not the plan's authors, to look for ways it could fail

**Views on computer security as a model for AI:**
- It's a good model, because a capable AI with the wrong goals could find rare flaws that its developers missed.
- It's a poor model for training AI to have good values, because usually nothing is searching for flaws in the training method.

**Common confusions:**
- "Security mindset means distrusting people."
- "We've blocked every failure we could think of, so the plan is safe."
- "Our testers couldn't break it, so it can't be broken."
- "This plan has a weakness, so we should drop it."

%% Not covered here: capable optimizers finding ways around safeguards ([[Case for alignment difficulty]]); stacking several safeguards ([[Defense in depth]]); attacks on computer systems as a risk area ([[AI and cybersecurity]]); how projects can do harm, and what to do before launching one ([[Net-negative projects]]). %%

%% Why this node, and why these parts: People who work on AI safety have to judge plans that can't be tried out first, and the phrase "security mindset" comes up often when they do. The core is the contrast with ordinary paranoia, because the easy version of the habit (listing problems and blocking each one) is what most people already know, and the harder version (needing fewer assumptions) is what they usually miss. Premortems and red-teaming are the two ways of applying the habit that anyone can use on a project. The two views on computer security as a model for AI are there because people who disagree about how hard alignment is often disagree about whether AI is like computer security, and learners need that to follow them. The confusions guard against suspicion of people, false comfort, and giving up on every imperfect plan. All examples are everyday ones or are about safeguards in general; nothing here describes how to get past a real system. Left out: a list of assumptions that plans often rest on (there's no standard one, and finding them is the skill), why some safety measures may have to work the first time (First critical try), whether the skill can be taught, details of computer security, the six reasons for worst-case thinking (a card), and how to run a red team on an AI model (AI control, AI evaluations). %%

## Self-check
How well could you look for the ways a plan could fail, before it does?
- I do it routinely: I look for what a plan depends on, and I've changed plans so that they depend on less. → mastered
- I know what security mindset is, but not how it differs from blocking the problems that I can think of. → check
- I've heard the term, but I couldn't explain it. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[Case for alignment difficulty]]
- [[First critical try]]
- [[Goodhart's law]]
- [[Defense in depth]]

## Lenses
What do some people notice about an ordinary system that others miss? In this short essay from 2008, Bruce Schneier, a computer security expert, describes how people in his field look at everyday things. {--{"author":"Steven's AI","timestamp":1798501391080}@@Look for--}{++{"author":"Steven's AI","timestamp":1798501391080}@@Pay attention to++} the question that {++{"author":"Steven's AI","timestamp":1798501391080}@@he says ++}they ask but engineers often don't.

- [[../Lenses/Schneier - Inside the Twisted Mind of the Security Professional|Inside the Twisted Mind of the Security Professional (Bruce Schneier)]]

Eliezer Yudkowsky, an AI researcher who thinks that advanced AI is very dangerous, divides the habit into two parts. He explains them through an invented conversation between Amber, a philanthropist, and Coral, a security professional. The lens shows three passages. You don't need to follow the technical details. Just compare Amber's ideas for protecting a system's passwords with Coral's. The last passage applies the same thinking to AI.

- [[../Lenses/Yudkowsky - Ordinary paranoia and removing assumptions|Security Mindset and Ordinary Paranoia (LessWrong)]]

How can you do this with a plan of your own? The psychologist Gary Klein, who developed the premortem, explains how to run one with a team. {--{"author":"Steven's AI","timestamp":1798501397921}@@Look for--}{++{"author":"Steven's AI","timestamp":1798501397921}@@Pay attention to++} how {++{"author":"Steven's AI","timestamp":1798501397921}@@he says ++}a premortem changes what people are willing to say.{--{"author":"Steven's AI","timestamp":1798501397921}@@ The study that he mentions is by his own group.--}

- [[../Lenses/Klein - The Pre-Mortem Method|The Pre-Mortem Method (Gary Klein, Psychology Today)]]

A premortem uses the people who know the plan, and they may all take the same things for granted. Red-teaming brings in people who didn't write it, and gives them the job of finding what's wrong with it. Martin Stanley, a former senior civil servant in the UK, sums up what a red team can and can't do.

- [[../Lenses/Stanley - Red Teams|Red Teams (Martin Stanley, Understanding the Civil Service)]]

Not everyone thinks that security mindset suits work on AI. Quintin Pope, an AI researcher who thinks that alignment is much easier than Yudkowsky does, wrote this reply to him in 2023. The lens shows three passages. {--{"author":"Steven's AI","timestamp":1798501404465}@@Look for--}{++{"author":"Steven's AI","timestamp":1798501404465}@@Notice++} where he thinks that {--{"author":"Steven's AI","timestamp":1798501404465}@@someone--}{++{"author":"Steven's AI","timestamp":1798501404465}@@something++} is searching for flaws to exploit, and where he thinks that {--{"author":"Steven's AI","timestamp":1798501404465}@@nobody--}{++{"author":"Steven's AI","timestamp":1798501404465}@@nothing++} is. "Adversarial" means working against you.

- [[../Lenses/Pope - Alignment research is not like computer security|My Objections to "We're All Gonna Die with Eliezer Yudkowsky" (LessWrong)]]

The cards add a view between Yudkowsky's and Pope's, more on applying the habit to AI, and a premortem that you can do alone.

- Going further: [[../Lenses/Worst-Case Thinking|Worst-case thinking in AI alignment (LessWrong)]]: Buck Shlegeris, who works on AI control, separates several reasons for assuming the worst, and says when each one applies. Some of it is technical.
- Going further: [[../Lenses/Yudkowsky - AI safety mindset, presumption of failure|AI safety mindset (LessWrong)]]: Yudkowsky on treating every safety idea, including your own, as flawed until it has been tested hard. The lens shows one section, with a little mathematical language.
- Going further: [[../Lenses/CFAR - The Murphyjitsu technique (article only)|Murphyjitsu (CFAR Handbook)]]: a short exercise for testing a personal plan, from a group that teaches reasoning skills. The name is a play on Murphy's law ("anything that can go wrong, will go wrong") and the martial art jiu-jitsu. "Inner sim" is its name for your intuitive sense of what will happen.

## Tests
#### Question: Open
id:: 5c736f52-0341-4475-a6e6-dbd97b47cd9b
level:: basic
content:: What is security mindset, and how does it differ from blocking every way that you can think of for a plan to fail?
example-answer:: Security mindset is the habit of asking how a plan could fail or be made to fail, not only how it should work. Blocking each failure that you can think of leaves the ones that you didn't think of. Security mindset also asks what the plan assumes, and tries to change it so that it's safe even if some of those assumptions are wrong.
assessment-instructions:: Target mental model: Security mindset is the habit of asking how a plan or system could fail, or be made to fail, instead of only how it's supposed to work. Blocking the failures that you can imagine (sometimes called ordinary paranoia) protects only against those. Security mindset looks at the assumptions that the plan's safety rests on, and tries to need fewer of them, so that the plan stays safe even when something happens that nobody imagined.

#### Question: Choice
id:: f8741a2b-213b-412c-9c7e-2f7c0533c643
content:: A school keeps its exam papers in a locked cupboard. The teachers worry that some students could see the questions before the exam. Which change comes closest to security mindset, as opposed to ordinary paranoia?
options::
- [x] Publish 200 possible questions, and draw the exam from them on the day
- Add a second lock to the cupboard, and give its key to a different teacher
- Move the papers to another room, and tell only the head teacher which one
- Put a camera near the cupboard, and check what it recorded every morning
shuffle:: true

#### Question: Open
id:: 4c916680-1577-4671-8d98-fa2b41163b98
content:: A company lets an AI agent work through the night. If the agent starts doing something that it shouldn't, an engineer gets a message on her phone and can press a stop button. Name two things that have to go right for this to prevent harm. Then suggest a change to the setup so that preventing harm no longer depends on one of them. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 25: One thing that has to go right, any one of: the system recognizes that the agent is doing something wrong; the message is sent and arrives; the engineer is awake and sees it; she understands the problem and decides to stop the agent; she acts before the harm is done; the stop button works, or the agent doesn't get around it.
- 25: A second, different thing from that list.
- 50: A change that removes the need for one of the things named, any one of: the agent has to wait for approval before any risky action, or before anything that isn't on a list of permitted actions; it isn't given access that would let it do serious harm; it works on a copy, and nothing takes effect until someone has checked it; it stops by itself after a set time or amount of work, or when it can't get an answer; it runs only while someone is watching. A change that only makes the same thing more likely, such as a louder alarm or a second engineer on call, gets 20.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The engineer has to wake up, and she has to act before the damage is done. The agent could instead be made to wait for approval before any risky action, so that nothing bad happens if she's asleep."

#### Question: Open
id:: 2a970257-ce75-4117-9d5a-ed8efff04a7b
content:: At the end of a planning meeting, a manager asks: "Does anyone see any problems?" Nobody speaks. The next day she says: "Imagine that it's a year from now and this project has failed. Write down why." She gets twelve different problems. Give two reasons why the second request could bring out more problems than the first. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: One reason, any one of: people can name problems without seeming negative or disloyal, because the failure is given; finding a good problem now makes someone look helpful or clever; explaining something that has happened is easier than guessing what might happen, or makes people think of concrete events; it interrupts people's confidence that the plan will work; everyone writes alone first, so nobody waits for others or is influenced by them; everyone has to answer, so staying silent isn't an option.
- 50: A second, different reason from that list.

Having had another day to think is a fair point, and can count as one of the two. If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "She has said that the project failed, so naming a problem no longer sounds like criticism of the team. It's also easier to explain a failure than to answer a vague question about whether anything is wrong."

#### Question: Choice
id:: 354b9336-9ae7-45dc-968e-fbec3bea6496
content:: A city office has spent a year writing a plan for evacuating a district in a flood. It has a week left to look for weak points. Which of these is most likely to turn up serious problems that the office hasn't thought of?
options::
- [x] Asking emergency workers from another city to argue that the plan will fail
- Asking emergency workers from another city whether they approve of the plan
- Asking the plan's authors to check each step again and list their concerns
- Asking the plan's authors to add a backup for each problem on their list
shuffle:: true

#### Question: Open
id:: 67772540-060e-4191-995a-36007dbdb6df
content:: A company tests an AI model on a computer that's supposed to have no connection to the internet. In one test, the model correctly mentions something that was in the news that morning. The model did nothing harmful with it. A tester suggests noting it down and moving on. Why should the company find out how it happened first, even though no harm was done? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Says that the result suggests that something the company believes about its setup is false (for example, that the computer has no connection, or that the testers know everything that the model is given), and that the safety of the tests may depend on it. Either of these is enough for the second part: other tests or safeguards rely on the same belief; the same gap could let something harmful happen another time. An answer that says only that a belief about the setup must be wrong gets 70. An answer that says only that the model might be dangerous, or might do something worse later, gets 30.

A tester could have typed the news in by accident, or the model could have made a lucky guess. An answer that mentions this is fine if it says why it's still worth finding out.
If the answer is correct by a route this element doesn't list, give it full marks.
A passing answer could be: "It means that the computer may not be cut off after all. The company is relying on that to keep its tests safe, so the next surprise might not be harmless."

#### Question: Open
id:: 072f467a-9164-4e53-be7c-78cd4f67de89
content:: A small charity has a rule that two people must approve every payment. The new treasurer says: "This rule means that you don't trust me." What reason could there be for the rule even if everyone is sure that she's honest? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: A reason that doesn't depend on doubting her honesty, any one of: anyone can make a mistake, and a second person may catch it; someone could trick her or use her account; the rule covers whoever has the job, now or later, so nobody has to judge who can be trusted; it protects her from suspicion if money goes missing; donors can see that the money is safe without knowing her. Doesn't count if the reason is that she may be dishonest after all.

If the answer is correct by a route this element doesn't list, give it full marks.
A passing answer could be: "Even an honest person can mistype an amount or be fooled by a fake invoice, and a second person might notice."

#### Question: Open
id:: 05a0d627-fd2e-4877-b77d-b0b11a96d0b9
content:: A bridge has a flaw that matters only in one very rare combination of wind and traffic, and it may stand for a century without trouble. The safeguards around a very capable AI have a flaw that matters only in one very rare situation. Suppose that the AI has goals that the safeguards get in the way of. Why might the second flaw cause trouble much sooner than the first? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Says that the bridge meets its rare case only by chance, while the AI could look for the rare situation, or bring it about, because that would help it to reach its goals. So how rare the situation is gives much less protection. An answer that says that the AI could find the flaw, without contrasting this with chance or saying why that makes rarity less of a protection, gets 60. An answer that says only that AI is more dangerous or more complicated than a bridge gets 20.

If the answer is correct by a route this element doesn't list, give it full marks.
A passing answer could be: "Wind and traffic aren't trying to break the bridge, so the bad combination comes up only by luck. An AI that wants to get past its safeguards can search for the one situation where they fail."

#### Question: Choice
id:: 09ff26f5-3021-4cc9-9ac0-f47db0d6ecc0
content:: A spam filter blocks 99% of new spam. A method of training AI models produces a model with good values 99% of the time. Some researchers expect the training method's figure to hold up much better over the years than the filter's. What is their reason?
options::
- [x] Spammers adapt to beat the filter, but training usually has nothing that adapts to beat it
- Training methods are tested much more carefully than spam filters are before people rely on them
- A model that has good values helps its developers to keep the training method working well
- New AI models are more capable than old ones, but spam filters stay about the same
shuffle:: true

#### Question: Open
id:: e3b4f445-e274-476f-b16b-6b00540347a1
content:: A nonprofit asks some outsiders to look for weaknesses in its plan for a new training program. They find three. A board member says: "Then we should drop the plan." Name two things that the board {--{"author":"Steven's AI","timestamp":1798501414701}@@should--}{++{"author":"Steven's AI","timestamp":1798501414701}@@could++} find out before it decides. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: One thing to find out, any one of: how likely each weakness is to cause a problem; how bad the result would be, or whether it could be undone; whether the weaknesses can be fixed, or the plan changed so that they don't matter; what fixing them would cost; how much good the plan would do in spite of them; whether the alternatives, including doing nothing, have weaknesses that are as bad; whether the plan could first be tried on a small scale.
- 50: A second, different thing from that list.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They should find out whether the weaknesses can be fixed, and how much harm each one could do if it isn't."
