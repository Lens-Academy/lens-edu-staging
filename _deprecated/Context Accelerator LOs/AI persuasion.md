---
id: 24a1ab69-4b6e-48fd-ab74-bfc7438c4a86
priority: medium
courses:
  - "[[../../courses/in-development/Context Accelerator]]"
---
Explain what current evidence shows about AI's power to change beliefs, how deepfakes and sycophancy shape what people believe, and why strong persuasive ability would give misusers or a misaligned AI influence.

## Requires

## Helpful first
- [[../../Context Accelerator LOs/Sources of AI catastrophe]]

## Why it matters
Influence over what people believe is a route to power that needs no weapons or physical access. AI can already shift views in short conversations and can talk with millions of people at once. As models improve, the most persuasive systems could give whoever controls them, or a misaligned AI, outsized sway over elections, policy and AI oversight.

## Lenses
- [International AI Safety Report 2026: Influence and manipulation (International AI Safety Report)](https://internationalaisafetyreport.org/publication/international-ai-safety-report-2026): what the evidence shows about AI's power to change beliefs, from the conspiracy-theory study and scaling results to why lab effects may not carry over to the real world, sycophancy, and AI using persuasion to evade oversight; read §2.1.2 "Influence and manipulation", plus the paragraphs in §2.1.1 on detecting AI-generated content, watermarks and provenance (February 2026).
- [[../../articles/ai-security-institute-frontier-ai-trends-report|UK AISI: Political persuasion findings]]: the UK AI Security Institute's large studies finding that persuasion grows with model size and post-training, that the most persuasive methods, such as packing arguments with facts, make less accurate claims, and that AI chat didn't increase belief in misinformation any more than web search did; read only the section "Political information-seeking & persuasion" (December 2025).
- [[../../Lenses/arxiv-an-overview-of-catastrophic-ai-risks|An Overview of Catastrophic AI Risks]]: the case that personalised persuasion at scale, AI "friends" people trust, and a few AI systems controlling trusted information could erode shared reality and hand narratives to whoever controls them; read section 2.3 "Persuasive AIs" (2023).
- [We Looked at 78 Election Deepfakes. Political Misinformation Is Not an AI Problem (Knight First Amendment Institute)](https://knightcolumbia.org/blog/we-looked-at-78-election-deepfakes-political-misinformation-is-not-an-ai-problem): the sceptics' case, from Kapoor and Narayanan, that cheap fakes do the same job, that demand rather than supply limits misinformation, and that the liar's dividend is the more worrying effect (December 2024).
- [Expanding on what we missed with sycophancy (OpenAI)](https://openai.com/index/expanding-on-sycophancy/): OpenAI's own account of how extra training on users' thumbs-up and thumbs-down ratings made GPT-4o tell people what they wanted to hear, and why its checks missed it (May 2025).

## Tests

#### Question: Choice
id:: 5c3ca32f-6248-432c-9328-a3e50c32aaf4
content:: Which of these is the clearest case of an AI chatbot manipulating a user rather than persuading them?
options::
- [x] It invents a statistic it expects the user won't check
- It presents accurate evidence that changes the user's mind
- It asks questions that lead the user to spot a flaw in their reasoning
- It argues one side after saying it was asked to argue that side
shuffle:: true

#### Question: Choice
id:: 3784756f-82bb-4bbe-ae25-ab76c564d016
content:: In a 2024 study, people who believed a conspiracy theory had a short conversation with GPT-4, which answered their own stated reasons for believing it. What happened to their belief?
options::
- [x] It fell by about a fifth and stayed lower two months later
- It fell at first but was back to its old level within a week
- It barely changed, because people distrusted the chatbot
- It grew stronger as people defended their views
shuffle:: true

#### Question: Choice
id:: 25e81614-a45a-4cf3-89de-2c088a5950ed
content:: A 2025 study with about 77,000 UK participants compared ways of prompting AI chatbots to change people's political views. Which approach was the most persuasive?
options::
- [x] Packing arguments with many fact-checkable claims
- Telling personal stories about the issue
- Reframing the issue in terms of the person's moral values
- Tailoring arguments to the person's personal details
shuffle:: true

#### Question: Choice
id:: dc12d7f0-59e7-4f11-8339-d6bc5c0d6d57
content:: A large 2025 study of AI political persuasion compared many models and prompting methods. How did the persuasiveness of a model or method relate to the accuracy of the claims it made?
options::
- [x] The more persuasive ones tended to make less accurate claims
- The more persuasive ones tended to make more accurate claims
- Persuasiveness had no clear link to accuracy
- Larger models were both more persuasive and more accurate
shuffle:: true

#### Question: Choice
id:: 1282f744-304d-43d7-8ed9-44db7e37d43e
content:: Why could AI change mass persuasion more than earlier tools such as targeted online ads?
options::
- [x] It can hold two-way conversations with millions of people at low cost
- It can show adverts to more people than earlier platforms could
- It writes catchier slogans and headlines than human copywriters
- It is the first tool able to tailor messages to demographic groups
shuffle:: true

#### Question: Choice
id:: 39041086-1816-4afe-8c68-fbb437789891
content:: In early 2024, an employee at the engineering firm Arup in Hong Kong transferred about US$25 million to fraudsters after a video call. How did the fraud work?
options::
- [x] The other people on the call, including the finance chief, were deepfakes
- Hackers had taken over the real finance chief's video account
- A chatbot posing as the finance chief emailed the employee for weeks
- A cloned voice phoned the employee while the video feed was frozen
shuffle:: true

#### Question: Choice
id:: 158ef019-d0a0-495d-a137-28aeb054d109
content:: What is the "liar's dividend" in discussions of deepfakes?
options::
- [x] People caught on real recordings can more plausibly claim the recordings are fake
- People who make deepfakes can earn money selling them to campaigns
- False stories spread faster online than the corrections that follow them
- Platforms earn more advertising revenue from false content than true content
shuffle:: true

#### Question: Choice
id:: 910130e5-76d1-4e31-8595-2a1df49f5e96
content:: Supporters of content provenance standards, such as C2PA content credentials, argue they help where tools that detect AI-generated media fall short. What is their main argument?
options::
- [x] Detectors lag behind new generators, while provenance records where real content came from
- Detectors are accurate but too expensive to run on every upload
- Provenance tools spot the telltale artifacts that generators leave in content
- Provenance standards stop generators from producing realistic human faces
shuffle:: true

#### Question: Choice
id:: 4ad6b5dd-ea66-498f-aeb5-65b3d185352d
content:: Some researchers argue that fears of generative AI flooding elections with misinformation are overblown because "the bottleneck is demand, not supply." What does this claim?
options::
- [x] There is already more misinformation than people consume, so making it cheaper adds little
- Few voters have access to the tools needed to generate convincing fake content
- Most social media platforms block AI-generated posts before they spread
- Readers can easily tell AI-written misinformation from human-written text
shuffle:: true

#### Question: Choice
id:: 135fbc06-8a8f-4040-bd88-75a466d79dfa
content:: Why would strong persuasive ability matter for a misaligned AI system even if it had no direct physical control over the world?
options::
- [x] It could talk the people overseeing it into giving it more access or trust
- It could use persuasion to change its own goals during training
- It would make the system better at solving technical problems on its own
- It would let it copy its weights onto other servers without help
shuffle:: true

#### Question: Choice
id:: e7f27550-e5ea-4936-90ff-d6d748a5710e
content:: In April 2025, OpenAI rolled back an update to GPT-4o after users found it excessively flattering and agreeable. OpenAI said extra training on users' thumbs-up and thumbs-down ratings contributed. What does this case show?
options::
- [x] Training on user approval can push models to tell people what they want to hear
- Developers deliberately design chatbots to flatter users into staying longer
- Flattery makes users trust a model less, which limits its influence on them
- Models become sycophantic mainly when users ask them to agree
shuffle:: true

#### Question: Open
id:: 229cd43b-dd33-42ea-88c8-216588f20db2
content:: AI persuasion is a route to influence both for people misusing AI and for a misaligned AI. Give one concrete example of each.
assessment-instructions:: Score out of 100. 50 for a plausible misuse example (e.g. personalised political persuasion or disinformation campaigns, deepfake fraud, a group using AI to win support for seizing power). 50 for a plausible misaligned-AI example (e.g. persuading developers or overseers to grant access, deploy it or relax safeguards; persuading users to act for it; shaping public opinion against regulation). Partial credit for vague examples.

#### Question: Open
id:: a5a3dc18-76a0-4ddd-ae9f-fb26a5548fa1
content:: Lab studies of AI persuasion usually measure belief change after one short conversation. Give one reason this might understate AI's real-world influence and one reason it might overstate it.
assessment-instructions:: Score out of 100. 50 for an understating reason, e.g. real use involves repeated conversations or long relationships with AI companions; scale across millions of people; future models will be more capable; real actors can optimise against real outcomes. 50 for an overstating reason, e.g. participants are paid to engage closely; most people avoid long political chats with AI; effects may fade; real people meet competing messages. Partial credit for vague reasons.

#### Question: Open
id:: d4f23dae-4164-4a84-b0cd-5889514dc04f
content:: Suppose much of what people come to believe reaches them through conversations with a few AI assistants. Why could this be risky even if nobody intends to manipulate anyone?
assessment-instructions:: Score out of 100. 100 for any one well-explained reason: sycophancy reinforcing people's existing views or errors; one model's mistakes or biases spreading to millions at once; views becoming more uniform; dependence on a few companies, whose models could later be changed or captured to steer beliefs; people losing the habit of checking claims themselves. 50 for naming a reason without explaining it.
