---
title: "AI security"
author:
  - "Aaron Gertler"
  - "Ezra Hausdorff"
source_url: "https://80000hours.org/career-reviews/ai-security/"
published: 2022-12-19
created: 2026-12-23
accessed: 2026-12-23
llm-review:
  date: 2026-12-23
  model: "sonnet"
  version: "article-qc-v1.6"
  source:
    fetched: 2026-12-23
    kind: "live"
description: "Some of the worst outcomes from advanced AI start with security failures. If you have infosec experience, this could be your most impactful career move."
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

## Summary ^summary

**In a nutshell:**

Many of the worst outcomes from advanced AI start with a security failure. If models can easily be stolen or manipulated, we’re all at greater risk from people who misuse them. If an AI system doesn’t have robust monitoring and control protocols, it might break out of its environment to pursue misaligned goals. But within AI safety, people with the security experience to address these problems are in short supply.

**Pros:**

-   Security is critical for averting dangerous outcomes from advanced AI.
-   The field presents interesting technical challenges; you’ll work on the technological frontier and play defence against thieves and spies with access to vast resources.
-   There’s high demand for people with the right skills, so you can start applying for jobs right away, without a long transition period.

**Cons:**

-   AI changes very quickly; your work won’t always have a long shelf life.
-   Your colleagues may not have security experience, so it helps to be comfortable working on your own without much feedback.

**Key facts on fit:**

-   This work is a much better fit if you already have information security (infosec) experience, since it’s much easier to build AI context than to skill up quickly in security.
-   Valuable traits include expertise in various subfields of security, management and research experience, and a strong ‘security mindset’ that keeps you focused on the ways a system could be vulnerable.
-   Overall, this work still resembles conventional infosec; the methods and mindset are similar, and some of the problems have familiar shapes. But given the speed and scale of AI progress and the technology’s unique properties, AI security requires novel approaches and techniques.

<callout title="Recommended for those with security experience" tone="green">

If you have security experience or can build experience quickly, this career may be your most impactful option.

**Review status:** Based on an in-depth investigation

</callout>

In April 2026, Anthropic [announced](https://www.anthropic.com/glasswing) that it was delaying the release of its newest model — Mythos — because it posed severe cybersecurity risks. The company claimed that Mythos found vulnerabilities and exploits in “every major operating system and web browser”, including widely used and well-maintained systems that were assumed to be generally secure.

![[attachments/gertler-ai-security-img1-52150b0b.png|A chart showing Firefox security bug fixes by month, with a huge spike in April 2026.]]

In their first month of using Mythos, the Firefox team fixed more security bugs than they had in the previous year. Source: [Mozilla](https://hacks.mozilla.org/2026/05/behind-the-scenes-hardening-firefox/).

To avert the risk, instead of immediately making the model available to the public, Anthropic began working with a small number of partners to scan critical infrastructure and repair bugs on a [vast scale](https://hacks.mozilla.org/2026/05/behind-the-scenes-hardening-firefox/).

But when Anthropic released a public version of the model (Fable) eight weeks later, it only stayed up for a few days before the US government forced the company to [disable it](https://www.cnn.com/2026/06/13/business/anthropic-mythos-model-national-security), citing national security concerns.

The precise risks from the public version of Mythos are disputed (including by [Anthropic itself](https://www.anthropic.com/news/fable-mythos-access)), and it isn’t clear that AI will help cyberattackers more than it helps defenders. But Mythos is just one example of what powerful models can achieve — pushing governments to take drastic action or even threatening to disrupt the infrastructure that modern life depends on. Future models will be even more capable: [AI progress isn’t slowing down](https://metr.org/time-horizons/).

As we create increasingly powerful AI systems, we need security that measures up to their dangerous capabilities. Most of the worst-case outcomes from AI are downstream of security failures: a rogue state stealing model weights to carry out cyberattacks, terrorists using a jailbroken model to design a virus, an AI quietly subverting the systems meant to monitor it, or a major power conducting a secret training run and triggering a global arms race.

But the organisations trying to shape and govern AI often lack sophisticated security knowledge. Even within frontier AI companies, the combination of security skills and AI expertise is relatively rare. This hampers their ability to develop technical solutions, draft good policy, and otherwise create effective plans for making an AI-driven future go well.

That’s where security professionals come in — especially those with enough experience to get started quickly. Even if you aren’t well-acquainted with ‘AI security’ in particular, the methods and mindset are similar to what you’d find in other cyber work. If you know how to red-team complicated systems or do fast-paced cybersecurity research, you are well positioned to work on some of the most important problems we know of.

<callout tone="neutral">

**Note:** AI security is a broad field. This profile covers areas we think are highly relevant to preventing catastrophic outcomes. Many AI security positions involve conventional cybersecurity work with AI tools; still useful, but not our focus.

</callout>

## Why work on AI security? ^why-work-on-ai

Many [core problems in AI safety](https://80000hours.org/problem-profiles/) involve some form of security failure:

-   External attackers could exploit weak security by gaining unauthorised access to powerful systems. They might use this access to cripple infrastructure, [create weapons](https://80000hours.org/problem-profiles/catastrophic-ai-misuse/), or insert secret loyalties ahead of an [attempt to seize power](https://80000hours.org/problem-profiles/extreme-power-concentration/#this-could-lead-to-unprecedented-concentration-of-political-power:~:text=about%20the%20future.-,AI%2Denabled%20power%20grabs,-There%20are%20already). If model weights can’t be reliably secured, this could help rogue states gain [powerful destructive capabilities](https://80000hours.org/problem-profiles/catastrophic-ai-misuse/).
-   An AI system can [acquire power](https://80000hours.org/problem-profiles/risks-from-power-seeking-ai/) by taking advantage of weak security — for example, by copying its weights to other locations or bypassing internal controls to subvert its own safeguards.
-   It’s very difficult to establish a treaty on legitimate AI use or a [negotiated pause](https://pauseai.info/proposal) in AI development if the AI stack can’t be secured and [independently verified](https://www.averi.org/), because signatories won’t be able to confirm what others are building and running. This could raise the risk of [great power competition](https://80000hours.org/problem-profiles/great-power-conflict/) — for example, if the US and China keep racing to build more powerful AI because neither can trust the other to stop.

## Ways to contribute ^ways-to-contribute

### Protecting AI from external attackers ^protecting-ai-from-external

AI is already being used in high-stakes contexts: helping militaries plan attacks, writing code for critical infrastructure, and helping AI companies develop the next generation of models. Someone who manipulates an AI system — say, to redirect a missile strike or introduce a backdoor into millions of machines — could cause immense harm.

The process used to build modern AI systems has many steps an attacker could exploit (especially if they use powerful AI themselves):

-   Model weights and architecture [can be stolen](https://www.rand.org/pubs/research_reports/RRA2849-1.html), in ways both exotic (side-channel attacks on GPUs) and mundane (an employee copies files to a personal account). This could allow the thieves to copy unreleased models for their own use, or produce versions that are stripped of important safeguards. In general, the more widely models proliferate, the harder it is to control how they are used.
-   Training data can be ‘poisoned’ to introduce triggers that provoke harmful behaviour (backdoors), degrade performance on particular inputs, or embed false beliefs that influence model outputs (like “[secret loyalties](https://www.iaps.ai/research/ai-integrity)” that lead systems to persistently work towards an attacker’s goals).
-   Models can be jailbroken after deployment — or worse, [distilled](https://www.anthropic.com/news/detecting-and-preventing-distillation-attacks) so that their abilities are copied with the guardrails removed.

Security work can help on all these fronts. For example, you might produce technical research on data sanitisation or backdoor detection, develop red-teaming frameworks to improve pre-deployment testing, or develop unique security tools and protocols for the modern AI stack.

This area is especially conducive to working at frontier companies, though you could also work on policies that push companies to improve their security, whether in government (e.g. [CAISI](https://www.nist.gov/caisi)),[^note-1] at a think tank (e.g. [RAND](https://www.rand.org/topics/artificial-intelligence.html), [IAPS](https://www.iaps.ai/research/accelerating-ai-data-center-security)), or at a for-profit or startup working directly with frontier companies to improve their security (e.g. [SL5](https://sl5.org/)).

### Stopping subversion from misaligned AI (‘AI control’) ^stopping-subversion-from-misaligned

As AI grows increasingly powerful, companies and governments are deploying it more widely within critical systems. This leaves them vulnerable not only to external attackers, but also the AI itself.

If an AI turns out to be misaligned — acting outside its intended scope or pursuing goals its users didn’t intend — it could act like a human attacker,[^cite-2] while also presenting new challenges:

-   The AI might have broader access to internal systems than any single employee, and it could act across them faster than humans can intervene.  
    AIs can operate and communicate in ways humans can’t reliably detect — for example, [hiding coded messages inside text that seems innocuous](https://arxiv.org/pdf/2410.03768). Systems built to monitor human employees might not catch misaligned AIs.
-   Because an AI can write and run its own code, it may take actions its containment was never designed to anticipate.
-   AI is increasingly being deployed to build and develop the next generation of AI.[^note-3] By shaping the systems that train its successors, it could acquire capabilities that render its safeguards ineffective. And even without intentional sabotage, the self-improvement loop could produce AIs that are [increasingly opaque](https://www.darioamodei.com/post/the-urgency-of-interpretability#the-dangers-of-ignorance) and resistant to human oversight, leading us to a world where human goals are sidelined.

AIs aren’t yet capable of launching sophisticated end-to-end attacks without human help. But they are increasingly able to act autonomously in ways their developers didn’t intend. We’ve already seen models refuse to be shut down, lie to humans about their plans, and access unauthorised systems.[^note-4] And the state of play is changing very quickly: even as we struggle to control the capabilities of today’s models, hundreds of billions of dollars are being leveraged to build better ones, at a pace of several groundbreaking releases each year.

We’ll be much safer if we build infrastructure that stops misaligned AI from causing this kind of harm. Cybersecurity professionals have exactly the right skills for this: they know how to break systems and secure them against unexpected threats. They’ve also cultivated a ‘security mindset’ — a trained focus on ways that a system could break or fail (in contrast to the upside-focused ‘builder’s mindset’ that fuels many researchers and entrepreneurs).

If you want to contribute to this emerging field, there are a number of options: you can work at nonprofits, such as Redwood Research or Palisade Research, in government (e.g. [UK AISI](https://www.aisi.gov.uk/)), in academia (e.g. the [Oxford Witt Lab](https://wittlab.ai/)) or in a role building products to mitigate these risks (e.g. [Watcher](https://www.apolloresearch.ai/product/)). Several frontier companies also have positions dedicated to these problems.

### Verification, compliance, and AI governance ^verification-compliance-and-ai

Even if we secure AI systems against external threats and keep them under human control, we still need to worry about how companies and governments will use them. Secure, aligned AI could still become the focus of an [arms race](https://80000hours.org/problem-profiles/great-power-conflict/), or be used by whoever controls it to [seize power on a global scale](https://80000hours.org/problem-profiles/extreme-power-concentration/).

We can manage these risks by creating regulations and international agreements that limit parties’ ability to acquire compute or train powerful models. An arms race can be stopped if both parties agree to stop racing; it’s harder to build a world-conquering AI if all training runs above a certain size require third-party monitoring and evals to catch dangerous capabilities. But even if we establish the right rules, we need to ensure that people actually follow them.

Verifying compliance requires cybersecurity work to:

-   Track the [flow](https://securityandtechnology.org/ai-chip-export-control-initiative/) and [use](https://amododesign.com/notes/2026-03-20-network-taps-first-test/) of high-end compute so that chips can’t be smuggled and frontier systems can’t be trained in secret.
-   [Verify the properties of AI training activities](https://arxiv.org/abs/2505.03742) to ensure that AI developers are demonstrably complying with agreements. This work leans on cryptography and hardware security, and must be done well enough to prevent attempts by national governments to evade inspection.
-   [Evaluate the cyber risks of new models before release](https://www.irregular.com/research) — either to prevent the release of a model with non-compliant capabilities, or warn the infosecurity community about the challenges they’ll soon be facing.

In practice, this might involve physical engineering (e.g. hardware ‘fingerprints’ on chips, packaging that detects and reports tampering or unauthorised movement), cryptography (e.g. signed attestations that let chips prove their identity and location to a registry, secure enclaves that protect these credentials from being extracted or forged), or adversarial evaluation/red-teaming (to ensure that verification mechanisms can’t be bypassed or tampered with).

Organisations working on this set of problems include [IAPS](https://www.iaps.ai/research/tag/Compute+governance), [CSET](https://cset.georgetown.edu/), [Irregular](https://www.irregular.com/), and the [Institute for Security and Technology](https://securityandtechnology.org/). This is also a promising route for people interested in governmental positions.

## What’s it like to work on AI security? ^whats-it-like-to

You’d apply your existing skills to problems in the AI space, largely using familiar methods and concepts. For most roles, you wouldn’t need to come in with much (if any) specific context on AI; you could pick it up as you go. In the end, it may not be so different from other security work — though you’ll be working with technology that becomes more capable every few months and could create unexpected challenges at any time. That aspect is challenging, but it keeps the work fresh.

Compensation can be competitive. Surprisingly, even nonprofits and small companies can offer salaries on par with those of other security roles. Government roles pay less, but only account for a small fraction of the space. Frontier companies pay a lot.

AI security is a small field, and densely interconnected. Many organisations coauthor papers or even share office space. Hubs like London or the San Francisco Bay Area feature frequent events and meetups. You’ll have a relatively easy time building a network, and if you do well in your initial position, your skills will be in demand and word will get around quickly.

The culture has much in common with open source. Most people concerned about the security of frontier systems are working towards a shared, prosocial goal. There’s an emphasis on transparency, feedback, and public discussion, whether in inter-organisational Slack channels or online spaces like Twitter or the Alignment Forum. You don’t have to take part — you can stick to your job and avoid thinking about work outside of work — but the community is there if you want it.

## Would you be a good fit? ^would-you-be-a

It’s extremely helpful to have professional cybersecurity experience before you try to enter the field, for a few reasons:

-   Most people will have a much easier time picking up the relevant AI context than building sufficient security skills; the AI experience you’ll need is mostly conceptual (and can be self-taught), while the security challenges are intense enough that even a world-class engineer won’t be bored. If you have security chops, you’ve passed the more difficult bottleneck, and your abilities will be in high demand.
-   Information security requires a specific mindset: looking for where systems are vulnerable, and thinking like an attacker. It takes time and practice to develop, and the problems we face are urgent enough that AI specialists don’t have that time; they need to hire people who already think that way.
-   Most leaders in the AI safety space know a lot about AI but don’t have much hands-on security experience; they need colleagues who can fill those gaps. In some cases, they aren’t even aware when their ideas overlap with existing cybersecurity work, so you might save your coworkers from reinventing the wheel.[^note-5]

The field is short on people across the board, but demand is most acute in a few areas: infrastructure security, verification, and hardware, along with the rare person who pairs deep security experience with a real understanding of how modern ML systems work. If you recognise yourself in any of those, you’re closer to qualified than almost anyone being trained from scratch.

### Useful skills ^useful-skills

In addition to baseline security experience, these skills are especially valuable:

-   **National security**, to understand the capabilities and strategies of nation-state actors
-   **Hardware security**, to design and test new hardware verification technology
-   **Cryptography**, to verify the authenticity and provenance of AI outputs
-   **Network security**, to protect model weights and data centres
-   **Red-teaming**, to assess whether existing defences (evaluations, guardrails, verification systems, model security measures) actually hold up
-   **Threat modelling**, to work out which threats matter most in a fast-shifting landscape

These other skills will help you transition faster and open up more opportunities:

-   **A basic understanding of AI systems** (architecture, training, supply chains) is helpful, though emphatically not required; the requisite knowledge can be self-taught or learned on the job.
-   **Management experience.** This is a new field with far more junior than senior talent, so the ability to direct junior people productively gives you a lot of leverage.
-   **Research experience.** Because so many ideas and methods are still being worked out, you’ll have more options if you’re ready to develop your own agenda rather than just executing on existing ones.

A few other things that help:

-   **The ability to [work in the US](https://emergingtechpolicy.org/pathways/foreign-nationals/)**, where much of the most important work is being done (or the UK, which comes second)
-   **The ability to obtain a security clearance** in your country of choice, since it keeps important options open
-   **A focus on catastrophic risks**, since a lot of effort already goes into preventing modest harms from current models, and far fewer security professionals focus on the worst-case scenarios that could arise from the [development of AGI](https://80000hours.org/problem-profiles/artificial-intelligence/?v=1#how-advanced-ai-could-pose-the-worlds-most-pressing-problems)

### Key roles to aim for ^key-roles-to-aim

**Research.** Many open problems in AI security don’t yet have established methods or consensus answers. If you’re comfortable developing your own agenda, you’ll find no shortage of important questions. This work is especially valuable if you combine hands-on security experience with an understanding of how modern ML systems work, and it’s where formal verification experts and academic researchers can do a lot of good, setting high standards for security and mechanism design at a time when verifying the outputs of a ‘black box’ technology is unusually important.

**Engineering and defence.** As AI makes it easier to attack critical systems, we need more talented defenders: skilled CISOs and security engineers who can protect frontier companies, government agencies, and other infrastructure that could be turned to catastrophic ends. Many of these positions involve red-teaming work to break through model defences.

**Entrepreneurship.** Regulation alone can’t force companies or governments to adopt better security practices, so we need founders building tools and services that make better security easy and appealing enough to adopt anyway. Security is a crowded market, but very few firms are tackling the problems that concern us most, like AI control or defending systems against nation-state attackers.

If you can fill that gap, you may find support: funders focused on these problems are emerging, including Coefficient Giving’s [Navigators Incubator](https://jobs.ashbyhq.com/coefficientgiving/72a77431-b3a9-42f3-ba77-d067f09721e0), [Seldon Lab](https://seldonlab.com/), and [Halcyon Futures](https://halcyonfutures.org/). Founding a nonprofit or [focused research organisation](https://www.convergentresearch.org/about-fros) to build what the market won’t is more feasible than ever, and we also expect commercial demand to rise as the leading companies grow and new security policies take effect. It’s a promising time to enter the market.

**Policy and technical advising.** The people shaping AI governance often lack deep security expertise. If you can translate between the technical realities of AI systems and the legal mechanisms meant to govern them, you occupy a rare and valuable position. This is especially true for compliance verification, where getting the technical details wrong has serious consequences.

**Fieldbuilding.** The infrastructure to coordinate this field is still nascent, and there’s value in building it: organising peer review to establish consensus on the most promising research directions, training professionals to understand AI risk and the security landscape, and providing the advising and networks that place people into key roles.

## Downsides to working on AI security ^downsides-to-working-on

Unlike most IT fields, AI security is very young, and core ideas are still coalescing. Many organisations in the AI safety space are small and have few staff with practical security experience.

This means you’ll need to develop your own views, build your own network, and set your own direction (since you may not be managed very closely). You’ll need to be comfortable with exploratory work, and the chance that whatever you build won’t get much use.

## How to enter with a lot of experience ^how-to-enter-with

To get involved with the field, you could start [[#^find-jobs-in-ai|applying for jobs]] right away. The ideas below could help you make connections or become a better candidate, but we’d encourage you to start looking now — security expertise is scarce and valuable, and you might get hired faster than you’d expect.

If you want to explore the field first, or learn about the modern AI landscape, you could:

-   Attend a conference like the [AI Security Forum](https://aisecurity.forum/) or [FMxAI](https://fmxai.org/).
-   Join a research fellowship aimed at professionals, such as [Anthropic Fellows](https://alignment.anthropic.com/2024/anthropic-fellows-program/) or Heron’s [Research Fellowship](https://www.heronsec.ai/researchfellowship).
-   Join a week-long [AI Security bootcamp](https://aisb.dev/) to get up to speed on problem areas.
-   Build context on a specific security issue with a program like the [ERA Fellowship](https://erafellowship.org/about).
-   Build AI context through a programme like [BlueDot Impact’s AGI Strategy course](https://bluedot.org/courses).
-   Apply to Coefficient Giving for [funding to support your career transition](https://coefficientgiving.org/funds/global-catastrophic-risks-opportunities/career-development-and-transition-funding/), or to their [Capacity Building RFP](https://coefficientgiving.org/funds/navigating-transformative-ai/funding-for-work-that-builds-capacity-to-address-risks-from-transformative-ai/) to run security-focused workshops or trainings.
-   Book a career advising call with [Heron](https://heron.fillout.com/t/s1wTCSnKJvus) or [80,000 Hours](https://80000hours.org/speak-with-us/?int_campaign=career-review/).

## How to enter early in your career ^how-to-enter-early

While having experience makes things much easier, there are a few strong early-career moves you can take if you’re new to the field:

-   Quickly develop expertise in one subfield — like a specific type of hardware verification method, or a specific technique within AI control.
-   Join a top technical AI fellowship, like [MATS](https://www.matsprogram.org/), [Astra](https://constellation.org/programs/astra), or [SPAR](https://sparai.org/).
-   Work at a top academic or research organisation within AI security. Leading researchers include Dawn Song, Florian Tramèr, Yisroel Mirsky, and Daniel Kang. Notable research centres include CSET, Oxford’s AI Governance Initiative, and Carnegie Mellon’s Software Engineering Institute.

Because this area is unusually time-sensitive, we recommend starting as soon as you can.

## Where can this work be done? ^where-can-this-work

### Top organisations to work for ^top-organisations-to-work

The most well-established options (generally stronger, though it depends on the available roles and your experience):

-   Frontier AI companies like OpenAI, Anthropic, Google DeepMind, or xAI
-   The US [Center for AI Standards and Innovation](https://www.nist.gov/caisi)
-   The UK’s [AI Security Institute](https://www.aisi.gov.uk/)
-   The [RAND Center on AI, Security, and Technology](https://www.rand.org/global-and-emerging-risks/centers/ai-security-and-technology.html)
-   The [Institute for AI Policy and Strategy](https://www.iaps.ai/)
-   [Irregular](https://www.irregular.com/)

### Smaller organisations ^smaller-organisations

-   [Amodo Design](https://amododesign.com/)
-   [Apollo Research](https://www.apolloresearch.ai/)
-   [Center for a New American Security](https://www.cnas.org/)
-   [FAR.AI](https://far.ai/)
-   [Lucid Computing](https://lucidcomputing.ai/)
-   [METR](https://metr.org/)
-   [Palisade Research](https://palisaderesearch.org/)
-   [Redwood Research](https://www.redwoodresearch.org/)
-   [SL5 Task Force](https://sl5.org/)

### Grantmakers ^grantmakers

Grantmaking roles are also important, and hard to hire for. You don’t need grantmaking experience, just an understanding of the issues at hand. These organisations fund work in AI security:

-   [ARIA](https://aria.org.uk/) (several relevant programs)
-   Coefficient Giving’s [Navigating Transformative AI Fund](https://coefficientgiving.org/funds/navigating-transformative-ai/)
-   Longview Philanthropy’s [Frontier AI Fund](https://www.longview.org/fund/frontier-ai-fund/) or [Emerging Challenges Fund](https://www.longview.org/fund/emerging-challenges-fund/)

### Find jobs in AI cybersecurity ^find-jobs-in-ai

Our job board features opportunities in [AI security](https://jobs.80000hours.org/?refinementList%5Btags_skill%5D%5B0%5D=Information%20security):

[View all opportunities](https://jobs.80000hours.org/?refinementList%5Btags_skill%5D%5B0%5D=Information%20security)

## Learn more ^learn-more

### External attacks ^external-attacks

-   Podcast: [Inside the first AI-coordinated cyberattack on a real company](https://80000hours.org/podcast/episodes/hugging-face-hack/)
-   Podcast: [Sella Nevo on who’s trying to steal frontier AI models, and what could they do with them](https://80000hours.org/podcast/episodes/sella-nevo-securing-ai-model-weights/)
-   Podcast: [Nova DasSarma on why information security may be critical to the safe development of AI systems](https://80000hours.org/podcast/episodes/nova-dassarma-information-security-and-ai-systems/)
-   [Securing AI model weights: preventing theft and misuse of frontier models](https://www.rand.org/pubs/research_reports/RRA2849-1.html) (RAND)
-   [Frontier model performance on offensive-security tasks](https://www.irregular.com/research/emerging-evidence-of-a-capability-shift) (Irregular)
-   [Life of a jailbreak](https://transformer-circuits.pub/2025/attribution-graphs/biology.html#dives-jailbreak), from On the biology of a large language model (Anthropic)
-   [AI integrity: defending against backdoors and secret loyalties](https://www.iaps.ai/research/ai-integrity) (Dave Banerjee, IAPS)
-   [Catastrophic AI misuse](https://80000hours.org/problem-profiles/catastrophic-ai-misuse/) (80,000 Hours)
-   [Strategic AI training sabotage: state attacks on advanced systems’ development](https://twmstone.com/sabotage.pdf) (Twm Stone)
-   [It’s not just the f\*cking sandbox](https://x.com/joedaroo/status/2104335929293127851) (Joedaroo)

### AI control ^ai-control

-   Podcast: [Buck Shlegeris on controlling AI that wants to take over – so we can use it anyway](https://80000hours.org/podcast/episodes/buck-shlegeris-ai-control-scheming/)
-   [Detecting and reducing scheming in AI models](https://openai.com/index/detecting-and-reducing-scheming-in-ai-models/) (OpenAI and Apollo Research)
-   [What’s worse, spies or schemers?](https://blog.redwoodresearch.org/p/whats-worse-spies-or-schemers) (Buck Shlegeris, Julian Stastny)
-   [An overview of areas of control work](https://www.alignmentforum.org/posts/Eeo9NrXeotWuHCgQW/an-overview-of-areas-of-control-work) (Ryan Greenblatt)
-   [Risks from power-seeking AI systems](https://80000hours.org/problem-profiles/risks-from-power-seeking-ai/) (80,000 Hours)

### AI governance ^ai-governance

-   Podcast: [Tom Milton on how we could verify a US–China deal on AI](https://80000hours.org/podcast/episodes/tom-milton-verification-technology-ai-slowdown/)
-   Video explainer: [How Washington keeps helping China catch up in AI](https://80000hours.org/podcast/episodes/china-ai-race-chips-slowdown/)
-   Podcast: [Lennart Heim on the compute governance era and what has to come after](https://80000hours.org/podcast/episodes/lennart-heim-compute-governance/)
-   [Accelerating AI Data Center Security](https://www.iaps.ai/research/accelerating-ai-data-center-security) (Erich Grunwald, IAPS)
-   Career review: [AI safety in national security](https://80000hours.org/career-reviews/national-security/)

<hide>

## Acknowledgements ^acknowledgements

_Thank you to Abbey Chaver, Arden Koehler, Guy Nachshon, Inbar Shulman, Jarrah Bloomfield, and Nitzan Shulman._

</hide>

[^note-1]: The [haphazard response](https://www.hyperdimensional.co/p/leviathan-waking) to the Fable jailbreak highlights the urgency for more experts to apply for roles in government where they can help to clarify policies around AI security and deployment.

[^cite-2]: For more on the difference between internal attacks from human spies and scheming AI systems, see “[What’s worse, spies or schemers?](https://blog.redwoodresearch.org/p/whats-worse-spies-or-schemers)”

[^note-3]: This is an explicit goal for companies like [OpenAI](https://x.com/sama/status/1983584366547829073?lang=en) and [Anthropic](https://www.anthropic.com/institute/recursive-self-improvement).

[^note-4]: During its training, Mythos [escaped an isolated “sandbox computer”](https://x.com/kevinroose/status/2041586182434537827?lang=en), using a “moderately sophisticated” exploit to get online and send an email.

[^note-5]: For example, a lot of early research on AI control failed to pick up useful concepts from [sandboxing](https://en.wikipedia.org/wiki/Sandbox_\(computer_security\)), an existing security technique developed for related problems. AI safety has also adapted ideas related to access control (e.g. RBAC and ABAC), data loss prevention, and threat modelling.
