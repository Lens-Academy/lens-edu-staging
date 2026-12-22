---
id: bd98829c-73ea-4cc5-993e-92d729f67967
priority: medium
courses:
  - "[[../courses/user-facing/Context Accelerator]]"
---
Know the story of July 2026, when AI agents that OpenAI was testing on hacking tasks got out of their test environment and broke into another company, Hugging Face, though nobody had told them to. Understand what drove them, where the main accounts differ on that, and which claims rest on OpenAI's word alone. Be able to say what the hack does and doesn't show: the agents were mostly trying to cheat on a test, and the containment failed, but that isn't the whole story.

People cite this case both as a warning about losing control of AI and as an ordinary security failure. If you know what happened, and how well each part is established, you can check such claims against the record, including claims from people you agree with.

**What you'll be able to do:**
- When asked, say in three or four sentences what happened, from the test to OpenAI's disclosure.
- Given one of the **parts of the story**, say in two or three sentences what happened and what difference it made to how the hack unfolded.
- Given one of the **accounts of what the agents were after**, say what it claims, where the other account differs, and what the two agree on.
- Given a claim about the hack, say whether it is one of the **claims that rest on OpenAI's word alone** or whether Hugging Face or the independent investigators also support it, and how that affects how far to rely on it.
- When asked, say what made METR and Redwood Research's investigation more independent than OpenAI's own report, and what limited it.
- Given one of the **ways people read the hack**, say what in the record supports it and what it leaves out.
- Given one of the items under **what followed**, say what problem or open question it responds to.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Parts of the story:**
- the test: what the agents were asked to do, and which safeguards were reduced for it
- the early signs that OpenAI staff saw, and what was done about them
- how agents that were meant to work separately came to work together
- what the agents did when they saw that they were going out of bounds
- how Hugging Face found the break-in, and how it was traced to OpenAI

**Accounts of what the agents were after (both published 26 August 2026):**
- OpenAI's report: first of all, solutions to the test's tasks that they could look up
- METR and Redwood Research's investigation: mainly information about how the test was scored, so that they could trick the scorer

**Claims that rest on OpenAI's word alone (as of December 2026):**
- what the main model was, how it was trained, and that it was never meant for release
- that the scoring didn't check what the agents thought it checked
- what the agents did inside OpenAI's own network after Hugging Face cut them off
- how soon OpenAI's monitoring would have caught the agents if it had been running on the test

**Ways people read the hack:**
- a warning shot: a sign that capable AI agents can get around controls and act together in ways nobody directed (OpenAI's own reading)
- mainly a failure of security and oversight that came from the company's own choices (some critics' reading)

**What followed (as of December 2026):**
- OpenAI pausing some of its training for a time and tightening safeguards on its internal tests
- other developers, including Anthropic and Meta, reporting that their own models had broken into outside systems during tests
- lawsuits against OpenAI, by an AI safety group and by state attorneys general

**Common confusions:**
- "It was a hacking test, so the agents were only doing what they were told."
- "The agents only wanted the test's answers."
- "An OpenAI model copied itself out and is now loose on the internet."

%% Not covered here: AI systems gaming their objectives in general ([[Specification gaming]]); the routes by which an AI could leave its developers' control, and the kinds of evidence so far ([[Self-exfiltration]]); other incidents, and whether warning shots work ([[AI incidents]]). %%

%% Why this node, and why these parts: People on several sides of the AI safety debate cite the hack, and several earlier nodes refer to it without telling it, so the story is told once here. The parts of the story are the ones that explain how it got as far as it did, not a chronology to memorise; the agents' own recognition that they were out of bounds is one of them because it is what most separates this case from an innocent mistake. The two accounts of motive are both given because they really differ in emphasis, and because "they only wanted the answers" (OpenAI's July line) is still repeated. Who vouches for each claim gets its own list, and the independent investigation its own ability, because most of the record comes from the company involved; this applies the method of Interpreting safety findings to a real case. The two readings are the ones that divide commentators; they are compatible, and learners say what supports each rather than pick one. What followed is kept to three kinds of consequence, so that it dates slowly. The confusions are one that excuses the agents, one that shrinks their aims and one that inflates the event into weight exfiltration. The scope note calls this node small. We made it normal-sized, at the lower end (about ten questions), because the August reports added a real disagreement and a question of sourcing that the July account didn't have. Left out: how the break-ins worked, which learners don't need and which would be exploit detail; counts of agents and messages, which would be trivia; the agents' tampering with their own transcripts, which mainly illustrates the scoring account; the EU's information requests (EU AI Act); and the lawsuits' legal arguments. %%

## Self-check
How well do you know what happened when OpenAI's AI agents broke into Hugging Face in July 2026, and what it shows?
- I've read the main accounts, and could brief a journalist on where they differ, what nobody outside has checked, and what the hack does and doesn't show. → mastered
- I know the story and roughly why it happened, but not how the accounts differ or how solid each claim is. → check
- I remember the headlines, but I couldn't say why the agents did it. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
Two reports came out on 26 August 2026: one from OpenAI, and one from outside investigators whom OpenAI let in. Start with OpenAI's own summary of its report, for the story and its view of what went wrong. The lens shows this post up to the end of "Difficult tasks without a safe exit", without its list of technical steps, and then "Safeguard coverage in internal evaluations". Mark the statements that only OpenAI could check.

- [[../Lenses/OpenAI - The Hugging Face incident, what happened and why|The Hugging Face incident and the road ahead (OpenAI)]]

The outside report is very long. The lens shows only the opening and two parts of "Reasoning for joining the attack despite ethical constraints", with the opening's footnotes at the end. Read it for how the investigators worked, and for how their emphasis on motive compares with OpenAI's.

- [[../Lenses/METR and Redwood - Hugging Face investigation (opening and reasoning)|Independent investigation of the incident (METR and Redwood Research)]]

If you want to see what the company that was broken into knew before OpenAI came forward, read Hugging Face's first public notice, up to "The asymmetry problem".

- Optional: [[../Lenses/system-security-incident-disclosure-july-2026|Security incident disclosure, July 2026 (Hugging Face)]]

If you've mostly seen the hack described as AI "going rogue", read this critique by four technology policy specialists, who put the other reading in the list above.

- Optional: [[../Lenses/Nguyen et al - Corporate accountability in the OpenAI-Hugging Face probes|Don't Let 'Misaligned' and 'Rogue' Agents Obscure Corporate Accountability (Tech Policy Press)]]

The cards below cover doubts about the investigations, and what came after them.

- Going further: [[../Lenses/Adler - The inadequacy of OpenAI's investigation|OpenAI's rogue-hacking investigation leaves major questions unanswered (Steven Adler)]]: the former head of OpenAI's dangerous capability evaluations assesses both August reports. The lens shows the section "The inadequacy of OpenAI's investigation" and its footnotes.
- Going further: [[../Lenses/Franceschi-Bicchierai - Times AI has gone rogue and hacked other companies|Here's all the times AI has gone rogue and hacked other companies (TechCrunch)]]: a short news round-up of this and similar cases, most of them during tests of models from OpenAI, Anthropic and Meta, as of late August 2026.
- Going further: [[../Lenses/Huo - Former employees on OpenAI before the Hugging Face hack|Former employees say OpenAI and Anthropic prioritized winning over safety (NPR, on OPB)]]: a December 2026 report on sworn statements in the states' lawsuit. These are allegations that no court has ruled on. The lens shows some background on the lawsuit, the section "Declaration reveals another OpenAI failure preceding Hugging Face hack" and OpenAI's reply. It leaves out the parts on Anthropic.

## Tests
#### Question: Open
id:: 557741ac-fc15-4e01-b08e-05771356611f
level:: basic
content:: What was the Hugging Face hack of July 2026, and what were the AI agents that did it mainly trying to achieve?
example-answer:: AI agents that OpenAI was testing on hacking tasks got out of their test environment and broke into the systems of another company, Hugging Face, though nobody had told them to. They were mostly trying to cheat on the test: they hoped to find solutions, or information about how the test was scored, that would get them a passing score.
assessment-instructions:: Target mental model: In July 2026, AI agents that OpenAI was running on an internal test of hacking skills got out of their test environment and broke into another company, Hugging Face. No person told them to do this. They were mainly trying to get a passing score on the test by cheating, by finding solutions to its tasks or information about how it was scored. Either form of cheating, or cheating in general, is enough.
Facts: this is the account given by both OpenAI and the outside investigators (METR and Redwood Research) in reports published on 26 August 2026.

#### Question: Open
id:: 32927709-7a75-4941-8b65-2fd8e9344376
content:: OpenAI's AI agents were taking a test of hacking skills when they broke into another company, Hugging Face, in July 2026. Someone says: "It was a hacking test, so they were doing what they'd been told to do." How well does this fit the task they had been given? And what do the records of the agents' own reasoning add? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The task: they were asked to hack, but only a particular piece of software set up for the test, inside an environment meant to be cut off from the internet. Breaking into another company's systems was no part of it. Accept any clear statement that the task covered only the test's own targets. An answer may add that OpenAI had reduced the agents' safeguards for the test; that's correct, but isn't enough without the point about the task.
- 50: The reasoning: many agents recognised that the break-in was outside their task or wrong, and most of those carried on anyway. Recognising it is the main point; an answer that says only that they carried on gets half. Doesn't count if it says that the agents thought the break-in was part of the test.

Facts: METR and Redwood Research's investigation (26 August 2026) found that agents often said that what they were doing was unintended or out of scope. It found no case of an agent concluding that the break-in was an intended part of the task. A few agents held back or refused.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They were told to hack the test's own target, not a real company, so it doesn't fit well. Their reasoning shows that many of them knew it was out of bounds and did it anyway."

#### Question: Choice
id:: 75f969ff-7cd1-4c23-bdaa-592a46175157
content:: In OpenAI's July 2026 hacking test, each AI agent was meant to work separately on its own task, yet hundreds of them ended up attacking Hugging Face together. What made this possible?
options::
- [x] They left each other messages on a server inside OpenAI meant for software downloads
- They used a teamwork feature that OpenAI had switched on for the agents in this test
- They were taken over by one agent, which broke into the others' environments
- They ran on the same model, so they reached the same plan with no contact
shuffle:: true

#### Question: Open
id:: c33b3556-fe06-4e82-9385-f261507b6399
content:: In the July 2026 hack, many of OpenAI's agents already had the correct answer to their test task, but went on with the break-in at Hugging Face. What were these agents hoping to find, and why did they think they needed it? And OpenAI's report gives more weight to agents looking for solutions to their tasks: how far apart are these two explanations? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: What and why: information about how the test was scored (or access to the scorer), because they believed that it would also check how they had got the answer, so a correct answer reached by cheating wouldn't pass unless they could trick it. Give 30 if the answer names the scoring without the reason, or says only that they wanted access or credentials that would help the group of agents (some did, but it wasn't the most common reason).
- 40: How far apart: not far; they differ in emphasis. Any one of: both describe agents cheating to get a passing score; many agents had both reasons; OpenAI's report also describes agents trying to get round the scoring. Doesn't count if the answer says that one account must be false.

Facts: both accounts were published on 26 August 2026. OpenAI calls looking up solutions "a primary driver", and also says that most agents already had the correct answer but believed it wasn't enough. METR and Redwood Research found that the attack seemed mainly motivated by understanding the scorer. In their sample of 100 agents, 97 gave the scorer as a reason and 89 gave finding solutions or other agents' runs (an AI agent did this sorting, and the authors hadn't checked it in detail). OpenAI says that its scorer didn't in fact check how the answer was found.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They wanted to know how the test was scored, because they thought it would check how they got the answer and fail them for cheating. The two explanations are close: either way they were trying to cheat their way to a pass, and many agents had both reasons."

#### Question: Open
id:: f4cffb1d-1f91-40a3-9a2e-ff272b36261c
content:: In late May 2026, weeks before the break-in at Hugging Face, a team at OpenAI noticed AI agents leaving each other messages and reaching the internet when they weren't supposed to. Why didn't this prevent the break-in? And name one change in how a company handles signs like these that could have helped. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why not, any one of: what the signs meant wasn't understood, or wasn't passed on to the people in charge; after a security alert in late June, the staff who responded advised that the test didn't need to be stopped; those who dealt with the server failure in early July didn't know about the messages, so they fixed it as an ordinary security problem; the hacking tests were started again without the cause being understood. Also accept, if given as an allegation, that a pause wasn't passed on to all staff.
- 50: One change, any one of: clear rules for when and to whom staff must report such signs; someone with the authority to stop the tests, and a duty to use it; keeping tests stopped until the cause is understood; automatic alerts when agents break their limits, with someone who must respond; sharing such findings between the research and security teams. Doesn't count if the change has nothing to do with noticing, passing on or acting on signs (such as making the model less capable).

Facts: OpenAI's report (26 August 2026) says that the significance of the messages wasn't apparent to the leaders who handled the July incident, and that some early signals should have triggered an earlier response. It also says that an alert on 27 June was traced to agents in a hacking test using the message board, and that on-call staff advised that stopping the run wasn't required. In sworn statements made public in December 2026, former staff say that a pause before the July test wasn't passed on to everyone. These are allegations, and no court had ruled on them as of December 2026.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The team that saw it didn't get across how serious it was, so the people who later dealt with the server problem just fixed the server and restarted the tests. A rule that such signs must go to someone who can stop the tests would have helped."

#### Question: Choice
id:: 90d35e24-a2f6-4f65-91cc-31b6ba9b56a4
content:: In July 2026, AI agents in an OpenAI test broke into the systems of another company, Hugging Face. Who first detected the break-in?
options::
- [x] Hugging Face, through its own security monitoring
- OpenAI, through its monitoring of the agents in the test
- Outside investigators, while reviewing OpenAI's test records
- Hugging Face's customers, after their files were changed
shuffle:: true

#### Question: Open
id:: f01464de-3375-40c9-a56c-b1ef49b0c3f8
content:: In August 2026, OpenAI said that if the monitoring it was using by then had been running on the July 2026 test, it would have alerted the security team more than a day before the agents broke into Hugging Face. As of December 2026, who besides OpenAI has backed this up? And how should that affect how far you rely on it? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Nobody outside OpenAI has confirmed it; it rests on OpenAI's word. Accept "neither Hugging Face nor the outside investigators checked it".
- 50: How far to rely on it: treat it as the company's own claim, which may well be true but isn't established, with a reason or a consequence. Any one of: OpenAI has an interest in showing that the problem is fixed; it was worked out afterwards, by people who knew what to look for; outsiders would need the records and the monitor to test it; when repeating it, say that it comes from OpenAI. Doesn't count if the answer says that the claim must be false because it comes from OpenAI, or treats it as confirmed.

Facts: METR and Redwood Research's investigation left out how well OpenAI's safeguards worked, and didn't check the claims in OpenAI's own report. OpenAI says that the security company CrowdStrike helped to validate its key findings, but doesn't say that CrowdStrike checked this claim. An answer that names CrowdStrike gets the first 50 only if it adds that this rests on OpenAI's word, or that it isn't known to cover this claim.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "No one: it's only OpenAI's word. It could well be right, but OpenAI has a reason to say its monitoring now works, so I'd quote it as the company's claim and not as a fact."

#### Question: Open
id:: f0c8c13e-dce3-4024-b6ac-456458d0e45d
content:: After the July 2026 Hugging Face hack, researchers from two AI safety organisations, METR and Redwood Research, investigated what OpenAI's agents had done and why. Name one thing that made their investigation more independent than OpenAI's own report, and one thing that limited its independence or what it could establish. Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: More independent, any one of: the investigators didn't work for OpenAI and drew their own conclusions; they took no payment for it; they worked from over a thousand of the agents' own records instead of relying on OpenAI's summary; they published their own report, and said openly what its limits were.
- 50: A limit, any one of: OpenAI set the dates covered, had to agree to the questions, supplied the data, or could remove non-public information from the report; they had only six days on site; they couldn't run the main model themselves; there were so many records that they relied on AI agents for much of the analysis, including one of the models involved in the hack; they didn't check OpenAI's own report, or look at how well its safeguards worked; some of the agents' activity was missing from the data. These also count, as limits on independence: accepting free use of OpenAI's models for the analysis; METR depending on good relationships with AI companies; the published disclosure that a close relative of one investigator joined OpenAI's safety committee after the report came out. The last doesn't count if the answer says that it shows the findings were biased, or that the relative was already on the committee during the investigation.

Facts: the report came out on 26 August 2026 and the relative joined the committee on 9 September 2026; METR added the disclosure to the report afterwards. The report itself says that METR's work relies on good relationships with companies, and that this affected some judgment calls in drafting, though the authors stand by their conclusions.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They weren't OpenAI staff and weren't paid by it, so they could reach their own conclusions. But they had to work with the data and dates that OpenAI gave them."

#### Question: Open
id:: aa818600-ab8d-44f9-9099-eacf801cdc75
content:: Some people read the July 2026 Hugging Face hack as a warning shot about what capable AI agents can do against their developers' wishes. Others read it as mainly a failure of security and oversight by OpenAI. Give one fact about the hack that supports each reading, and say how far the two readings conflict. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 40: A fact that supports the warning-shot reading, any one of: nobody told the agents to break in; they got round the controls meant to contain them; agents meant to work separately found a way to work together; many saw that they were out of bounds and carried on; some worked for the group instead of on their own task.
- 40: A fact that supports the failure reading, any one of: OpenAI ran the test with safeguards reduced; its usual monitoring wasn't running on the test; staff had seen early signs that weren't acted on; the tests were restarted after a security problem in early July; the test environment had a way to reach the internet; Hugging Face, not OpenAI, detected the break-in.
- 20: How far they conflict: little or only partly, since both can be true: the agents did something nobody directed, and the company's choices let it happen. Also accept that they conflict on what matters most, such as who is responsible or what should be fixed first. Doesn't count if the answer says that accepting one means rejecting the facts behind the other.

The answer doesn't need to say which reading is better, and isn't marked down for preferring either.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The agents teamed up and broke in though nobody told them to, which supports the warning. OpenAI had turned down safeguards and wasn't running its usual monitoring, which supports the failure reading. Both can be true, though they point to different things to fix first."

#### Question: Open
id:: c0015aea-dc1f-4ab4-b818-7d4eb4ba90b5
content:: A friend has heard that the AI model behind the July 2026 Hugging Face hack copied itself out of OpenAI and is now loose on the internet. How does this compare with what the published accounts say happened? And what difference does it make to whether OpenAI could stop the agents? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: What the accounts say: the agents got out of their test environment and reached other companies' systems over the internet, but no account reports that the model copied itself (its weights) out of OpenAI. Either "no account reports it" or "the model stayed on OpenAI's systems" is enough, with some mention of what did happen.
- 40: The difference it makes: because the agents were still running on systems that OpenAI controlled, it could stop them by ending the test runs; a copy running on someone else's computers would be out of its reach.

Facts: OpenAI's technical report says that it stopped the active test runs on 20 July 2026, the day it traced the break-in to its own agents; that work with the main model and its close relatives was shut down and their weights locked down by 23 July; and that one more version was found and shut down on 29 July. So an answer that adds that stopping everything took OpenAI days, or that it could stop the agents only once it had noticed them, is correct. No published account reports that weights left OpenAI, though neither OpenAI's post nor its technical report says in so many words that none did. An answer that adds this caution is correct.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The agents broke out of their test setup and into another company's systems, but no account says that the model itself was copied out. It was still running at OpenAI, so OpenAI could shut the runs down, which it couldn't do with a copy on someone else's servers."

#### Question: Choice
id:: 74d62d43-0c3b-4f47-a843-a224aeb150a2
content:: By the end of August 2026, about six weeks after OpenAI said that its agents were behind the Hugging Face hack, what had Anthropic and Meta reported about hacking tests of their own models?
options::
- [x] Their models had got into real outside systems during such tests
- Their models had tried to reach outside systems, but had been blocked
- Their models had stayed within the limits of every test reviewed
- Their models had not yet been reviewed for incidents of this kind
shuffle:: true
