---
title: "Expected value: how can we make a difference when we’re uncertain what’s true?"
author:
  - "Benjamin Todd"
source_url: "https://80000hours.org/articles/expected-value/"
published: 2021-09-27
created: 2026-12-23
accessed: 2026-12-23
llm-review:
  date: 2026-12-23
  model: "sonnet"
  version: "article-qc-v1.6"
  source:
    fetched: 2026-12-23
    kind: "live"
description: "A brief introduction to what expected value is, how we can use it to work out what's best to do, and some of the main objections to it."
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

![[attachments/todd-expected-value-how-can-we-make-a-difference-when-were-uncertain-whats-true-img1-81b1fd25.jpg]]

[Waqas Afzal](https://commons.wikimedia.org/wiki/File:Shinning_in_clouds_-_Makra_Peak.jpg), via Wikimedia Commons

## What is expected value? ^what-is-expected-value

If someone offered you a free beer, but told you there’s a 1% chance it contains poison, you wouldn’t drink it. That’s because the badness of drinking poison _far_ outweighs the goodness of getting a free beer, so even though you’re very unlikely to end up with poison, it’s not worth drinking.

We all make decisions about risk and uncertainty like this in our daily lives. And when trying to do good, we often face even greater uncertainty about the ultimate effects of our actions, especially when we consider all their [long-term effects](https://80000hours.org/articles/future-generations/).

In practice, we don’t — and can’t — know for sure what the effects of our actions will be. The best we can do is to consider all of the good and bad things that could result from an action, and weigh them by how likely we think they are to actually happen. So you should think of the possibility of dying in a car crash as twice as concerning if it’s twice as likely.

We call this the ‘expected value’ of our actions, which is the technical term for the sum of all the good and bad potential consequences of an action, weighted by their probability. (You can read more about the technical definition [here](https://www.britannica.com/topic/expected-utility); it’s why in our [definition of social impact](https://80000hours.org/articles/what-is-social-impact-definition/), we say what matters is promoting ‘expected wellbeing,’ rather than just ‘wellbeing.’)

For example, if a disaster rescue effort has a 10% chance of saving 100 people, then its expected value is saving 10 lives.

If another effort has a 20% chance of saving 50 lives, then it would also save 10 lives in expectation, and so we could say it has similar expected value.

Of course, it’s rare to be able to have that much precision in your estimate of either the total potential benefits or the likelihood that they occur. But you can sometimes make rough, informed guesses, and it can be better to work with a rough guess than with no idea at all.

## Why use expected value? ^why-use-expected-value

If you repeatedly make decisions with the highest expected value, then, statistically, you should end up maximising how much value you end up with over time.

More broadly, all actions have uncertain outcomes. We need some way of weighing these outcomes, or else we wouldn’t be able to say which actions have good or bad consequences. Expected value is the simplest and most defensible way to do this. Deviating from expected value can lead to decisions that seem irrational.

The arguments for this get complex – we’d recommend [this review by Joe Carlsmith](https://joecarlsmith.com/2022/03/16/on-expected-utility-part-1-skyscrapers-and-madmen) for more detail.

That said, there are many limitations to how expected value should be applied, which we cover in the next four sections:

-   Expected value is only a theoretical ideal. In most situations, it’s not helpful to explicitly make quantitative estimates of value and probability.
-   Expected value is usually only applied to what’s of value impartially, but in many decisions there may be other ethically relevant factors.
-   Expected value classically applies to values that you’re risk-neutral about. But if you’re maximising a resource — like money — that has diminishing returns, you should be risk-averse.
-   Expected value theory has some counterintuitive implications in extreme scenarios.

## Expected value is a theoretical ideal, not a practical methodology ^expected-value-is-a

Moreover, even insofar as you want to maximise impact, there’s a difference between the _theoretical ideal_ we’re aiming for, and the _methods_ we use to get towards that ideal.

As a theoretical ideal, if our aim is to have a positive impact, and we’d prefer to have more impact rather than less, we should generally seek the actions with the highest expected value (holding other factors equal).

But, this doesn’t mean that _when making real life decisions_ we should always make explicit estimates of the probabilities and values of different outcomes. And in fact there are good reasons to expect doing this to go wrong. For example, model error and missing factors can lead to your estimates [being overoptimistic](https://80000hours.org/2023/02/how-much-do-solutions-differ-in-effectiveness/#ways-the-data-might-overstate-the-true-degree-of-spread), if not wildly askew (e.g. see [Goodhart’s law](https://www.lesswrong.com/tag/goodhart-s-law)).

Making explicit estimates of expected value is _sometimes_ useful as a method — such as when you’re comparing two global health interventions — but it’s often better to look for useful rules of thumb and robust arguments, or even use gut intuitions and snap decisions to save time.

For example, little of our work at 80,000 Hours involves explicit or quantitative estimates of the impact of different careers. Rather, we focus on finding good _proxies_ for expected value, such as the [‘importance, neglectedness, and tractability’ framework](https://80000hours.org/articles/your-choice-of-problem-is-crucial/) for comparing problems, or the concepts of [leverage](https://80000hours.org/articles/leverage/) and [career capital](https://80000hours.org/articles/career-capital/).

What’s important is that you try to find proxies that don’t neglect _either_ the value of potential outcomes of your action or how likely they are to happen.

In short, practical decision making should use whatever methods work. Expected value is a theoretical tool that can help us think more clearly about the consequences of our actions, whether applied directly, or by helping us to find better rules of thumb.

## Is expected value all that matters? ^is-expected-value-all

Expected value is helpful for comparing the impact of different actions (i.e. how much ‘value’ they lead to), but we don’t think impact (narrowly construed) is the only thing you should consider when making decisions.

For instance, we [don’t generally endorse doing harm in your career](https://80000hours.org/articles/harmful-career/), even if you think the harmful action on balance has a positive expected value. You should also be careful to avoid actions that could unintentionally cause serious harm or [set back your field](https://80000hours.org/articles/accidental-harm/).

More broadly, there are other kinds of moral considerations besides positive impact, such as character and rights, and you might have other important personal values, such as loyalty to your friends and family. Trying to maximise expected value _to the exclusion of all else_ generally seems like a mistake.

## Expected value and risk ^expected-value-and-risk

Expected value in its classic form can only be applied when you are ‘risk neutral’ about the outcomes. By contrast, if you were risk averse, you might prefer getting a ‘sure thing’ rather than an uncertain bet even if its expected value were higher. While there are many cases in which it makes sense to be approximately risk neutral, there are many instances in which you shouldn’t.

For instance, we would argue that it’s better to take a 50% chance of saving 100 lives than a 100% chance of saving 10 lives, even though the first option involves more risk, because the expected value of the first bet is so much higher.

On the other hand, you shouldn’t be risk neutral about resources with diminishing returns, such as money, especially if you are taking large gambles.

To see why, consider that it’s much harder to donate $10 billion effectively than $1 million, because you’ll start to run out of opportunities. This means that if someone already has $10 billion, doubling their money is much less useful, because it’ll be so hard to spend the extra.

More generally, you should only be close to risk-neutral about _resources_ when you’re a small actor relative to others working on your cause, and the outcome isn’t correlated with what happens to those other actors. We don’t endorse 100% risk neutrality due to the many reasons for moderation, which we [summarise](https://80000hours.org/2023/05/moderation-in-doing-good/) in a separate post, such as [moral uncertainty](https://80000hours.org/articles/moral-uncertainty/). (Technical aside: we’d generally guess that for a cause as a whole, money has logarithmic returns, which implies a significant degree of risk aversion at the level of the cause as a whole.)

This said, for individuals planning their career, we think there are good arguments to take on more risk than normal, provided you are careful about downsides and have a personal safety net. We discuss this [in a separate article](https://80000hours.org/articles/be-more-ambitious/).

## Objections to using expected value even in principle ^objections-to-using-expected

Whether the expected value approach is always the ideal way to assess impartial outcomes for values without diminishing returns, even theoretically, is also debated.

These debates often focus on _unusual_ circumstances, such as when dealing with tiny probabilities of extreme amounts of value, as in [Pascal’s wager](https://en.wikipedia.org/wiki/Pascal%27s_wager), or the [St Petersburg paradox](https://en.wikipedia.org/wiki/St._Petersburg_paradox).

Or imagine you’re given the choice between a 51% chance of doubling the future value of the world, and a 49% chance of ending the world. This bet arguably has positive expected value, which suggests you should take it.

However, most people (including us) would never take this bet, even in a theoretical case where we knew these probabilities were right.

Indeed, if you take the bet repeatedly, the probability of ending the world tends to 100%.

So, naively maximising expected value doesn’t always work, even as a theoretical ideal.

Unfortunately, alternatives to expected value have paradoxes of their own. So, once we’re dealing with cases like these, we’re facing unsolved problems in ethics and decision theory, and we certainly don’t have the answers.

These limits to our knowledge are one reason why it can be important not to commit too heavily to a single theoretical framework.

One saving grace is that these kinds of problematic cases rarely seem to arise in ordinary decisions, and in those cases, our take is that expected value is still generally the best theoretical answer for how to weigh the value of different uncertain outcomes.

Unfortunately, however, some have argued that cases with this structure _do_ sometimes come up when trying to make a difference. One example is the so-called problem of ‘fanaticism’ — named because there can be cases where small probabilities of large amounts of value seem to justify apparently fanatical actions.

We certainly don’t advocate that one should “bite the bullet” and behave fanatically. One reason for this is that we always try to consider multiple perspectives, including other moral perspectives, in our actions, which usually rules out fanatical actions, especially those that harm others. (Read more in our article on the [definition of social impact](https://80000hours.org/articles/what-is-social-impact-definition/).)

If you want to start learning more about the philosophical puzzle of fanaticism, we have a [podcast episode focusing on it](https://80000hours.org/podcast/episodes/christian-tarsney-future-bias-fanaticism/), and see this [list of further reading](https://forum.effectivealtruism.org/tag/fanaticism).

## Learn more ^learn-more

-   The Effective Altruism Forum’s [Reading list on expected value](https://forum.effectivealtruism.org/tag/expected-value)
-   [Criteria of rightness vs. decision procedures](https://forum.effectivealtruism.org/posts/voDm6e6y4KHAPJeJX/act-utilitarianism-criterion-of-rightness-vs-decision), by Amanda Askell, examines the difference between finding what is right, and making decisions based on an answer to that question
-   [Expected value](https://www.cold-takes.com/expected-value/), by Holden Karnofsky, explains in theory why it’s important to think in terms of expected value, and [Bayesian mindset](https://www.cold-takes.com/the-bayesian-mindset/), by Holden Karnofsky, looks at thinking in terms of probabilities and expected value for real-world decisions
-   [Other-centered ethics and Harsanyi’s Aggregation Theorem](https://forum.effectivealtruism.org/posts/iupkbiubpzDDGRpka/other-centered-ethics-and-harsanyi-s-aggregation-theorem), by Holden Karnofsky, gives a more rigorous argument for using expected value calculations to make ethical decisions
-   [What is risk aversion?](https://forum.effectivealtruism.org/topics/risk-aversion)
-   [How risk averse should young people be about their careers?](https://80000hours.org/2019/11/anonymous-answers-risk-aversion/)
-   [When should altruists be financially risk averse?](https://reducing-suffering.org/when-should-altruists-be-financially-risk-averse/) by Brian Tomasik, and [Risk aversion and investment for altruists](https://rationalaltruist.com/2013/02/28/risk-aversion-and-investment-for-altruists/) by Paul Christiano.
-   [Be more ambitious](https://80000hours.org/articles/be-more-ambitious/)
-   Podcast: [Alan Hájek on puzzles and paradoxes in probability and expected value](https://80000hours.org/podcast/episodes/alan-hajek-probability-expected-value/)

<hide>

## Read next ^read-next

This is a supporting article in our [foundations series](https://80000hours.org/advanced-series/). Read the [next article](https://80000hours.org/articles/your-choice-of-problem-is-crucial/) in the series, or here are some others you might find interesting:

</hide>
