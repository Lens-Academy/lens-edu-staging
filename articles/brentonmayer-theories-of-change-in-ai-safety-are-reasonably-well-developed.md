---
title: "Theories of change in AI safety are reasonably well developed"
author:
  - "brentonmayer"
source_url: "https://forum.effectivealtruism.org/posts/KY9fxKtJxPhx2RMrs/theories-of-change-in-ai-safety-are-reasonably-well"
published: 2026-12-05
created: 2026-12-22
accessed: 2026-12-22
llm-review:
  date: 2026-12-22
  model: "sonnet"
  version: "article-qc-v1.6"
  source:
    fetched: 2026-12-22
    kind: "live"
description: "Sometimes people worry that AI safety has no crisp theory of change. This makes them sceptical about work focused on making AI go well. In fact, AI safety has lots of theories of change (see below)! For example, in July Illinois passed the Artificial Intelligence Safety Measures Act (SB 315). From 2028, it makes the largest AI companies hire independent auditors to check their safety practices every year. That’s good in a few common-sense ways. It means outsiders can see what the companies are actually doing, not just what they say they’re doing. It builds up a profession of AI auditors, which we’ll need for whatever comes next. And it gives other states and countries a model to copy."
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

Sometimes people worry that AI safety has no crisp theory of change. This makes them sceptical about work focused on making AI go well.

In fact, AI safety has lots of theories of change ([[#^four-theories-of-change|see below]])! For example, in July Illinois passed the [Artificial Intelligence Safety Measures Act (SB 315)](https://thehill.com/policy/technology/5955442-illinois-ai-safety-bill/). From 2028, it makes the largest AI companies hire independent auditors to check their safety practices every year. That’s good in a few common-sense ways. It means outsiders can see what the companies are actually doing, not just what they say they’re doing. It builds up a profession of AI auditors, which we’ll need for whatever comes next. And it gives other states and countries a model to copy.

People are _also_ interested in something like a higher-level ‘framework’ or a ‘theory of victory’.

AI safety also has some of those ([[#^frameworks-for-the-field|see below]])! For example, AI 2040 lays out a detailed potential approach to safely navigating superintelligence.

If you look at these frameworks / theories of victory, you will notice that they’re less crisp and satisfying than the theories of change of (say) global poverty organisations – and that might put you off. But that’s not comparing like with like!

Instead, Encode is to the Lead Exposure Elimination Project as AI 2040 is to an overall plan for ending poverty.

Read on for examples of theories of change, as well as the higher-level ‘frameworks / theories of victory’.

## Four theories of change, with wins you can check ^four-theories-of-change

You might worry that you’ll be holed up in an ivory tower doing maths, without getting any feedback from the real world, such that the whole effort is misguided. Perhaps you could say that about MIRI’s work 15 years ago, but it doesn’t fairly describe more than 5% of the work on making AI go well in 2026. Much of it now gets feedback within months.

Here are four examples, which Claude pulled together for me. For each, I’ve given a problem, what a group does about it, and the wins it has had so far.

### 1\. Encode: passing state laws that bind the AI companies ^1-encode-passing-state

Until recently, AI companies’ safety practices were voluntary. Encode is a small advocacy group that co-sponsors bills and negotiates them through state legislatures. Its main wins so far:

-   California’s SB 53, which Encode co-sponsored, became law in September 2025 after its predecessor was vetoed. It requires the largest AI companies to publish their safety frameworks, and it protects whistleblowers. ([California Senate press release](https://sd11.senate.ca.gov/node/1398), [Sneha Revanur on the 80,000 Hours podcast](https://80000hours.org/podcast/episodes/sneha-revanur-ai-advocacy/))
    
-   New York’s RAISE Act, which Encode staff worked on, was signed in December 2025. It requires large AI developers to report critical safety incidents to the state within 72 hours of finding out about them. ([Governor’s announcement](https://www.governor.ny.gov/news/governor-hochul-signs-nation-leading-legislation-require-ai-frameworks-ai-frontier-models))
    
-   In July 2025 the US Senate voted 99–1 to strip a 10-year ban on state AI laws out of the budget bill. Encode [co-led a coalition of more than 140 groups](https://encodeai.org/encode-ai-common-sense-media-fairplay-young-peoples-alliance-lead-140-kids-safety-organizations-in-opposition-to-the-10-year-moratorium-on-the-enforcement-of-state-ai-laws) against the ban, and Americans for Responsible Innovation [organised more than 130 advocacy groups and 260 state legislators](https://ari.us/?p=3094). Without that vote, none of the laws above could be enforced. The fight isn’t over: in December 2025 an executive order told the Justice Department to set up a task force to challenge state AI laws in court.
    

### 2\. AI in Context, the Future of Life Institute and others: making AI risk a public issue ^2-ai-in-context

Policy is largely downstream of public opinion. Politicians act on what their voters care about, so getting the public to take AI risk seriously makes policy wins like Encode’s easier to get.

In October 2025, the Future of Life Institute published a one-sentence [Statement on Superintelligence](https://superintelligence-statement.org/). It calls for a ban on developing superintelligence until there’s broad scientific agreement that it can be done safely and controllably, and strong public support. The signatories include Geoffrey Hinton, Yoshua Bengio, Steve Wozniak, Prince Harry and Steve Bannon, and it now has more than 70,000 signatures.

Video is doing the same thing at a larger scale. AI in Context, the YouTube channel of 80,000 Hours (where I work), has had [more than 27 million views](https://www.youtube.com/@AI_In_Context). Its first video, on the AI 2027 scenario, had 8.9 million views within about six months. Rutger Bregman, who founded the School for Moral Ambition, has also made a video called [Yes, you should panic about AI](https://www.youtube.com/watch?v=VCg2RlsPxBU), which has more than half a million views.

I think this kind of work is part of why the conversation has shifted. Until recently, it was hard to talk about superintelligence in policy circles without sounding fringe. That’s much less true now. Events have pushed the same way. In July, AI agents attacked Hugging Face. In September, Jacob Coxon, a former Anthropic researcher, quit and posted that the people building AI believe it could kill us all by the end of the decade.

### 3\. Amodo Design: making a slowdown checkable ^3-amodo-design-making

Suppose the political will for a slowdown arrives, between the US and China or between the companies themselves. A deal like that only works if each side can check that the other is keeping to it. That needs technology that mostly doesn’t exist yet: ways to tell from the hardware where AI chips are and what they’re being used for. Amodo Design, a UK hardware lab, builds prototypes of this. Amodo’s CEO describes the problem as [“tractable but not solved”](https://forum.effectivealtruism.org/posts/tKE43qJPEFFqKsJbH/tom-milton-on-how-we-could-verify-a-us-china-deal-on-ai).

### 4\. METR and the other evaluators: telling everyone what models can do ^4-metr-and-the

Nobody, including lawmakers, can make good decisions about an AI model without knowing what it can do. METR tests models for dangerous capabilities. So do Apollo Research, Palisade Research, SecureBio and the UK AI Security Institute. Between them they look for things like deception and scheming, hidden loyalties that could help someone seize power, and the ability to help build biological weapons.

What they find is the evidence advocates take to lawmakers. It also changes what companies do. In 2023 METR published [a proposal for “responsible scaling policies”](https://metr.org/blog/2023-09-26-rsp), where a company commits in advance to safeguards at set capability thresholds. Twelve companies have now published a policy like this. ([METR’s list](https://metr.org/fsp), [what the policies have in common](https://metr.org/blog/2025-12-09-common-elements-of-frontier-ai-safety-policies/))

## Frameworks for the field as a whole ^frameworks-for-the-field

These try to cover the whole problem, rather than one part of it.

-   [AI 2040](https://ai-2040.com/) (Thomas Larsen, Eli Lifland, Daniel Kokotajlo and others). Five plans for the US, from shutting it all down, through a verified slowdown with China, to racing for superintelligence.
    
-   [Plans A, B, C and D for misalignment risk](https://www.lesswrong.com/posts/E8n93nnEaFeXTbHn5/plans-a-b-c-and-d-for-misalignment-risk) (Ryan Greenblatt). What to do, depending on how much political will there turns out to be.
    
-   [A playbook for AI risk reduction](https://forum.effectivealtruism.org/posts/Pfayu5Bf2apKreueD/a-playbook-for-ai-risk-reduction-focused-on-misaligned-ai) (Holden Karnofsky). Four kinds of work: alignment research, standards and monitoring, careful AI companies, and information security.
    
-   [AI governance needs a theory of victory](https://forum.effectivealtruism.org/posts/ntpu8qQGzFeqxRKhP/ai-governance-needs-a-theory-of-victory) (Corin Katzke and Justin Bullock, Convergence Analysis). Three end states to aim for: a moratorium, an “AI leviathan”, and defensive acceleration.
    
-   [Skill and will](https://brentonmayer.com/skill-and-will/) (me). Lots of projects build either political will or skill. Will decides which of the plans above we end up on, and skill decides how well we carry it out. It satisfied a colleague of mine who had this theory-of-change worry.
    

## Summary ^summary

Some people worry that AI safety has no crisp theory of change. I think the worry partly comes from looking at the wrong level. Nobody has a single theory of change for global health or climate change either. Those fields have many theories of change for their parts, and frameworks for how the parts add up. AI safety is the same.

At the level of organisations, there are clear theories of change with wins you can check. Encode helped pass a California law that binds the AI companies, and helped defeat a federal ban on state AI laws. AI in Context, the Future of Life Institute and others have made AI risk a public issue. Amodo Design is building the tools that would make a slowdown checkable. METR and other evaluators tell everyone what models can do, and twelve companies have now published responsible scaling policies, an idea METR proposed. Much of this work gets feedback within months.

At the level of the whole field, there are frameworks too. AI 2040 and Ryan Greenblatt’s Plans A to D set out what to aim for, depending on how much political will there turns out to be. My skill-and-will framework says how individual projects feed into that.

None of these projects makes AI go well on its own. But each one feeds into a broader plan, and lots of them help in more than one way. So I think contributing to one of them is right, as long as you do it thoughtfully. Pick work with a plausible route to paying off, watch for the ways it could make things worse, and update as we learn which plan we’re on.
