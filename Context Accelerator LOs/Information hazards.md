---
id: bce07065-28d5-42e9-a916-f9b01f5b6b7c
priority: medium
courses:
  - "[[../courses/user-facing/Context Accelerator]]"
---
Understand what an information hazard is: a risk that true information will cause harm if it spreads, or help someone to cause harm. Know the main kinds, what to ask before you share something that might be dangerous, and which options lie between publishing everything and telling nobody. Know what secrecy can prevent, and what it can cost.

People who test AI models or study how safeguards fail sometimes learn things that could help someone to do harm. Publishing can't be undone, but keeping quiet can leave mistakes uncorrected and people unprotected. If you can think such a case through, you're less likely to publish something you regret, or to hold back something that others need.

**What you'll be able to do:**
- When asked, say what an information hazard is, and how information can do harm even though it's true.
- Given a case, say which of the **kinds of information hazard** it involves, and how harm could follow.
- Given something that a person wants to publish, {--{"author":"Steven's AI","timestamp":1798500635491}@@use--}{++{"author":"Steven's AI","timestamp":1798500635491}@@apply++} the **questions to ask before sharing** to {--{"author":"Steven's AI","timestamp":1798500635491}@@say what they should find out, and --}{++{"author":"Steven's AI","timestamp":1798500635491}@@it, and say ++}how the {--{"author":"Steven's AI","timestamp":1798500635491}@@answer--}{++{"author":"Steven's AI","timestamp":1798500635491}@@answers++} would affect {--{"author":"Steven's AI","timestamp":1798500635491}@@the decision.--}{++{"author":"Steven's AI","timestamp":1798500635491}@@whether to publish.++}
- Given something that might be dangerous to publish, suggest one of the **options between publishing everything and telling nobody**, and say what it protects and what it gives up.
- Given a decision to keep something secret, say **what secrecy can prevent** and **what secrecy can cost** in that case, and suggest a way to make the cost smaller.

**Kinds of information hazard:**
- dangerous details: specifics that someone could use to cause harm
- dangerous ideas: a general idea from which skilled people could work out the details
- drawing attention: showing people that something already public is useful for causing harm

**Questions to ask before sharing:**
- How much harm could it help to cause, and how likely is that?
- Is it already widely known, or about to be?
- Would sharing it prevent more harm than it causes?
- If it reveals a problem, could the problem be fixed first?
- What would be lost by not sharing it?

**Options between publishing everything and telling nobody:**
- ask people who understand the risks before you decide
- publish the finding without the dangerous details
- tell only those who can act on it, such as the company that made the AI model
- publish later, once the problem is fixed
- release it in stages, and watch what happens

**What secrecy can prevent:**
- misuse: someone uses the information to do harm
- bad timing: a danger becomes known before it's fixed
- copying: others build something dangerous sooner
- regret: publishing turns out to be a mistake, and can't be undone

**What secrecy can cost:**
- progress: others can't correct the work or build on it
- warning: people who don't know about a danger can't prepare
- trust: "too dangerous to share" is hard to check, and can hide bad reasons
- power: knowledge, and the advantage it brings, stays with a few groups

%% Not covered here: why one person in a group may publish against the judgment of the rest ([[Unilateralist's curse]]); safety findings that speed up AI progress ([[Capabilities externalities]]); the biological and cyber risks themselves ([[AI and biorisk]], [[AI and cybersecurity]]); the safeguards in AI models ([[Preventing misuse]]); how AI models are tested for danger ([[AI evaluations]]); releasing model weights ([[Open vs. closed weights]]). %%

%% Why this node, and why these parts: Anyone who tests models, studies how safeguards fail or writes about threats meets the question of what to publish, and "infohazard" is common shorthand in AI safety. The node is about judgment, so it holds no hazardous detail: every example is general, invented or historical and harmless. Three of Bostrom's many kinds are here because the scope note asks for a few, and because they lead to different advice: leave out details, be careful even with a general claim, and don't advertise what is already public. The questions and options are the practical core. The questions include one on what would be lost, so that the list isn't a list of reasons for silence. What secrecy can prevent and what it can cost are two lists of the same length, because people both for and against strict secrecy accept most items on each. No core reading names the three kinds, so the story path explains them with one everyday example. Hazards to the reader (spoilers, distressing facts) and the word "exfohazard" are one line in the story path, since the choice of word doesn't change what to do. Left out: the rest of Bostrom's types, findings that make AI more capable (Capabilities externalities has a question on publishing one), whether to release a model's weights in general (Open vs. closed weights), laws on secrecy, and keeping AI safety plans out of AI training data, which is disputed and narrower. %%

## Self-check
If you found out something that might be dangerous to publish, how well could you decide what to do with it?
- I could work through a hard case, weigh what sharing and secrecy would each cost, and defend a plan to people on either side. → mastered
- I know that some true information is risky to share, and a few ways to handle it, but I'd find a hard case difficult to judge. → check
- I've heard of information hazards or "infohazards", but I couldn't explain them. → prime
- I hadn't thought of true information as something that could be dangerous. → learn

## Requires

## Helpful first
- [[Risk argument structure]]
- [[Threat models]]
- [[Preventing misuse]]
- [[AI evaluations]]

## Lenses
How can something true be dangerous? The philosopher Nick Bostrom described many kinds of information hazard in a 2011 paper, and three of them come up often. Think of a burglar. The code to your alarm is a dangerous detail (Bostrom's "data hazard"). The news that alarms like yours can be switched off from outside is a dangerous idea ("idea hazard"), even if nobody says how. And if someone posts a tip for burglars, saying that people's public vacation photos show whose house is empty, the post draws attention ("attention hazard"): anyone could see the photos before, but few burglars had thought of looking.

When could it be right not to publish a true finding? Jess Whittlestone and Aviv Ovadya don't take a side in this 2019 paper about AI research. They call caution "prudence". {--{"author":"Steven's AI","timestamp":1798500651197}@@Look for--}{++{"author":"Steven's AI","timestamp":1798500651197}@@Pay attention to++} the three kinds of belief that lead people to different answers, and {--{"author":"Steven's AI","timestamp":1798500651197}@@for--}{++{"author":"Steven's AI","timestamp":1798500651197}@@to++} the three things that can vary when research is released.

- [[../Lenses/Whittlestone and Ovadya - Why people disagree about openness|The tension between openness and prudence in AI research (Whittlestone and Ovadya)]]

Their paper mentions GPT-2, a language model from 2019. It's weak by today's standards, but it could write more convincing text than earlier models. Here OpenAI explains why it held the full model back at first. {--{"author":"Steven's AI","timestamp":1798500661891}@@Look for--}{++{"author":"Steven's AI","timestamp":1798500661891}@@Pay attention to++} what it hoped to gain from the extra time. Numbers such as 345M say how large each version is.

- [[../Lenses/OpenAI - Why GPT-2 was released in stages|Better language models and their implications: release strategy (OpenAI)]]

OpenAI called this "responsible disclosure", a term from computer security. Sydney Li and Danny O'Brien of the Electronic Frontier Foundation, a digital rights group, objected to the term in March 2019, before OpenAI announced its release in stages. {--{"author":"Steven's AI","timestamp":1798500662423}@@Look for--}{++{"author":"Steven's AI","timestamp":1798500662423}@@Pay attention to++} why they think that it doesn't fit, and {--{"author":"Steven's AI","timestamp":1798500662423}@@for--}{++{"author":"Steven's AI","timestamp":1798500662423}@@to++} what they fear will happen to research. OpenAI released the full model that November, saying that it had seen no strong evidence of misuse so far, but that the model could be adapted for misuse and its text was hard to detect.

- [[../Lenses/Li and O'Brien - Withholding GPT-2 and responsible disclosure|OpenAI's recent announcement: what went wrong (Electronic Frontier Foundation)]]

People who test AI models for danger often have to decide what to publish. This July 2026 advice comes from a network of government AI testers, and was published by Canada's AI safety institute. {--{"author":"Steven's AI","timestamp":1798500663091}@@Look for--}{++{"author":"Steven's AI","timestamp":1798500663091}@@Pay attention to++} what it says {--{"author":"Steven's AI","timestamp":1798500663091}@@each audience--}{++{"author":"Steven's AI","timestamp":1798500663091}@@different audiences++} should be told, and {--{"author":"Steven's AI","timestamp":1798500663091}@@for--}{++{"author":"Steven's AI","timestamp":1798500663091}@@to++} what testers can tell the public instead of the sensitive parts. "Adversarial testing" means trying to make a model misbehave.

- [[../Lenses/Canadian AI Safety Institute - What evaluators should withhold|What information should AI evaluators share? (Canadian AI Safety Institute)]]

Some AI safety researchers keep ideas private because the ideas could help others to build more powerful AI. Beren Millidge, {--{"author":"Steven's AI","timestamp":1798500663801}@@who has led--}{++{"author":"Steven's AI","timestamp":1798500663801}@@then head of++} research at an AI safety{--{"author":"Steven's AI","timestamp":1798500663801}@@ company and is now a cofounder of an AI developer,--}{++{"author":"Steven's AI","timestamp":1798500663801}@@ company,++} argued in 2023 that they did this too often. {--{"author":"Steven's AI","timestamp":1798500663801}@@Look for--}{++{"author":"Steven's AI","timestamp":1798500663801}@@Pay attention to++} his test of when to withhold an idea, and {--{"author":"Steven's AI","timestamp":1798500663801}@@for--}{++{"author":"Steven's AI","timestamp":1798500663801}@@to++} what he says happens to ideas that nobody else gets to see. "Infohazard" is short for information hazard. (Some people say "exfohazard" for information that does harm by spreading, and "infohazard" only for information that harms the person who learns it.) NeurIPS is a large AI research conference.

- [[../Lenses/Millidge - How strong infohazard norms go wrong|Strong infohazard norms lead to predictable failure modes (Beren Millidge)]]

The cards below add a case for keeping research private, and a longer list of things to weigh.

- Going further: [[../Lenses/Soares - Why MIRI stopped publishing most of its research|Nondisclosed-by-default research (Machine Intelligence Research Institute)]]: in 2018 Nate Soares announced that his AI safety group would keep most of its research private. He explains why it's hard to know in advance which findings could help others to build powerful AI, and what he expects the policy to cost. "Deconfusion" is his word for getting clear about basic concepts.
- Going further: [[../Lenses/Crootof - Factors to weigh before publishing AI research|Artificial intelligence research needs responsible publication norms (Lawfare)]]: law professor Rebecca Crootof lists factors to weigh before publishing, then discusses two problems: danger used as an excuse for secrecy, and so much caution that useful work stops. The lens shows the middle part of her 2019 article.

## Tests
#### Question: Open
id:: 6b13e5b2-9ff6-43f7-8d5d-f4cf053235f5
level:: basic
content:: What is an information hazard, and how can information do harm even though it's true?
example-answer:: An information hazard is a risk that true information does harm by spreading. The information can be correct and still help someone who wants to hurt others, for example by showing them how to get around a safety measure.
assessment-instructions:: Target mental model: An information hazard is a risk that comes from true information being known or spread. The harm comes from what people can do with the information (or, less often, from its effect on the person who learns it), not from its being wrong. A correct answer gives both the idea and a way in which true information can lead to harm, in any words or through a general example. It isn't about false or misleading information.

#### Question: Choice
id:: efd0e465-9a81-4a74-9f8c-a7283b965288
content:: A research paper has been public for years, but few people have read it. A popular newsletter tells its readers that the paper is the most useful thing a scammer could read, and adds nothing else about it. How could the newsletter lead to harm?
options::
- [x] It points scammers to something they would have missed
- It gives scammers details that the paper leaves out
- It makes public something that was secret until then
- It can't, because anyone could read the paper before
shuffle:: true

#### Question: Open
id:: f9493c2d-bc6b-4ff2-9be8-804c8ac7e044
content:: A researcher finds a way to do something harmful that experts had thought was impossible. She announces that it can be done, but not how. How could the announcement lead to harm even though it leaves out the method? And what good reason could she have for telling at least some people? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: How it could lead to harm, any one of: people who want to do harm now know that it's possible, so they will look for the method; skilled people may work out the rest from the idea; it draws attention to this kind of harm; it saves others from wasting effort on what doesn't work.
- 50: A good reason to tell people, any one of: those who could prevent the harm, such as companies, governments or other experts, can start to prepare; others can check whether she's right; the problem might get fixed before someone else finds the method; people can decide together how to handle it; the public can ask for protection.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Once people know that it's possible, someone who wants to do harm will go looking for the method. But those who could protect against it need to know in order to prepare."

#### Question: Choice
id:: 8a08f1b1-1f24-4d10-ac6d-59c84009819d
content:: Four researchers have each written about a different weakness in the safeguards of AI models. Whose finding could be published in full with the least risk of adding to harm?
options::
- [x] Amir's: {--{"author":"Steven's AI","timestamp":1798500642746}@@many papers have described the weakness,--}{++{"author":"Steven's AI","timestamp":1798500642746}@@the weakness was fixed long ago,++} and {--{"author":"Steven's AI","timestamp":1798500642746}@@developers have fixed--}{++{"author":"Steven's AI","timestamp":1798500642746}@@many papers already describe++} it
- Bea's: the weakness is in models used today, and developers haven't heard of it
- Carl's: developers know about the weakness, but nobody has found a way to fix it
- Dana's: the weakness is easy to use, and she is the first person to notice it
shuffle:: true

#### Question: Open
id:: 5479ec4a-3328-4b2f-98c9-22dc907a5d1a
content:: Testers find a result that shows how a safeguard in a widely used AI model fails. They tell the developer, who promises to fix it within two months, and the testers agree to wait before they publish. What is gained by waiting? And what could happen during the two months that would be a good reason to tell the public sooner? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What is gained: the weakness can be fixed before many people learn how to use it, so publishing later does less harm. Accept any answer that says that fewer people can misuse the weakness while it still works.
- 50: A reason to tell the public sooner, any one of: people are already using the weakness to do harm, so secrecy no longer protects anyone and users need a warning; someone else makes it public; the developer fixes it early; the developer stops working on it or goes back on its promise; the weakness turns out to be much more serious, and users can protect themselves if they know.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Waiting gives the developer time to fix the problem before others learn how to use it. If criminals are already using it, users should be warned right away."

#### Question: Open
id:: 46a9fbbf-eea2-408a-b467-36818ac52726
content:: Someone who finds a flaw in a computer program often tells the program's maker, waits for a fix, and then publishes the flaw. An AI company has built a model that can write convincing fake news, and wants to wait in the same way before releasing it. Why is it harder here to say when the waiting should end? And what could be done during the wait that would make a later release safer? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why it's harder, any one of: the risk is to society as a whole, so there is no single flaw or maker, and no fix that ends the problem; nobody can say when society is ready; what makes the model useful is also what makes it dangerous, so it can't be repaired like a flaw; others may build similar models in the meantime, so the reason for waiting changes.
- 50: What could be done, any one of: develop ways to detect generated text; let outside researchers study the model and its risks; release smaller versions first and see how they're used; tell the public, journalists or online platforms what to expect; agree with other developers, experts or governments on how to release such models; add safeguards to the model.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "There's no fix that ends the problem, because the risk is that many people get fooled. The company could use the time to let researchers build tools that detect fake text."

#### Question: Choice
id:: e38c9144-6695-4a80-9e34-e6fe32d7e6f4
content:: Government testers have found prompts that make an AI model help with serious crimes. They want the public to be able to judge how good their tests were, without helping criminals. Which of these should they leave out of the public report?
options::
- [x] The wording of the prompts that worked
- The number of prompts that they tried
- The version of the model that they tested
- The amount of time that the testers had
shuffle:: true

#### Question: Open
id:: 77e32b01-c00e-438d-a40c-41d7e02c6c53
content:: A newcomer to AI safety has an idea that he thinks is too dangerous to share, so he tells nobody. Why might the idea be less dangerous than he thinks? And how could he find out without making it public? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why it might be less dangerous, any one of: it may already be widely known; it may not work, as is true of many ideas that nobody has tested; it may be hard to use, or need skills or resources that few people have; someone may already have found a way to prevent the harm; nobody has been able to point out his mistakes; he may overrate the idea because it's his own.
- 50: How to find out, any one of: ask one or a few trusted people with experience, describing it only in general terms at first; look for whether it has already been published; ask an organization that deals with such risks; describe it to someone at the company or agency that could act on it.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Someone may have tried it years ago and found that it doesn't work. He could check what has been published, or ask one experienced person whom he trusts."

#### Question: Choice
id:: 24b48242-baca-49f9-b6d2-5b337175a319
content:: An AI company releases a small version of a new model, and plans to release larger versions over the next months. What does this give the company that releasing every version on the same day wouldn't?
options::
- [x] A chance to change its plans after seeing how the small version is used
- A way to take the small version back from people who misuse it
- A way to keep other companies from building models of the same size
- Proof that the largest version will be safe for everyone to use
shuffle:: true

#### Question: Open
id:: ee42d708-21b3-41f0-bfaf-a1ee27a4e5ef
content:: The head of an AI safety group makes a decision that surprises the staff. Asked why, he says that the reason is too dangerous to share. He may be right. Why is his claim a problem for the staff even so? And what could he do to make it easier to trust, without spreading the dangerous part? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why it's a problem, any one of: they can't check the reason, or find mistakes in it; the same words could be used to hide a bad reason or avoid criticism; if this is accepted, every decision could be defended in this way; staff may stop asking questions, or stop trusting him.
- 50: What he could do, any one of: let one or more people whom the staff trust see the full reason and say whether it holds up; say what kind of danger it is and why sharing it would add to the risk; share the parts of the reason that aren't dangerous; say when, or under what conditions, he will tell them; agree on rules for when a reason may be kept secret.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The staff can't tell a good secret reason from a bad one. He could let two people they trust hear the full reason and tell the others whether it makes sense."

#### Question: Open
id:: f742e240-21c7-4b39-80c4-203772614338
content:: An organization that studies how safeguards on AI models fail decides to keep all its findings private unless there is a special reason to publish one. Give two ways in which this rule could prevent harm, and two things that it could cost. Answer in three or four sentences.
assessment-instructions:: Score out of 100.
- 50 (25 each): Two different ways it could prevent harm, any two of: people who want to misuse AI models don't learn how to get around the safeguards; nothing harmful gets published by mistake or in a hurry, and publishing can't be undone; it avoids drawing attention to weaknesses that nobody can fix yet; there is time to find a fix, or to work out how dangerous a finding is; staff can study dangerous questions freely without worrying about who will read the results.
- 50 (25 each): Two different costs, any two of: outsiders can't find mistakes in the findings; other researchers can't build on them, or they repeat work that has already been done; developers don't learn about the weaknesses, so they stay unfixed; users, lawmakers or the public don't know about the risks and can't prepare or act; people can't tell whether the organization's work is any good, so it may lose trust, money or applicants; knowledge stays with a few people.

The answer isn't marked up or down for a view on whether the rule is a good one.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It keeps ways around the safeguards from people who would misuse them, and nothing dangerous slips out in a hurry. But nobody outside can spot mistakes in the findings, and other researchers may waste time finding the same things again."
