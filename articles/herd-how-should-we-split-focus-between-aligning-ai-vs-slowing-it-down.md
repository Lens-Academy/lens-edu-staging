---
title: "How should we split focus between aligning AI vs. slowing it down?"
author:
  - "Seth Herd"
  - "cousin it"
source_url: "https://www.lesswrong.com/posts/6XKHB8dFTABGPQYiD/how-should-we-split-focus-between-aligning-ai-vs-slowing-it"
published: 2026-11-28
created: 2026-12-22
accessed: 2026-12-22
llm-review:
  date: 2026-12-22
  model: "sonnet"
  version: "article-qc-v1.6"
  source:
    fetched: 2026-12-22
    kind: "live"
description:
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

People who want to reduce AI risk can spend their money and effort on AI alignment, or on slowing AI down. (There are other options, but we'll just focus on these two.) The choice is not obvious, and right now there is substantial money and effort allocated to both options. This post presents an exchange between [Seth Herd](https://www.lesswrong.com/user/seth-herd) and [cousin\_it](https://www.lesswrong.com/user/cousin_it) about which option is better.

The process was the same as in our [previous debate](https://www.lesswrong.com/posts/YtZBfbYRvMTynCfnC/how-risky-would-it-be-to-make-powerful-ai-obey-one-or-a-few): we exchanged statements in private and revised them in response to each other, until we both agreed to stop revising and publish. Unlike the previous debate, in this one we both ended up successfully convincing each other on many points, and our positions converged a lot. You can read our final pair of statements below.

We spent a long time iterating on this post, and got a bit scooped by Scott Alexander's [SURA post](https://www.greaterwrong.com/posts/xikGZ8fuhdG6DApAo/against-sura) and ensuing discussion ([1](https://www.lesswrong.com/posts/ziMP83D2JYWRQ5jtu/scott-alexander-s-against-sura-seems-deeply-confused), [2](https://www.lesswrong.com/posts/enzpS72uDmomiWN7a/against-strawmanning-unilateral-pauses)). But our central question is different and some of our points below haven't been discussed so far, so it's worth getting it out.

# cousin\_it's statement ^cousin-its-statement

I think activism to slow down the AI race is currently undervalued. A large part of the altruistic money and effort that goes to alignment (though not all) should be reallocated to slowdown instead. By that I don't necessarily mean pausing for N months, but more generally using public pressure to slow down AI progress, similar to what happened with nuclear power.

Here's the reasons I think it's a good idea:

1) Slowdown would give society more say in AI progress.

Currently the AI industry runs on a faster "clock" than human institutions. The labs are the ones deciding whether to [enable mass surveillance](https://openai.com/index/our-agreement-with-the-department-of-war/), [take steps against plagiarism](https://www.gamedeveloper.com/programming/anthropic-appears-to-have-ordered-ai-tool-claude-to-stop-remaking-video-games), or [race to recursive self-improvement](https://openai.com/index/building-standards-next-phase-ai/). Normally society should have a say in such things, but AI progress is outpacing society's ability to respond. Slowing down the race would allow society to set the rules: which uses of AI are okay or not, which further progress is safe or not, and how economic benefits should be distributed.

This is of course a double edged sword. Society is not composed of angels: it has lots of power-hungry people who would happily use AI to disempower everyone else. That's why many lab folks seem to operate on the logic of Heinlein's "The Moon is a Harsh Mistress", where a small group of good guys with AI (magically none of whom are power-hungry) set out to implement utopia before the bad guys can stop them. But if that's the case, it should be acknowledged openly! If you want labs to take power - say it out loud. If you'd prefer society to remain in control of its own fate, democratic or undemocratic as it may be - then push for a slowdown.

2) Slowdown activism is more unambiguously good than a lot of alignment work.

Alignment work can enable capabilities: [RLHF](https://arxiv.org/abs/2203.02155) (enabling ChatGPT) and the [HHH paper](https://arxiv.org/abs/2112.00861) (enabling Claude) were both billed as alignment advances. Leo Gao, an alignment researcher at OpenAI, said to me: ["i don't believe in working on short term alignment research; it seems morally at least complicated to me"](https://www.lesswrong.com/posts/zxXPEtSSSEdwpjopb/we-ve-saved-the-world-before-what-the-ozone-hole-teaches-us?commentId=hzwLijvjGJ3ZhcbLC). If a lot of alignment work is unclearly positive or negative, then moving the marginal dollar or person-hour from alignment to slowdown has positive expected value.

Many people are worried that if all good people stop working on AI, they'll have no influence on what happens next, and the future will be left to scoundrels. But the choice is not between working vs. quitting! It's between working to help labs vs. working to help society keep labs in check. Ralph Nader didn't spend a minute working on car technology, but his activism still made cars much safer.

AI labs today have billions of dollars and thousands of talented people, and still act unsafely. Sure, we can insist on pouring more money and talent into doing their alignment homework for them. But putting more public pressure on them can also do a lot of good.

\*\*\*

I'm not saying _all_ resources should move from alignment to slowdown. My point is more on the margin: alignment currently gets [hundreds of millions per year](https://coefficientgiving.org/tailwind/) and lots of people are [funneled to it](https://80000hours.org/career-reviews/ai-safety-technical-research/), while slowdown activism is way under-resourced.

If you're a funder, I recommend taking a look at your money allocation: how much of it is going to slowdown activism? And if you work on AI, consider spending more of your time pushing for slowdown, in ways that prove you're serious. I think this is an anomalously good opportunity today, the press loves it, and a lot of people are undervaluing it.

# Seth's statement ^seths-statement

Achieving alignment on short timelines might be near-impossible. Or it might be mostly-covered by AI labs. Either would make independent alignment work nearly worthless. Or perhaps it is slowdown that is a hopeless project. If the exponential of AI progress is already set to outrace our attempts to communicate and coordinate, then we should work fast on alignment techniques, strategies, and risk models the labs may neglect.

Working on this piece has been interesting; I've updated nontrivially over several drafts and many exchanges with cousin\_it. I've arrived at elements of the logic that weren't clear to me before. Alignment work's side effects on capabilities now look mostly irrelevant, but its indirect effects when it hides misalignment seem large.

Weighing work comes down to analyzing individual projects. Broad arguments don't cover the complex situation, particularly given the large uncertainties. The below analysis might help you in weighing the worth of different types of work.

## Factors ^factors

I'll use the term slowdown and awareness work and abbreviate it to S/A work. They're separable but closely tied. Awareness work includes communicating about AI x-risk in any form. Slowdown work includes strategy for policy and governance, crafting policy proposals, hardware governance schemes, and anything else that could help slowdown that isn't awareness work. Advocacy for policy and governance is mostly slowdown but also spreads awareness from the top down.

S/A work has mostly beneficial effects.[^note-1] It helps slow progress so that there's more time to do alignment work and more slowdown work. It could lead to a pause or careful pacing like Plan A. It also creates more background caution about AI risks, which leads to more alignment work being funded and done, and to more alignment and control measures being actually implemented at game time. I think this benefit may be under-recognized, since humans tend to do their epistemics as a group project, with subtle emotional influences playing a large role. Finally, awareness work also increases awareness of concentration-of-power risks, which helps efforts to mitigate them. Together these are powerful reasons to fund and do more work on raising awareness and finding viable routes to slowdown.

Good alignment work improves the odds of surviving at the point we create ASI or effectively hand off power to AI. Some or even most alignment work might be worthless for the big problem of aligning takeover-capable AI, since that may be different in kind than current LLMs with their limited situational awareness and domains of deployment. That's a crucial debate[^note-2] but I set it aside for this short piece.

In addition, much alignment work has real negative impacts on slowdown and awareness work. It will on-average reduce warning shots that produce more slowdown and more caution. And alignment work will on-average also advance capabilities.

I spent some time making simple math models of how first and second-order effects of alignment and awareness work interact. That process clarified my thinking and informs these conclusions.

### **Primary conclusions** ^primary-conclusions

**Shifting funding from alignment to S/A work helps or hurts depending on assumptions. Evaluating individual projects is a key factor**. I initially thought shifting funding from alignment to S/A work was a pretty clear win, since S/A work currently has much less funding than alignment work. However, factoring in the substantial unpaid "volunteer" advocacy complicates the matter.[^note-3] My current guess is that we should probably shift some funding to S/A, but I'd much rather dramatically increase funding to both types of work.

That's in large part because of another factor. Even if you think slowdown or pause is very difficult (e.g., POTUS is the only adequate power, and this one won't act until too late), well-targeted awareness work creates more fear of AGI risks floating around in our group epistemic swamp. This will change how much safety work is actually implemented at game time. I think that change could be pretty dramatic.

**Avoiding alignment work in general to avoid capabilities dual-use makes sense only if you think solving alignment on the current path is highly unlikely.** Alignment work definitely does speed progress. But it contributes little to capabilities relative to the much larger effort directed toward capabilities.[^note-4] And it's the only runner on that side if you think of it as a race between capabilities and alignment work. Capabilities work has vastly more workers and funding, perhaps 15-150 times more depending on what we count.[^note-5] If you thought there's about 50x more capabilities work, you'd have to think alignment work is approximately 50x less useful than slowdown to argue its capabilities side effects are critical (even if you thought it contributed as much to capabilities as direct capabilities work, a 1:1 dual-use ratio).

However, there's another factor that's probably bigger. **Some alignment and control work is probably net-negative by reducing evidence of misalignment, and thereby caution/fear** (if that work doesn't pay its way by really helping align takeover-capable AI or preventing otherwise-lethal shots - see the appendix for more). I think we should be modeling ambient levels of caution or fear in the population, and particularly within developers' and politicians' epistemic/emotional environments. By the inverse token, alignment work devoted to finding evidence of serious misalignment is probably extra-helpful.

**Alignment work will prevent warning shots** and thereby reduce counterfactual caution and slowdown. It's hard to estimate how much, but the parameter choices I find plausible suggest that most alignment work is still net-positive while factoring this in, because:

**Preventing warning shots also prevents lethal shots.** Warning shots can help raise caution dramatically. But it's hard to figure out what work would prevent warning shots without helping prevent lethal shots - successful takeover. Drawing that line is very ticklish. Refusing to do alignment work to allow warning shots, then doing that work at the last minute to prevent takeover, is playing chicken with the headlights out, because we don't know where that line is, or what prosaic alignment work will help keep LLM systems aligned as they progress into superintelligence and assist with alignment.  
  
See the appendix for more detail, and the spreadsheet model linked in it to plug in your own estimates.

### **Action recommendations:** ^action-recommendations

If your work does a lot to reduce evidence of misalignment, and little to reduce risk of misalignment in truly superhuman AI, you should probably change your approach to help more. If you're not sure, you should probably spend some real time figuring that out.

The hard part of this is predicting the form of superhuman AI, and thinking about how the differences between it and current AI make current techniques relevant or less-relevant.

This also happens to be my #1 priority for alignment risk work in general. We're largely using vibes to guess the extent to which current alignment successes and failures predict success or failure when it counts. More explicit thinking would both dramatically aid alignment work and slowdown work, in the likely case the convincing answer is that we can't reliably predict success with future systems based on success with current ones.

**More good S/A work is better. More good alignment work is also better.** Given our epistemic situation, we should probably be working frantically on both, and on better models to evaluate what work is most useful.

### **Additional considerations** ^additional-considerations

Another reason to work on both alignment and S/A is that there may be **separate pools of talent and funding** for each. Each route benefits from a different skillset. An alignment worker switching to public advocacy helps only to the extent they are good at it. And much donor money is given based on belief in one approach or the other.

**En-masse quitting from alignment work at developers would substantially raise our chances of dying from evaporative cooling.** Widescale quitting among the most concerned alignment workers would leave labs less capable of and less inclined toward serious alignment work. Perhaps worse, leaving only alignment optimists at labs makes their local group epistemics much less of a fair sample, reducing their caution, and the extent they'll implement alignment and control techniques. I think the consequences of pressuring x-risk concerned people to quit en masse (rather than a few loud quitters) are potentially quite negative. The truly risk-concerned are more easily shamed into quitting, while those less attentive to risks but equally capable will very likely continue to work on alignment and with developers. It would probably be ideal if some (<5%) of workers loudly quit from lab alignment teams, while more loudly quit from capabilities work.

Another criticism of alignment funding is that it sometimes feeds the capabilities talent pipeline. That's obviously bad and should be avoided, but that seems even less relevant than the others I've considered; there's plenty of enthusiasm for seven-figure jobs on the most important project in the world at this point in history.

## In sum ^in-sum

Of course the conclusions depend on your view of the situation. But that should include substantial uncertainty. I am trying to not use my numbers, but to guess at averages. If you're certain one type of work is useless, I think you're probably favoring your own world model and intuition far too highly over others'. These are extremely complex questions. I've spent a whole lot of time considering every argument I can find on alignment difficulty and slowdown difficulty. I find many of them strong but all of them far from complete. Changing that by making better arguments and analyses would be a highly valuable contribution. Until then, collectively, we don't know, and must act under uncertainty.  
  
We collectively don't know whether alignment or slowdown work is a more efficient path toward survival. One probably wins out in a careful sum of best expert guesses; but a modest advantage shouldn't make us put all our eggs in that basket. Work on most problems has diminishing returns, since people try to do the most efficient work first. Diversifying our bets therefore seems like the best strategy overall.

The best work of all types will be based on careful consideration of its likely impact. There aren't really shortcuts in deciding what's best to do, but better gears-level models of impacts will help.

  
  
**Thanks to**: Peter Gebauer, Richard Juggins, and an anonymous friend for comments and conversations, and particularly cousin\_it for an exchange through drafts and messages that substantially improved my thinking.

<callout title="Appendix: Models of side effects of alignment work" collapse="closed">

There's a pretty simple way to think about comparing the value of alignment work with its negative impacts. But it's not totally trivial, so if you're interested, bear with me for five minutes. This is intended to help you work through the upsides vs. downsides of alignment work, if you suspect it's not worth doing in general, or for particular projects.

Alignment work reduces warning shots, and thereby caution; but it reduces them by mostly the same mechanisms it might reduce lethal shots, and thereby give extra time to slow down or solve alignment. (That's less of a factor if you think that most current alignment work won't help once capabilities are superhuman enough for takeover.[^note-6])

So, the rough math:

All the alignment work collectively might speed up progress by around .66% to 7%, 2.5 days to 3.5 weeks per year, if you assume it's actually contributing as much to capabilities, per unit of work, as capabilities work itself does, and depending on whether you take the lowest or highest estimate of alignment vs. capabilities work. That's the externality.

So if you think a year of alignment work at the 2026 pace is worth more than around a week and a half (the median estimate, about 3%) to do more slowdown work, that externality doesn't offset it. I certainly think this is true, and would argue that the average of expert opinions would agree (I'd expect a very tricky argument because we'd have to debate how to weight each type of researcher's expertise).

That's for all alignment work together, so considering the worth of smaller projects makes the cost in time much much smaller, minutes to hours per year.

But the caution cost is probably bigger, and it's a little harder to think about.

Alignment work also reduces caution. You can think of caution as expanding timelines (some by helping slowdown work, some by causing more slowdown work, some by causing more alignment work to be done in the same time, and some by causing more alignment work to be actually implemented on Game Day).

The easiest way I've found to engage my intuition is thinking about caution costs in units of Hugging Face incidents. All the alignment work done in 2026 might have a caution cost of preventing maybe half a Hugging Face incident on average (this of course depends hugely on what type of alignment work is skipped, and it counts minor evidence of misalignment into the sum). I'd call the HF incident a major change in caution - I'd say it might help S/A work be a full 25% more effective, and get 25% more alignment work funded and done afterward (it will fade over time and as other things happen - I'll assume 1 year at full strength rather than modeling an exponential decay). That's a lot like time dilation - 25% more gets done per unit time, so it's like we have 25% more time in the world where that happens. Thus, cutting all of 2026's alignment work under these assumptions would have an expected time benefit of around 12.5% (.5 HF units). This is substantially more than the maybe 3% time cost from capabilities side effects. But we skipped a full year of alignment work to get that.

So, counting just the time gained, you'd want to stop alignment work if you think that a 2026 year of alignment work is worth less to our odds than around two months of 2026-level S/A and alignment work. This estimate uses ~15.5%, the sum of capabilities and expected lost caution effects on slowdown and alignment work, under my parameter choices. If we think timelines are 1-3 years to Game Day, and caution has some sort of decay, that might get to something like 3 months' worth of effective alignment and S/A work total. That's about nine months of alignment work lost on net, for three months of S/A work gained, so a month of S/A work would need to be 3 times as useful as a month of alignment work. And since in 2026 there was probably more than 2.5x as much alignment work as S/A work, you'd need to think a unit of S/A work is more than 8 times as useful as a unit of alignment work. (The two-month figure gives about 14 times, which is what the spreadsheet shows.)

### Implementation benefits from caution ^implementation-benefits-from-caution

But we're not done, because caution also increases the amount of alignment work actually implemented on Game Day.

This complicates the model substantially, but I think it's important to include it, because there's a reasonable chance that we already know enough about alignment to succeed by sheer luck, but only if we do a careful and thorough job implementing it.

I'd say that the Hugging Face incident might have caused enough freakout and additional consideration of the issue (which IMO leads directly to the conclusion "we should at least really try hard to align our first AGIs") to get substantially better implementation of whatever we understand about alignment by Game Day.

So the value of skipping some alignment project is highly dependent on how much it decreases warning shots vs. actually helps on Game Day. And it's also dependent on the degree to which you think we might do the critical alignment work between now and Game Day vs. the degree to which we already have the knowledge and just need to implement it carefully.

Less alignment research being done but more of its findings being put to use, with more focus, might matter a lot. We're in the home stretch here; we need one more guesstimate: how much alignment work was done in 2026 vs. all the alignment work that has been done and will be done by Game Day. This way of estimating the impact of caution is questionable, but it should work okay as a Fermi estimate to assist thinking this through.

2026 was probably the biggest year for alignment work so far, because the field is still expanding. We could argue about how useful the work this year was vs. foundational work or later AI-assisted work, but we're going for OOMs here. Let's just say it's 1/10th of the total, counting some acceleration from AI assistance and increased funding in the coming year(s). Skipping that much would directly reduce the total done by Game Day by 10%, but if we use the same 1/2 HF unit and 25% effect from caution I used above, we're expecting it to increase the fraction that gets implemented by 12.5%. That comes to over 100%. So if that much increased caution is present on Game Day, there's no loss in effective alignment efforts for skipping a year of work. And that's before counting in the benefit to slowdown work! Even if we said 2026 is 1/5 of all alignment work, it's only a ~10% net loss under those assumptions.

So: stop alignment work, just like the strongest skeptics have been saying? I don't think so.

Because here's the lethal catch: if we skip work that would've prevented not a warning shot, but a fatal shot, it's a total loss. And the two kinds of work are very highly overlapping. We want major warning shots just on the threshold of being disastrous. But that's playing chicken with the headlights out. If we counted even a 10% chance that the incident prevented would've been the lethal one, we're back to net positive for doing alignment work. Even if more attempts are coming, stopping one lethal shot buys more time to work on alignment and pause.

### Conclusions and notes ^conclusions-and-notes

This is all pretty rough, but I find it useful in sharpening my thinking about what sort of work we should try to do.

Of course, these results swing a lot with your estimates of the effects of caution and how long it lasts, likelihood and impact of warning shots, and the relative difficulty of technical alignment vs. slowdown/pause.

The above math is in a spreadsheet, [here](https://docs.google.com/spreadsheets/d/1EvQj8I0bAK2IMKukMtIfaxtCvsO-fBytH5CC3q0o6Yo/copy). You can enter your own values there. The above verbally-presented model was created and worked out iteratively first; the spreadsheet was created by Fable at the end of editing, one shot with only a few of my corrections.

I would like to see more careful models that scaffold thinking beyond the intuitions we usually see as arguments. And more careful thought going into figuring out what types of work on both sides are more likely to help than hurt. This is my initial foray into doing that modeling; I don't know of better work, but it may already be out there. Clearly much more could be done!

From this logic, my bottom line is: don't do alignment work that will cover up evidence of misalignment more than it will help align LLM AGI (since that will either become or help us align ASI). That's a tough and contentious call. But it's the one we've got to make.

</callout>

[^note-1]: Awareness work has conditional downsides if it's done badly: crying wolf and polarization could hamper further awareness efforts. It has one downside that seems major but I think is actually minor: it makes more people aware of just how powerful AI will be, how soon, which can encourage them to invest and build it as well as to try to make it safe. This is probably the whole reason we're in dire straits this early, but at this point I think the cat is out of the bag. Spreading the [ASI pill](https://www.lesswrong.com/posts/fcYrqEw8kbLMa7orw/the-three-ai-pills) could be pretty bad by increasing governments' mad rush for power, but at this point I think they're pretty much guaranteed to figure this out with plenty of time to assert control if they want to.
[^note-2]: I've argued in many places that much prosaic alignment work may be missing the point. As of now, though, I think those misses are only fractional. It actually looks to me like all but the most trivial "patch" alignment work improves the odds of keeping LLM AGI aligned, at least long enough for it to possibly help solve ASI alignment. I also think there's a good chance it marginally improves the odds of adequate alignment if that [LLM AGI reasons about its goals](https://www.lesswrong.com/posts/4XdxiqBsLKqiJ9xRM/llm-agi-may-reason-about-its-goals-and-discover) and decides whether to seize control or strengthen the aligned goals it settled on.
[^note-3]: Gauging the amount of slowdown work in 2026 is quite difficult when we factor in the unpaid effort of everyone who publicly says "stop AI before it takes our jobs or kills us". There's been no real volunteer effort in governance or policy to date, but we can expect some people in those fields to start carrying the banner if the issue continues to gain more mindshare.
[^note-4]: Alignment work in unusual areas is more likely to be negative expected value, since its contributions aren't diluted by large amounts of capabilities work in that area.  
    Don't invent whole new paths to ASI just to start working on aligning them! Even if a first pass suggests it's net-positive. This is something I frequently debate, with myself.

    I suspect that alignment work sometimes does more for capabilities than direct capabilities work does. RLHF is the classic (but unique) example. But even if alignment work were 10x better at producing capabilities than capabilities work, it would still probably be worth doing, since there's so much capabilities work relative to alignment (See the Appendix and spreadsheet to plug in that extreme assumption).

    To attempt a metaphor: We are going downhill increasingly faster and learning to steer as we go; yelling at people about steering a little further downhill to learn probably isn't useful, but steering us at a much closer (dramatic speedup) or higher cliff (harder to align approach, e.g. thoroughly RL/brainlike) is still worth yelling about.
[^note-5]: I ran through estimates of alignment vs. capabilities work with Fable, Astra, and Argon; the results varied hugely with exactly what was included in each category (data is also incomplete but that's a smaller problem). Using compute funding vs human work time vs salaries also adds complexity. But all assumptions agree that there's vastly more capabilities than alignment work, 15x-150x or more.
[^note-6]: How alignment work generalizes to LLM AGI and from there to ASI is probably the most crucial question in alignment right now. So if you can answer it with any communicable reasons for certainty, please do let us know! The arguments seem pretty strong for some types of work (training to "patch" specific behaviors) but highly incomplete in general, leaving us making decisions in a state of collective uncertainty.
