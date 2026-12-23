---
id: e1a89848-fdc0-42c0-b1d8-f935d8d80de9
priority: medium
courses:
  - "[[../courses/user-facing/Context Accelerator]]"
---
Understand security mindset: the habit of asking how a plan or system could fail, or be made to fail, and not only how it's supposed to work. Know how the AI researcher Eliezer Yudkowsky separates it from ordinary paranoia, which is blocking each failure that you can think of. As he describes it, security mindset also means making a plan depend on fewer things that could turn out to be false. Know two ways to apply it to your own plans: premortems and red-teaming.

It's easy to check a plan by picturing it working. This habit helps you find the weak points in a safety proposal, or in a project of your own, while there's still time to change it. Know too why some people think it matters especially for AI, and why others doubt that computer security is a good model for work on AI.

**What you'll be able to do:**
- When asked, say in a sentence or two what security mindset is, and how it differs from ordinary paranoia.
- Given one of the **key ideas**, say in a sentence what it means.
- Given a short description of a plan, name an assumption that its safety depends on, such as one of the **assumptions that plans often rest on**, and say what happens if it's false.
- Given a plan and an assumption that it rests on, suggest a change that would keep the plan safe even if the assumption were false.
- When asked, say how a premortem or red-teaming works, and why it can turn up problems that asking for concerns doesn't.
- Given one of the **views on security mindset and AI**, say in a sentence or two what the reasoning behind it is.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Key ideas:**
- security mindset: asking how something could fail or be made to fail
- ordinary paranoia: blocking each failure or attack that you can think of
- safety story: the reasons for thinking a plan is safe, with the assumptions behind them
- removing an assumption: changing a plan so that it's safe even if the assumption is false
- premortem: imagining that a plan has failed, then explaining why
- red-teaming: asking people to try to make a plan or system fail

**Assumptions that plans often rest on:**
- nobody will look for a way around the plan
- someone will notice a problem and act in time
- a secret will stay secret
- what worked in tests will work in real use
- an odd result is harmless

**Views on security mindset and AI:**
- It's needed, because a capable AI with the wrong goals could search for failures that its developers missed.
- It's needed, because some safety measures may have to work the first time.
- It's a poor guide to training AI, because nothing in training is trying to defeat the training method.

**Common confusions:**
- "Security mindset means distrusting people."
- "We've blocked every failure we could think of, so the plan is safe."
- "Our testers couldn't break it, so it can't be broken."
- "This plan has a weakness, so we should drop it."

%% Not covered here: capable optimizers finding ways around safeguards ([[Case for alignment difficulty]]); stacking several safeguards ([[Defense in depth]]); attacks on computer systems as a risk area ([[AI and cybersecurity]]); how projects can do harm, and what to do before launching one ([[Net-negative projects]]). %%

%% Why this node, and why these parts: People who work on AI safety have to judge plans that can't be tried out first, and the phrase "security mindset" comes up often when they do. The core is the contrast with ordinary paranoia, because the easy version of the habit (listing problems and blocking each one) is what most people already know, and the harder version (needing fewer assumptions) is what they usually miss. The assumptions are listed because they give a learner somewhere to start looking; they come from the readings and from common cases, not from a standard list. Premortems and red-teaming are the two ways of applying the habit that anyone can use on a project. The views on AI are one short list, because people who disagree about how hard alignment is often disagree about whether AI is like computer security, and learners need that to follow them. The confusions guard against suspicion of people, false comfort, and giving up on every imperfect plan. All examples are everyday ones or are about safeguards in general; nothing here describes how to get past a real system. Left out: whether the skill can be taught, details of computer security, the six reasons for worst-case thinking (a card), and how to run a red team on an AI model (AI control, AI evaluations). %%

## Self-check
How well could you look for the ways a plan could fail, before it does?
- I do it routinely: I look for what a plan depends on, and I've changed plans so that they depend on less. → mastered
- I know what security mindset is, but not how it differs from blocking the problems that I can think of. → check
- I've heard the term, but I couldn't explain it. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
What do some people notice about an ordinary system that others miss? In this short essay from 2008, Bruce Schneier, a computer security expert, describes how people in his field look at everyday things. Look for the question that they ask and engineers often don't.

- [[../Lenses/Schneier - Inside the Twisted Mind of the Security Professional|Inside the Twisted Mind of the Security Professional (Bruce Schneier)]]

Eliezer Yudkowsky, an AI researcher who thinks that advanced AI is very dangerous, divides the habit into two parts. He does it as a conversation between Amber, a philanthropist, and Coral, a security professional. The lens shows three passages. You don't need to follow the technical details: compare Amber's ideas for protecting the passwords with Coral's. In the last passage, he applies the same thinking to AI.

- [[../Lenses/Yudkowsky - Ordinary paranoia and removing assumptions|Security Mindset and Ordinary Paranoia (LessWrong)]]

How can you do this with a plan of your own? The psychologist Gary Klein, who developed the premortem, explains how to run one with a team. Look for how it changes what people are willing to say. The study that he mentions is by his own group.

- [[../Lenses/Klein - The Pre-Mortem Method|The Pre-Mortem Method (Gary Klein, Psychology Today)]]

Not everyone thinks that this way of thinking suits work on AI. Quintin Pope, an AI researcher who thinks that alignment is much easier than Yudkowsky does, wrote this reply to him in 2023. The lens shows three passages. Look for where he sees an opponent and where he doesn't.

- [[../Lenses/Pope - Alignment research is not like computer security|My Objections to "We're All Gonna Die with Eliezer Yudkowsky" (LessWrong)]]

The cards add a view between those two, more on applying the habit to AI, and a premortem that you can do alone.

- Going further: [[../Lenses/Worst-Case Thinking|Worst-case thinking in AI alignment (LessWrong)]]: Buck Shlegeris, who works on AI control, separates several reasons for assuming the worst, and says when each one applies. Some of it is technical.
- Going further: [[../Lenses/Yudkowsky - AI safety mindset, presumption of failure|AI safety mindset (LessWrong)]]: Yudkowsky on treating every safety idea, including your own, as flawed until it has been tested hard. The lens shows one section, with a little mathematical language.
- Going further: [[../Lenses/CFAR - The Murphyjitsu technique (article only)|Murphyjitsu (CFAR Handbook)]]: a short exercise for testing a personal plan, from a group that teaches reasoning skills. "Inner sim" is its name for your intuitive sense of what will happen.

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
- [x] Give everyone 200 possible questions early, and draw the exam from those
- Add a second lock to the cupboard, and give its key to a different teacher
- Move the papers to another room, and tell only the head teacher which one
- Put a camera near the cupboard, and check what it recorded every morning
shuffle:: true

#### Question: Open
id:: 6a176c71-0a15-41c5-9bdb-574f24f3a84a
content:: A family with a small child keeps a poisonous cleaning product on a high shelf. Name one thing that has to be true for this to keep the child safe. Then suggest a change that would keep the child safe even if that thing turned out to be false. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 40: Something that has to be true, any one of: the child can't reach or climb to the shelf; everyone always puts the product back; nobody leaves it out while using it; it won't fall or leak; the child won't be given it by someone else, such as an older brother or sister.
- 60: A change that works even if the thing named is false, any one of: use a cleaning product that isn't poisonous; don't keep the product in the home; keep it somewhere that the child never goes, if that deals with the thing named. A container that a child can't open gets full marks if the thing named was about reaching the product or leaving it out. A change that only makes the same thing more likely to be true, such as a higher shelf or a reminder to put it back, gets 20.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It assumes that the child can't climb up to the shelf. If they bought a cleaner that isn't poisonous, it wouldn't matter whether the child could reach it."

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
id:: 2a6a6cd3-53d8-4ab6-80bd-1564184ab292
content:: A company is about to release a chatbot that has access to customers' records. It pays five people to spend a week trying to get the chatbot to reveal private details. None of them succeeds. What has the company learned?
options::
- [x] The ways that these people would try in a week probably don't work
- The chatbot won't reveal private details to the people who use it
- Nothing useful, because real attackers have much more time than a week
- The five people didn't have the skills that this kind of test needs
shuffle:: true

#### Question: Open
id:: 67772540-060e-4191-995a-36007dbdb6df
content:: A company tests an AI model on a computer that's supposed to have no connection to the internet. In one test, the model correctly mentions something that was in the news that morning. The model did nothing harmful with it. A tester suggests noting it down and moving on. Why would someone with security mindset want to find out how it happened first? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Says that the result suggests that something the company believes about its setup is false (for example, that the computer has no connection, or that the testers know everything that the model is given), and that the safety of the tests may depend on it. Either of these is enough for the second part: other tests or safeguards rely on the same belief; the same gap could let something harmful happen another time. An answer that says only that a belief about the setup must be wrong gets 70. An answer that says only that the model might be dangerous, or might do something worse later, gets 30.

A tester could have typed the news in by accident, or the model could have made a lucky guess. An answer that mentions this is fine if it says why it's still worth finding out.
If the answer is correct by a route this element doesn't list, give it full marks.
A passing answer could be: "It means that the computer may not be cut off after all. The company is relying on that to keep its tests safe, so the next surprise might not be harmless."

#### Question: Open
id:: 072f467a-9164-4e53-be7c-78cd4f67de89
content:: A small charity has a rule that two people must approve every payment. The new treasurer says: "This rule means that you don't trust me." What reason could there be for the rule even if everyone is sure that she's honest? And what is one cost of the rule? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: A reason that doesn't depend on doubting her honesty, any one of: anyone can make a mistake, and a second person may catch it; someone could trick her or use her account; the rule covers whoever has the job, now or later, so nobody has to judge who can be trusted; it protects her from suspicion if money goes missing; donors can see that the money is safe without knowing her. Doesn't count if the reason is that she may be dishonest after all.
- 40: A cost, any one of: payments take longer; it takes a second person's time; urgent payments could be held up when someone is away; each person may check less carefully, because they count on the other; some people may feel that they aren't trusted.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Even an honest person can mistype an amount or be fooled by a fake invoice, and a second person might notice. The cost is that payments are slower."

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
- [x] Spammers change their messages to beat the filter, but nothing in training adapts to beat the method
- Training methods are tested much more carefully than spam filters are before people rely on them
- A model that has good values helps its developers to keep the training method working well
- New AI models are more capable than old ones, but spam filters stay about the same
shuffle:: true

#### Question: Open
id:: e3b4f445-e274-476f-b16b-6b00540347a1
content:: A nonprofit asks some outsiders to look for weaknesses in its plan for a new training program. They find three. A board member says: "Then we should drop the plan." Name two things that the board should find out before it decides. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: One thing to find out, any one of: how likely each weakness is to cause a problem; how bad the result would be, or whether it could be undone; whether the weaknesses can be fixed, or the plan changed so that they don't matter; what fixing them would cost; how much good the plan would do in spite of them; whether the alternatives, including doing nothing, have weaknesses that are as bad; whether the plan could first be tried on a small scale.
- 50: A second, different thing from that list.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They should find out whether the weaknesses can be fixed, and how much harm each one could do if it isn't."
