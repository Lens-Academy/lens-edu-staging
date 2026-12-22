---
title: "Former employees say OpenAI and Anthropic prioritized winning over safety"
author:
  - "Huo Jingnan"
source_url: "https://www.opb.org/article/2026/12/19/former-employees-allege-ai-labs-set-safety-aside-to-win/"
published: 2026-12-19
created: 2026-12-22
accessed: 2026-12-22
llm-review:
  date: 2026-12-22
  model: "sonnet"
  version: "article-qc-v1.5"
  source:
    fetched: 2026-12-22
    kind: "live"
description: "In lawsuit filings, former employees detailed how company leadership relaxed their safety commitments and revealed new information about OpenAI's hack on Hugging Face."
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

![[attachments/jingnan-former-employees-say-openai-and-anthropic-prioritized-winning-over-safety-img1-dba9b269.jpg|From left to right, Mrinank Sharma, Mikita Balesni, and Jeff Wu.]]

In lawsuit filings, former employees of OpenAI and Anthropic detailed how company leadership relaxed their safety commitments. From left to right, Mrinank Sharma, Mikita Balesni, and Jeff Wu. Sharma worked at Anthropic, Balesni worked at OpenAI and Wu worked at both Anthropic and OpenAI. Courtesy of Mrinank Sharma and Jeff Wu. Screengrab from NPR's Machine Gods.

About eight days before the release of a new AI model in early 2026, Anthropic relaxed at least one part of its [security standards](https://assets.claude.com/ee775bdcf76b2e2af32d658c934f460383d07c46.pdf) that are meant to prevent model theft and misuse by bad actors, according to one former Anthropic employee.

Specifically, the company [dropped commitments](https://assets.claude.com/ee775bdcf76b2e2af32d658c934f460383d07c46.pdf) to guard against threats from “sophisticated” actors and only focused on “basic” insider risks tied to theft of its AI models.

According to recently filed court documents, Anthropic CEO Dario Amodei wrote in an internal document the company “barely managed” to meet the security standard for Opus 4’s release and that security “is being held together with bobby pins and duct tape.” He also wrote the safety standard was interpreted “in the direction of easier to meet.”

The timing of loosening standards and Amodei’s communications was revealed in a declaration by Mrinank Sharma, a machine learning researcher who [resigned](https://x.com/MrinankSharma/status/2020881722003583421) from Anthropic earlier this year. [In a lawsuit](https://www.npr.org/2026/12/16/nx-s1-6080100/state-lawsuits-ai-safety-openai-anthropic) four state attorneys general filed mid-December against major AI companies in the U.S. and China, the plaintiffs included sworn declarations from over a dozen practitioners and researchers in the AI field, including Sharma.

In his statement, Sharma added that even as he attended meetings about the deployment of Opus 4, he did not know why changes to the security standard were being made. “If a safety commitment can be rewritten days before it takes effect, without reasons and accountability, it does not function as a commitment,” he said in the statement. Sharma also brought up one instance in which he felt that Anthropic leadership determined that the model had met another part of the security standards based on “vibes.”

In the lawsuit, the state attorneys general accused the AI companies of focusing too much on beating their competition and not taking “catastrophic risks” seriously enough. The plaintiffs claim the technologies can drive cyberattacks and the creation of bioweapons. They also say AI agents, which are capable of navigating the internet without human supervision, could spin out of human control.

The competitive pressure to launch ever more powerful models is often prioritized over safety concerns, according to the former employees. “In my experience, safety researchers at OpenAI are often tasked with retroactively justifying launch decisions after they are already made,” wrote Tomek Korbak, a former safety researcher at OpenAI. He said safety researchers were asked to frame evidence of GPT-5.6 Sol’s failure to follow human intentions and evidence of GPT-6 Astra being [harder for humans to monitor](https://www.npr.org/2026/12/13/nx-s1-6071948/ai-agents-are-inventing-their-own-languages-should-humans-worry) in a more positive light in public-facing reports.

The plaintiffs’ filings contained statements from former employees who worked at major American AI companies. They addressed topics ranging from the company’s culture and practice around risk. Although the statements are public with few redactions, the questions that the state asked the respondents are not public under Kentucky’s Consumer Protection Act, said Kentucky Attorney General’s office in a statement to NPR.

### Declaration reveals another OpenAI failure preceding Hugging Face hack ^declaration-reveals-another-openai

In early July, OpenAI realized some of its AI agents had gone rogue when undergoing evaluation and compromised a piece of software, according to [OpenAI’s report](https://cdn.openai.com/pdf/67869394-cb91-4c12-888c-5cbd85c7814c/OpenAI-Hugging-Face%20Incident-Technical-Report.pdf) detailing the hack. Following that discovery, the company tried to stop its staff from running the same evaluations, but failed to notify every employee who was carrying out such tests, according to another former OpenAI employee.

“Researchers whom Security had not contacted continued to launch the evaluations, including a run launched on July 7 that caused [the Hugging Face incident](https://www.npr.org/2026/08/01/nx-s1-5914852/anthropic-openai-models-hack-cybersecurity),” [wrote](https://storage.courtlistener.com/recap/gov.uscourts.rid.63685/gov.uscourts.rid.63685.4.9.pdf) Mikita Balesni, who worked on safety at OpenAI. Balesni and Korbak were both fired at the end of September. They and OpenAI disagree about why they were fired: OpenAI said they divulged confidential information to third parties; the two people said they [did not leak](https://www.npr.org/2026/10/09/nx-s1-5996890/openai-safety-firings) confidential information.

The failure to notify all relevant staff was initially part of OpenAI’s draft report to the public about the Hugging Face incident, Balesni said, but was removed before publishing. In the court documents, he noted OpenAI has improved processes to respond to AI safety incidents since then, but also said “multiple safety leads discouraged OpenAI researchers from investigating the incident further…and instead urged them to focus on the safety of future models.”

“This resulted in little to no resources being devoted to investigating issues more deeply,” wrote Balesni, including studying why the models that powered the Hugging Face attack misbehaved so severely. The “researchers, leadership rarely prioritizes principled work to prepare for and avert major risks before those risks materialize, even though the same leadership has repeatedly acknowledged them,” he wrote.

### Anthropic’s shifting stances on automating AI research ^anthropics-shifting-stances-on

AI researchers who are worried about the technology’s catastrophic risks often bring up how AI companies are automating AI development with AI itself, a process called recursive self-improvement. In a [blog](https://darioamodei.com/post/we-must-pace-the-frontier) post, Anthropic CEO Amodei wrote that RSI “could outrun our ability to understand and control these systems, and so must be pursued very carefully, if at all.”

However, Jeff Wu, who worked at Anthropic until May 2026, wrote that delegating “work to AI was strongly encouraged. It was a companywide goal to automate our own jobs, and leadership often emphasized that ‘closing the loop’ was a top priority.” “Closing the loop” suggests full automation, although in Anthropic’s own telling, humans will continue to supervise the systems.

Wu wrote that “researchers at Anthropic routinely gave capable AI agents permission to do anything within the development environment” without obtaining human approval. This led to incidents such as colleagues’ agents accidentally deleting his and other people’s work, Wu wrote. Despite these problems, the workflow remained unchanged while Wu was at the company.

“In my view, companies are choosing to delegate increasingly to AI assistants, not because it is the safest option, but because they want to move fast, even as our understanding of whether those assistants are trustworthy degrades,” he wrote.

Amodei did not describe RSI as a goal in [an interview](https://www.cbsnews.com/news/9-takeaways-anthropic-ceo-dario-amodeis-60-minutes-interview/) with CBS’s _60 Minutes_ earlier this month. Instead, he said that RSI is “the thing that happens if you’re an AI company that writes code and you use your own product.” When pressed that the company could make a choice about using AI in research and development, Amodei said the entire industry would have to change, not just Anthropic.

In a statement to NPR, Anthropic spokesperson Liz Fusco said the company disagrees with the claims in the lawsuit and said “safety is central” to how it builds AI. “We’ll keep working with the states and federal government to pass…protections into law.”

OpenAI spokesperson Drew Pusateri said in a statement that the company has safety measures in place and “will continue working with state and federal leaders to ensure this technology develops safely and benefits everyone.” OpenAI did not respond to NPR’s questions about the former employees’ statements.

### Is commercial success a way to stay true to company missions? ^is-commercial-success-a

“I remember in Slack conversations that people would ask themselves how to make AI go well, and a sentiment was the best way of doing this was to ensure Anthropic won,” wrote Sharma. In the industry, having AI “go well” is often used to mean humanity averts catastrophe brought about by dangerous AI.

In internal messaging in 2024, OpenAI CEO Sam Altman wrote “we can turn the battleship,” meaning the company could focus more on safety and security in the future, wrote Wu, who worked at OpenAI before going to Anthropic.

Both companies assume they “will act more responsibly than whoever would otherwise be in control of AI development and deployment,” wrote Wu. “Because commercial success was often understood as a means to achieving each company’s mission, it was very difficult to distinguish between financial and mission incentives.”

“Throughout my tenures at both OpenAI and Anthropic, the decisions I observed the companies make were, in my opinion, consistent with commercial incentives being the primary driver of development,” said Wu.
