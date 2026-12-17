---
id: f9364774-5ffa-4450-ae7b-716c946b808a
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand the main ways a government could regulate the companies building the most capable AI models by law, and what each kind of rule is meant to achieve. The tools most often proposed are licensing, liability for harms, transparency and safety-reporting requirements, mandatory testing or auditing, and protection for whistleblowers. Know the main objection to each, and roughly how much of this is already law.

Calls to "regulate AI" can mean anything from asking companies to publish their safety plans to requiring a government license before a model is trained. Knowing the tools lets you see what a bill, or a company's call for legislation, would actually require, and whether it would reach the risks from the most capable models.

**What you'll be able to do:**
- Given a description of a bill, a law or a proposal, such as one of the **laws in force**, say which of the **regulatory tools** it uses (often more than one) and what it would require developers to do.
- Given one of the **regulatory tools**, say in a sentence or two how it is meant to reduce risk from frontier AI.
- Given one of the **objections**, or a remark that alludes to one, say in a sentence or two what it claims, which of the **regulatory tools** it bears on most, and what supporters of those tools reply.
- Given two of the **regulatory tools**, say what one adds that the other lacks. For example, transparency rules show what a company says it does, and whistleblower protections make it easier to learn whether it does it.
- Given a voluntary commitment or a company's safety framework, say which of the **regulatory tools** would make something like it binding, and what would still be left to the company.

**Regulatory tools:**
- licensing: developers need government permission, which can be refused, before training or releasing a model above some threshold
- liability: developers can be made to pay for harms their models cause, through the courts (some proposals add required insurance)
- transparency and safety-reporting requirements: publishing safety plans and reports on new models, and telling a government body about serious incidents
- mandatory testing or auditing: having models checked for dangerous capabilities before release, by a government body or approved outside auditors
- whistleblower protections: legal protection for employees who report safety risks or broken rules to the authorities

**Laws in force (as of December 2026):**
- the EU AI Act's obligations for general-purpose AI models (since August 2025)
- California's SB 53 (since January 2026)
- New York's RAISE Act (passed in 2025, in force from January 2027)

**Objections:**
- that rules written for a few large companies protect those companies from competitors (regulatory capture)
- that the worst harms couldn't be paid for after the fact, so the threat of having to pay may do little to prevent them
- that publishing and reporting don't by themselves stop a developer from doing anything
- that tests can miss what a model can do, and regulators may lack the expertise to judge the results
- that it works only if insiders know about a problem and are willing to speak up
- that the costs fall on careful developers and slow them down, or push development elsewhere, for little gain in safety

%% Not covered here: what specific laws say in detail (EU AI Act; US AI policy); companies' own safety rules and voluntary commitments ([[Frontier safety frameworks]]); rules on chips and data centers ([[Compute governance]]); proposals to pause or stop frontier development ([[Pause debate]]); the claim that calls for regulation serve the companies (AI risk as hype). %%

%% Why this node, and why these parts: We're including this node because binding law is the step most people in AI safety policy argue for beyond voluntary commitments, and "we need regulation" is said so often that it helps to know what the options actually are. AI governance (Module 2) gives the levers in outline; this node takes the domestic legal tools in detail. The five tools are the ones that recur in bills and policy proposals since 2023 (licensing and an oversight body in the 2023 Blumenthal–Hawley framework; liability bills; the transparency laws now in force; mandatory pre-release testing; whistleblower bills), and between them they cover the main choices: permission in advance, payment afterwards, disclosure, checking, and inside information. Each tool has a main objection that people on most sides recognise, given as a separate list so questions can ask which objection bears on which tool; the last objection (cost for little gain) applies to all of them and is how much of the opposition to regulation is put. The laws-in-force list is short and dated, because the scope note asks for a line and the point to take away is that what exists is mostly transparency and reporting, and that no major jurisdiction licenses frontier training runs. The last ability connects to Frontier safety frameworks, since several of these laws turn a voluntary framework into a published, enforceable one. We left out rules on how models must be built or secured (such as cybersecurity for model weights or the ability to shut a model down), which appear inside some of these laws and belong with Securing model weights; the fight over whether federal law should override US state laws, which belongs to US AI policy; and any verdict on which tool is best, which is contested. %%

## Self-check
How well do you know the main ways governments could regulate frontier AI developers by law, and the case for and against each?
- I could take a new AI bill, say what kinds of rule it uses, and give the strongest case for and against each. → mastered
- I know a few of the kinds of rule people propose, but I'd struggle to say what each is meant to achieve or what the objections are. → check
- I know there are calls to regulate AI, but not what the proposals would actually require. → prime
- I haven't followed AI regulation. → learn

## Requires

## Helpful first

## Lenses
Calls to "regulate AI" can mean very different rules. Start with a survey of the tools, written in 2024 for newcomers to AI governance. Read "Licensing", "Third-party auditing", "Transparency requirements" and "Whistleblowing". For each, look for what it asks of developers and what can go wrong with it.

- [The AI regulator's toolbox (LessWrong)](https://www.lesswrong.com/posts/EyEeznwJuQEgYERAk/the-ai-regulator-s-toolbox-a-list-of-concrete-ai-governance)

The survey leaves out liability. Gabriel Weil, a law professor and a leading proponent of it, argues that it should come before rules set by regulators. Read it for how he would deal with a catastrophe too large to pay for, and for the limits he concedes.

- [[../Lenses/weil-tort-law-should-be-the-centerpiece-of-ai-governance|Tort Law Should Be the Centerpiece of AI Governance (Lawfare)]]

Little of this is law yet. If you don't know what California's SB 53 and New York's RAISE Act require, this February 2026 piece compares them. Read it for what developers must do, and for what is still unclear about enforcing it.

- Optional: [[../Lenses/phillips-robins-with-the-raise-act-new-york-aligns-with-california-on-frontier-ai-laws|With the RAISE Act, New York Aligns With California on Frontier AI Laws (Carnegie)]]

The cards add a critique of licensing, whole proposals broken into their parts, and one view of what lighter rules can achieve.

- Going further: [Licensing is neither feasible nor effective for addressing AI risks (Narayanan and Kapoor)](https://www.normaltech.ai/p/licensing-is-neither-feasible-nor): two computer scientists, critics of many AI safety arguments, on why they oppose licensing (June 2023). The whole post is short.
- Going further: [[../Lenses/security-cset-ai-governance-at-the-frontier|AI Governance at the Frontier (CSET)]]: a 2025 report setting out who would do what under five US proposals. For practice, read the case studies "Academia: Frontier AI Regulation: Managing Emerging Risks to Public Safety", "State Government: California's Safe and Secure Innovation for Frontier Artificial Intelligence Models Act" (a bill vetoed in 2024) and "Federal Government: Framework to Mitigate AI-Enabled Extreme Risks".
- Going further: [How valuable are weak AI safety regulations? (LessWrong)](https://www.lesswrong.com/posts/peHyxRozoQbcMSzxm/how-valuable-are-weak-ai-safety-regulations): Michael Dickens, who wants an international ban on superintelligent AI, on what lighter rules such as mandatory testing, transparency and whistleblower protections can and can't do (June 2026). Read part III, "Specific policies, and how they might reduce extinction risk".
