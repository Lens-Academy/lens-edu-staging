---
title: "ITN 201: pitfalls in ITN BOTECs"
author:
  - "Lizka"
source_url: "https://forum.effectivealtruism.org/posts/ECYrN8aY42KyQbPZe/itn-201-pitfalls-in-itn-botecs"
published: 2025-08-13
created: 2026-12-23
accessed: 2026-12-23
llm-review:
  date: 2026-12-23
  model: "sonnet"
  version: "article-qc-v1.6"
  source:
    fetched: 2026-12-23
    kind: "live"
description: "The fact that the ITN framework can help us prioritize between problems feels almost magical to me.  But when I see ITN BOTECs in the wild, I’m often very skeptical. It seems really easy for these estimates to be inadvertent “conclusion-laundering” — regurgitating the author’s opinions in a quantitative or more robust-seeming form without actually providing any independent signal. And even when that’s not the case, the bottom-line estimates can seem so noisy and ungrounded that I trust them less than my fuzzy, un-BOTECed intuitions."
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

The fact that the ITN framework[^note-1] can help us prioritize between problems feels almost magical to me.

But when I see ITN [BOTECs](https://forum.effectivealtruism.org/topics/fermi-estimate) in the wild, I’m often very skeptical. It seems really easy for these estimates to be inadvertent “conclusion-laundering” — regurgitating the author’s opinions in a quantitative or more robust-seeming form without actually providing any independent signal. And even when that’s not the case, the bottom-line estimates can seem so noisy and ungrounded that I trust them less than my fuzzy, un-BOTECed intuitions.

**So I’m**[^note-2] **sharing notes on some pitfalls that seem especially pernicious and common** to (i) help BOTEC authors avoid these issues, (ii) nudge readers to be somewhat cautious about deferring to such estimates, and (iii) encourage people to supplement (and/​or to replace) ITN BOTECs with other approaches.

_Note: I expect the post will make more sense to people who are already somewhat familiar with ITN and estimation. (See other content for_ [_background on the ITN framework_](https://forum.effectivealtruism.org/topics/itn-framework?sortedBy=relevance) _or on_ [_BOTECs_](https://forum.effectivealtruism.org/topics/fermi-estimate)_/​_[_fermi estimates_](https://forum.effectivealtruism.org/posts/iJSYZJJrLMigJsBeK/lizka-s-shortform?commentId=cte7xmTMvhJckpzcW)_.) It’s also a fairly informal post — more like “research/​field notes” than “article”. As always, expect mistakes._

### **Brief outline of my views** ^brief-outline-of-my

-   ITN BOTECs are useful for quick comparisons of well-defined, reasonably narrow problems that are of a similar kind (and that we can picture solving), like malaria and diabetes.
    
-   **The further we stray from this “safe zone”** — e.g. if the problems we’re evaluating are loosely scoped, very broad, or speculative/​hard to picture, or if there are significant structural differences between them — **the less we should update on the results.**
    
-   (Although the BOTECs can still be useful as exercises for prompting richer discussions and clarifying the problems)
    

Specific pitfalls (outside the safe zone) include:

1.  **Illusions of tractability:** ITN BOTECs may rely on (and obscure) unwarranted optimism about the fraction of a problem that we can realistically make progress on
    
    -   _→ Make sure the way you define the “problem” only covers things that contemporary humans can predictably affect or that the approach (implicitly) considered has leverage over, and take care when applying the “tractability doesn’t differ that much” heuristic_
        
2.  **Inflated neglectedness\*importance:** ITN estimates sometimes consider broad versions of the problem when estimating _importance_ and narrow versions when estimating total investment for the _neglectedness_ factor (or otherwise exaggerate neglectedness), which inflates the overall results
    
    -   _→ Be more explicit when outlining the problem areas & make sure to use consistent boundaries for different parts of the estimate, double check that you’re not missing relevant work (including over time) for your estimates of the amount of investment in the space, and if you’re estimating “neglectedness” via “slices” of investment instead of trying to account for everything, check how consistently representative those slices seem to be (particularly if the problems you’re comparing are structurally quite different)_
        
3.  Notes on a few other ITN-specific pitfalls
    
    1.  _(This collects links on (i) cases when the returns to investment are not our standard log-ish curves, (ii) the two envelopes problem, as it shows up in ITN estimates, and (iii) complications when using point estimates of problem difficulty.)_
        
4.  **Precarious frameworks:** ITN BOTECs suffer from all of the issues that plague any quantitative frameworks
    
    1.  _→ Avoid complex, “spindly” models, do some sensitivity checks, sanity check your results by trying to approach the problem from a very different direction — including via non-ITN BOTECs — and generally try to update cautiously and only after poking at the model_
        

Finally, I think **ITN is simply not the best tool for every prioritization job**, and I worry it’s become a strong default or authority even when other approaches are more appropriate. For instance, it’s sometimes better to just weigh the expected [effects (and costs)](https://forum.effectivealtruism.org/topics/cost-effectiveness-analysis?sortedBy=relevance) of a potential intervention. (Or to sketch out what exactly an influx of resources in an area might accomplish and evaluate those outcomes.) Then we can find [conversion factors](https://80000hours.org/2014/01/neglectedness-and-impact/) to compare between our exciting options. Alternatively, we could focus more on heuristics like “[relative to society, how much do I value this cause?](https://80000hours.org/2014/01/neglectedness-and-impact/)” Or we could shift somewhat away from EV-focused calculations (for discussion see [e.g.](https://forum.effectivealtruism.org/posts/RSxff9TRoggYuFHAL/cooperative-or-competitive-altruism-and-antisocial), and [more notes here](https://forum.effectivealtruism.org/posts/yYX7Rk7mHWxgwc762/notes-on-dynamism-power-and-virtue)). Etc.

---

# 1\. Illusions of tractability ^1-illusions-of-tractability

There’s a useful rule of thumb that “[Most problems fall within a 100x tractability range](https://forum.effectivealtruism.org/posts/4rGpNNoHxxNyEHde3/most-problems-fall-within-a-100x-tractability-range-under)”. (See the footnote for a summary of the basic argument.[^note-3])

But this kind of heuristic is applied where it shouldn’t be, sometimes in ways that are very hard to notice.

### **a. Hard upper limits;** our leverage may only cover a small fraction of the problem we’re hoping to solve ^a-hard-upper-limits

We sometimes use ITN to evaluate _approaches_ (e.g. vaccines, alternative proteins, [IIDM](https://forum.effectivealtruism.org/topics/improving-institutional-decision-making), AI alignment) instead of _problems_ (people getting sick, farmed animal welfare, …). This requires some care, as **the approach we’re considering may only be able to solve a small fraction of the underlying problem** — even with unlimited investment. (For instance, I think no amount of investment in technical alignment research could reduce the risks of rogue AI agents making the Earth uninhabitable to humans to ~0.) In extreme cases, our approach could be a total dud.[^note-4]

And simply sticking to “approach-agnostic” ITN BOTECs wouldn’t get us very far; the whole point of these estimates is directing additional resources to real-world areas of work.[^note-5] So even if the BOTEC focuses exclusively on the underlying problems, whatever area will get extra investment may only ever be able to help with a small fraction of the problem and we’ve merely shifted the concern to a different point in the story.

![[attachments/lizka-itn-201-pitfalls-in-itn-botecs-img1-746ae18a.png]]

Illustration; scaling up investment in a particular approach might only solve a fraction of the underlying problem, even in the limit.

This gets even trickier when we’re dealing with a broad, speculative problem area. Even if we can list some interventions that could help, **we (modern-day humans) may have no real ways of predictably helping with more than a tiny fraction of the problem space**.[^note-6] Any progress we manage to achieve might be limited in reach, making a difference only for specific sub-areas (e.g. in [pockets of predictability](https://stefanschubert.substack.com/p/against-cluelessness-pockets-of-predictability?utm_medium=reader2)). So although the problem may be solvable _in theory_, we really shouldn’t expect that doubling investment would solve a nontrivial portion[^note-7] of the overall space (as the tractability heuristic might suggest).

For instance, ITN BOTECs of problems like “(optimal) allocation of [space resources](https://forum.effectivealtruism.org/topics/space-governance?sortedBy=relevance)” or “[post-AGI non-human-animal suffering](https://forum.effectivealtruism.org/posts/tGdWott5GCnKYmRKb/a-shallow-review-of-what-transformative-ai-means-for-animal)” might gesture to the sheer scale of the issue — the potential of many galaxies, an astronomical number of animals — and then appeal to the tractability-range heuristic and the causes’ (real!) neglectedness to argue that we should invest more in them today. But the practical area of work that we can currently pursue may be fundamentally limited.

**We can try to resolve this “hard upper limits” issue by zooming in on the accessible subset of the problem space** (and penalizing our “importance” score to account for the change): i.e. redrawing the boundaries of the problem to count only the (expected) subset that, in the limit, seems solvable via modern methods /​ a chosen approach. Bypassing ITN entirely and trying to directly estimate the cost-effectiveness of an exciting-seeming project could also help, especially when the extent of our leverage is very uncertain.

### **b. The “cause-stuffing pump”** — or why the 100x heuristic can bias us towards wider (and/​or vaguely defined) problem areas ^b-the-cause-stuffing-pump

A related issue can be illustrated by demonstrating how it can be exploited.

Let’s say I want to argue for Cause A, comparing it to Cause B. And let’s assume that my initial ITN estimates come out roughly similar for A and B. Then I can _pump_ A’s “ITN score” up by expanding its boundaries and applying the tractability-range heuristic:

**The cause-stuffing pump—instructions**

1.  Find a bunch of problems in A’s vicinity — ideally ones that could arguably fall under A’s broad mission — that are extremely neglected and collectively extremely high on “importance”
    
    1.  Let’s say that if we managed to solve them all, it’d be 1000x as valuable as solving A
        
    2.  Crucially, these problems don’t have to be at all _tractable_[^note-8], and (unless we’ve stumbled on a gold mine) they’ll probably be worse targets for extra investment than what we were originally considering in A
        
2.  Now redraw the boundaries of A, making sure to include all those extra problems
    
    1.  For instance, if “A” was originally “vaccinate these 100 people”, then in Step 1 we might have identified 100,000 additional unvaccinated people who are extremely difficult to reach (e.g. they’re in an active war zone), and in Step 2 we redefined A to include vaccinating the new group of people, too
        
    
3.  Reap the benefits:
    
    1.  A quick-and-dirty ITN BOTEC for A would find that:
        
        1.  Its _importance_ has gone up by ~1000x
            
        2.  We chose extremely neglected problems to add, so we didn’t really move A’s _neglectedness_
            
        3.  And we can apply our tractability heuristic and say that we’ve cut down tractability by, at most, 100x
            
        
    2.  → So marginal investment in A suddenly looks (at least) 10x better than it did before — despite the fact that it’d be going to the exact same target
        
    

![[attachments/lizka-itn-201-pitfalls-in-itn-botecs-img2-12ccd28a.jpg]]

Illustration of the “cause-stuffing pump”

**Is this just a theoretical concern?**

The setup above may seem contrived and adversarial, but the underlying dynamic shows up naturally (and in sneakier forms!) **when we compare crisp, narrow problems with neglected-but-broad problems with blurry boundaries**.

For instance, it’s easy to accidentally inflate ITN results for a field like “[preparing for the intelligence explosion](https://www.forethought.org/research/preparing-for-the-intelligence-explosion)”, by imagining that a “solution” would ensure that non-Earth resources are allocated ideally from an impartial point of view (and forgetting to ask whether we have any plan of attack on that portion of the overall problem, or fully accounting for the hit to tractability). There’s no need to assume manipulation to worry about the dynamic; the _natural_ description of what “success” looks like for areas like “preparing for the IE” could easily include low-leverage, high-importance issues as sub-goals.[^note-9]

(And we should be careful about responses here that amount to: “Sure, it’s _unlikely_ that we can affect the overall problem. But we _might_ be able to, and the resulting EV is really high.” See links on two-envelopes-problem-like issues, below, and various discussions of [Pascal’s mugging](https://forum.effectivealtruism.org/topics/pascal-s-mugging).)

**Some specific recommendations for avoiding the cause-stuffing pump:**

-   Be very careful with the 100x heuristic when we’re comparing problems of radically different breadth
    
-   Where possible, replace broader problem areas with sub-problems[^note-10] that are more similar in scope to the other problem(s) in the ITN comparison
    
-   More generally, try to always focus on the _leverage_ we have
    
    -   In particular, sometimes focusing on broader problems _actually makes sense_. The key question here is whether zooming out and focusing on the broader problem gives us an unusual amount of **leverage**, making it possible to make faster progress on the whole thing than we’d be able to do by focusing on a sub-domain. (More in this monster-footnote.[^note-11])
        

_(Related discussion in_ [_Why we look at the limiting factor instead of the problem scale_](https://www.charityentrepreneurship.com/post/why-we-look-at-the-limiting-factor-instead-of-the-problem-scale)_, and parts of_ [_this recent post_](https://forum.effectivealtruism.org/posts/tGdWott5GCnKYmRKb/a-shallow-review-of-what-transformative-ai-means-for-animal#1__Paradigm_shifts__how_they_screw_up_our_levers__and_the__eras__we_might_target).)

# 2\. Inflating neglectedness\*importance ^2-inflating-neglectedness-importance

### **a. Mismatched boundaries** ^a-mismatched-boundaries

It’s easy to artificially exaggerate “_how I\*T\*N_ an area is” by considering a broad mission for its “importance”[^note-12] while counting only specific kinds of work as “relevant investment” for the “neglectedness” factor.

Let’s take “[improving institutional decision-making](https://forum.effectivealtruism.org/topics/improving-institutional-decision-making)” (IIDM) as an example. We might try to estimate a (baseline for) “importance” by asking how valuable it would be if key institutions were more sane (by some measure). We might then be tempted to estimate “neglectedness” in terms of the number of people working _explicitly_ on “IIDM.”

**But the resulting estimate would be very off**. We’re ignoring all the _other_ investment that helps improve the sanity of those institutions, so our guesses about the amount of low-hanging fruit left in the space will be overly optimistic. (You can picture this as noticing that we’re further along the diminishing-returns curve than we initially thought we were, so the value of an extra unit of investment here will be lower than we expected.)

![[attachments/lizka-itn-201-pitfalls-in-itn-botecs-img3-dab1b7f1.jpg]]

Illustration of the “mismatched boundaries” issue: we sometimes consider a broader range of work/​activity when estimating “importance” (eyeballing the potential of the space) than we do when evaluating how neglected it is, which inflates “ITN scores”

(Like before, this pitfall is harder to avoid when the problem’s boundaries are blurrier.)

To guard against this issue, I recommend indexing the problem’s definition on the thing you want to count as “relevant investment”; take whatever method/​approach you want to consider for “neglectedness” and use that to specify the problem’s overall boundaries (which in turn will get used to estimate the area’s potential impact). For instance, we could define the mission of preparing for the intelligence explosion as “better understand the issues a potential intelligence explosion would bring and advance AI macrostrategy research” instead of “prepare for the intelligence explosion” — and then penalize “importance” to account for the narrowed focus. (This is related to the “hard upper limits” discussion above.)

But we can basically just choose which of I, T, or N we want to try to adjust to fit with the other two.[^note-13] The point is consistency.

And simply explicitly describing the problem’s boundaries can help a lot.

### b. Other ways “neglectedness” gets exaggerated or skewed ^b-other-ways-neglectedness

An undercurrent in the above is that it’s quite easy to think a problem area is more neglected than it is, because of things like:

-   **Methodology myopia:** Counting only a specific kind of approach to making progress on the problem (often the approach that falls under the sticker label we give the problem)
    
-   **Insider’s curse:** Being ignorant of investment from sources that we’re less familiar with
    
-   **Presentism:**
    
    -   Not accounting for future investment[^note-14]
        
    -   Not realizing that a lot of (relevant) investment has already gone into the problem in the past (in fact, maybe, the approach you’re considering has already been tried and filtered out — there were [skulls](https://slatestarcodex.com/2017/04/07/yes-we-have-noticed-the-skulls/))
        
    

![[attachments/lizka-itn-201-pitfalls-in-itn-botecs-img4-138d42e4.jpg]]

Methodology myopia meme-illustration ([Source for the image](https://knowyourmeme.com/memes/our-blessed-homeland-their-barbarous-wastes))

These biases are more potent for certain kinds of problems. We should take extra care when, for instance:

-   Blurry boundaries — many very different kinds of work _could_ be contributing non-trivially, but it’s kinda unclear
    
-   The network/​population you’re familiar with accounts for a smaller fraction of the relevant investment
    
-   You’re exploring what _seems_ like a niche, relatively new methodology (and you wouldn’t immediately notice if other types of work contribute a lot)
    
-   The problem is a globally relevant future challenge that appears to be gaining traction/​attention, or one that’ll likely get automated as quickly as it can be
    
    -   ...so it’ll likely get a lot of future investment — although be careful with your [windows of opportunity](https://www.forethought.org/research/preparing-for-the-intelligence-explosion?reloaded=true#5-when-can-we-defer-challenges-to-aligned-superintelligence)
        
    

_(See also this_ [_list_](https://forum.effectivealtruism.org/posts/zdAst6ezi45cChRi6/list-of-ways-in-which-cost-effectiveness-estimates-can-be#How_cost_estimates_can_be_misleading) _of ways in which cost estimates can be misleading.)_

**Note: We can also** _**under**_**appreciate the “neglectedness” of an area.**

Some popular areas of work might have highly neglected (and important) _subareas_. To evaluate such cases, we can simply introduce the subarea as a standalone problem and focus on _that_ for both “importance” and “neglectedness”.[^note-15]

Alternatively, you might be exploring a new _angle_/​approach on an established problem. If we treated investments from the new angle as “more of the same”, we’d effectively be ignoring the possibility of newly-unlocked low-hanging opportunities. But we can’t just pretend like investment from the old angles didn’t exist and act as if we’re dealing with a [green field](https://blog.givewell.org/2014/05/29/potential-u-s-policy-focus-areas/#Sec3); _some_ of the fruit have in fact been picked. Indexing the problem (or “opportunity”) on the specific angle and its potential could help. For instance, an ITN-style BOTEC of [fracking](https://en.wikipedia.org/wiki/Fracking) could focus on _newly accessible_ deposits of oil/​natural gas.[^note-16]

_(For more, see_ [_this post_](https://forum.effectivealtruism.org/posts/pckJu3L6XDwDgHKvZ/there-can-be-highly-neglected-solutions-to-less-neglected) _on highly neglected solutions to less-neglected problems.)_

Finally, it’s also worth remembering that a problem that’s getting a large amount of _discussion_ may not be getting significant amounts of _investment_.

### c. Using unrepresentative “slices” of total investment for comparisons of problems’ overall “neglectedness” ^c-using-unrepresentative-slices

A variant on the “mismatched boundaries” issue shows up in _relative_ ITN BOTECs. (“How much more ‘ITN’ is A than B? Well, A is 2x more ‘important’ than B …”)

Instead of comparing _total_ relevant investment (of all kinds, across the world, etc.) to get the relative “neglectedness” of some problems, we often look at _slices_ of investment, like _money invested in a particular year, from a particular country_. (E.g. “in _2023_ in the _US_, there was \[N\] times less _money_ spent on farmed animal welfare than there was on wildlife conservation”.) This often makes sense, since accounting for literally all relevant investment everywhere and across all time is not feasible.

But naively **extrapolating from comparisons of such slices to overall “neglectedness”** **ratios** can skew our results if the slices aren’t similarly representative. In particular, the slicing we choose may account for a much smaller fraction of “all relevant investment” for one of the areas in question than for the other(s).

For instance, it might be the case that:

-   ...the US is an outlier for one of the problems (e.g. because Americans care an unusual amount about one of the issues), so shifting to a global view would change the ratio
    
-   ...one of the problems gets a lot more non-financial investment (e.g. relevant volunteering)
    
-   ...investment is growing or falling rapidly for one of the areas (or otherwise fluctuating by year, such that e.g. 2023 isn’t representative)
    

![[attachments/lizka-itn-201-pitfalls-in-itn-botecs-img5-2e91c770.png]]

Illustration; we narrow our comparison of investment to “slices”, but these may not be similarly representative.

Extrapolating from slice-based comparisons is generally safer for problem areas that are of a similar type (since investment will fluctuate similarly across time, vary less idiosyncratically by country or type of investment, etc.).

# **3\. “Edge cases” & other issues with ITN** ^3-edge-cases-other

Applying the ITN framework can mislead us in other ways, too. Here are quick notes and links on a few additional ones (this is still not exhaustive):

-   **i) ITN assumes diminishing returns to investment, and sometimes that’s not actually appropriate.** See e.g.:
    
    -   [Concave and convex altruism](https://forum.effectivealtruism.org/posts/GzJHagyuEbWdxDFjJ/concave-and-convex-altruism)
        
        -   And also: [Complications in evaluating neglectedness](https://casparoesterheld.com/2017/06/25/complications-in-evaluating-neglectedness/)
            
        
    -   Additionally, even if we expect that returns to investment are _generally_ log-ish, returns might be different on the scale on which you’ll realistically operate
        
        -   Related: [A cause can be too neglected](https://forum.effectivealtruism.org/posts/NktbYpwa48u23c5XL/a-cause-can-be-too-neglected)
            
        
    
-   **ii) The “two envelopes problem” can show up in ITN estimates** when we’re trying to evaluate “importance” via ratios/​relative values
    
    -   See [this recent post](https://forum.effectivealtruism.org/posts/atdmkTAnoPMfmHJsX/multiplier-arguments-are-often-flawed), more discussion from Brian Tomasik [here](https://reducing-suffering.org/two-envelopes-problem-for-brain-size-and-moral-uncertainty/), and [this thread](https://forum.effectivealtruism.org/posts/btTeBHKGkmRyD5sFK/open-phil-should-allocate-most-neartermist-funding-to-animal?commentId=nt3uP3TxRAhBWSfkW) from Carl Shulman
        
    -   ([This post](https://forum.effectivealtruism.org/posts/8Ban7AnoqwdzQphsK/we-can-do-better-than-argmax) on argmax & content linked in it might also be useful, as might [this one](https://forum.effectivealtruism.org/posts/nwckstt2mJinCwjtB/we-should-be-more-uncertain-about-cause-prioritization-based))
        
    
-   **iii)** And using point estimates instead of distributions can also get messy
    
    -   See, for instance, [Beware point estimates of problem difficulty](https://forum.effectivealtruism.org/posts/hhivmG7KJZrCJ3qyF/beware-point-estimates-of-problem-difficulty)
        
    

# **4\. Precarious frameworks & the garbage-in, garbage-out effect** ^4-precarious-frameworks-the

A final type of pitfall is not specific to ITN estimates, but seems to show up a lot in that context: **over-updating on the results of precarious, complicated, and untested models.**

Any quantitative framework suffers from the “garbage in, garbage out” problem.[^note-17] It’s really easy to rely on a chain of biased inputs and decisions about how to combine them, such that the ultimate result is systematically skewed (or extremely noisy). Even when we try to track uncertainty, [model uncertainty can dwarf the estimated uncertainty in the model](https://www.lesswrong.com/posts/nLkkzrZvD5mWbLMe3/when-the-uncertainty-about-the-model-is-higher-than-the) — which is [especially likely](https://arxiv.org/pdf/0810.5515) when we’re dealing with low probabilities and high stakes.

As a general rule, the less _grounded_ an input (or a decision about how to combine inputs) is, the more wiggle room our biases will have to fudge the process and skew the results. Moreover, BOTEC results can be very sensitive to a single input or logical step.

We worry more if our result depends on the product of many sub-estimates. The uncertainty/​noise around each will ~multiply, it’s easy for the inputs to be off in a correlated way, and the way we’ve set up the model might imply something about the distributions they’re drawn from that we do not endorse.[^cite-18] This suggests we should, all else equal, favor simpler models with fewer layers.

And the more complex the framework, the harder it is for us or others to notice the weakest links and stay calibrated about the results’ strength.

![[attachments/lizka-itn-201-pitfalls-in-itn-botecs-img6-7ba7de16.jpg]]

Meme illustration

So if you’re relying on an ITN BOTEC, I fairly strongly suggest that you:

-   Check how trustworthy the BOTEC setup seems, understand its assumptions
    
    -   Do some stress tests & sensitivity checks — e.g. see what happens when you tweak your setup or inputs
        
    -   Don’t just vary parameters randomly; think about what perspectives or worldviews would systematically push multiple parameters in the same direction
        
    
-   Check how [_tethered_](https://forum.effectivealtruism.org/posts/uHDsgBroWB9pEJ32L/fake-thinking-and-real-thinking#5_4_Tethering_your_concepts) the concepts/​inputs that feed into it are
    
    -   (Can you actually imagine success? Can you picture what “doubling” would mean, where that effort would go?)
        
    
-   Sanity check the conclusion by approaching it from a very different direction — e.g. by constructing a very different kind of estimate (see footnote[^note-19])
    

_**See also**_

[_Why We Can’t Take Expected Value Estimates Literally (Even When They’re Unbiased)_](https://www.lesswrong.com/posts/RdpqsQ6xbHzyckW9m/why-we-can-t-take-expected-value-estimates-literally-even)_, an_ [_older post_](https://forum.effectivealtruism.org/posts/zdAst6ezi45cChRi6/list-of-ways-in-which-cost-effectiveness-estimates-can-be) _on ways in which cost-effectiveness estimates can be misleading,_ [_Many Weak Arguments vs. One Relatively Strong Argument_](https://www.lesswrong.com/posts/9W9P2snxu5Px746LD/many-weak-arguments-vs-one-relatively-strong-argument), [_Potential downsides of using explicit probabilities_](https://forum.effectivealtruism.org/posts/KfqFLDkoccf8NQsQe/potential-downsides-of-using-explicit-probabilities),[^note-20] _and_ [_Do The Math, Then Burn The Math and Go With Your Gut_](https://www.lesswrong.com/posts/mRsm8gibyuPWas7K5/gems-from-the-wiki-do-the-math-then-burn-the-math-and-go).

_Less related to “garbage-in, garbage-out”, but still very relevant for this post:_ [_On category I and category II problems_](https://musingsandroughdrafts.com/2021/04/05/on-category-i-and-category-ii-problems/).

<hide>

# Thanks! ^thanks

Thanks to Owen Cotton-Barratt, Max Dalton, Will MacAskill, Fin Moorhouse, Toby Ord, and various others for useful comments and feedback on an earlier draft and conversations that led to this post. (Any mistakes are mine, and these folks may disagree with some of what I’ve written here.)

</hide>

![[attachments/lizka-itn-201-pitfalls-in-itn-botecs-img7-7a0be55b.png]]

[2110](https://xkcd.com/2110/)

[^note-1]: ITN is a [framework](https://forum.effectivealtruism.org/topics/itn-framework) for estimating _the value of allocating marginal resources to a given problem area_, based on the area’s **importance** (how valuable making some amount of progress is), **tractability** (how much progress we’d make on solving this problem by increasing resources devoted to it), and **neglectedness** (a factor that corresponds to the quotient of total investment, or: “if we add one unit of resources, how much, in relative terms, will total investment in this area grow?”).

    The ITN framework is basically a way to leverage the phenomenon of **diminishing returns** to investment — the fact that making the same amount of progress on solving a problem tends to be harder further down the line, once we’ve invested more resources in the problem. This shouldn’t be too surprising; if we assume that earlier waves of investment have been [picking the lower-hanging fruit](https://www.effectivealtruism.org/articles/prospecting-for-gold-owen-cotton-barratt), then what’s left should be harder to pursue/​solve. Specifically, it [turns out](https://www.fhi.ox.ac.uk/law-of-logarithmic-returns/) we can roughly model the “return on investment” via a [log-like curve](https://www.fhi.ox.ac.uk/law-of-logarithmic-returns/). (Although you can generally use whatever diminishing-returns function you think is most appropriate given your context. See [isoelastic utility](https://forum.effectivealtruism.org/posts/LrQKdzffzkojbjLEY/pareto-distributed-opportunities-imply-isoelastic-utility).)

    Visually, you can imagine that we’ve got some general shape for a curve that models our diminishing returns to further investment. Then you can picture ITN as asking us to pick & input: (1) for _importance_, something like a scalar/​bound/​point that tells us how high up the Y-axis this curve should reach \[at a given point in time\], (2) _tractability_ can either be seen as determined by the curve itself or considered as an optional ~penalty/​adjustment on the ~slope for unusually slow/​rapid progress \[around a specific point, perhaps\], and (3) _neglectedness_ is determined by the total investment that’s gone into this area so far; i.e. where we are on the X-axis.

    (I’ll flag that I think this way of thinking about “tractability” is somewhat messy, and generally prefer to mostly just consider the shape of the curve.)
[^note-2]: I should flag that while I’ve spent a decent amount of time thinking about ITN*\[1\],* most of that has been in the form of “side-quests” and I would not call myself an ITN /​ cause prioritization expert.

    (Honestly, in many ways this post was written as a document recent-past-Lizka would have appreciated and benefited from.)

    _\[1\] especially relative to the_ [_average person_](https://xkcd.com/2501/)
[^note-3]: My rough summary of the core argument in the post (which seems sound) is:

    Let’s assume roughly logarithmic returns to investment; i.e. each doubling of resources solves approximately the same additional fraction of a given problem in expectation (a significant but pretty reasonable assumption).

    Then notice that a problem (A) being an order of magnitude less _tractable_ than some “baseline” means it takes _10 doublings_ (a ~1000x scale-up of resources) to make as much (relative) progress on that problem as we’d make by merely _doubling_ resources for a normal-tractability problem.

    That already seems like a very unusually low level of tractability; scaling up investment on a given problem by 1000x seems like it would usually give us good odds of solving the problem (i.e. would solve more than half the problem in expectation). (This ~claim will also be used below.) (The post references examples like starting a Mars colony or solving the Riemann hypothesis to suggest that most problems that are solvable in theory seem at least as tractable as this.)

    To get more extreme differences (two OOMs or more) in tractability, then, we can either find _even more_ intractable problems (that are still solvable in theory… — this seems hard), or look for unusually _tractable_ problems on the other end of the comparison. But to get a problem (B) that’s >10x _more_ tractable than is “normal” we’d need to assume that doubling investment _once_ does more than what scaling up investment in a baseline problem by _1000x_ does — i.e. more than solving most of the problem in expectation (see the above note). Which means doubling investment on B solves most of the problem (in expectation), since as noted above that’s what we think a 1000x scale-up of investment in a “baseline” problem usually does. As the post notes: “It’s rare that we find an opportunity more tractable than this that also has reasonably good \[importance\] and neglectedness.”
[^note-4]: or be insanely inefficient, and thus violate the tractability-range heuristic above
[^note-5]: These areas of work might be fuzzier and more portfolio-like (diverse) than the “methodologies” listed as examples above, but they’re still ultimately practical approaches whose viability depends on more than whether the underlying problems are, in theory, solvable.
[^note-6]: See some discussion of this kind of concern here: [A\_Note\_on\_Pascalian\_Wagers](https://forum.effectivealtruism.org/posts/tGdWott5GCnKYmRKb/a-shallow-review-of-what-transformative-ai-means-for-animal#A_Note_on_Pascalian_Wagers)
[^note-7]: if we weren’t worried about these dynamics and quickly applied the tractability heuristic, we’d expect each doubling to be at least 1/​100th as good at solving the overall problem as doubling investment in a space like farmed animal welfare
[^note-8]: (It’s _hard_ to find extremely important, tractable, neglected problems! We can pick stuff like “perfectly allocate all resources past the Earth” without worrying about whether we have any way of making progress on those issues.)
[^note-9]: I personally have done this kind of thing in some docs in the past, for this exact field (inadvertently!)
[^note-10]: (ideally your best guess at the sub-area within the broad problem that’s actually most promising /​ where you would actually direct resources if you were scaling investment)
[^note-11]: In particular, let’s start by assuming that our broad area X (e.g. “preparing for the IE”) does _not_ have synergies /​ cross-cutting interventions — such that we can basically just treat it as a bundle of distinct sub-domains. Then for the assumptions underpinning ITN to hold, we need to believe that ~each additional unit of investment in the overall bundle will be allocated _optimally_ across the sub-domains. If we assumed, instead, that additional units would be allocated randomly across the areas, then even if investment in each of those areas follows a standard log curve, overall progress would look a fair bit worse (see yellow curve below):

    ![[attachments/lizka-itn-201-pitfalls-in-itn-botecs-img8-27a01439.png]]

    (If we knew investment would go towards the single most promising sub-area, I think we should just focus on that sub-area.)

    However, **sometimes there’s real leverage**; zooming out and focusing on a broader problem allows us to make progress faster than we could by focusing on any of the sub-problems (even if we allocated investment perfectly). For “preparing for the IE” I do think there are a number of strategies/​issues that the sub-problem-focused approach would miss (and I in fact think “preparing for the IE” is more pressing right now, although mostly for non-ITN-BOTEC reasons). (But I think it’d be better to pull that synergy-oriented cluster of work — a small fraction of all work relevant to preparing for the IE — out specifically and use _that_ for ITN-style comparisons.)

    We can think of this in terms of what’s happening under the hood of the ITN framework. ITN leverages the general pattern of “diminishing returns” of investment in any given area — solving the same fraction of a given problem tends to be harder further down the line, since earlier investment likely already took care of the lowest-hanging fruit. Conversely, we’re quite likely to find unusually good opportunities ([gold](https://www.effectivealtruism.org/articles/prospecting-for-gold-owen-cotton-barratt)) to help when exploring a new area or new approach. (And it [turns out](https://www.fhi.ox.ac.uk/law-of-logarithmic-returns/) we can roughly model the “return on investment” via a log-ish curve.)

    When zooming out gives us more leverage, we can basically treat the zoomed-out version of the problem as a new, distinct area in which we may encounter gold others have missed. (Or a way to get a good vantage point on a massive field in which others are digging, to notice patterns, etc. that could help uncover better strategies...)
[^note-12]: As one specific example of this in the wild (picked randomly, not because it’s unusually bad on this front, tbc!); [gesturing](https://forum.effectivealtruism.org/posts/QkRq6aRA84vv4xsu9/space-governance-is-important-tractable-and-neglected) at the potential astronomical scale of what space governance could affect
[^note-13]: The other two:

    Adjust our _neglectedness_ estimate to account for _all_ investment that helps the problem’s broad mission (and use standard heuristics for “tractability”)

    Try to massively penalize _tractability_ — viewing it as _the ability of the specific methodology/​reference class we considered for “neglectedness”_ to make progress on solving the overall mission of the problem
[^note-14]: which, for problems that will manifest in the future, could ramp up and arrive early enough to make a real difference...

    (Thanks to Will for this point!)
[^note-15]: For example, if you think that overall, there’s a reasonable amount of investment in “nuclear risk” (given its total importance), but that nuclear winter specifically is unusually neglected, you can just define your problem as “mitigating the harms of a potential nuclear winter, assuming a significant exchange occurs” and focus on that.
[^note-16]: focusing specifically on the extraction of natural gas
[^note-17]: Every input in a BOTEC is a noisy estimate of some “true” value, and basically every “step” in the calculation (how you put “inputs” together) will further distort the true signal carried by the inputs (or lose some of it).
[^cite-18]: See [_Dissolving the Fermi Paradox_](https://arxiv.org/abs/1806.02404) for a demonstration of how much can change when a model like this is replaced by probability distributions.
[^note-19]: One way to get more [stable](https://www.lesswrong.com/posts/K33mYmEk9LoTbN92L/estimate-stability) estimates is to take **an** “_**input-search-first**_” **approach to setting up the BOTEC framework**, instead of starting with a general framework and looking for ways to estimate the inputs it demands. I.e. cast around to notice “foothold” inputs that are harder to mess with, or for which we have better intuitions and taste. Then see if you can chart a path through those via logical steps you basically trust to produce an estimate for the question you’re interested in. ([Related discussion/​advice/​tips here.](https://forum.effectivealtruism.org/posts/3hH9NRqzGam65mgPG/five-steps-for-quantifying-speculative-interventions))

    This type of approach means each input will generally be more grounded. It also often makes it easier to avoid long multiplicative chains; when we _don’t_ take the input-first approach we often end up having to sneak in “sub-BOTECs” for the supposedly bottom-line inputs like “amount of investment” (adding extra layers and injecting more noise), or sometimes reuse inputs in multiple places (making the bottom-line results more sensitive to mistakes in those inputs).

    The input-first approach might involve being flexible about the kind of end-estimate you hope to produce, and might not always look like an ITN BOTEC.

    **For instance,** if we started by hoping to produce ITN BOTECs for marginal investment in “preparing for the intelligence explosion” and a separate BOTEC for something like “alignment”, we might find that we have more footholds for comparing projects in this space to some intermediate thing, or pursuing a non-ITN BOTEC for something like “if we were to try setting up a research group focused on preparing for the intelligence explosion, how much value would it produce within the next three years relative to \[some comparable project\], in expectation?”
[^note-20]: Edited the post to add this when I came across it (again). Might add other links opportunistically again in the future, without adding new footnotes.
