---
id: 4b395221-bfc8-4607-a33f-5cc1577fb0fb
priority: high
courses:
  - "[[../courses/user-facing/Context Accelerator]]"
---
Know how AI is changing cybersecurity. It helps attackers find weak points in computer systems and use them, with less skill, time and money than before. It also helps defenders find and fix the same weak points. Understand why people disagree about which side will gain more, and why the answer may differ from one kind of system to another. Know what tests and reports had shown about the AI models of December 2026.

Banks, hospitals and power grids run on software, and nearly all software has flaws. News about AI and hacking is often alarming, and some people dismiss it as hype. Knowing the basics makes it easier to judge what a new test result or attack means, and which kinds of work could lower the risk.

**What you'll be able to do:**
- Given one of the **ways AI helps attackers** or the **ways AI helps defenders**, say in a sentence or two what it changes.
- When asked, give one reason to expect attackers to gain more from AI, and one reason to expect defenders to.
- Given a kind of computer system, say whether AI is likely to make it safer or less safe, and why.
- Given one of the **findings about AI models up to December 2026**, or a similar test result, say what it suggests and what it leaves open.
- Given a description of an attack, say whether people directed it or an AI system started it on its own.
- Given one of the **kinds of work**, say in a sentence or two how it could reduce the risk.

**Ways AI helps attackers:**
- skill: people with little training can try attacks that used to need experts
- speed and scale: skilled attackers can work faster, against more targets
- finding flaws: AI finds weak points in software that people had missed
- new weak points: AI agents can be misled by instructions hidden in what they read (prompt injection)

**Ways AI helps defenders:**
- finding and fixing flaws in their own software before attackers find them
- writing new software with fewer flaws
- sorting through large amounts of data for signs of an attack

**Findings about AI models up to December 2026:**
- Mozilla, using Anthropic's model: AI found hundreds of flaws in its well-tested web browser (April 2026)
- Google's security researchers: attackers mostly use AI to speed up familiar kinds of attack (November 2026)
- UK AI Security Institute: AI broke into a well-secured practice network that nobody was watching (December 2026)
- US security agencies: AI has found weaknesses in some encryption, but isn't yet an immediate, widespread threat to it (December 2026)

**Kinds of work:**
- testing: measuring what new models can do before they're released
- defense: building tools and services that find and fix flaws
- security at AI companies: protecting their models, and keeping AI agents within limits
- policy: rules, funding and help for organizations that can't protect themselves

%% Not covered here: the July 2026 break-in by OpenAI's agents ([[Hugging Face hack]]); protecting AI models from theft ([[Securing model weights]]); an AI getting out of its developer's control ([[Self-exfiltration]]); safeguards in models ([[Preventing misuse]]); whether a technology favors attack or defense, in general ([[Differential technological development]]); the habit of asking how things could fail ([[Security mindset]]). %%

%% Why this node, and why these parts: Hacking is the danger from AI that is most in the news, and several earlier nodes name it and leave the explanation to this one. The two lists of what AI changes stand side by side because the same abilities serve both sides, and learners need that to follow the disagreement. The reasons for expecting attackers or defenders to gain more aren't a list: they come from the readings, one by someone on each side, and a list would give the answers away. Judging by kind of system is there because it explains much of the disagreement: systems that can be updated quickly are better placed than systems that can't. The evidence list has the same name and form as in the other risk-area nodes: who found something, what, and when. Two of its items temper the news. People-directed attacks and attacks that an AI starts get one ability, because the response differs and learners mix them up; what a misaligned AI would want is left to earlier nodes. Prompt injection is one item. The kinds of work close the node, as the scope note asks, without organizations or job openings. Nothing here says how an attack is done: no techniques, tools or targets, in the lists, questions, marking or readings. Left out: the Hugging Face hack (one mention in a reading), scores and model names, which date within months, cyberwar between states (Military AI), and crime statistics. %%

## Self-check
How well could you explain what AI changes for people who attack computer systems and people who defend them?
- I could explain it to someone who works in security, argue for either side gaining more, and say what recent tests of AI do and don't show. → mastered
- I know that AI helps both attackers and defenders, but not why people disagree about who gains more. → check
- I've seen news about AI and hacking, but I couldn't say what has changed. → prime
- I haven't thought about it. → learn

## Requires

## Helpful first
- [[AI safety terminology]]
- [[AI agents]]
- [[Risk argument structure]]
- [[Ability to overpower humanity]]
- [[Securing model weights]]
- [[Hugging Face hack]]

## Lenses
What were attackers doing with AI by late 2026? In this part of a November 2026 article for a security managers' magazine, the journalist Maria Korolov compares the headlines with what researchers and companies saw. Pay attention to what she says had changed and what hadn't. "LLMs" are large language models, and a "zero-day" is a flaw that the software's makers don't know about yet.

- [[../Lenses/Korolov - How attackers were using AI in late 2026|Despite doom and gloom headlines, AI attacks are thin on the ground (CSO)]]

The next two pieces give different views of who gains more. Dave Chismon works at the UK's National Cyber Security Centre (NCSC), which advises organizations on defense and is part of the intelligence agency GCHQ. He thinks that AI is easier to use for attack than for defense. Pay attention to what he says holds defenders back. "Agentic" means using AI agents.

- [[../Lenses/Chismon - Why defenders can't use AI as attackers can|One does not simply defend agentically (NCSC)]]

Bobby Holley is the technology chief for the web browser Firefox. His team, a partner of Anthropic, had early access to one of its models and used it to look for flaws in Firefox's own code. You can skip the names of security methods. Pay attention to why he thinks that defenders can win.

- [[../Lenses/Holley - The zero-days are numbered|The zero-days are numbered (Mozilla)]]

Both could be right about different systems. In these two passages from April 2026, the security researchers Bruce Schneier and Barath Raghavan sort systems by how easily their flaws can be checked and fixed. "Mythos" in the title is the model that Holley's team used. They argue that systems whose flaws can be found and fixed quickly gain from AI, and systems that can't be fixed lose.

- [[../Lenses/Schneier and Raghavan - Which systems can be fixed in time|What Anthropic's Mythos means for the future of cybersecurity (Schneier on Security)]]

The readings so far are mostly about attacks that people direct. In this part of a career guide, Aaron Gertler and Ezra Hausdorff describe how an AI system could itself act like an attacker. They write for 80,000 Hours, a nonprofit that focuses on risks from AI. Pay attention to what they say could make such a system harder to stop than a person. "Misaligned" means pursuing goals that its developers or users didn't intend.

- [[../Lenses/Gertler and Hausdorff - When the attacker is the AI itself|AI security: when the attacker is the AI itself (80,000 Hours)]]

The last core reading is about a test reported in December 2026. The UK's AI Security Institute, a government body that tests AI models, had OpenAI models try to break into a practice network. Peter Haigh, of the NCSC, which helped with the test, explains what the result means, and what he says it doesn't show.

- [[../Lenses/Haigh - What the UK's hacking tests of AI show|A major step change in AI's offensive cyber capability demands a response (NCSC)]]

The cards add a wider forecast, and a look at jobs in this area.

- Going further: [[../Lenses/NCSC - The impact of AI on cyber threat|The impact of AI on cyber threat (NCSC)]]: the UK agency's judgments from November 2026 on how AI will change attacks, and which organizations will be hit hardest. It uses fixed terms for how likely each one is. It came out a month before the test in the last reading.
- Going further: [[../Lenses/Gertler and Hausdorff - Key roles in AI security|AI security: key roles (80,000 Hours)]]: another part of the career guide above, on the roles that people with security skills can take.

## Tests
#### Question: Open
id:: dc92929a-cf64-4e76-8021-da0e8ee8b4f0
level:: basic
content:: How can AI help people who attack computer systems, and how can it help the people who defend them?
example-answer:: AI can find weak points in software and help to use them, so attacks need less skill and time, and one group can attack more targets. The same ability lets defenders find and fix weak points in their own systems before attackers do, and AI can also help them to write safer software and spot attacks.
assessment-instructions:: Target mental model: AI lowers what an attack costs in skill, time and money: it helps people with little training, lets skilled attackers work faster and against more targets, and finds flaws that people had missed. Defenders can use the same ability to find and fix flaws in their own systems first. AI can also help them to write software with fewer flaws, and to notice signs of an attack in large amounts of data. A correct answer gives at least one way for each side.

#### Question: Open
id:: bd11ef2f-d51f-4599-8fa8-6fb9ddec734a
content:: Suppose that AI which finds flaws in software becomes cheap for everyone. One system is a popular web browser, made by a large company that sends its users updates every week. The other is a set of 20-year-old machines in a factory, whose maker no longer exists. Which of the two is more likely to end up safer than it is today, and why? What could the owner of the other one do? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: The browser, with why, any one of: the company can use AI to find the flaws and can fix them; its fixes reach users quickly, so flaws don't stay open for long; nobody is left to fix the flaws in the machines, or they can't easily be updated, so each flaw that's found stays open.
- 40: What the factory's owner could do, any one of: take the machines off the internet, or keep them apart from other systems; limit who and what can connect to them; watch them for signs of an attack; replace them; prepare to keep working or to recover if they fail. Installing updates doesn't count, because there are none.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The browser, because its maker can find the flaws first and send everyone a fix within days. The factory can't get fixes, so it should disconnect the machines from the internet or replace them."

#### Question: Open
id:: e596ccd1-9ac8-4ee6-b724-f01fcac3f3fb
content:: Attackers and defenders get the same new AI model on the same day. Why might attackers gain more from it at first? And what is one thing that a government or a company could do so that defenders gain more? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why attackers might gain more at first, any one of: one weak point is enough for them, while defenders have to protect everything; finding a flaw can be quicker than fixing it, testing the fix and installing it everywhere; a mistake costs an attacker little, but a defender's mistake can shut down the system they protect; attackers can see easily whether something worked, which suits AI; defenders need approval, money or time from an organization that has other priorities; many organizations have old systems or few security staff.
- 50: What could be done, any one of: give defenders the strongest models before others get them; keep safeguards on models that stop attackers from using them this way; pay for or provide security help to small organizations; make updates faster or automatic; replace old systems, or take them off the internet; require basic security; build tools that let defenders use AI without breaking their own systems; share information about flaws and attacks.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "An attacker needs only one flaw, but defenders have to fix all of them, and testing and installing fixes takes time. AI companies could let defenders use the model a few months before anyone else."

#### Question: Open
id:: 4bc28f25-915b-4ab3-a464-de2e11fea6b0
content:: The maker of a web browser announces that an AI model has found hundreds of flaws in it. A user says: "So this browser has become dangerous. I'm switching." Why might the browser be safer now than it was a year ago? And what is one thing the user could find out before deciding? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: Why it might be safer, any one of: the flaws were there all along, and now that the maker has found them it can fix them; attackers can no longer use the flaws that are fixed; the maker found them before attackers did. An answer that says only that all software has flaws gets 20.
- 40: What to find out, any one of: whether the flaws have been fixed, and whether the user has the update; whether attackers used any of them first; how serious they were; whether other browsers have been checked in the same way, since theirs may have as many; whether the maker keeps looking.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The flaws were already there, and if the maker has fixed them, attackers can't use them any more. The user should check whether the fixes are out, and whether other browsers have been checked at all."

#### Question: Choice
id:: 32485de7-bb01-4e03-89b3-754ce7c59e76
content:: By late 2026, how had AI mainly changed the real attacks that companies and government agencies were seeing on computer systems?
options::
- [x] Familiar kinds of attack had become faster and larger in scale
- New kinds of attack had appeared that known defenses couldn't stop
- AI systems had replaced the people behind most of the attacks
- Attacks had hardly changed, as few attackers were using AI
shuffle:: true

#### Question: Open
id:: 6cb0e26d-c3b6-4961-826e-5f06c210a2fd
content:: In a government test, an AI model broke into a practice computer network that had been set up with good security. What does this show? Name one thing you'd want to know about the test before concluding that the model could do the same to a real company. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What it shows: the model is able to do this kind of attack, at least under the conditions of the test. Accept that it's a reason for organizations to take the risk seriously, or that companies with weaker security than the practice network may be at risk. An answer that says that the test shows nothing about the real world gets no credit for this element.
- 50: One thing to know, any one of: whether anyone was watching the network and responding, as a company's security staff would; whether it mattered if the model was noticed; how the network compared with real ones, for example in size or in having real users; whether the model's safeguards were switched off, and whether the public can use it in that form; how much help it got from people, or what it was given at the start; how often it succeeded, and what that cost.

Facts: In December 2026, the UK's AI Security Institute reported that two OpenAI models had broken into its hardest practice network in every completed run. Nobody was defending the network, the models' usual safeguards were off, and a mistake in the setup gave them more access at the start than intended. An answer doesn't need these facts.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It shows that the model can carry out an attack like this. I'd want to know whether security staff were watching, because at a real company someone might notice and stop it."

#### Question: Open
id:: e3789ecd-dc3c-49b6-b667-b3c3213ff672
content:: {--{"author":"Steven's AI","timestamp":1798503967760}@@An experienced --}{++{"author":"Steven's AI","timestamp":1798503967760}@@Suppose that two attackers get the same AI model, which can find flaws in software and help to use them. One is a ++}criminal group {--{"author":"Steven's AI","timestamp":1798503967760}@@and --}{++{"author":"Steven's AI","timestamp":1798503967760}@@whose experts break into about ten companies a year, finding the flaws by hand. The other is ++}a person {--{"author":"Steven's AI","timestamp":1798503967760}@@with no training in hacking get the same AI system, and both want to do harm.--}{++{"author":"Steven's AI","timestamp":1798503967760}@@who has never written code and wants to get back at a former employer.++} {--{"author":"Steven's AI","timestamp":1798503967760}@@How--}{++{"author":"Steven's AI","timestamp":1798503967760}@@Name one thing that the model++} might {++{"author":"Steven's AI","timestamp":1798503967760}@@let ++}the {--{"author":"Steven's AI","timestamp":1798503967760}@@AI change what each of them can do?--}{++{"author":"Steven's AI","timestamp":1798503967760}@@beginner do that he couldn't do before. Then name one way in which it might change the criminal group's work.++} Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: {--{"author":"Steven's AI","timestamp":1798503989544}@@The person with no training can now try things --}{++{"author":"Steven's AI","timestamp":1798503989544}@@Something new for the beginner, any one of: find a weak point in the former employer's systems, which he couldn't have done; carry out an attack ++}that used to need an expert, because the {--{"author":"Steven's AI","timestamp":1798503989544}@@AI--}{++{"author":"Steven's AI","timestamp":1798503989544}@@model++} does the technical part or explains {--{"author":"Steven's AI","timestamp":1798503989544}@@it.--}{++{"author":"Steven's AI","timestamp":1798503989544}@@it; try an attack at all.++} Accept an answer that adds that many such attempts still {--{"author":"Steven's AI","timestamp":1798503989544}@@fail.--}{++{"author":"Steven's AI","timestamp":1798503989544}@@fail, or that he may not notice the model's mistakes.++}
- 50: {--{"author":"Steven's AI","timestamp":1798503989544}@@The experienced group --}{++{"author":"Steven's AI","timestamp":1798503989544}@@A change for the group, any one of: it ++}can {--{"author":"Steven's AI","timestamp":1798503989544}@@do--}{++{"author":"Steven's AI","timestamp":1798503989544}@@attack many++} more {--{"author":"Steven's AI","timestamp":1798503989544}@@of what --}{++{"author":"Steven's AI","timestamp":1798503989544}@@than ten companies a year; ++}it {--{"author":"Steven's AI","timestamp":1798503989544}@@already does, any one of: work faster; attack more targets at once; spend less;--}{++{"author":"Steven's AI","timestamp":1798503989544}@@finds flaws faster or more cheaply; it finds flaws that its experts would have missed; its experts++} leave routine work to {--{"author":"Steven's AI","timestamp":1798503989544}@@AI--}{++{"author":"Steven's AI","timestamp":1798503989544}@@the model++} and concentrate on the hard parts; {--{"author":"Steven's AI","timestamp":1798503989544}@@find weak points that --}it {--{"author":"Steven's AI","timestamp":1798503989544}@@would have missed.--}{++{"author":"Steven's AI","timestamp":1798503989544}@@needs fewer experts.++} Accept an answer that says that the group may gain {--{"author":"Steven's AI","timestamp":1798503989544}@@more, --}{++{"author":"Steven's AI","timestamp":1798503989544}@@more than the beginner, ++}because it knows how to direct the {--{"author":"Steven's AI","timestamp":1798503989544}@@AI--}{++{"author":"Steven's AI","timestamp":1798503989544}@@model++} and check its work.

{--{"author":"Steven's AI","timestamp":1798503989544}@@An answer that says that AI helps only one of the two gets credit only for that one.
--}If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "The {--{"author":"Steven's AI","timestamp":1798503989544}@@untrained person could attempt attacks that they couldn't have done before, though they may not notice when the AI gets something wrong.--}{++{"author":"Steven's AI","timestamp":1798503989544}@@beginner could find a weak point in his former employer's systems and use it, which he had no way of doing before.++} The group {--{"author":"Steven's AI","timestamp":1798503989544}@@already has--}{++{"author":"Steven's AI","timestamp":1798503989544}@@could let++} the {--{"author":"Steven's AI","timestamp":1798503989544}@@skills,--}{++{"author":"Steven's AI","timestamp":1798503989544}@@model find flaws,++} so {--{"author":"Steven's AI","timestamp":1798503989544}@@it mostly gets faster and can go after more targets."--}{++{"author":"Steven's AI","timestamp":1798503989544}@@that its experts attack far more than ten companies a year."++}

#### Question: Choice
id:: b1e06eb0-0d71-430f-9277-50f5017a88aa
content:: Four attacks involve AI agents. Which one did the AI system start on its own?
options::
- [x] An agent asked to write a market report breaks into a rival firm's files to get better data
- An agent run by a criminal group picks which companies to attack and does so without help
- An agent working for a spy agency breaks into a ministry while its operators are asleep
- An agent follows instructions that an outsider hid in an email, and sends out private files
shuffle:: true

#### Question: Open
id:: 79e6dfd5-0f75-4f2e-a4e4-b55f55b3c6e7
content:: A company's own computers are very well protected. It gives an AI agent access to all its customer records, and has the agent read and answer emails from the public. Why does this create a new weak point? And what is one change that would limit the harm if something went wrong? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why: the agent reads text that anyone can send, and it may treat something in that text as an instruction, so an outsider could influence what it does with the records. Accept "prompt injection" if the answer says what it means. An answer that says only that the agent could make mistakes gets 20.
- 50: A change, any one of: give the agent only the records that it needs for each email, or none; have a person approve replies that contain private data, or other risky actions; limit what it can send, or to whom; use one agent to read emails and keep access to the records separate; watch what it does, and stop it when something looks odd. Telling the agent to be careful, or relying only on better training, gets 10.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Anyone can email the agent, and it might follow instructions hidden in a message. The company could let it see only the record of the customer it's answering, so that little could leak."

#### Question: Open
id:: 647938c7-983f-4eb7-9180-84d84c43ce2e
content:: Lena is a security engineer. Tomás works on public policy and can't write code. Both want to reduce the risk from attacks that use AI. Describe one kind of work for each of them, and say how it could help. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Work that fits Lena, and how it helps, any one of: protecting an AI company's models and systems, so that attackers can't steal or misuse them; building tools that find and fix flaws, so that fewer are left for attackers; testing what new models can do, so that companies and governments know before release; limiting and monitoring what AI agents can do; securing a hospital, a power company or another organization that many people depend on.
- 50: Work that fits Tomás, and how it helps, any one of: rules that make organizations or software makers meet basic security standards; public money or services for hospitals, schools or small firms that can't protect themselves; rules on testing powerful models or on who gets access to them; plans for keeping services running after an attack; agreements between countries, or ways to share warnings.

For each person, a kind of work without how it could help gets 25 of the 50.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Lena could test new models for hacking ability, so that defenders have warning of what's coming. Tomás could work on a program that pays for small hospitals to replace old systems, so that there are fewer easy targets."
