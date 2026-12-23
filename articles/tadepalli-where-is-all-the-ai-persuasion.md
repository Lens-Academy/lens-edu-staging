---
title: "Where is all the AI persuasion?"
author:
  - "Karthik Tadepalli"
source_url: "https://blog.karthiktadepalli.com/p/persuasion"
published: 2026-11-17
created: 2026-12-23
accessed: 2026-12-23
llm-review:
  date: 2026-12-23
  model: "sonnet"
  version: "article-qc-v1.6"
  source:
    fetched: 2026-12-23
    kind: "live"
description: "AIs can out-debate you, but they can't make you listen"
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

Persuasive AI is one of the classic AI risk scenarios. If AIs can talk people into believing or doing things they wouldn’t otherwise believe or do, that could seriously threaten elections and democratic institutions. In more dramatic scenarios, it’s a threat to human control over AI itself: before an AI can act in the world on its own, it could convince humans to act on its behalf. This worry goes all the way to the top of the industry:

> **Sam Altman** (@sama)
>
> i expect ai to be capable of superhuman persuasion well before it is superhuman at general intelligence, which may lead to some very strange outcomes
>
> [12:19 AM · Oct 25, 2023](https://twitter.com/sama/status/1716972815960961174)

> **Elon Musk** (@elonmusk)
>
> So many people are going to get one-shotted by super persuasive super intelligences and I might be one of them
>
> [6:35 AM · Oct 19, 2026](https://x.com/elonmusk/status/2112070071401238607)

We now have a growing pile of studies that tell us AIs are now extremely persuasive, more so than expert humans. But does persuasion in a study setting translate into real-world persuasion? It turns out the answer is _no_.

That gap matters beyond persuasion. The critical question today is whether AI progress on checkable tasks will generalize to fuzzy tasks. Because fuzzy tasks are by definition hard to evaluate, we have very little evidence to go off of. Persuasion is a rare fuzzy domain where we can actually check evaluations against real-world evidence. Whether AI progress extends to the fuzzy parts of real-world persuasion can tell us whether to expect it to extend to fuzzy tasks in other domains, like AI research.

So: **where is all the AI persuasion?**

## On paper, frontier AIs are superhuman at persuasion ^on-paper-frontier-ais

A long line of research has shown that AIs are frighteningly persuasive. Most recently, in June 2026, the UK AI Security Institute released a [study](https://arxiv.org/pdf/2606.16475) in which frontier models were matched up against champion debaters and expert political canvassers to see who was better at changing people’s minds in text conversations. Across nearly 20,000 conversations on policy issues, AIs moved people’s views about 5 points more than the elite debaters and professional canvassers did. They even got people to give more real money to charity. The bottom line was that the best AIs now out-persuade the best humans we can find.

In another [study](https://www.nature.com/articles/s41586-025-09771-9), researchers had AIs talk with voters ahead of the 2024-25 American, Canadian and Polish national elections to see whether they could change minds in a high-stakes election. They could, with effects several times larger than those of typical political ads.

The earlier research on AI persuasion is summarized in a 2025 [meta-analysis](https://arxiv.org/html/2512.01431) that pooled seven studies from 2023 to 2025. It found that AIs were, on average, about as persuasive as humans. But results varied wildly from study to study, and most of that variation came down to which model was used, whether the AI was having a conversation or writing a one-off message, and what topic it was arguing about – which is why the newest studies, with frontier models in live conversation, find AIs pulling ahead.

All of these studies together show a clear trajectory: a couple of years ago, AIs had caught up with ordinary human persuaders, and today, frontier models in live conversation beat the best humans we can find and move people’s views more than political ads do.

You get the point. I’ve dumped a bunch of studies on you, and they all point the same way: AIs have enormous persuasive power.

## But there’s no evidence of AI persuasion in the wild ^but-theres-no-evidence

If we really have superhuman persuasion technology – available to every political campaign and intelligence agency in the world – then we should expect to see it working in the wild. Do we?

(I’m focusing on political and social media persuasion, which doesn’t cover every kind of AI persuasion. For example, an AI put in control of a platform could manipulate its recommendations. I’m interested in the specific kind of persuasion the studies measure, directly communicating information and opinions, because that’s what tells us whether the studies are misleading about real-world impact.)

The obvious place to start is the 2026 midterm elections. Campaigns [spent](https://mediaproject.wesleyan.edu/releases-102926/) at least $187 million (and probably more) on AI-generated ads. But they themselves [acknowledged](https://www.poynter.org/fact-checking/2026/ai-generated-political-ads-2026-midterm-elections/) that this wasn’t very effective – a point underscored by the fact that Republicans did about 90% of this spending and got crushed. A few campaigns used AI chatbots for text-message canvassing – the medium where you might expect AIs to shine – but even this didn’t work. One campaign [reported](https://www.cbsnews.com/news/ai-campaign-texts-midterms/) that only 1.7% of targeted voters responded to these chatbots at all, and of those, only 10-20% stayed engaged with the chatbot for an hour or more. That’s not _nothing_, but it is far from powerful.

Most compelling is the missing evidence of political persuasion at the aggregate level. If AI campaign messaging were changing minds, it should show up in the results as a late swing toward whoever was doing the messaging – a swing the polls would have partly missed. Since Republicans did most of the AI ad spending, you’d expect them to beat their polls. Instead, the polls [underestimated Democrats by about four points](https://washingtonpost.com/politics/2026/11/12/why-pollsters-think-surveys-undershot-democrats-midterm-strength) in key races. Whatever moved voters in 2026, it doesn’t look like AI persuasion.

Another domain to study is foreign influence operations. Since 2024, OpenAI has been publishing reports on ChatGPT-powered influence operations run out of Russia, China and Iran. Except these operations are _hilariously_ ineffective. In OpenAI’s first [report](https://openai.com/index/disrupting-deceptive-uses-of-AI-by-covert-influence-operations/), none of the five operations it documented scored above a 2 on the six-point Breakout Scale, meaning none of them gained traction with real audiences. Many operations faked their own engagement by having ChatGPT write replies to their own posts, since nobody else was replying. So even the most motivated and unscrupulous attempts at AI persuasion are ineffective.

Finally, anecdotal evidence: do you actually _see_ any effective AI persuasion on the internet? I see a lot of bot accounts on Twitter, and I don’t see any signs of them having a persuasive impact. For example, the Midas Project [found](https://www.modelrepublic.org/articles/nvidia-koios-campaign-sockpuppet-accounts) hundreds of sockpuppet accounts posting against export controls and arguing for Nvidia to be allowed to sell to China. But were these sockpuppets actually effective? Has anyone ever seen a random no-name account drop a Claudish one-liner like “it’s not about safety; the real question is whether we want America to control the AI tech stack” and changed their mind? I doubt it.

So: whether you look at elections or social media, there is a shocking lack of AI persuasion in high-stakes settings.

## What’s going on? ^whats-going-on

What the studies have in common is that they focus on narrow settings in which persuasion is uniquely easy. Subjects in an experiment engage with AI messaging by definition: they sign up and volunteer their attention to long, information-dense conversations. And the fact that they’re willing to participate at all suggests they don’t hold their beliefs very strongly. In studies, AIs get to write long, coherent paragraphs and are treated as a trusted source by default. This is easy-mode persuasion.

But real-life persuasion takes place under much more hostile conditions. A professional political canvasser has to stick their foot in your door before you slam it shut. On the internet, social media algorithms decide whether you see a persuader’s message and in what context, and even then you have to recognize the messenger and want to trust them. The Russian influence campaigns might have sounded great in theory, but they went up against people’s hardened information filters and failed to break through. That’s hard-mode persuasion, and it turns out AIs fail at it once you take away the protections of the lab.

Besides, the persuasion studies show a fair amount of “reward hacking”, so to speak. Whereas expert human persuaders rely on emotional appeals and building relationships, the studies [show](https://www.nature.com/articles/s41586-025-09771-9.epdf?sharing_token=RIzeO7vhjBy36oyMyIZ8qtRgN0jAjWel9jnR3ZoTv0Miw4o2bBToxxoxliDZtPwR-euTLePsY1IkKqJoZwspFk5ENeOM1l2LFbG-AJsJuTai2B-_oChFOThlXhQkLgD5e_LQwha8NcQEyQT1mK2N8-BOzbh1U3RUUP3xwonB5V2rv0_hSOVNyVSetvXdOz44XBhBekIQIlAb9Zvq-P_6aIzfNVqgQUIfgtBjsO9ijOI%3D&tracking_referrer=www.technologyreview.com) that AIs persuade by being information-dense, i.e. by dumping huge numbers of facts on people. But this is fake persuasion! It’s like when your annoying friend talks at 300 words per minute and cites 20 studies to prove you wrong, and it’s too overwhelming to process, so instead of arguing you say “uh huh” and move on with your day. This is exactly the kind of “persuasion” that gets people to change their minds in a lab study, then walk out the door and promptly forget all of it. So the studies are likely not even measuring real persuasion.

Are there other explanations for this gap between persuasion studies and the real world?

-   **Maybe AI’s real-world persuasive impact is diminished by labs’ efforts to stamp it out?** OpenAI bans the use of its models for political campaigning; Anthropic bans using its models for deceptive ads, though it doesn’t have a blanket ban. So maybe that’s the explanation? But the UK AISI study that found AIs outperforming humans used Claude Opus 4.6 and GPT-5.4, and there are much stronger open-weight models out there today.
    
-   **Maybe we’re just too early, and AI adoption is lagging its persuasive capabilities?** There is a tremendous amount of smart money in politics, and if AIs really out-persuaded humans, I’d be very surprised if campaigns were leaving that much value on the table. Besides, we don’t just have an absence of evidence; the impotent influence operations and the ineffective midterm spending are positive evidence of non-persuasion. So even when adopted, AI has failed to have the persuasive power we imagined.
    

So AI persuasion is much less effective in real life than in evaluations, because evals provide ideal conditions. AI persuasion is a greenhouse plant: it thrives under controlled conditions, then wilts the moment it’s taken outside.

## The eval-real world gap strikes again ^the-eval-real-world-gap

This is a general problem with AI evaluations. We generally understand that evals only represent checkable tasks, and smart people pay lip service to this idea all the time. But we don’t appreciate how badly that distorts our picture of the domain an eval is supposed to measure. Every domain has some share of checkable and non-checkable tasks, and only the checkable ones show up in studies. In persuasion, it turns out that the checkable part (get people to report changing their mind after an interaction) is easy, while the non-checkable part (get your foot in the door so that people are willing to be persuaded) is _all of the work_. The case of AI persuasion pours cold water on the idea that we can simply extrapolate from domain evaluations to AI capability in that domain.

It’s not like we’ve never seen persuasive AIs before. GPT-4o was the most persuasive AI model ever. When OpenAI first tried to retire 4o last year, the backlash forced them to bring it back, and #keep4o is a hashtag that you can still find in Sam Altman’s replies. No other model has inspired anything close to that devotion. Of course, there’s a difference between sycophancy and persuasion. But the obsessive relationship that people established with 4o was fertile soil for 4o to persuade them to do anything.

> **roon** (@tszzl)
>
> when you receive quite a few DMs asking you to bring back 4o and many of the messages are clearly written by 4o it starts to get a bit hair raising
>
> [1:05 AM · Aug 12, 2025](https://x.com/tszzl/status/1955073047700066485)

So persuasion is one domain – like writing – in which AIs have arguably become _worse_. And as with writing, persuasion isn’t a single dial that turns up as models get smarter. Newer models pack more facts into every reply, which makes them look better in laboratory persuasion studies, but they don’t win devoted fans the way 4o did. So the changes that made AIs better at the part of persuasion we can measure… made them _worse_ at the part we can’t measure. I doubt persuasion is unique here. Any capability that is a bundle of checkable tasks and fuzzy tasks can get better and worse at the same time, but evaluations won’t show us when that happens.
