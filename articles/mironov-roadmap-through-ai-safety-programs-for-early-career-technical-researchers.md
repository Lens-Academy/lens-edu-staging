---
title: "Roadmap through AI safety programs for early-career technical researchers"
author:
  - "Mikhail Mironov"
source_url: "https://www.lesswrong.com/posts/muH6H9i8CtNAubcoo/roadmap-through-ai-safety-programs-for-early-career"
published: 2026-05-19
created: 2026-12-23
accessed: 2026-12-23
llm-review:
  date: 2026-12-23
  model: "sonnet"
  version: "article-qc-v1.6"
  source:
    fetched: 2026-12-23
    kind: "live"
description: "A rough progression path through AI safety courses, upskilling programs, and fellowships for early-career technical researchers aiming at full-time research jobs."
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

Navigating AI safety fellowships and other programs as an early researcher is confusing because there are many of them, and it's not obvious which to prioritize or in what order. This post gives a rough progression path.

For this post, we assume the goal is to get a full-time job as a technical AI safety researcher. Fellowships and other programs help achieve this goal in three ways: 1) upskilling, 2) gaining career capital, and 3) networking in the AI safety community.

Let me lay some background on skills, career capital, and networking, and after that, my thoughts on how to navigate AI safety programs.

## **Background** ^background

### **Skills** ^skills

We can roughly divide technical AI safety research into two categories – empirical and theoretical. Empirical research is mostly about hands-on experiments with transformers, and theoretical research is essentially mathematical research. The majority (I would estimate >80%) of full-time AI safety researchers do empirical research, and the majority of teams on fellowships do empirical research, so I will concentrate on that.

**Empirical research.** A non-senior empirical researcher needs two main sets of skills:

-   General research – ability to understand research papers, generate interesting questions, design experiments to answer these questions, interpret the results, notice contradictions and missing parts.
-   Engineering – ability to write code that works, conduct experiments, set up infrastructure for these experiments.

You can see fellowships through the lens of upskilling via these two axes. There are two corresponding archetypes of people who participate in fellowships:

-   Researchers from other science areas. They have several years of experience researching physics/math/cognitive science or other sciences, but have little coding experience. They focus on improving their engineering ability with transformers.
-   Engineers without research experience. They have several years of software development experience. They either already worked with transformers or quickly learn transformer-related engineering. They focus on improving research skills.

Note that if you already have both engineering skill and general research skill – for instance, you are a machine learning researcher with several publications – then you probably should apply only for the top fellowships (like MATS) or straight to the full-time researcher jobs.

### **Career capital** ^career-capital

Fellowships and other programs generate career capital in two ways – output and resume lines, with the first one having much more weight.

**Output.** The usual output is a write-up, but it can also be a benchmark or a dataset. For write-ups, here is the approximate order of importance:

1.  LessWrong post or arXiv preprint
2.  Accepted publication to an ML conference
3.  Accepted publication to a top ML conference (like ICML, ICLR, NeurIPS)

Many conferences accept two types of papers – for workshops and for the main venue. Workshop papers have a lower bar for results and are easier to get accepted than papers for the main venue, so workshop papers generate less career capital than main venue papers. Order of authors also matters – being the first author generates more career capital.

**Resume line.** Having AI safety-related lines in your resume helps you get other AI safety positions.

Note that you need career capital not only to land a full-time job, but to progress through different fellowships and programs, from less selective to more selective ones.

### **Networking** ^networking

In online fellowships, you will mostly communicate with your mentor and team members. In on-site fellowships, you have a chance to talk to all other mentors, mentees, and potentially other AI safety researchers who co-work in the same place where your fellowship is.

## **Approximate path through AI safety programs** ^approximate-path-through-ai

### **Level 1. BlueDot** ^level-1-bluedot

Two BlueDot courses – [AGI strategy](https://bluedot.org/courses/agi-strategy) (5 days) and [Technical AI safety](https://bluedot.org/courses/technical-ai-safety) (6 days). They give a high-level understanding of the AI Safety area and networking with peers. I do not know the exact acceptance rate, but getting here should be easy.

From the career capital perspective, nearly all other AI safety programs are more selective than BlueDot, and having a BlueDot certificate increases your chances of being accepted.

### **Level 2. Machine learning upskilling, research upskilling** ^level-2-machine-learning

[ARENA](https://www.arena.education/) (1 month). Covers deep learning fundamentals, transformer architecture, and mechanistic interpretability, all with hands-on programming. Many mentors on fellowships explicitly or implicitly assume that you know material from ARENA.

If you do not have an engineering background, ARENA is your main resource to upskill in engineering. If you have an engineering background but have not worked with transformers, then ARENA is your main resource to upskill in this area.

You can go through ARENA in two ways – either get accepted to an in-person bootcamp, or work through the [online material](https://learn.arena.education/) on your own. In the latter case, I recommend joining [ARENA’s Slack](https://join.slack.com/t/arena-uk/shared_invite/zt-3d3sro2sn-lACCkkoA3Sjm8J0pvWSaGQ) and taking part in one of the study groups there, which will help you stay motivated.

Other upskilling resources:

-   [Apart hackathon](https://apartresearch.com/sprints) (3 days) – online hackathon, short intense version of the AI Safety research process (can lead to Apart Fellowship, more on this later).
-   [BlueDot Technical AI Safety Project Sprint](https://bluedot.org/courses/technical-ai-safety-project) (30 hours) – online, short intense version of the research process.
-   [ML4Good](https://ml4good.org/technical-track/) (7 days) - in-person bootcamp, more entry-level and less demanding than the ARENA bootcamp.

### **Levels 3 and 4. Fellowships** ^levels-3-and-4

On a fellowship, you and several other fellows form a team mentored by a senior scientist, working together to produce research results. Most fellowships are ~3 months long. There are two types of fellowships:

-   Part-time, unpaid, online fellowships (like [SPAR](https://sparai.org/))
-   Full-time, paid, on-site fellowships (like [MATS](https://www.matsprogram.org/))

The first type is easier to get into. For instance, chances of getting into SPAR Fall 2025 were ~20% (if you applied to 3-5 projects)[^cite-1], while for MATS Summer 2026, the acceptance rate is ~5%[^cite-2].

### **Level 3. Part-time, unpaid, online fellowships** ^level-3-part-time-unpaid

The main goal here is to get a first strong research result, preferably a publication at a top ML conference. There is no guarantee that it will happen on the first try, so you will probably need to participate in several part-time fellowships in a row. The good thing about part-time fellowships is that you can pursue them in parallel with a full-time job.

Here are five such fellowships that I know about.

1.  [SPAR](https://sparai.org/) – the largest number of participants (>200)[^cite-3]. As mentioned above, SPAR has a ~20% acceptance rate. SPAR is a default entry point, so I mention it first.

The other four fellowships are more selective. Here they are in alphabetical order, with brief comments:

2.  [AI Safety Camp (AISC)](https://www.aisafety.camp/) – the oldest and most established.
3.  [Algoverse AI safety](https://algoverseairesearch.org/ai-safety-fellowship) – has had AI research fellowships since 2023, started an AI Safety branch in Winter 2025-2026, so they are very new.
4.  [Apart Fellowship](https://apartresearch.com/fellowships) – they have a bit of a [different structure](https://apartresearch.com/news/explaining-the-apart-research-fellowships) from ordinary 3-month fellowships. Firstly, you pass a 3-day hackathon (I mentioned it in Level 2), after that you can get to a 4-6 week Studio (5%-20% of the submissions), and after that you can get to a 4-6 month fellowship (40% of Studio participants).
5.  [MARS](https://caish.org/mars) – has its first full-time one-week onsite, which is good for networking.

### **Level 4. Full-time, paid, on-site fellowships** ^level-4-full-time-paid

These are essentially full-time researcher positions. So if you have been accepted to such a fellowship and have generated strong results during it, then you are ready for researcher positions in AI safety labs.  
  
From anecdotal evidence, the median person accepted to such a fellowship has at least one first-author paper at a main venue of a top ML conference, or equivalent achievement. I do not have the exact acceptance rates for each of these fellowships, but I would estimate them as 3% - 10%.

Here are the fellowships that I know about, in alphabetical order:

1.  [Astra](https://constellation.org/programs/astra),
2.  [CBAI](https://www.cbai.ai/ais-research-fellowship),
3.  [CHAI](https://humancompatible.ai/jobs#chai-internship),
4.  [ERA](https://erafellowship.org/),
5.  [LASR](https://www.lasrlabs.org/),
6.  [MATS](https://www.matsprogram.org/),
7.  [PIBBSS](https://princint.ai/programs/fellowship/)[^note-4],
8.  [Pivotal](https://www.pivotal-research.org/fellowship).

There are also two AI safety fellowships from AGI labs:

8.  [Anthropic Fellows Program for AI safety research](https://alignment.anthropic.com/2025/anthropic-fellows-program-2026/) – in the Fall 2025 cohort, there were 32 participants from 2000+ applications[^cite-5], which is at most a 1.6% acceptance rate.
9.  [OpenAI Safety Fellowship](https://openai.com/index/introducing-openai-safety-fellowship/) – new, announced April 2026.

### **Miscellaneous** ^miscellaneous

-   I recommend reading this [post](https://georglange.com/post/ai-safety-application-guide/) by Georg Lange on what application reviewers actually look for in AI safety fellowship applications.
-   If you are considering leaving your current job to focus on a career transition to AI safety full-time, apply for career transition grants, like [Career development and transition funding](https://coefficientgiving.org/funds/global-catastrophic-risks-opportunities/career-development-and-transition-funding/) from Coefficient Giving or [Career transition grant](https://bluedot.org/programs/career-transition-grant) from BlueDot. In the optimistic case, transitioning to AI safety takes several months; in the median case, it takes a year or more.
-   To explore all AI safety fellowships and programs, go to [https://aisafety.com/map](https://aisafety.com/map) and either look through them in the “Training town” part of the map, or as cards (filter “Training and education”).

[^cite-1]: [https://sparai.org/advice/](https://sparai.org/advice/), see section "Apply to lots of projects"
[^cite-2]: [https://www.linkedin.com/posts/ryan-kidd-1b0574a3\_mats-received-a-record-breaking-2368-applications-share-7423450552828645376-2Sbc/](https://www.linkedin.com/posts/ryan-kidd-1b0574a3_mats-received-a-record-breaking-2368-applications-share-7423450552828645376-2Sbc/)
[^cite-3]: [https://agucova.dev/now/](https://agucova.dev/now/) section "Building Kairos" mentions 400+ SPAR mentees, I guess more than half of them are in technical AI safety
[^note-4]: Not for empirical researchers, but I want to mention it. This fellowship is for researchers from other fields to do interdisciplinary research in AI safety.
[^cite-5]: [https://x.com/PingbangHu/status/1980867328163402181](https://x.com/PingbangHu/status/1980867328163402181)
