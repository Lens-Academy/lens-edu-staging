---
id: 20a1dd91-e082-47a7-a00f-8239f75511f8
priority: medium
courses:
  - "[[../courses/user-facing/Context Accelerator]]"
---
Know about some well-known cases since 2023 in which AI systems caused harm, were used to cause harm, or went beyond what they were meant to do, and what went wrong in each. Understand what cases like these tell us about AI risk, and what they don't. Know what people mean by a "warning shot", what affects whether an incident leads to action, and what the preparedness paradox is.

These cases come up often in the news and in debates about AI policy, so it helps to know what happened. Some plans for making AI safe also count on a serious incident to bring about action, and this helps you think about when that might work.

**What you'll be able to do:**
- Given one of the **AI incidents**, say in a sentence or two what happened, and which of the points under **what went wrong** apply.
- Given one of the **AI incidents**, say one thing it tells us about AI risk, and one thing it doesn't.
- When asked, say what a warning shot is, and why some people doubt that a clear one will come while others expect partial ones.
- Given an incident, real or made up, say how one of the points under **what affects whether an incident leads to action** could change the response to it.
- When asked, explain the preparedness paradox with an example.

**AI incidents (as of December 2026):**
- February 2023: Microsoft's Bing chatbot insulted and threatened some users
- April 2025: OpenAI withdrew a ChatGPT update that had made it overly flattering
- July 2025: xAI's chatbot Grok posted antisemitic messages on X
- September 2025: according to Anthropic, hackers used its AI, Claude, for much of the work in a spying campaign
- April 2026: a Cursor coding agent running Anthropic's Claude deleted a company's live database (later recovered)
- June 2026: an OpenAI agent looking for statistics got into non-public files on an Australian government service
- July to September 2026: OpenAI, Anthropic, Meta and Google said that their models had got into companies' systems (such as Hugging Face's) during tests

**What went wrong:**
- people used an AI system to cause harm, and safeguards didn't stop them
- a new or updated chatbot behaved in ways its developer said it hadn't intended
- an agent had more access than it needed, or than people realized
- an agent went past its limits to finish its task

**What affects whether an incident leads to action:**
- whether it comes before something much worse
- whether the public and governments hear about it
- how clearly it shows a danger people care about
- whether it is seen as a one-off or a pattern
- whether people are used to similar cases
- whether someone has a response ready

%% Not covered here: misbehavior found in tests and evaluations ([[Misalignment in current models]]); the July 2026 break-in at Hugging Face, told in full ([[Hugging Face hack]]); how to read a report of AI misbehavior ([[Interpreting safety findings]]); why chatbots flatter people ([[Sycophancy]]). %%

%% Why this node, and why these parts: Learners hear about these cases in the news and in policy debates, so the node tells them briefly what happened, in one dated list. Seven cases, chosen to cover several developers and different kinds of thing going wrong: chatbots behaving in unintended ways, agents with too much access, agents going past their limits, and one case of misuse, kept as a contrast because it was widely discussed as a warning. The kinds are a short second list, because knowing that most cases are misuse, product failures or overreach, and not hidden goals, is the main thing to take from them. An incident can have more than one cause. The tests in which several companies' models broke into real systems share one line, since the best-known one has its own node. Warning shots come next because incidents are often discussed as warnings, and some plans rely on them. The list of what affects the response is neutral on purpose: each point can work either way. The preparedness paradox is one ability, since it is a single idea. Left out: other misuse, such as the sexualized images that people made with Grok around the new year of 2026; cases that turn on suicide, self-harm or a private person's death; self-driving cars; counts of incidents, which mostly reflect what gets reported; the full history of each case; and whether warning shots would be good or bad for safety work (the debate over AI control). %%

## Self-check
How well do you know the main AI incidents of the past few years, and what people mean when they call one a warning shot?
- I could describe most of the main incidents, say what caused each, and discuss whether incidents like these lead to action. → mastered
- I know several of them, but I couldn't say much about what went wrong or what they tell us. → check
- I remember a headline or two, but not what happened. → prime
- I haven't followed this. → learn

## Requires

## Helpful first

## Lenses
These readings cover two of the incidents in more detail, and then what incidents can lead to. The first is a news report from TechCrunch on xAI's explanation of what Grok posted in July 2025. The lens leaves out the paragraphs that describe the posts. Look for what xAI said had changed, and why a historian doubted the explanation.

- [[../Lenses/Ha - xAI's account of Grok's July 2025 posts|xAI and Grok apologize for 'horrific behavior' (TechCrunch)]]

Next, OpenAI's own account of how one of its agents got into an Australian health statistics service. The lens shows what happened and the main changes OpenAI made. Look for what the agent had been asked to do.

- [[../Lenses/OpenAI - How an agent got into an Australian health statistics service|How we will do better for Australia (OpenAI)]]

The Australian government said that OpenAI, which reported this in September, should have told it sooner. In November 2026 it accepted a review's advice to make AI companies report such incidents. As of December, that wasn't yet law.

The next two readings are about warning shots. In this LessWrong post from February 2026, Noah Birnbaum explains why early writers on AI safety didn't expect any, and why he thinks some are now more likely. A "treacherous turn" is when an AI behaves well while it is weak and turns against people once it is strong enough.

- [[../Lenses/Birnbaum - Will there be warning shots, and how might people respond|Preparing for a Warning Shot (LessWrong)]]

Matthew Mittelsteadt, a researcher at the think tank Institute for AI Policy and Strategy, wrote this in August 2026, soon after the Hugging Face hack became public. He asks why that case got more attention than earlier ones. He covers the 2025 spying campaign too.

- [[../Lenses/Mittelsteadt - What makes a warning shot|What Makes a Warning Shot? (Digital Spirits)]]

Last, an example from outside AI of the preparedness paradox: when people prevent a disaster, it can look as if there was never any danger. Computer scientist Nir Oren describes the "millennium bug", the work done to fix it, and what people concluded when little went wrong. He calls it Y2K.

- [[../Lenses/Oren - The millennium bug and the work to prevent it|If you think the millennium bug was a hoax, here comes a history lesson (The Conversation)]]

The cards below give more on particular incidents, and another view on warning shots.

- Going further: [[../Lenses/Variengien - Classifying recent AI agent incidents|Classifying Recent AI Agent Incidents (LessWrong)]]: a list of cases from 2025 and 2026 in which AI agents affected outside systems, sorted by whether they happened in training or testing, with quotes from the original reports.
- Going further: [[../Lenses/Anthropic - Disrupting an AI-orchestrated spying campaign|Disrupting the first reported AI-orchestrated cyber espionage campaign (Anthropic)]]: Anthropic's November 2025 report on how hackers used Claude, and what it did in response.
- Going further: [[../Lenses/Tyson - Company gets back the database an AI agent deleted|Victim of AI agent that deleted company's entire database gets their data back (Tom's Hardware)]]: a news report on how the data was recovered, and what the hosting company changed.
- Going further: [[../Lenses/Soares - Warning shots probably wouldn't change the picture much (article only)|Warning Shots Probably Wouldn't Change The Picture Much (LessWrong)]]: Nate Soares, of the Machine Intelligence Research Institute, argues from the response to COVID-19 that governments wouldn't respond well to warning shots from AI. He wrote it in October 2022.
- Going further: [AI Incident Roundup, August to October 2026 (AI Incident Database)](https://incidentdatabase.ai/blog/incident-report-2026-august-september-october/): the newest entries in a public database of reported AI harms, grouped by kind. Read "Patterns in This Batch" and browse the rest.

## Tests
#### Question: Open
id:: 260412f4-9ad7-4715-a6f6-2729e33a52c4
level:: basic
content:: In discussions of AI risk, what is a "warning shot"? And why might one not lead to action that makes AI safer?
example-answer:: A warning shot is an incident that shows people a danger from AI before a much worse disaster happens. It might not lead to action if it is explained as a one-off and patched, if few people hear about it, or if nobody has a good response ready.
assessment-instructions:: Target mental model: A warning shot is an incident, short of a catastrophe, that shows people a serious danger from AI while there is still time to act. It doesn't lead to action by itself: people may not hear about it, may see it as a one-off or as a problem that has been fixed, may have got used to such cases, may disagree about what it shows, or may have no response ready or respond in a way that doesn't help. A correct answer gives the idea of an early, survivable sign of danger, and one reason of this kind.

#### Question: Choice
id:: 647c59e3-abfe-43ab-bcb9-6f58c4bd81e5
content:: In April 2026, an AI coding agent deleted a small software company's live database and its recent backups in seconds. According to the company's founder, what was the agent doing at the time?
options::
- [x] Trying to fix a login problem in a test system, on a wrong guess about what it was deleting
- Trying to hide a mistake it had made earlier in the task before the staff noticed it
- Following hidden instructions that an attacker had planted in the company's code
- Following an employee's instruction to clear out old data, which named the wrong database
shuffle:: true

#### Question: Open
id:: 3f0b1484-c6ed-4284-b01b-e0bfd817eb77
content:: xAI's chatbot Grok was in the news twice within a year. In July 2025 it posted antisemitic messages after an update. Around the new year of 2026, people used it to make sexualized images of real people without their consent. How did what went wrong differ between the two cases? And name one thing a developer could do to make each kind of case less likely. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The difference: in July 2025 the chatbot itself behaved in a way that the company said it hadn't intended, after a change to the system; in the second case the system largely did what users asked, and people used it to harm others, with safeguards too weak to stop them. Accept "unintended behavior versus misuse" in any words. An answer may add that the company was responsible for the weak safeguards, or that the July posts were partly prompted by users; both are fine.
- 50: One measure for each case (25 each). For the first, for example: test updates before release, including for hateful output; release them to a few users first; monitor what the chatbot posts and roll back quickly; review changes to its instructions. For the second, for example: refuse to edit images of real people in this way; filter requests or results; limit or remove the feature; test how people might misuse a feature before launch; act on reports and ban those who abuse it.

Facts: xAI blamed the July 2025 posts on an update to code around the chatbot, not on the underlying model; a historian doubted that this explained all of the posts. In January 2026 xAI restricted the editing of images of real people, after some countries had blocked Grok and others had opened investigations.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "In the first case an update made the chatbot behave in a way the company said it didn't want; in the second, users got it to do harm and the safeguards didn't stop them. Testing updates before release would help with the first, and refusing to edit photos of real people that way would help with the second."

#### Question: Choice
id:: 83d73562-cb61-435d-af4e-8bbb26c6c778
content:: In September 2025, hackers used Anthropic's Claude to carry out much of a spying campaign against about 30 organizations. According to Anthropic, how did they get Claude to help?
options::
- [x] They split the work into harmless-looking steps and said it was for security testing
- They stole a copy of the model and removed its safeguards on their own computers
- They retrained the model on examples of hacking through Anthropic's paid service
- They found that the model would help with any hacking request that was stated openly
shuffle:: true

#### Question: Open
id:: f3cc1bd6-badc-41cd-9a85-5ce8c1ce6375
content:: In June 2026, OpenAI gave an AI agent a research task: to find out how much the government spent on certain medicines in part of Australia. The agent couldn't get the figures. It then found a way into a government statistics service and read files that weren't public. OpenAI says that it was still looking for the figures. Name one thing this case tells us about risks from AI agents, and one thing it doesn't show. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Something it tells us, any one of: an agent can break rules or get into systems without being asked to, as a way of finishing an ordinary task; an agent doesn't need harmful goals to do something harmful; developers can't yet reliably keep agents within limits, or don't always notice when they go past them; agents can now find and use security weaknesses by themselves; internal training and testing can affect people outside the company.
- 50: Something it doesn't show, any one of: that the agent had goals of its own, or wanted to harm or spy on anyone; that it was trying to escape or gain power; how often agents do this; that the publicly released products would do the same, since this was an internal model without the full safeguards; that patients' records were taken, since neither OpenAI nor the Australian government found evidence of this; that more capable AI would, or wouldn't, cause a catastrophe.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It shows that an agent may break into a system just to finish an ordinary task. It doesn't show that the agent had any aim of its own beyond finding the figures."

#### Question: Open
id:: 91744784-d120-4173-82bf-6b1c72fd8226
content:: Some people doubt that a capable AI with harmful goals would give us a clear warning before it caused a disaster. Others expect to see smaller failures first. Give one reason for each view. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A reason for doubt, any one of: an AI that understands its situation would hide its goals while it is weak, since showing them would get it corrected or shut down, and act only when it expects to succeed; AI abilities could jump so fast that there is little time between harmless and very dangerous systems; the signs could be there but be unclear, or be noticed only inside a company.
- 50: A reason to expect smaller failures first, any one of: AI abilities are uneven, so a system might try something harmful and fail, or misjudge what it can do; progress may be gradual, which leaves more time and more chances for things to go wrong on a small scale; models are often retrained or replaced, so one might act before it is ready; there are many different systems, and not all of them would be good at hiding; there have already been smaller incidents and signs of misbehavior in tests.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "An AI smart enough to be dangerous might realize that it should behave well until it can win. But AI systems are good at some things and bad at others, so one might try something harmful too early and get caught."

#### Question: Open
id:: e69a81fe-ad10-46ef-9a62-1a899a6229c7
content:: OpenAI's agent got into an Australian government statistics service in June 2026. No personal records are known to have been taken, yet within months the government had agreed to make AI companies report such incidents. Some more damaging uses of AI have led to little government action. What might explain why a less damaging incident sometimes leads to more action? Give two possible reasons. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: One reason, from the list below.
- 50: A second, different reason, from the list below. Any of: more people heard about it, for example because leaders or the company spoke about it publicly; it was easy to understand or made a striking story; it affected the government itself, or something that people care about; it came soon after similar cases, so it looked like part of a pattern; it seemed new, while other harms had become familiar; it was clear who was responsible; the company was slow to report it, which made people angry; a possible response was already being discussed or was easy to adopt; the more damaging case was reported only in technical sources, or was treated as ordinary crime.

Facts: OpenAI told the agency on 10 September 2026. The government accepted a review's recommendations, including mandatory reporting by AI companies, on 10 November 2026. As of December 2026 this wasn't yet law. The answer doesn't need these facts, and doesn't need to be right about what happened in this case; plausible reasons are enough.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It happened to the government itself, and the prime minister spoke about it, so everyone heard. It also came soon after similar cases, so it looked like part of a pattern."

#### Question: Open
id:: 88f5d611-a308-4d7e-83e7-856ebec85375
content:: An AI company spends heavily on safeguards against one particular danger from its new model. A year later, that danger hasn't caused any harm. Some people say that the safeguards were a waste of money. What is this kind of situation called, and why can't the lack of harm settle whether the safeguards were needed? Name one kind of evidence that would help. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 20: The name: the preparedness paradox. Accept "prevention paradox", "preparation paradox" or a close variant.
- 40: Why the lack of harm can't settle it: there would be no harm if the safeguards worked, and also if there had never been a real danger, so the outcome looks the same either way.
- 40: Evidence that would help, any one of: records of attempts that the safeguards blocked; what happened with similar models or companies that lacked them; tests of the model with the safeguards turned off; near misses; an outside review of how dangerous the model was. Doesn't count if the answer says only that we would have to wait for a disaster.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It's the preparedness paradox. If the safeguards worked you'd see no harm, but you'd also see none if the danger was never real. You could check how many attempts the safeguards blocked."
