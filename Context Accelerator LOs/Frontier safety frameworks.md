---
id: 29f7880b-42c5-4046-8993-4f52414a8665
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand how frontier AI companies set safety rules for themselves through if-then commitments: published frameworks, such as responsible scaling policies, that say which safeguards a model needs once tests show it has reached a dangerous capability. Know the voluntary commitments that governments have brokered with companies since 2023, and the main criticisms of how far either can be relied on.

As of late 2026, no major country limits or licenses the training of frontier models, so many of the rules on how the most capable models are built are ones companies have written for themselves or promised to governments. Knowing how these rules work lets you read a company's safety announcement for what it actually commits the company to, and see what outside checks or binding law would add.

**What you'll be able to do:**
- When asked, say in two or three sentences how an if-then commitment is meant to reduce risk, and why it ties safeguards to capabilities that tests can detect rather than requiring every safeguard from the start.
- Given a clause from a company's framework, or a description of one, say which of the **parts of a framework** it belongs to and what it would require the company to do.
- Given the name of one of the **main frameworks**, say which company published it.
- Given one of the **government-brokered commitments**, say in a sentence or two who took part, roughly what companies promised, and how it differs from a company's own framework.
- Given one of the **criticisms of frameworks and commitments**, say in a sentence or two what it points to, and name one kind of change that would answer it. For example, outside auditors would answer the worry that a company checks itself.
- Given a news item about a company's safety plans, such as a revised framework or a new pledge, say what it commits the company to and which of the **criticisms of frameworks and commitments** apply to it. For example, the November 2026 proposals by Anthropic and OpenAI to pace frontier development are plans to slow progress and tie further steps to safeguards, not a pause on all development, and nothing yet makes them binding.

**Parts of a framework:**
- capability thresholds: the dangerous capabilities that call for stronger safeguards (such as helping to make biological weapons, carrying out cyberattacks, automating AI research or, in some frameworks, undermining its developers' control)
- the evaluations that check whether a model is near a threshold, and when they are run
- the safeguards required at each threshold: security against theft of the model's weights, limits on deployment against misuse and, in some frameworks, measures against a misaligned model
- what the company does if the safeguards aren't ready: pausing development or deployment
- who decides and who checks: internal sign-off, oversight by the board, outside reviewers
- how the framework itself gets revised

**Main frameworks:**
- Anthropic's Responsible Scaling Policy
- OpenAI's Preparedness Framework
- Google DeepMind's Frontier Safety Framework

**Government-brokered commitments:**
- the White House voluntary commitments (July 2023)
- the Frontier AI Safety Commitments at the Seoul summit (May 2024)
- the White House Accord on Super Intelligence (September 2026)

**Criticisms of frameworks and commitments:**
- not binding: a company can loosen or drop its own rules, and no one enforces them (though some laws now require large developers to publish a framework)
- checked by the company itself: it runs most of the tests and judges whether a threshold has been crossed
- vague terms: thresholds and required safeguards defined too loosely to tell whether they were met
- reliance on tests that can miss what a model is able to do
- partial coverage: the rules bind only the companies that adopt them, so those that do face rivals that don't

%% Not covered here: structured arguments that a system is safe enough ([[Safety cases]]); binding law, including laws that require companies to publish frameworks ([[Regulatory proposals]]); each company's framework in detail (OpenAI, Anthropic, Google DeepMind); pausing frontier development in general ([[Pause debate]]); how dangerous-capability tests work ([[AI evaluations]]). %%

%% Why this node, and why these parts: We're including this node because company frameworks and voluntary pledges are, as of late 2026, the main instruments that apply directly to building the most capable models, and many debates about whether self-regulation is enough turn on them. The parts of a framework are there because news and criticism refer to them piece by piece (a threshold was moved, an evaluation was rushed, a pause condition was dropped), and a learner who knows the structure can place such a story. The theory-of-change ability is in because the if-then form is the idea worth taking away: it lets people who disagree about when dangerous capabilities arrive agree on what to do when they do. The three government-brokered commitments mark how the approach spread from single companies to government-brokered pledges; we test what each asked and how it differs from a company framework, not dates. The criticisms are the ones people on most sides accept as real limits; we left out the contested claim that thresholds are set too high or safeguards too weak, which depends on how dangerous one thinks the capabilities are. Each framework's details, Meta's included, belong to the company nodes in Module 5; Meta's April 2026 change and OpenAI's April 2025 clause on rivals are for readings and questions as examples. The pacing proposals get only an example in an ability, as the scope note asks. %%

## Self-check
How well do you know how AI companies' safety frameworks and voluntary safety pledges work, and what their limits are?
- I could explain how a framework such as a responsible scaling policy works, compare two companies' frameworks, and say what binding rules would add. → mastered
- I know roughly what these frameworks are for, but I couldn't name their parts or the main criticisms of them. → check
- I've heard of responsible scaling policies or companies' safety pledges, but I couldn't say how they work. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
Frontier AI companies set themselves rules for when their models become dangerous. Holden Karnofsky, who helped develop the idea in 2023, explains the if-then form these rules take. Read "Introduction", then skip to "The Example If-Then Commitment" and read up to "Operationalizing the Tripwire". Then read "Limitations and Common Concerns About If-Then Commitments", stopping at "The Path to Robust, Enforceable If-Then Commitments". He wrote in 2024, so he describes the companies' first frameworks.

- [[../Lenses/karnofsky-if-then-commitments-for-ai-risk-reduction|If-Then Commitments for AI Risk Reduction (Carnegie)]]

METR compares the frameworks twelve companies had published by late 2025. Read "Summary" and "Introduction" for the parts most share (grouped differently from the six parts above), then "Conditions for Halting Development Plans" for how real clauses are worded. Some clauses it quotes have changed since.

- [[../Lenses/metr-common-elements-of-frontier-ai-safety-policies|Common Elements of Frontier AI Safety Policies (METR)]]

In February 2026 Anthropic rewrote its framework. Researchers at GovAI, a governance research institute, set out what changed and weigh it. Read "Summary", "Reasons to be concerned" and "Reasons to be more positive".

- [Anthropic's RSP v3.0: How it Works, What's Changed, and Some Reflections (GovAI)](https://governance.ai/analysis/anthropics-rsp-v3-0-how-it-works-whats-changed-and-some-reflections)

Companies have also made pledges to governments. If you're unsure what they promised at the 2024 Seoul summit, read the eight numbered commitments on this UK government page.

- Optional: [Frontier AI Safety Commitments, AI Seoul Summit 2024 (UK government)](https://www.gov.uk/government/publications/frontier-ai-safety-commitments-ai-seoul-summit-2024/frontier-ai-safety-commitments-ai-seoul-summit-2024)

The cards cover the other two government-brokered pledges and two companies' own accounts of their frameworks.

- Going further: [How does Trump's White House AI accord work? (Al Jazeera)](https://www.aljazeera.com/news/2026/9/30/how-does-trumps-white-house-ai-accord-work): a short explainer on the September 2026 accord signed by six companies. Read "What does the White House Accord do and what doesn't it do?".
- Going further: [Voluntary commitments from leading AI companies (White House, July 2023)](https://bidenwhitehouse.archives.gov/briefing-room/statements-releases/2023/07/21/fact-sheet-biden-harris-administration-secures-voluntary-commitments-from-leading-artificial-intelligence-companies-to-manage-the-risks-posed-by-ai): the fact sheet announcing the first of these pledges. Read the list of commitments under its three headings.
- Going further: [[../Lenses/openai-our-updated-preparedness-framework|Our updated Preparedness Framework (OpenAI)]]: OpenAI's April 2025 summary of the second version of its framework, including who reviews its safeguards and when it may change its requirements. The whole post is short.
- Going further: [Anthropic's Responsible Scaling Policy: Version 3.0 (Anthropic)](https://www.anthropic.com/news/responsible-scaling-policy-v3): Anthropic's own account of what its policy was meant to achieve, what worked, and why it rewrote it. Read up to "Updating our Responsible Scaling Policy".
