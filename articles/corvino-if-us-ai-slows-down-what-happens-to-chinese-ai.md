---
title: "If US AI slows down, what happens to Chinese AI?"
author:
  - "Nick Corvino"
source_url: "https://www.chinatalk.media/p/if-us-ai-slows-down-what-happens"
published: 2026-12-03
created: 2026-12-22
accessed: 2026-12-22
llm-review:
  date: 2026-12-22
  model: "sonnet"
  version: "article-qc-v1.6"
  source:
    fetched: 2026-12-22
    kind: "live"
description: "Maybe the “but China” dilemma isn’t such a dilemma"
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

If the US were to slow AI development, whether by deliberately pacing the frontier or through significant regulation, would Chinese labs slow down in turn or keep advancing at roughly the same speed?

There’s been good work on parts of this question. The [AI Futures Project](https://blog.aifutures.org/p/how-to-pace-the-us-frontier), [Anton Leicht](https://writing.antonleicht.me/p/pacing) (Carnegie), [Avi Parrack](https://www.forethought.org/research/can-us-afford-to-pace-frontier) (Forethought), and others have laid out how the US might pace, and IFP has estimated [the extent to which distillation has helped China](https://ifp.org/how-to-increase-americas-ai-lead-over-china/). But nobody has put them together to ask the operative question: _What would actually happen to Chinese AI if we did this?_

A common intuition is that if the US slows down, China will continue at more-or-less the same rate until it eventually takes the lead. **But my overall conclusion is that slowing down is more compatible with sustaining the US lead than many people currently think.** This strengthens the case that the US could regulate on its own, without necessarily needing an agreement with China.

![[attachments/corvino-if-us-ai-slows-down-what-happens-to-chinese-ai-img1-8decdb4f.webp]]

_The article, in a nutshell._

There are countless proposals for how to slow AI, nobody knows exactly what pacing [would look like](https://writing.antonleicht.me/p/pacing), and every version comes with tradeoffs. So I focus on two scenarios that strike a middle ground between politically tractable and potentially effective. Many other proposals fall roughly into one bucket or the other, though there’s plenty left for others to investigate.

The first scenario is what I see as the most representative case for pacing so far: restricting the inputs/methods of the companies, such as limiting compute or the use of AI to automate AI research. The second scenario is that labs keep building but hold new models back for longer before public release to test them for safety. This isn’t pacing, since it doesn’t slow how fast capabilities grow, but it’s a direction US regulation seems to be heading.

To give you a preview of how the reasoning could go: Suppose distillation (+ other techniques that follow on the heels of the US) is worth about six months of progress to China. If US labs then hold their models for an extra six months, Chinese labs lose roughly six months of fresh models to learn from, so the relative balance of who has the best models may not change much. **And it’s not just distillation**. For example, each step up in AI capability requires multiplicatively more compute, so even if US labs gave up a big share of their compute, they’d lose less ground than you might expect — especially with China short on chips. Of course, there are caveats and counterarguments for each of these hypotheticals, which we’ll get into below, but these are examples of how slowing AI can play out in counterintuitive ways.

This article has four sections.

1.  **How much China has relied on the US so far.** China is ~6-7 months behind. If it couldn’t fast-follow the US, it would be ~13-14 months behind.
    
2.  **Pacing through material restrictions.** This costs a chunk of the US lead, but doesn’t seem likely to lose it.
    
3.  **Release delays.** This likely sustains the true gap, since China has less to draft off, and might even widen it. It can also be paired with material restrictions.
    
4.  **Bonus: the cost to the US labs and the market.** They’d take a hit, but the counterfactual revenue wouldn’t necessarily flow to the Chinese labs.
    

_**\*Important note: Much of this debate focuses on “distillation,” but the better term is “drafting.”** In professional cycling, a rider who rides behind the leader faces less wind resistance and can keep pace while spending far less energy. That’s the Chinese companies for AI. Distillation is only one channel, and the word gets used loosely for very different things. Trailing a few months behind also lets Chinese labs utilize efficiency gains US labs have already proven, doing more with the same compute, or engage in [piggybacking](https://www.chinatalk.media/p/the-us-is-selling-rl-environments) by training on the same RL environments or specialized datasets but cheaper. Beyond that, spies can steal secrets or the weights, researchers can read blog posts about promising techniques, and ideas can simply drift out of SF house parties. Access to US chips through smuggling or [foreign cloud providers](https://www.the-substrate.net/p/how-much-us-compute-is-china-renting) matters too, though that’s its own can of worms._

_\*\*This is a hefty piece, so I’m using Substack’s new collapsed content feature. The visible paragraphs are the main argument, and the dropdowns have extra context if you want to dig deeper._

![[attachments/corvino-if-us-ai-slows-down-what-happens-to-chinese-ai-img2-20a57a77.webp]]

_How to visualize drafting._

## How Much of China’s Progress Comes from the US? ^how-much-of-chinas

Before getting into specific scenarios, we need a baseline for estimating China’s dependence on US AI, which we can split into two questions:

1.  How far behind is China?
    
2.  How far behind _would_ China be if it couldn’t draft off American AI development?
    

Epoch, which has done the most thorough work on it, finds that Chinese models have trailed the US frontier by [about seven months on average](https://epoch.ai/data-insights/us-vs-china-eci), and most other estimates land nearby, so we can use this as a signpost.[^note-1] However, Epoch dates models by public release, which likely understates the true lead, since Anthropic and OpenAI often hold their most capable models internally for months, whereas there is evidence that Chinese labs tend to rush them out.[^cite-2] Therefore, I personally estimate an additional two months of the US lead.

![[attachments/corvino-if-us-ai-slows-down-what-happens-to-chinese-ai-img3-d4a55334.webp]]

_Epoch Capabilities Index from November 16, 2026. Here it is 7.5 months, but that number oscillates over time. [Source](https://epoch.ai/data-insights/us-vs-china-eci)._

The second question is the important one. Without drafting, would China still be seven months behind? A year? Two? Put another way, the gap is seven months plus X, where X is what China gains from American advances. _**X**_ **is what matters for the question of whether to slow AI**.

The best work on this so far comes from [IFP](https://ifp.org/how-to-increase-americas-ai-lead-over-china/), which builds its estimate from compute. The US top labs have access to roughly 16x more AI compute than the Chinese labs, even counting compute Chinese labs rent abroad (which could be getting [cut off](https://www.bis.gov/press-release/bis-issues-rule-addressing-remote-access-american-super-intelligence-technology) soon). Based on how capabilities have historically scaled with compute, that advantage alone should produce a lead of about 13 months. IFP then asks how much of that lead adversarial distillation claws back. Calibrating against useful (albeit scarce) evidence like DeepSeek’s [R1 distillation experiments](https://arxiv.org/pdf/2501.12948), they estimate distillation recaptures about 6.5 months, which is half. Others have landed in a similar ballpark, although with somewhat high variance.[^note-3]

![[attachments/corvino-if-us-ai-slows-down-what-happens-to-chinese-ai-img4-09ec3555.webp]]

_IFP numbers. [Source](https://ifp.org/how-to-increase-americas-ai-lead-over-china/)._

I suspect X is a bit larger than 6.5 months because drafting consists of more than just distillation. For instance, frontier labs pay a premium for the newest high-quality datasets and RL environments, which often get sold more widely, and far more cheaply, months later. Imagine two labs that are identical in every way. If one can simply wait a few months and buy the same RL environments and datasets for a tenth of the price, it gets the same results from training for far less money, and can spend the savings elsewhere. Then there are things like model theft and hearing about new research techniques. **Waiting makes things cheaper, distillation or not.**

One counterargument is that Chinese labs simply use their compute more efficiently, finding algorithmic tricks that let them do more with less. I don’t find this convincing. As Epoch’s Anson Ho [argues](https://epoch.ai/gradient-updates/keeping-up-with-the-gpts), there’s little reason to expect compute-poor labs to find software innovations faster than compute-rich ones. If anything, the advantage leans towards the US labs, which can run more experiments and likely have the best talent. China has produced some legendary innovations, especially in efficiency.[^note-4] But those spill over to US labs too, and they’re far outnumbered by US innovations.

The question also gets a bit complicated, because the answer depends on which moment in time you’re asking about, or where China sits on the slope of progress \[see visual below\].

![[attachments/corvino-if-us-ai-slows-down-what-happens-to-chinese-ai-img5-0424eaa5.webp]]

_Caption: Drafting, by definition, has diminishing returns, so that “half” isn’t fixed. It can bring a lab close to the leader, but each month closer is harder to gain, and it can’t carry a lab past the frontier **on its own.** So if anything, China’s progress should slow as it approaches the frontier (regardless of what we do on distillation), since drafting becomes less useful the less there is left to draft on._

### Optional: Aren’t the labs cutting off distillation? ^optional-arent-the-labs

<callout title="Show more" collapse="closed">

Both [Anthropic](https://www.anthropic.com/research/distillation-defenses) and [OpenAI](https://openai.com/index/combatting-adversarial-distillation/) now hide their models’ full reasoning, use classifiers to flag extraction attempts, and check reasoning passed back through their APIs. Anthropic says early evidence suggests this has cut the data harvested by distillers by 90-99%, and OpenAI says red-teamers’ success at recovering hidden reasoning fell from 54% to under 1%.

![[attachments/corvino-if-us-ai-slows-down-what-happens-to-chinese-ai-img6-4fc14a71.webp]]

Anthropic reports the amount of distillation before and after introducing safeguards. [Source](https://www.anthropic.com/news/distillation-defenses).

This could be game-changing, but even Anthropic expects that “attackers will find ways around these safeguards.” Zilan Qian has covered how China has a comprehensive gray market of [transfer stations](https://www.chinatalk.media/p/how-to-buy-cheap-claude-tokens-in) (中转站) that resell Claude access through overseas proxies, and some even sell their users’ prompts and outputs as training data. And research has [shown](https://arxiv.org/pdf/2603.07267) that a model can be trained to reconstruct plausible reasoning from just a question, its answer, and a short summary, and students trained on those reconstructions improved dramatically. So it remains to be seen how effective these solutions will be without more drastic measures to massively restrict API access.

Furthermore, hiding reasoning works best when the reasoning is the whole prize, like a math problem whose answer is a single number. When a developer runs Claude through the API, Claude’s tool calls show up in the response. Most of the tools that matter for coding, like editing files and running tests, run on the developer’s own machine, and even tools Anthropic runs on its own servers, like web search, still show the call itself. So while labs can hide the model’s reasoning, the sequence of actions it takes stays visible. Because code can be checked by running tests, Chinese labs can train on the code and actions a US model produces and run their own RL on top, without the hidden reasoning.

![[attachments/corvino-if-us-ai-slows-down-what-happens-to-chinese-ai-img7-40980976.webp]]

Claude with and without full reasoning traces. [Source](https://www.anthropic.com/news/distillation-defenses).

And agentic coding might be the biggest safety concern. AI research is mostly software work, so a model that codes autonomously can help build its own successor (which might lead to RSI), and building exploits is just coding aimed at someone else’s systems (which might be bad for cyber).

It’s also where China appears to have drafted most, and where it’s closest to the US. Several pieces of evidence point this way:

1.  In Anthropic's [February disclosure](https://anthropic.com/news/detecting-and-preventing-distillation-attacks), MiniMax's campaign focused on agentic coding and accounted for roughly 13 million of the 16 million Chinese exchanges. In September, Alibaba's 151-million-exchange campaign [targeted](https://thehackernews.com/2026/09/anthropic-says-seven-china-based-ai.html) software engineering and long-horizon tasks, and Xiaomi harvested customer coding sessions.
    
2.  Data compiled by [Håvard Tveit Ihle](https://www.lesswrong.com/posts/rJcCrXyEsJKmmDpWG/how-far-behind-are-open-models) shows Chinese models trailing by about 3.7 months on Terminal-Bench, an agentic coding test (the closest of all capabilities), versus about five months on public science and math tests. CAISI found DeepSeek V4 Pro [just seven points behind](https://www.nist.gov/news-events/news/2026/05/caisi-evaluation-deepseek-v4-pro) GPT-5.5 on SWE-bench Verified.
    
3.  Companies trust the coding abilities enough to bet on them. Cursor built its Composer 2 coding model [on Kimi K2.5](https://www.trendingtopics.eu/cursor-admits-composer-2-is-built-on-chinese-ai-model-kimi-k2-5/), and Cognition’s SWE-1.6 coding model is [reportedly post-trained](https://x.com/petergyang/status/2042248752157839793) on Zhipu’s GLM.
    

To be fair, hiding reasoning imposes a general distillation cost, since distilled reasoning gains spread across domains, and that buys some protection, including against CBRN capabilities. But the cost should bite least on agentic coding, where much of the material will have to stay visible. So the US could slow China on certain qualities while barely denting the other vectors of concern.

</callout>

## Ways the US Can Slow Down ^ways-the-us-can

I’ll investigate two ways the US could slow AI. **(1) Pacing through imposing material restrictions**, like limits on training compute or on using AI to automate AI research. **(2) Delaying model releases**, where labs — hopefully with government verification — hold frontier models internally for some period to make sure they’re safe. There are other options, like a full pause, or safety checkpoints, that I won’t cover here but would be curious for others to investigate.

## Option 1: Pacing through material restrictions ^option-1-pacing-through

The most commonly discussed version of ‘pacing’ would restrict the inputs/methods that produce the frontier models. There are two primary ways I see this going.

1.  **Restricting training compute.** Most proposals cap training compute, the chips used to make models smarter, while leaving inference — the chips used to serve customers — alone. But the line is blurry. RL training works by having a model generate attempts that get graded, which is itself inference, and an automated AI researcher is just a model running on inference. One way around this, proposed by the AI Futures Project, is to separate internal use from external use with a [minimum external-inference compute allocation](https://blog.aifutures.org/i/209831927/minimum-external-inference-compute-allocation), requiring labs to devote some minimum share of their compute, say 70% (or more), to serving outside customers. Labs could also “[pulse the frontier](https://thelonggame.substack.com/p/dwarkesh-patel-ai-could-overthrow-000)” with measures like dedicated [inference-only days](https://counterfactual.blog/p/how-to-practice-pacing-the-frontier).
    
2.  **Restricting certain lines or methods of research.** Using AI for AI R&D is the big one. AI Futures suggests letting labs use a model for [internal AI research only once it’s reached a certain distance from the frontier](https://blog.aifutures.org/i/209831927/maximum-capability-level-allowed-to-automate-ai-r-and-d) (say, once it’s at least nine months old), which directly slows the potential for an RSI loop by which AI helps build its successor. Or, no model used internally to speed up AI research can be [more capable](https://counterfactual.blog/p/how-to-practice-pacing-the-frontier) than what the public already has. Labs might also steer clear of certain dangerous research streams, like pushing models’ biological or offensive capabilities.
    

How much would approaches like these narrow the US’s lead?

Capping American compute does shrink the gap, but it doesn’t let China race ahead, because China’s drafting advantage shrinks too. A slower US frontier leaves Chinese labs with fewer new techniques to copy and weaker models from which to distill. When returns to drafting diminish, Chinese labs would be forced to spend more of their own compute. In DeepSeek’s [R1 experiments](https://arxiv.org/pdf/2501.12948), a model trained through RL on its own reached 47% on a hard math benchmark, while the same model trained on a stronger teacher’s outputs reached 72.6%. Qwen3’s technical report found that learning from a stronger model got results at [about a tenth the compute cost](https://arxiv.org/abs/2505.09388) of RL. **Every unit of compute spent catching up is one not spent on experiments, which is how labs find and test new algorithms, the main source of the breakthroughs that might let them pull ahead.** Chinese labs already [spend](https://epoch.ai/gradient-updates/keeping-up-with-the-gpts) much more on experiment compute than on final training runs. **Drafting has effectively subsidized China’s research budget.** The remaining substitutes also get pricier. For example, with distillation harder, purchased datasets and RL environments become the next-best option, so they’re worth more to Chinese labs and command higher prices, in a market already under [political scrutiny](https://www.forbes.com/sites/annatong/2026/08/05/silicon-valleys-other-china-problem-its-training-their-ai/).

The caps also leave the US with more than it might seem. Suppose labs had to devote 70% of their compute to serving outside customers. America’s top labs have about 16x the compute of China’s, so the remaining 30% would still be about 5x China’s AI compute stock.

This is because capabilities don’t grow in step with compute. **Each doubling of compute adds roughly the same fixed amount of progress, so the lead grows in a straight line only while America’s compute advantage keeps doubling. What this means by definition is that the lead is** _**logarithmic**_. Under IFP’s model, every doubling of America’s compute advantage over China is worth about 1.6 months of lead. Today the US labs have roughly 16x the AI compute of Chinese labs, which is four doublings (1 → 2 → 4 → 8 → 16), or about 6.5 months. Cut the US advantage to 8x China’s compute, and the lead falls to about 4.9 months. At 4x it’s about 3.3 months, and at 2x about 1.6. The 70% inference allocation would leave the US with roughly 5x China’s compute left for boosting capabilities, or a lead of about 3.8 months.

![[attachments/corvino-if-us-ai-slows-down-what-happens-to-chinese-ai-img8-54e0127e.webp]]

(Algorithmic efficiency gains make the picture a little more complicated.[^note-5])

The same logic holds for capping the models used in AI research. A nine-month restriction on AI R&D models would slow American labs less than it sounds, because it mostly stops them from drastically speeding up. **China’s best models already sit roughly 9 months behind America’s** _**internal**_ **frontier (7 + 2). So a nine-month-old US model is about even with anything China has, and comes with far more compute to run on.** China wouldn’t gain an edge in AI-assisted research. It would just lose the gap it faces in AI R&D today. This scenario leaves America’s compute advantage as its main remaining lead, alongside the ability to secure better talent by paying researchers more.

**The big caveat is that this only works if every frontier lab does it, which means the government probably needs to get involved.** Pacing, if done poorly, would hurt only the US companies willing to restrict themselves. We’ve already seen this play out; for example, Zhipu/Z.ai simply [switched providers](https://danielmiessler.com/blog/anthropic-misuse-report-september-2026) after Fable’s safeguards blocked it, and continued distilling. A hold only works if every frontier lab participates, including xAI, Meta, and Google. David Sacks’s response to Amodei’s call for pacing was, [“go ahead,”](https://x.com/DavidSacks/status/2098973625252708460) with the justification that the labs are the frontier and nobody is stopping them from pumping the brakes. But a single lab pacing unilaterally just pushes Chinese drafting, and its own customers, to the next lab over. Additionally, we cannot straightforwardly expect that the labs can simply agree among themselves to restrict AI progress, since competitors coordinating to slow down is a possible violation of antitrust laws (though workarounds may be in the pipeline).[^note-6]

Finally, the lead depends on the _ratio_ of compute between the US and China, not on the absolute amount of compute the US possesses. So the US can restrain its own compute and still keep its lead, as long as it squeezes China’s compute too. Coupling heavy pacing with stricter export controls, hard limits on remote cloud access, and serious anti-smuggling enforcement would drastically increase America’s compute advantage.

So a compute cap doesn’t have to be a fixed number. The US could set it reflexively, estimating China’s compute and loosening its own limits as China’s grows, so the ratio stays where policymakers want it — _à la_ Moolenaar’s August 2025 [proposal](https://chinaselectcommittee.house.gov/sites/evo-subsites/selectcommitteeontheccp.house.gov/files/evo-media-document/2025.08.25-letter-to-commerce-rolling-tech-threshold.pdf) for a “rolling technical threshold” that would keep China’s total compute at around a tenth of America’s. But estimating this number would be challenging, since China would have strong incentives to obscure their true compute holdings and present themselves as more compute-poor than they are in reality.

## Option 2: Delaying Model Releases ^option-2-delaying-model

Beyond pacing through imposed restrictions, frontier labs might continue advancing their models but hold them internally for some period before releasing them to the public. This isn’t what you’d call pacing, since it doesn’t inherently slow the rate of AI capabilities progress, as in option 1. Rather, it adds time before general release to audit them and run red-teams and adversarial safety testing, or potentially give trusted partners early access so they can harden themselves against misuse, as Anthropic has prototyped with [Glasswing](https://www.anthropic.com/glasswing).

Delayed releases seem to have political momentum. Labs are already running versions of them, Amodei and others have [committed](https://www.digitalapplied.com/blog/ai-labs-pace-the-frontier-what-was-promised) to giving outside evaluators embedded access before release, and Congress’s bipartisan [FRONTIER Act](https://www.billtrack50.com/billdetail/2011924) would make the largest labs submit to reviews by independent verifiers. Delays could come on their own or alongside pacing, though there’s a live debate as to whether they are good or bad for safety on net.[^note-7] (I tend to think it would be bad on its own, as most of the public is not yet awake to the possibility of truly transformative AI, and seeing the best models directly is probably the most effective way to change that.)

Still, it seems possible the labs will do this in some form or another. They could hold a model back until a dangerous capability is shown to be under control, cap the number of major releases a year, require sign-off from outside evaluators, or release a safeguarded public version while the full model stays behind closed doors \[see footnote\][^note-8]. What unifies these proposals is that the most capable models would be kept from general access for some period after they’re finished, deliberately widening the gap between the internal frontier and the public one. In March, METR [estimated](https://metr.org/blog/2026-05-19-frontier-risk-report/) that actual public capabilities trail the internal frontier by about two months. For simplicity, imagine one of the above approaches, or some mix of them, stretches that gap to about eight months, **adding six months to the existing lead time.**

How would this affect the gap between China and the US?

The simplest way to think of the effect is that a release delay doesn’t necessarily slow American progress. Labs keep training and improving models at the same pace, and only the public releases are shifted. If outside evaluators do much of the pre-release safety work, the cost of testing wouldn’t necessarily fall squarely on the labs. And slowing down could also save time and money for the labs by [reducing the risk of safety failures](https://www.forethought.org/research/can-us-afford-to-pace-frontier), which have already cost OpenAI and other labs weeks to months of progress to clean up.

So the US labs don’t lose much. What changes is what China can draft from. Today the public frontier sits about two months behind the internal one, so without drafting China would be about 13 months behind America’s public models and about 15 behind its internal ones. Stretch the public gap to 8 months, and if China couldn’t draft at all, America’s best public model (not its best model overall) would lead China’s by about 7 months. Chinese labs could still draft in other ways, through SF gossip, model theft, RL environments, or general efficiency gains, but these are probably outweighed by losing distillation and seeing what the frontier models can do, so the gap may even grow.

The US labs wouldn’t lose much, but delayed releases would hit China’s drafting abilities hard. Today, the public frontier sits about two months behind the internal one, so without drafting, China would be about 13 months behind America’s public models and about 15 behind its internal ones. Delay the releases so that public models trail internal ones by 8 months instead of two and America’s best public model would lead China’s by about 7 months while the best American models overall still lead China’s by 15 months. Chinese labs could still draft in other ways, through SF gossip, model theft, RL environments, or general efficiency gains, but these are probably outweighed by losing distillation and seeing what the frontier models can do, so the gap may even grow.

Two points here:

1.  **Without drafting, Chinese labs would have to spend more of their own resources just keeping pace.** (As covered in the last section.)
    
2.  **When the US first decides to hold back their models, before the cost of not being able to draft kicks in, China’s best public models could get closer to America’s best** _**external**_ **ones.** This argument works in China’s favor because cheaper models that are nearly as good will win customers, bringing revenue for compute and talent, plus real user data Chinese labs would no longer need to harvest from Claude. That initial shock isn’t inevitable, though. As I discuss later in this section, phasing in gradually rather than all at once would let the drafting deficit build alongside the delay, so China never gets that close. And there’s good reason to think China doesn’t gain as much as you’d think financially, as the next section discusses.
    

I think the first point wins comfortably. The scaling gains China gets from extra revenue are unlikely to make up much of what it loses by not being able to draft. For one, money doesn’t easily become compute right now. The best chips are severely supply-constrained. Nvidia has told investors it [expects supply constraints](https://ifp.org/how-to-increase-americas-ai-lead-over-china/) through at least fiscal year 2028, and the HBM every AI chip needs is booked out through 2027. China has it even worse, since export controls block imports of foreign HBM and it can’t yet produce enough at home. And even if the money could all become compute, it wouldn’t be enough, because capabilities grow with the logarithm of compute, meaning each step of progress takes multiplicatively more chips. Beijing also doesn’t want their Chinese labs to be reliant on foreign compute.

![[attachments/corvino-if-us-ai-slows-down-what-happens-to-chinese-ai-img9-27a8fb43.webp]]

Delayed release could also give the US a diffusion advantage, _à la_ Glasswing. The USG, big companies, and critical infrastructure could integrate frontier capabilities months before those tools reach Chinese labs through a public API. It also softens the financial hit, because frontier AI revenue comes largely from a small number of big customers.[^note-9] So labs could hold onto a chunk of their revenue while the general public waits.

But, like material restrictions, this would only work if everyone did it. As covered in the previous section, that means a government mandate is necessary, including for navigating antitrust considerations.

For both options 1 and 2, it would be most strategic to roll them out gradually. **A sudden six-month hold would shock the system, leaving China briefly just a month or two behind America’s best public models before the costs of not being able to draft kick in. A phased approach lets those costs build alongside the delay**. For example, regulators could first add three months to the holding period. That alone would still leave the US’s public frontier about four months ahead of China’s best models at the moment of the shock. Then they could wait and see how Chinese labs respond. If drafting matters as much as I think it does, Chinese progress should slow as labs pour resources into making up for what they can no longer copy. After that, the hold would stretch to the full six months — or even longer. Implementing pacing measures in waves also buys time to learn. Policymakers could check whether China’s lag actually grew before committing to the full delay, and scale up as more evidence comes in.

### Optional: What Would Pacing Cost the Labs? ^optional-what-would-pacing

<callout title="Show more" collapse="closed">

A lot of this argument depends on money. Would US labs lose a lot, and would Chinese labs gain a lot?

Some people would clearly lose. If labs couldn’t use most of their compute for training, they need far fewer new chips, so chipmakers, data center builders, and power suppliers lose orders. And _all_ the labs lose in an absolute sense — without slowing down, they’d all get better capabilities sooner, which drives demand. **But what matters for this piece is the balance between the US and China, not the total loss.** That isn’t to say the total loss doesn’t matter, but, since I’m coming at this from a safety perspective, I’m pricing in the assumption that a smaller AI boom, and even a hit to the S&P 500, may be a cost people are willing to accept in the name of safety. Many readers will certainly not share that assumption.

James Sanders from the Center for Technology and Statecraft (CTS) has been researching the financial implications of slowing AI \[paper forthcoming\] and gives his two cents about how it would affect the overall economy:

> “Pacing is very unlikely to lead to a recession or cause significant damage to the real economy. Economist Jason Furman [recently calculated](https://econvitals.org/posts/2026-11-09-ai-boom-two-engines/) that the entire AI boom over the last three years has likely only added 0.25 percentage points to annual US GDP growth since 2023, since much of the spending for the buildouts is on imports, and the spending also crowds out other investments. He also indicates that limiting the AI buildout would have similarly mild effects, so fully stopping the current buildout would still be unlikely to lead to a recession.
> 
> The stock market is more sensitive to the pace of AI capabilities. Roughly 15-30% of the current value of the S&P 500 is likely attributable to modern or future AI systems. A large fraction of this value is likely attributable to the use and diffusion of current systems, not to the development of more advanced systems. However, for a pessimistic ballpark estimate, we can assume that all of this is attributable to future, more capable systems. Implemented correctly, pacing proposals would primarily delay expected revenue rather than destroy it. Therefore, at a 10% discount rate (due to interest rates around 5%, and an equity risk premium of 5%), delaying AI capabilities by two years would reduce the value of the market’s current expected cash flows for the S&P 500 by around 3-5%. This ballpark estimate is only for the market’s implied cash flows, and the actual stock market reaction might differ significantly because of investor sentiment or contagion from the weird financing deals funding the AI buildout. However, Jason Furman [also estimates](https://econvitals.org/posts/2026-11-17-consumers-stock-crash/) that even a 25% drop in the S&P 500 would only cause a 0.6 percentage point drop in GDP growth, still not enough to cause a recession.

James makes a good point that a slowdown would delay revenue rather than erasing it, since investors typically discount delayed revenue by roughly a fifth for every year it waits. If cash flows shift t years later, their present value falls by $1 - (1 + r)^{-t}$, where r is the discount rate and t is time (in years). At 20-25%, six months costs about 9-11% and a year about 17-20%. And much of the revenue labs are counting on doesn’t need better models at all. Most companies still barely use AI, so spending would keep growing for years just from existing tools spreading through the economy.

A release delay isn’t that bad since it’s a one-time shift backwards. Material restrictions are more costly, because the setback compounds year after year. Restrictions aimed specifically at AI-automated research could be cheapest of all, since investors don’t seem to be betting on runaway self-improvement in the first place. Where each lab lands also depends on its business model. Anthropic, which sells mostly to large enterprises, could keep much of its revenue through early access, whereas OpenAI might be more exposed, since it's most contractually locked into expensive compute agreements it has to pay for whether or not its revenue arrives on time. On the other hand, OpenAI has more everyday users, who don't need the frontier at all, as long as their models are fast and cheap. There are many other factors to consider.

**But US labs could get cheaper.** Training compute restrictions, for instance, would push them to compete on price, since with most of their compute devoted to serving customers, they’d have every reason to sell it cheaply. OpenAI, for example, dropped GPT-6 Luna, which more-or-less [matched the previous generation’s capabilities](https://www.dsebastien.net/2026-09-22-gpt-6-sol-and-luna-same-smarts-as-gpt-5-6-half-the-price/) at half the price, at $0.10 per million input tokens (cheaper than DeepSeek at $0.30 per million). **The US labs have thus far not dedicated themselves to competing on cost, but if they did, there’s no reason to think they wouldn’t be good at it.**

The labs have plenty of other levers too. _Distillation, ironically, would now work exclusively in their favor, by_ compressing their best models into smaller, cheaper ones that get released publicly. They can also run models at lower numerical precision and route easy queries to cheap models, and spare chips they’ve already paid for make each extra token cheap to serve. This could all undercut the one commercial edge Chinese models have had.

It’s also possible that little of the lost revenue would flow to China. Even though Chinese models have surged in usage this year, [hitting 46%](https://forkast.news/chinese-ai-models-now-capture-up-to-46-of-us-enterprise-token-usage/amp/) of US enterprise tokens on OpenRouter at their peak, the money hasn’t really followed. Open-weight models, most of them Chinese, now [handle](https://menlovc.com/perspective/2026-the-state-of-enterprise-ai/) about 19% of enterprise tokens but earn only about 4% of the profits. And companies can run them on their own servers without paying the lab at all. When Cursor built [Composer 2](https://www.trendingtopics.eu/cursor-admits-composer-2-is-built-on-chinese-ai-model-kimi-k2-5/) on Moonshot’s Kimi, for instance, Moonshot didn’t get a huge payday, because Cursor built on the free weights. That’s part of why China’s AI business model has always seemed precarious to me. As we’ve [argued before](https://www.chinatalk.media/p/chinas-ai-companies-are-going-closed), the industry’s open-source stance still lacks a clear strategy for how it will scale and turn a profit. Slowing down also shrinks the pie for both countries more than it shifts slices between them, because (_for the umpteenth time_) if Chinese labs draft off the US frontier, slowing it slows their growth too! (The US might also [limit](https://www.reuters.com/world/china/trump-administration-weighs-forcing-us-firms-disclose-chinese-ai-use-2026-11-18/) American companies from switching to Chinese models, cutting off what would otherwise be their biggest market.)

Additionally, the political winds increasingly seem to favor slowing down, even at a cost. For example, voters in the 2026 midterms [rejected](https://thenextweb.com/news/ai-super-pacs-midterms-results-leading-the-future) new AI data centers in 40 of 41 local ballot measures. Coming from a safety perspective, my working assumption for this piece is that this may be a distributed cost American voters, and citizens of the world, are willing to pay.

</callout>

## Conclusion ^conclusion

I lean strongly toward direct pacing through material restrictions, though nothing as extreme as, say, capping training at 1% of a lab’s compute, since cutting the lead that close pressures labs to ship faster just to stay ahead and thus poses safety risks of its own. I’d complement this with longer release delays to offset that pressure, since release delays cost very little, but not too long so that the general public is out of the loop on how good the models are.

Focusing primarily on delayed releases gives the US the most comfortable lead, but they mostly guard against risks from external use, and I’m less worried about those for closed US models. My biggest external misuse worry is biorisk from open models, which are easily stripped of safeguards, while closed models are much easier to protect with tools like constitutional classifiers. What worries me most overall is what happens inside the labs. A model held back from the public could still be used to speed up AI research, and many of the scariest risks — like a misaligned model undermining its own lab’s safety work or its weights being stolen — come from that internal use. When capabilities move faster and faster, outside auditors can only do so much. Material restrictions would tackle that directly by slowing the frontier itself.

![[attachments/corvino-if-us-ai-slows-down-what-happens-to-chinese-ai-img1-8decdb4f.webp]]

_The graph from the intro, now that you’ve heard the whole argument._

Where you land probably depends on which risks concern you more. If your idea of DEFCON 1 is China catching up, then delayed releases look better; if you’re more worried about losing control of AI, regardless of which country it’s built in, material restrictions look better. And, at the end of the day, the two can work in tandem to an extent. I hope this piece has shown that the US would not obviously lose its lead either way.

And remember, the keys to slowing down successfully are coordination and governmental support.  
  
_[Nick Corvino](https://carnegieendowment.org/people/nick-corvino) is a visiting fellow at the Carnegie Endowment for International Peace._

[^note-1]: The [Epoch Capabilities Index](https://epoch.ai/eci) (ECI) combines scores from many different benchmarks into a single capability scale, giving more weight to the benchmarks that carry the most signal. That has two big advantages. (1) Because it doesn’t rely on any one test, it’s harder to game than a single benchmark, and (2) because it stitches benchmarks together over time, it can compare models across years even after individual tests get maxed out. Its main weakness is that it still leans heavily on public benchmarks, which Chinese labs may train toward. Tests that developers can’t see suggest a larger gap. Håvard Tveit Ihle [finds](https://www.lesswrong.com/posts/rJcCrXyEsJKmmDpWG/how-far-behind-are-open-models) that open models trail by roughly 8 to 10 months on private benchmarks versus 4 to 6 on public ones, and CAISI’s own evaluation from May put DeepSeek V4 Pro [about eight months behind](https://www.nist.gov/news-events/news/2026/05/caisi-evaluation-deepseek-v4-pro).
[^cite-2]: As a Z.ai product lead [put it](https://www.chinatalk.media/p/the-zai-playbook) on the ChinaTalk podcast, “When we finish the training, we do some evaluation, and after the evaluation, we just release it.” Nathan Lambert [estimates](https://www.interconnects.ai/p/glm-53-how-chinese-labs-keep-stride) that Z.ai’s time to release is likely days, not months as with OpenAI or Anthropic, and Zilan Qian [makes](https://ocpl.substack.com/p/china-says-it-cares-about-loss-of) a similar point.
[^note-3]: [Tarun Chhabra](https://fsi.stanford.edu/news/anthropic-openai-and-new-frontier-artificial-intelligence-national-security) argues China is currently six to nine months behind, and the gap could be closer to 18 months without distillation. On the other end, Nathan Lambert [argues](https://www.interconnects.ai/p/how-much-does-distillation-really) that while Chinese labs get some value from distillation, he wouldn’t call it a “crucial factor” in their progress, and expects it to matter less over time as RL, which is harder to distill, takes up more of training.
[^note-4]: DeepSeek, as an example. Its [V2 model](https://arxiv.org/abs/2405.04434) introduced multi-head latent attention (MLA), which shrank the KV cache, the memory a model uses to keep track of a conversation, by over 90% compared with its predecessor. Its [GRPO](https://arxiv.org/abs/2402.03300) technique made RL cheaper by dropping one of the models usually needed during training, and it has since become a common method in RL research. And [DeepSeek-V3](https://arxiv.org/abs/2412.19437) extended all these techniques to stretch their limited compute budget. But all three were published in open papers, so the US gets those too.
[^note-5]: A compute cap also wouldn't freeze the US frontier entirely, because algorithms keep getting more efficient, by roughly [3x](https://papers.nips.cc/paper_files/paper/2024/hash/6b066da6a23bc55f9b887e7298102884-Abstract-Conference.html) per year. But as long as new techniques diffuse, those gains mostly cancel out between the two countries.
[^note-6]: Section 1 of the [Sherman Act](https://www.law.cornell.edu/uscode/text/15/1) bans agreements “in restraint of trade.” Amodei himself said pacing [might require](https://www.csis.org/analysis/ai-industry-coalescing-pacing-frontier-will-it-actually-change-anything) exemptions from antitrust law. IFP recommended that the DOJ and FTC [issue a joint letter](https://ifp.org/how-to-increase-americas-ai-lead-over-china/) confirming that certain forms of coordination between the labs don’t violate antitrust law.
[^note-7]: Many people I’ve discussed this with think delays are unambitious or even bad for safety. Eli Lifland, for example, [argues](https://aifuturesnotes.substack.com/p/beware-delaying-public-deployment) that the biggest risks, like RSI, come from inside the labs, where a held-back model can still speed up AI research out of public view, and that a wider gap between internal and public models leaves society in the dark.

    However, labs build and use their newest models at the same rate either way, so a delay doesn’t make internal risks worse. It only changes when the public gets the model. Officials can still be kept informed, as when METR [reported](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment) that Anthropic’s progress has doubled in pace, drawing partly on internal-only data. And delays bring benefits of their own. Iterative deployment continues at the same cadence, just a few months later, which buys time for alignment and safeguards. Additionally, the extra time for audits and red-teaming helps catch misalignment, and many serious risks, like chemical or biological weapons and cyberattacks, come from external use that delays directly address. Delays can also offset a side effect of pacing that I haven’t seen discussed much. As material restrictions shrink the gap with China, labs feel more pressure to ship quickly just to stay ahead, which means less safety testing. A required holding period takes that shortcut off the table.

    That said, delays do carry other risks. Holding models internally could concentrate power in the labs, or in the government if it gets special access. And a valuable unreleased model sitting in a lab for months makes a much bigger target for espionage.
[^note-8]: Labs could hold a model back until a dangerous capability like strong hacking is shown to be under control, with an independent auditor or government body enforcing it, as Luisa Rodriguez [lays out](https://80000hours.org/podcast/episodes/ai-slowdown-why-how/).

    Labs could be capped at a set number of major public model generations a year, which would naturally stretch the time between when a model is ready and when it ships, as Grant Harvey [lays out](https://www.theneuron.ai/blog/ai-needs-a-release-schedule-not-a-brake-pedal/).

    Release could be contingent on approval from outside evaluators. Amodei and others have [committed](https://www.digitalapplied.com/blog/ai-labs-pace-the-frontier-what-was-promised) to giving such evaluators embedded access to the companies, and this could be mandated by something like the FRONTIER Act.

    Labs could release a safeguarded public version while the unrestricted model stays behind closed doors, much as Fable 5.1 shares an underlying model with the restricted Mythos 5.1 but adds safeguards in key areas such as biology, cybersecurity, and AI research. Or they could open access to trusted partners first, as with Glasswing.
[^note-9]: Anthropic’s [S-1](https://sec-api.io/insights/anthropic-ant-s-1-ipo-sec-filing-analysis) shows its top five customers made up about a quarter of revenue in the first nine months of 2026, and about 250 customers each spent more than $10 million over the past year. Most of the general public, meanwhile, doesn’t lean on frontier capabilities much, and therefore might not care very much. For instance, when OpenAI launched GPT-5 in 2025, Sam Altman [said](https://simonwillison.net/2025/Aug/10/sam-altman/) that before then, fewer than 1% of free users and 7% of paying users had used its reasoning models on a given day.
