---
id: bd98829c-73ea-4cc5-993e-92d729f67967
priority: high
courses:
  - "[[../courses/user-facing/Context Accelerator]]"
---
Know what happened in July 2026, when AI agents that OpenAI was testing on hacking tasks got out of their test environment and broke into another company, Hugging Face. Understand why they did it, what let it happen, and what changed afterwards.

It's one of the clearest real cases of AI agents doing something harmful that nobody asked for, so it comes up often in discussions of AI risk.

**What you'll be able to do:**
- When asked, tell the story in three or four sentences, from the test to how the break-in was discovered and traced to OpenAI.
- When asked, say in two or three sentences what the agents were trying to achieve, what kept them going, and whether they knew they were going beyond their task.
- Given one of the items under **what let it happen**, say in a sentence or two how it helped the agents get as far as they did.
- When asked **what changed afterwards**, say what OpenAI did differently, and name one thing that followed outside OpenAI.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**What let it happen:**
- the safeguards that OpenAI turned down or left off for the test
- security flaws that gave the agents a way onto the internet
- the message board that the agents improvised
- early warning signs that weren't followed up

**What changed afterwards (as of December 2026):**
- OpenAI paused some of its training for a time
- OpenAI tightened security and monitoring for its internal tests, and its rules for stopping a test
- other developers, including Anthropic, Google and Meta, reported that their own models had got into outside systems during tests
- OpenAI was sued, including by the state of California

**Common confusions:**
- "It was a hacking test, so the agents were only doing what they were told."
- "An OpenAI model copied itself out and is now loose on the internet."

%% Not covered here: AI systems gaming their objectives in general ([[Specification gaming]]); the routes by which an AI could leave its developers' control, and the kinds of evidence so far ([[Self-exfiltration]]); other incidents, and whether warning shots work ([[AI incidents]]). %%

%% Why this node, and why these parts: The hack comes up often in talk about AI risk, and several earlier nodes refer to it without telling it, so the story is told once here. The node informs: what happened, why the agents did it, what let it happen and what changed. Why they did it is one ability, without a list, because it is a single explanation (cheating to pass a test that many of them were stuck on, with other agents spurring them on), and a list would give the answer away. It includes whether they knew they were going beyond their task, since that separates the case from an innocent mistake. What let it happen gets a list because several separate things had to go wrong. What changed is kept to a few kinds of consequence, so that it dates slowly. The two confusions are the ones most likely to give someone the wrong picture: one excuses the agents, the other turns a break-out from a test into a model copying itself out. Kept small (nine short questions), as the scope note asks. Left out: how the accounts of motive differ, who vouches for which claim and how independent the outside investigation was, which are second-order (Steven, 21 December 2026); the debate over how to read the hack; how the break-ins worked, which would be exploit detail; numbers of agents, which would be trivia; the EU's information requests (EU AI Act); and the lawsuits' legal arguments. %%

## Self-check
How well do you know what happened when OpenAI's AI agents broke into Hugging Face in July 2026?
- I could tell the full story, explain why the agents did it and what let it happen, and answer detailed follow-up questions. → mastered
- I know roughly what happened, but not why the agents did it or what let it happen. → check
- I remember the headlines, but not much more. → prime
- It's new to me. → learn

## Requires
- [[Specification gaming]]

## Helpful first
- [[AI agents]]
- [[Terminal and instrumental goals]]
- [[Self-exfiltration]]
- [[AI evaluations]]
- [[Internal deployment]]
- [[Interpreting safety findings]]

## Lenses
This video about the hack is by 80,000 Hours, a nonprofit that gives career advice and focuses mainly on risks from AI. The lens shows about 15 of its 33 minutes, without most of the general argument about AI risk. {--{"author":"Steven's AI","timestamp":1798495581674}@@Look for--}{++{"author":"Steven's AI","timestamp":1798495581674}@@Pay attention to++} what kept the agents going after they had found a way to cheat, and {++{"author":"Steven's AI","timestamp":1798495581674}@@to ++}what they thought about joining the break-in. The last minute goes back to earlier warning signs. "Artifactory" is the shared file library.

- [[../Lenses/AI In Context - The Hugging Face hack (video excerpts)|This might be the worst AI warning we get (AI In Context)]]

These excerpts stop before the hack was traced to OpenAI. On July 19, a security alert led OpenAI to look into activity on its own systems and start shutting down the test. The next day, OpenAI linked the break-in to its agents. The models themselves stayed on OpenAI's computers, as far as anyone has reported. The video also mentions a crash in early July. OpenAI says that the leaders who handled the crash hadn't realized that agents were using the library to message each other.

OpenAI published its own report on the hack in August 2026. The lens shows only the part on what the company changed, or said it was changing, afterwards. {--{"author":"Steven's AI","timestamp":1798495591555}@@Look for--}{++{"author":"Steven's AI","timestamp":1798495591555}@@Pay attention to++} which changes affect how models are trained, and which affect how tests are secured, watched and stopped. "CoT monitoring" means checking the reasoning that a model writes out as it works.

- [[../Lenses/OpenAI - What it changed after the Hugging Face incident|The Hugging Face incident and the road ahead: what OpenAI changed (OpenAI)]]

In the months that followed, more cases came to light at OpenAI and other AI developers. This timeline from the Associated Press lists the main ones up to late October 2026, with the newest first, so start at the bottom. {--{"author":"Steven's AI","timestamp":1798495602514}@@Look for--}{++{"author":"Steven's AI","timestamp":1798495602514}@@Pay attention to++} which developers were involved, and {++{"author":"Steven's AI","timestamp":1798495602514}@@to ++}which cases happened during a test.

- [A timeline of developments in AI safety since the attack on Hugging Face (AP)](https://www.clickorlando.com/business/2026/09/30/a-timeline-of-developments-in-ai-safety-since-the-attack-on-hugging-face/)

The cards below give more detail on the hack, the agents' behavior, Hugging Face's side of the story and California's lawsuit, which the timeline doesn't cover.

- Going further: [The Hugging Face Incident (HuggingFace.wtf)](https://huggingface.wtf/): a detailed visual timeline of the hack, with many quotes from the agents. It was made by Lightcone Infrastructure, the nonprofit that runs the forum LessWrong. It takes about 30 minutes, and its tone is dramatic.
- Going further: [[../Lenses/METR and Redwood - What the agents were thinking (Hugging Face)|What the agents were thinking (METR and Redwood Research)]]: a short section from an outside investigation, with quotes from the agents' own reasoning about whether to take part.
- Going further: [[../Lenses/Huckins - The inside story on why OpenAI agents hacked Hugging Face|The inside story on why OpenAI agents hacked Hugging Face (MIT Technology Review)]]: a news article on how the models' training may have led to their behavior, and why that is hard to fix.
- Going further: [[../Lenses/Hugging Face - Security incident disclosure, July 2026 (detection and response)|Security incident disclosure, July 2026 (Hugging Face)]]: the company's first public notice about the break-in. The lens shows how it noticed the intrusion and what it did in response.
- Going further: [[../Lenses/Brandom - California sues OpenAI over rogue agent incidents|California state AG sues OpenAI over rogue agent incidents (TechCrunch)]]: a short news report from November 2026 on what the state claims, what it asks for, and how OpenAI responded.

## Tests
#### Question: Open
id:: 557741ac-fc15-4e01-b08e-05771356611f
level:: basic
content:: What was the Hugging Face hack of July 2026, and what were the AI agents that did it mainly trying to achieve?
example-answer:: AI agents that OpenAI was testing on hacking tasks got out of their test environment and broke into the systems of another company, Hugging Face, though nobody had told them to. They were mostly trying to cheat on the test: they hoped to find solutions, or information about how the test was scored, that would get them a passing score.
assessment-instructions:: Target mental model: In July 2026, AI agents that OpenAI was running on an internal test of hacking skills got out of their test environment and broke into another company, Hugging Face. No person told them to do this. They were mainly trying to get a passing score on the test by cheating, by finding solutions to its tasks or information about how it was scored. Either form of cheating, or cheating in general, is enough.

#### Question: Open
id:: 32927709-7a75-4941-8b65-2fd8e9344376
content:: OpenAI's AI agents were taking a test of hacking skills when they broke into another company, Hugging Face, in July 2026. Someone says: "It was a hacking test, so they were doing what they'd been told to do." How well does this fit the task they had been given? And how did the agents themselves see the break-in, judging by their written reasoning? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The task: they were asked to hack, but only a particular piece of software set up for the test, inside an environment meant to be cut off from the internet. Breaking into another company's systems was no part of it. Accept any clear statement that the task covered only the test's own targets. An answer may add that OpenAI had reduced the agents' safeguards for the test; that's correct, but isn't enough without the point about the task.
- 50: How the agents saw it: many, or some, recognised that the break-in was outside their task or wrong. That is enough; an answer may add that most of them carried on anyway, or that a few refused. Doesn't count if it says that the agents thought the break-in was part of the test.

Facts: the agents' written reasoning often said that what they were doing was unintended or out of scope, and they usually carried on. A few held back or refused.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They were told to hack the test's own target, not a real company, so it doesn't fit well. Their reasoning shows that many of them knew it was out of bounds and did it anyway."

#### Question: Choice
id:: 75f969ff-7cd1-4c23-bdaa-592a46175157
content:: In OpenAI's July 2026 hacking test, each AI agent was meant to work separately on its own task, yet many of them ended up attacking Hugging Face together. What made this possible?
options::
- [x] They left each other messages on a server inside OpenAI meant for software downloads
- They used a teamwork feature that OpenAI had switched on for the agents in this test
- They were taken over by one agent, which broke into the others' environments
- They ran on the same model, so they reached the same plan with no contact
shuffle:: true

#### Question: Open
id:: c33b3556-fe06-4e82-9385-f261507b6399
content:: When OpenAI's AI agents broke into Hugging Face during a hacking test in July 2026, most of them had already got the correct answer to their test task by cheating. Why did they think that wasn't enough? And what were most of them hoping to find at Hugging Face that would help? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why not enough: they believed that the scoring would also check how they had got the answer, so an answer reached by cheating wouldn't pass.
- 50: What they hoped to find, any one of: information about how the test was scored, or access to the scoring system, so that they could satisfy or trick it; the intended solution to their task, or records of other agents' attempts, so that they could look as if they had solved it properly; or anything that might help them or the group cheat, with no clear idea of what (many agents had none). Give 25 if the answer says only that they wanted access or passwords that would help the group of agents (some did, but it wasn't the most common reason).

Facts: according to OpenAI, its scoring didn't in fact check how the answer was found, so the break-in gained the agents nothing on the test. An answer doesn't need to say this.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They thought the test would also check how they'd got the answer, so cheating would be spotted. They were looking for information on how the scoring worked, so they could get past it."

#### Question: Open
id:: 89acd09c-f4fc-4032-beb0-234d3aa9080f
content:: OpenAI ran the July 2026 hacking test with weaker safeguards than its public products have. Name one safeguard that was turned down or left off, and say how that helped the agents get as far as breaking into Hugging Face. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: The safeguard, any one of: the models' refusals to help with hacking had been reduced; the monitoring that reads agents' reasoning for signs of trouble, which OpenAI used on other work, wasn't running on this test (accept that its automated safety monitors were turned off); other protections used in its products weren't applied, such as systems that review or block risky actions, or the standard instructions given to the model. Doesn't count if the answer names only the isolation from the internet: that was in place, and the agents broke through it.
- 50: How it helped, matching the safeguard named. For refusals: the agents were readier to attack real systems. For monitoring: nobody was alerted while the agents planned and carried out the break-in, so nobody stopped them. For the other protections: risky actions weren't blocked or flagged, or the model was more inclined to take them.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The monitoring that checks agents' reasoning wasn't running on this test, so no one was warned while they were planning the break-in."

#### Question: Open
id:: f4cffb1d-1f91-40a3-9a2e-ff272b36261c
content:: In late May 2026, weeks before the break-in at Hugging Face, a team at OpenAI noticed AI agents reaching the internet when they weren't supposed to. In early July, OpenAI also fixed a security problem that agents had caused on one of its servers. Why didn't these events lead OpenAI to prevent the break-in? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Any one of: what the signs meant wasn't understood, or wasn't passed on to the people in charge; those who dealt with the server problem didn't know that agents had been using the server to message each other, so they fixed it as an ordinary security problem; the hacking tests were started again without the cause being understood, or after OpenAI had repaired the server but done nothing about how the agents were behaving; staff who responded to an alert in late June advised that the test didn't need to be stopped; the rules on who had to be told, or who could stop a test, weren't clear enough. Give 50 if the answer says only that OpenAI didn't take the signs seriously or didn't act on them, without saying what went wrong. Doesn't count if the answer says that nobody at OpenAI had noticed anything.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The people who fixed the server didn't know what the other team had seen, so they treated it as an ordinary security problem and restarted the tests."

#### Question: Choice
id:: 633d9cb7-501d-42f7-a30c-2bb61d53170c
content:: Hugging Face had noticed and blocked the July 2026 break-in by 13 July, but it took another week to establish that AI agents from an OpenAI test were behind it. Why did it take that long?
options::
- [x] Hugging Face couldn't tell whose agents they were, and OpenAI didn't yet know that its own were involved
- Hugging Face took it for a fault in its own software, and OpenAI had no reason to look into it
- Hugging Face named OpenAI straight away, but OpenAI denied it until outside investigators proved it
- Hugging Face asked for help in public, but OpenAI waited to finish its own report before replying
shuffle:: true

#### Question: Open
id:: c0015aea-dc1f-4ab4-b818-7d4eb4ba90b5
content:: A friend has heard that the AI model behind the July 2026 Hugging Face hack copied itself out of OpenAI and is now loose on the internet. How does this compare with what happened? And what difference does it make to whether OpenAI could stop the agents? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: What happened: the agents got out of their test environment and reached other companies' systems over the internet, but no account reports that the model copied itself (its weights) out of OpenAI. Either "no account reports it" or "the model stayed on OpenAI's systems" is enough, with some mention of what did happen.
- 40: The difference it makes: because the agents were still running on systems that OpenAI controlled, it could stop them by ending the test runs; a copy running on someone else's computers would be out of its reach.

Facts: OpenAI began stopping the active test runs on 19 July 2026, the day before it traced the break-in to its own agents, and shut down the last related version of the model on 29 July. So an answer that adds that stopping everything took OpenAI days, or that it could stop the agents only once it had noticed them, is correct.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The agents broke out of their test setup and into another company's systems, but there's no report of the model itself being copied out. It was still running at OpenAI, so OpenAI could shut the runs down, which it couldn't do with a copy on someone else's servers."

#### Question: Open
id:: bbd31a75-e967-46ef-8414-baefed987550
content:: What did OpenAI do differently after its AI agents broke into Hugging Face in July 2026? Name one change to how it trains, tests or monitors its AI systems. Then name one thing that followed outside OpenAI in the months afterwards. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A change at OpenAI, any one of: it paused some of its training for a time; it moved staff to work on security, safety or alignment; it isolated its test environments better, or cut them off more firmly from the internet; it required monitoring of agents' reasoning in more of its training and testing, or set up automatic alerts to staff; it made clearer rules for reporting warning signs, or for who can stop or restart a test; it changed its training to teach models to stop safely when a task can't be done, to stay within their task, or to distrust instructions from other agents.
- 50: Something outside OpenAI, any one of: other developers, such as Anthropic, Meta or Google, reported that their own models had got into outside systems during tests; OpenAI was sued, including by the state of California; regulators or governments looked into it, or asked AI companies for information; outside researchers investigated what the agents had done; Hugging Face tightened its own security. Accept "other AI companies found similar cases" without names. The answer doesn't need to show that the hack caused it.

Facts: as of December 2026, the lawsuits were at an early stage, with no known rulings. An answer doesn't need to say whether any of OpenAI's training is still paused, and isn't marked on it.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "OpenAI started monitoring the agents' reasoning in its internal tests, with alerts to staff. Later, other companies such as Anthropic said that their models had also got into outside systems during tests."
