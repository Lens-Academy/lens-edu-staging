---
title: "Five lessons from having helped run an AI-Biology RCT"
author:
  - "Luca Righetti"
source_url: "https://metr.org/blog/2026-02-19-five-lessons-from-ai-biology-rct/"
published: 2026-02-19
created: 2026-12-23
accessed: 2026-12-23
llm-review:
  date: 2026-12-23
  model: "sonnet"
  version: "article-qc-v1.6"
  source:
    fetched: 2026-12-23
    kind: "live"
description: "Luca Righetti shares takeaways on the role of randomized controlled trials in AI safety testing."
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

## Evidence-based AI policy is important but hard. We need more in-depth studies – which often don’t fit into commercial release cycles. ^evidence-based-ai-policy-is

**NOTE: This post reflects my personal _meta_ takeaways about the role of Randomized Controlled Trials (RCTs) in AI safety testing. If you have not yet read the Active Site RCT study itself, consider doing so first: see the [main results](https://activesite.substack.com/p/rct) and [forecasts](https://forecastingresearch.substack.com/p/how-well-did-superforecasters-and).**

In early 2025, AI systems began outperforming biology experts on biology benchmarks – [OpenAI’s o3 outperformed 94% of virology experts](https://www.virologytest.ai/) on troubleshooting questions in their own specialties. However, it remained unclear how much this [translated to real-world novice “uplift”](https://epoch.ai/gradient-updates/do-the-biorisk-evaluations-of-ai-labs-actually-measure-the-risk-of-developing-bioweapons): Could a novice actually use AI to perform wet-lab tasks they could not otherwise perform?

Over the summer, I tested this question directly with [Active Site](https://activesite.bio/) (formerly called Panoplia Laboratories). We recruited 153 novices and randomly divided them into an LLM group and an Internet-only group. Over 8 weeks, participants performed fundamental wet-lab tasks involved in molecular biology workflows like reconstructing a virus from a genetic sequence.

We found that, while AI showed signs of helpfulness at individual steps, it did not produce a significant effect on end-to-end success across the three core tasks _together_ – a result that [surprised many experts](https://forecastingresearch.substack.com/p/how-well-did-superforecasters-and).

The result provided a mid-2025 snapshot of how well AIs assist novices at molecular biology. I think there are at least two reasons why this result is very informative:

1.  It surprised most domain experts and superforecasters, causing several people to revise their current risk estimates somewhat downwards. That’s helpful for decision making.
2.  It helped establish a baseline for novice ability – [previously a major point of disagreement](https://cdn.governance.ai/Dual-Use_AI_Capabilities_and_the_Risk_of_Bioterrorism.pdf#page=29). Now, if future RCTs find larger AI uplift – say, 15 percentage points – we will better understand the implications for biosecurity and policy decisions.

![[attachments/metr-five-lessons-from-having-helped-run-an-ai-biology-rct-img1-3790e95f.png|Charts of how much LLMs helped]]

In this post, I’ll share five lessons for evidence-based AI policy from running this RCT.

1.  **Rigorous long-term studies don’t fit hectic commercial release schedules**. We need an additional pipeline of RCTs to validate benchmarks, ideally run every six months
2.  **The main barrier to more RCTs is talent—especially excellent ops—not cost.** We should pool efforts to build dedicated teams. I hope Active Site can find great hires.
3.  **Many critical threat models will require RCTs that will be substantially harder to design and execute.** We should begin piloting new study designs for expert uplift now.
4.  **RCTs are informative but have their own caveats.** We don’t yet know if RCTs over- or underestimate ‘real-world’ AI-biology effects – and future studies should dig into this.
5.  **AI firms should _develop_ safeguards before RCTs find there is an urgent need to _deploy_ them.** Gaining experience is good; as is thinking about what results trigger this.

## Lesson 1: Rigorous long-term studies don’t fit hectic commercial release schedules ^lesson-1-rigorous-long-term

A fundamental timing mismatch exists. Rigorous RCTs can require many weeks to run, while AI companies typically have days or a few weeks between finalizing model training and planning deployment. Consider that, in the time we ran our RCT, we saw four new frontier models launch!

Until recently, companies could rely on biology benchmarks with [AIs performing worse than experts to help rule out risks](https://www.planned-obsolescence.org/p/openais-cbrn-tests-seem-unclear). Since [AIs now outperform experts on most of these benchmarks](https://arxiv.org/abs/2505.06108), benchmarks alone are insufficient for risk assessment. That means we now need rigorous RCTs—and so this mismatch in timing is a real issue.

I’m sympathetic to the view that running an RCT for every model release is infeasible – and testing multiple models together is more efficient. Instead, I propose an additional pipeline of in-depth RCTs – perhaps twice annually and more over time[^note-1] – whose results can help validate the benchmark-based testing that can still be run for each model between RCTs.

This proposal only applies where AI release decisions are, at least to a meaningful degree, ‘reversible’. If a closed-weight model is released and a subsequent RCT finds its safeguards need strengthening, those safeguards can still be tightened — operating at an elevated risk level for a few months may be tolerable if the likelihood of misuse is low. This assumption breaks down for AI releases that cannot be rolled back, or where the stakes between RCTs are intolerably high, or when the gap to the next RCT is too long.

![[attachments/metr-five-lessons-from-having-helped-run-an-ai-biology-rct-img2-5bf20135.png|Diagram of proposal]]

## Lesson 2: The main barrier to more RCTs is talent—especially excellent ops—not cost ^lesson-2-the-main

If the Active Site RCT is so informative, why didn’t it happen earlier? I think it [should have](https://www.planned-obsolescence.org/p/dangerous-capability-tests-should-be-harder). Having now helped set one up, I understand the obstacles better.

Setting up an RCT is time-intensive, especially when it is novel: designing and piloting laboratory tasks, securing IRB and ethics approval, recruiting 153 participants, and the study itself lasted several weeks. Although some AI-biology pilots happened earlier \[[1](https://openai.com/index/openai-and-los-alamos-national-laboratory-work-together/),[2](https://red.anthropic.com/2025/biorisk/)\], a large-scale RCT required a team of 4 people’s dedicated focus for over a year.

I think these timelines can be shortened without sacrificing rigor, now that we have learned a lot about how to run these studies. But new challenges and applications will come up. How do we get novices to learn how to elicit new AI models? How do we go through hundreds of pages to notice where LLMs gave wrong advice? Answering questions like these and turning this into a well-oiled machine will still demand an excellent team.

Cost is less of a barrier than people might assume. The Active Site RCT cost $1.9M, which is comparable to leading bio benchmarks like VCT ([est. $0.4M](https://aisfund.org/update-on-the-aisf-grantmaking-and-upcoming-funding-opportunity/)) and LAB-Bench ([$2.9M](https://web.archive.org/web/20241204084841/https://www.openphilanthropy.org/grants/future-house-benchmarks-for-biology-research-and-development/)).[^note-2] RCTs can also be funded by [pooled AI company contributions](https://www.frontiermodelforum.org/updates/latest-from-the-fmf-grant-making-to-address-ai-bio-risk-challenges/) or be [run by AI Safety Institutes](https://www.aisi.gov.uk/frontier-ai-trends-report#chemistry--biology:~:text=in%20our%20internal%20studies%2C%20novices%20can%20succeed%20at%20hard%20wet%20lab%20tasks%20when%20given%20access%20to%20an%20LLM.%20Those%20who%20interacted%20with%20the%20model%20more%20during%20the%20experiment%20were%20more%20likely%20to%20be%20successful.). Most costs are fixed; once participants have been recruited, adding another AI model for them to use is straightforward.

The challenge is building centers of excellence that are up for the task. I am very excited about Active Site and expanding RCTs that can also have applications to other threat models and questions in AI-biology. They are [currently hiring](https://jobs.ashbyhq.com/activesite)!

![[attachments/metr-five-lessons-from-having-helped-run-an-ai-biology-rct-img3-5a9daebd.png|Active Site job listings]]

## Lesson 3: Many critical threat models will require RCTs that will be substantially harder to design and execute ^lesson-3-many-critical

Part of what motivates me to encourage more talent into this field is that the Active Site RCT only directly addressed a single threat model:[^note-3] Could a novice actually use AI to perform wet-lab tasks they could not otherwise perform?

Many future studies – such as if AIs help teams of experts at novel CBRN designs – will be substantially harder to implement. Recruiting expert teams is harder than recruiting novices; defining success metrics for novel research is harder than assessing performance on established protocols; and studying dual-use research demands more responsible oversight.

I think these challenges are surmountable – and that such studies are both feasible and essential for studying low-probability high-consequence misuse risks. But we must begin now, especially if we are to iterate on our methodologies. Again, I see Active Site as well-positioned to lead this work, and I encourage others to contribute to its growth. I am also excited for AISIs to be empowered to facilitate more [public-private partnerships](https://time.com/7373405/weapons-of-mass-destruction-ai-security-gap/) for national security.

## Lesson 4: RCTs are informative but have their own caveats ^lesson-4-rcts-are

While I see our RCT as very informative, it would be a mistake to see it as replacing all other safety testing. As noted, it only directly covers one threat model. More fundamentally: every evaluation is one source of evidence to a broader picture of risk. RCT results may well be “first among equals”, but they also require careful interpretation.

There are [many hypotheses](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/#:~:text=Here%20are%20a%20few%20of%20the%20broad%20categories%20of%20hypotheses%20for%20how%20these%20observations%20could%20be%20reconciled%20that%20seem%20most%20plausible%20to%20us%20%28this%20is%20intended%20to%20be%20a%20very%20simplified%20mental%20model%29%3A) to explain why an RCT and a benchmark may not line up. For the purpose of safety testing, one important hypothesis is that RCT test conditions might underestimate the model’s ‘real-world’ capabilities. RCTs like ours measure the _combined_ effect of a model’s maximum capability and participants’ ability to use it. Many participants may be [slow to learn how to best make use of AIs](https://epoch.ai/data/polling#reasoning-frequency).[^note-4] Similarly, it could take months for third parties to develop [tools](https://www.ai4labos.com/) and [techniques](https://metr.org/blog/2024-03-15-measuring-post-impact-enhancements/) built on top of the AI model to increase its usefulness.

![[attachments/metr-five-lessons-from-having-helped-run-an-ai-biology-rct-img4-fb3fc055.png|Framework for uplift RCTs]]

To clarify, other explanations also exist, and the Active Site study still suggests current AI-biology risk is lower than most experts had thought from looking at the benchmark results alone. But, if RCTs do underestimate capabilities relative to real-world scenarios they are being used to inform, they cannot be the sole basis for risk assessment. Policymakers should still look at the whole portfolio of evidence available to them.

Two things help: (1) RCT methodologies must be [transparent](https://streamevals.com/) so policymakers can accurately interpret results; (2) pre-registering predictions is a very useful reference point, as it was for us.

## Lesson 5: AI firms should develop safeguards proactively, before RCTs identify the need for them ^lesson-5-ai-firms

One thing that running this study with a goal of informing AI policy helped me clarify is that AI companies face two questions when anticipating risks: (1) When should they start _developing_ safeguards to be ready in time? (2) When do safeguards now need to be _implemented_ reliably?

Over the last year, we have also learned that safeguards take time to develop. Recent CBRN classifiers likely required months of development by teams of software engineers. By the time an RCT identifies a risk threshold being crossed, battle-tested safeguards should be ready to deploy – not only then scrambled upon (and potentially risking deployment delays altogether).

I suspect proactive investment in safeguards will pay off: early deployment lets developers refine them through stress-testing and customer feedback. This can help [reduce costs](https://x.com/ohlennart/status/2017022409279172710) and their ‘false positive’ rate – i.e. AI models refusing to answer scientific questions, which will only become more important as AIs will hopefully become more useful for science.

![[attachments/metr-five-lessons-from-having-helped-run-an-ai-biology-rct-img5-f2b4f5a1.png|Diagram of safeguards stages]]

## Conclusion ^conclusion

In theory, almost everyone agrees AI policy should be evidence-based \[[1](https://metr.org/fsp),[2](https://understanding-ai-safety.org/),[3](https://red-lines.ai/),[4](https://carnegieendowment.org/research/2024/09/if-then-commitments-for-ai-risk-reduction),[5](https://time.com/7171432/conditional-ai-safety-treaty-trump/)\]. But, in practice, science is often messy and full of caveats – things that sit uneasily with policymakers’ demands for clean “yes/no” answers.

In 2025, as many AI benchmarks saturated and could no longer give a clear “no” on risk, we saw some of the first large RCTs examining AI effects in more realistic settings – from [AI R&D](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/) to [political persuasion](https://www.science.org/doi/10.1126/science.aea3884). Many of these RCTs revealed messier pictures of AI capabilities and new caveats of their own.

I remain excited about evidence-based AI policy. Recent RCTs show how much we still have to learn. We’ve moved from a world where we had benchmarks that showed a clear “no”, to one where some hard calls about emerging AI risks will need to be made. I think the bar for establishing that evidence will be high. Again, [we should spend less time proving that today’s AIs are safe and more time figuring out how to tell if tomorrow’s AIs are dangerous.](https://www.planned-obsolescence.org/p/dangerous-capability-tests-should-be-harder)

![[attachments/metr-five-lessons-from-having-helped-run-an-ai-biology-rct-img6-cd061cc3.png|Diagram of difference between theory and practice in bio evals]]

[^note-1]: If there is a period of time where constant evidence is required, we could even imagine a ‘continuous’ RCT where new participants are recruited and their performance observed as new models are released.
[^note-2]: While one advantage of benchmarks is that they can be re-run on new models, if a lot of the value came from being able to use them to validate that LLMs don’t beat experts, then the fact that most benchmarks seem to be ‘beaten’ within months is a major penalty – so the annualized costs become even more comparable.
[^note-3]: Though I personally do take this RCT as having useful insights for lots of threat models – especially as many [benchmark scores appear highly correlated across different domains](https://epoch.ai/data-insights/benchmark-correlations).
[^note-4]: For example, 40% of participants never uploaded images to make use of AIs’ multimodal features that may be useful for troubleshooting experiments. I suspect we will need more data to know if this helps.
