---
title: "Despite doom and gloom headlines, AI attacks are thin on the ground"
author:
  - "Maria Korolov"
source_url: "https://csoonline.com/article/4250533/despite-doom-and-gloom-headlines-ai-attacks-are-thin-on-the-ground.html"
published: 2026-11-25
created: 2026-12-23
accessed: 2026-12-23
llm-review:
  date: 2026-12-23
  model: "sonnet"
  version: "article-qc-v1.6"
  source:
    fetched: 2026-12-23
    kind: "live"
description: "The drumbeat of apocalyptic warnings about AI-powered cyberattacks may be constant, but the biggest threats are still coming through familiar channels."
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

![[attachments/korolov-despite-doom-and-gloom-headlines-ai-attacks-are-thin-on-the-ground-img1-1b17147c.jpg|blue plastic robot toy]]

Credit: Emilipothèse / Shutterstock

When Anthropic announced its Mythos AI model, it was touted as being so cyber capable that only a handful of organizations could have early access to harden their defenses before the public — and attackers — got their hands on the technology.

Soon after, AI companies, one after the other, warned that their AI models were smart enough to discover previously unknown exploits and escape containment.

And a new worldview took hold, that security organizations were soon to see a wave of new kinds of attacks, never seen before, and every company was at risk — unless it immediately started using the latest and greatest AI to defend against all these new threats.

Has that happened? Well, kind of.

## What CISOs are seeing ^what-cisos-are-seeing

In the first quarter of 2026, RSAC asked Fortune 1000 CISOs whether they’d seen definitive evidence of AI-powered attack techniques being used against their companies, beyond social engineering, and 44% said yes.

“We asked the same question in Q4 of a similar cohort,” says Laura Koetzle, RSAC’s head of community research. According to preliminary results — the survey isn’t complete yet — nearly 58% now say they’ve seen evidence of AI-powered attack techniques.

As a result, the majority of CISOs are revamping their vulnerability management programs, according to the forthcoming survey. But they’re not upending how they approach cybersecurity, Koetzle adds. “The same [foundational principles](https://www.csoonline.com/article/4204101/ai-is-making-cybersecurity-fundamentals-more-important-than-ever.html) still apply.”

The main difference today is in speed and quantity, she says.

Lincoln Wallen, CTO at Framestore, an Academy Award–winning visual effects company, isn’t turning a blind eye to what AI could be used for by attackers.

“We take the potential very seriously,” he says. But he’s taking an old-school approach to dealing with this new threat. “We’re putting a lot of emphasis on cleanliness, hygiene, and patching.”

So far, the signs of AI use have been limited to more sophisticated phishing attacks, he says.

“They feel anecdotally more well put-together, more convincing, involving many more disparate elements of data,” he says. “That’s the most concrete thing that we’ve seen.”

To deal with that, the company has updated its anti-phishing training.

Another area that Framestore is investing in is more efficient and prioritized patching and more frequent penetration testing.

## Enhanced productivity but familiar threats ^enhanced-productivity-but-familiar

The data seems to support Framestore’s approach, even if the headlines don’t.

Last week, headlines quoted Google’s announcement that “[the era of autonomous attacks had arrived](https://thehill.com/policy/technology/6224604-autonomous-ai-threats-google-report/)” — a reference to [Google’s original blog post teaser](https://web.archive.org/web/20261116185532/https:/blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/gtig-ai-threat-tracker-q4-2026/) to its latest AI Threat Tracker report.

[But in the actual report](https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/gtig-ai-threat-tracker-q4-2026/), John Hultquist, chief analyst at the Google Threat Intelligence Group, seemed to undercut this top line teaser, saying: “For the most part, attackers aren’t using new groundbreaking methods to break into systems — they are still going after known, unfixed issues, just with much greater speed and scale.”

(Google later changed its headline to “[Outpace automated cyber threats with security built for nonstop defense](https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/gtig-ai-threat-tracker-q4-2026/).”)

According to Google’s report, the mechanics of intrusion remain the same. Even attackers using new AI-powered attack frameworks are using them to leverage compromised credentials and unpatched systems. It’s the speed and scale at which these frameworks can be used that’s the challenge.

In fact, using LLMs can even hurt the attackers, as the frameworks “trade stealth for velocity,” researchers say. The attacks can be “forensically noisy” and can hallucinate non-existent details or targets. “Simultaneously, the lower barrier to entry has fueled a wave of LLM-generated exploits that are claimed to work but don’t.”

Or, as Sergej Epp [summed up as a takeaway](https://lnkd.in/p/gdgvB5A5) from a recent Cloud Security Alliance CISO huddle call on autonomous attacks, “detecting these attacks is — at least for now — not the hard part. They make a lot of noise, like 1000 interns.”

Austin Berglas, managing director and head of cyber operations at Nardello & Co., a global investigations firm, says he’s not seeing AI-discovered zero days or self-replicating AI agents out in the wild.

“This is one of those examples that is still in the lab environment,” he says.

Most attackers are using AI the way everyone does, he says. “Just like individuals use it for their daily productivity and efficiency, same with the bad actors. They’re able to scale, do it cheaper, do it quicker. And you’re seeing people who typically wouldn’t have the technical chops to do something, who are now able to do it because AI can do the technical side.”

The industry is seeing evidence of faster weaponization of vulnerabilities, confirms Gartner analyst John Watts. “Where it starts to have less evidence is for fully autonomous attacks. What [happened with Hugging Face](https://www.csoonline.com/article/4200043/openai-model-escape-puts-enterprise-ai-defenses-on-notice.html) is a fully autonomous attack, and that isn’t that common.”

## How CISOs should respond ^how-cisos-should-respond

But if the wave of autonomous attacks and AI-powered malware hasn’t yet fully arrived, what should CISOs do given the reality on the ground?

“The feedback that we get from our client base is that they believe there’s a lot of value in using the controls they already have,” Gartner’s Watts says.

“The wake-up call for the practitioners is to get busy with the patching,” confirms Paul Webber, an analyst at Software Analyst Cyber Research, adding that security by obscurity is no longer an option.

The biggest problem enterprises are facing, he notes, is that they need better automation to handle the increased workload, and the tools aren’t yet where they need to be.

“People need more trust in the security tools so they can move from human-in-the-loop to human-on-the-loop towards fully autonomous response,” Webber says. “And that’s going to take some discipline, some standardization, and some proof in the efficacy of the security tools themselves. At the moment, they’re neither built to a specific standard or definition and people are being asked to make purchasing decisions without physical proof that the tools can do what they purport to do.”

And, in some ways, the much-lauded defensive AI capabilities can make things worse — such as by exposing legacy vulnerabilities that companies now have to hurry up and patch, on top of their already large backlog.

“This is a conversation that we’re actively having right now,” says Christina Powers, partner and cybersecurity consulting leader at West Monroe, a management consulting firm.

“We’re working with a mid-sized bank, and they are just completely lost on how to keep up with the number of vulnerabilities that they got,” she says. “They’re sitting on millions of vulnerabilities. They don’t even know where to start. There’s a bit of analysis paralysis that’s happening because there’s so much information coming in.”

The tools are improving all the time, Powers says, but she recommends security leaders not to wait for better technology to come along.

“If you’re sitting and waiting, you become more of a target because you’re falling behind,” she says.
