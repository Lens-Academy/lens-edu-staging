---
title: "What you need to know about AI energy use"
author:
  - "Nikita Ostrovsky"
source_url: "https://epoch.ai/publications/ai-energy"
published: 2026-07-14
created: 2026-12-23
accessed: 2026-12-23
llm-review:
  date: 2026-12-23
  model: "sonnet"
  version: "article-qc-v1.6"
  source:
    fetched: 2026-12-23
    kind: "live"
description: "A guide to AI's growing energy demands — why a single chatbot query uses less energy than many fear, and the reality of AI's impacts on climate and local communities."
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

Energy is at the heart of almost every conversation about AI. The homeowner in middle America [says](https://www.ibtimes.co.uk/ai-data-centres-electricity-costs-2026-midterms-1801207) that AI is hiking her energy bill. The educated big-city dweller [worries](https://www.france24.com/en/live-news/20240915-ai-is-accelerating-the-climate-crisis-expert-warns) that it’s accelerating climate change. The AI company [warns](https://openai.com/global-affairs/seizing-the-ai-opportunity/) that energy could be the reason the US loses the AI race to China.

Why is energy so central to AI? Is AI really impacting energy bills and the environment? And what are the consequences of the rapid buildout of energy-intensive AI data centers across the US and around the world?

> **Key facts about AI energy use:**
> 
> -   **Individual chatbot messages are not very energy-intensive:** according to estimates from [Epoch AI](https://epoch.ai/gradient-updates/how-much-energy-does-chatgpt-use) and independent researchers, a 100-word prompt to a free chatbot uses less energy than a microwave running for 10 seconds.
>     
> -   **Aggregate consumption is still small, but growing fast:** AI use currently accounts for only a few percent of America’s annual power consumption, substantially less than air conditioning (12%) and lighting (8%), but data center power requirements have been roughly doubling every year.
>     
> -   **AI’s climate impact is still modest:** data centers account for less than 1% of global CO2 emissions, according to a 2025 International Energy Agency report, but reliance on natural gas makes AI’s current energy mix slightly dirtier than the US grid average.
>     
> -   **Local environmental impacts have been observed:** a 2025 analysis by University of Tennessee researchers for TIME found that levels of nitrogen dioxide — a pollutant that can aggravate respiratory diseases — spiked in Memphis neighborhoods near xAI’s Colossus 1 data center following the installation of gas turbines.
>     
> -   **The effect on local electricity prices remains unclear:** states dense with data centers often saw smaller price increases than the national average between 2020 and 2025, and analysts disagree over whether some recent increases are attributable to AI demand.
>     

## Why energy is so central to AI ^why-energy-is-so

AI systems use computing power to execute algorithms that learn from data. Energy is needed for the entire process. There are many different AI systems: some help forecast the weather, others categorize photos or subtitle online videos. However, when people talk about “AI” today, they are usually referring to the large language models (LLMs) that power chatbots and coding assistants, such as OpenAI’s ChatGPT and Anthropic’s Claude. Today, LLMs are the fastest-growing driver of AI energy demand.

### Developing AI models ^developing-ai-models

Before these AI models can be used, they must be trained, a process of “learning” patterns in vast amounts of data. This involves a huge number of calculations called floating-point operations (FLOP). Each individual calculation is tiny — something you could do on a calculator — but the scale of data used to train modern LLMs is enormous, representing a significant share of all the text on the internet. Recent frontier LLM training [involves](https://epoch.ai/data/ai-models?view=graph&tab=notable) around 100 septillion — that’s a 1 followed by 26 zeros — calculations. If every person on Earth were tasked with performing one of these calculations every second, it would take about 400 million years to train a frontier model.

To complete training in a reasonable amount of time, AI companies [use](https://epoch.ai/data/ai-data-centers?view=graph&tab=h100e) hundreds of thousands of specialized computer chips called graphics processing units (GPUs) each capable of performing trillions of calculations per second. But this speed requires a lot of energy. For example, training the final version of Grok 4, released by Elon Musk’s xAI (now SpaceXAI) in July 2025, [consumed](https://epoch.ai/data-insights/grok-4-training-resources) as much energy as it would take to power a town of 4,000 Americans for a year.

And training the final version of a model is just the last step in a much longer research and development process. Compared to final training runs, Epoch AI researchers [find](https://epoch.ai/gradient-updates/r-and-d-vs-training-compute) that AI companies burn through many times as much compute on experiments, dead ends, and models that never see the light of day.

![[attachments/ostrovsky-topic-overview-ai-energy-use-img1-18d44b83.png|Horizontal bar chart showing final training compute as a share of R&D compute spending for OpenAI, MiniMax, and Z.ai, each below 25% with error bars.]]

### Inference ^inference

While training a model is particularly energy-intensive, it isn’t the end of its energy use. Once trained, it is stored on a data center’s servers waiting for a user to “prompt” it with a request, which it executes in a process called “inference.” This requires some energy to perform the 100 trillion-odd calculations required to generate your response, as well as to keep the data center running and cooled.

### Dealing with heat ^dealing-with-heat

A cheap and efficient way to arrange AI chips is to pack them [close](https://epoch.ai/publications/what-you-need-to-know-about-ai-data-centers#huge-power-densities-call-for-unique-cooling-systems) together in servers — racks of computers the size of fridges — inside enormous data centers. These densely packed chips generate intense heat. In fact, less than half of the power consumed in an AI data center goes to [powering](https://epoch.ai/data-insights/gpus-power-usage-in-ai-data-centers) the chips themselves — with a significant share of the rest spent on cooling them.

![[attachments/ostrovsky-topic-overview-ai-energy-use-img2-49ca605a.jpg|Interior view of a liquid-cooled server aisle at Google's New Albany, Ohio, data center.]]

Coolant distribution units at the front of a server aisle in Google’s New Albany, Ohio, data center. Source: [Google](https://datacenters.google/discover-more/photo-gallery/).

In modern data centers, a liquid coolant [flows](https://epoch.ai/publications/what-you-need-to-know-about-ai-data-centers#huge-power-densities-call-for-unique-cooling-systems) through metal plates to absorb heat generated by server racks. The coolant then flows out of the server rack and exchanges heat with a stream of water, which in turn releases the heat outdoors.

![[attachments/ostrovsky-topic-overview-ai-energy-use-img3-4d8e3949.png|Satellite view of a Meta Prometheus data center building, with cooling equipment outlined in blue.]]

Building on the Meta Prometheus data center campus, with cooling equipment outlined in blue. Source: [Epoch AI’s Data Center satellite explorer](https://epoch.ai/data/ai-data-centers/directory/meta-prometheus/satellite-explorer), image © 2026 Vantor.

### So, how much energy does your LLM query use? ^so-how-much-energy

For many people, very little. The energy used to answer your chatbot query depends on the length of your prompt, which model answers it, how much it “thinks” about the query, and the length of its final output.

Free chatbots — [used](https://epoch.ai/data/polling/blue-rose-2025#paid-subscriptions) by over 90% of American AI users — spend [limited](https://openai.com/index/gpt-5-5-instant/) computing power “thinking” about your query, leading to a relatively modest energy cost. If you prompt a free chatbot with a 100-word message, [it](https://andymasley.com/writing/whats-the-full-hidden-climate-cost/) [takes](https://epoch.ai/gradient-updates/how-much-energy-does-chatgpt-use) [around](https://arxiv.org/pdf/2508.15734) 0.6 watt-hours (Wh) of energy to generate your response, including a share of the upfront energy [cost](https://epoch.ai/data-insights/company-spending-breakdown) of developing the model.

This is a tiny contribution to most Americans’ energy footprint: 0.6 Wh is less energy than a microwave [uses](https://epoch.ai/gradient-updates/how-much-energy-does-chatgpt-use) in 10 seconds or a 10 W lightbulb uses in five minutes. This means an [average](https://www.eia.gov/tools/faqs/faq.php?id=97&t=3#:~:text=average%20of%20about-,899%20kWh%20per,-month.%20Louisiana%20had) American household would need to send over 400 chatbot messages a day to add 1% to its daily energy use of around 29,000 Wh.

While the majority of individuals rely on free chatbots, which use relatively little energy, LLMs also power increasingly popular AI agents such as Claude Code. In this application, LLMs receive larger inputs, consume more computing power “thinking” about them, and produce longer outputs — using substantially more energy in the process than when deployed in chatbot form.

### Individual users’ chatbot energy use is modest, but what about when you add it all up? ^individual-users-chatbot-energy

As of mid-2026, AI computing power (“compute” for short) uses tens of gigawatts (GW) of electric power globally, [comparable](https://epoch.ai/data-insights/ai-datacenter-power) to New York state’s peak power usage. Of this total demand, [a large share](https://epoch.ai/publications/power-demands-of-frontier-ai-training#:~:text=maintains%20a%2050%25%20share) is located in the US. This sounds like a lot, but it actually means that AI currently [accounts](https://epoch.ai/publications/what-you-need-to-know-about-ai-data-centers#what-does-this-all-mean-for-ai-progress-and-policy:~:text=AI%20data%20centers%20collectively%20use%201%25%20of%20total%20US%20power%2C21) for only a few percent of America’s annual power consumption, substantially less than air conditioning (12%) and lighting (8%). Our physical lives — the clothes we wear, the food we eat, and so on — still consume far more energy than AI services.

## Climate impact ^climate-impact

If AI energy demand isn’t yet great in the overall scheme, we might worry that it is significantly dirtier, or more carbon-intensive, than the average online service. This does not appear to be the case yet, either. Data centers account for less than 1% of total global CO2 emissions, according to a 2025 International Energy Agency [report](https://www.iea.org/reports/energy-and-ai/energy-supply-for-ai#:~:text=accounting%20for%20less%20than%201%25%20of%20total%20global%20CO2%20emissions), with AI responsible for a small subset.

In the quest to rapidly build more AI data centers, AI companies have been bottlenecked by connection points to the grid. To overcome this, they have [turned](https://epoch.ai/publications/openai-stargate-where-the-us-sites-stand) to on-site power generation, typically using natural gas. In 2020, data centers [used](https://www.iea.org/data-and-statistics/charts/electricity-generation-for-data-centres-by-fuel-in-the-united-states-base-case-2020-2035) roughly 60% nonrenewable energy, which has grown to roughly 65% in 2026 as new power plants rely on natural gas-fired turbines to rapidly scale up and meet the need for a reliable energy baseline, particularly during training. If that’s right, this is slightly [worse](https://www.iea.org/countries/united-states/electricity) than the US power grid as a whole, which uses about 57% nonrenewable energy. This may [drop](https://epoch.ai/publications/what-you-need-to-know-about-ai-data-centers#what-does-this-all-mean-for-ai-progress-and-policy:~:text=the%20long%20run,to%20Anthropic%E2%80%99s%20Claude%29.) into 2030 as more data centers interconnect with the grid.

There is also a possibility that AI could [reduce](https://www.iea.org/reports/energy-and-ai/executive-summary#:~:text=efficiency%20and%20operational%20gains%20for%20the%20energy) emissions, for example, by increasing the efficiency of heating and cooling systems or the energy grid as a whole. Many of these potential savings would come from traditional machine learning-based management of energy systems — a different type of AI from LLMs. However, some efficiencies could [come](https://www.iea.org/reports/energy-and-ai/executive-summary#:~:text=Accelerated%20innovation%20could%20be%20one%20of%20the%20most%20significant%20longer%2Dterm%20impacts%20of%20AI) from accelerated scientific discovery, where frontier LLMs show promise.

## Local impacts ^local-impacts

AI energy use has not yet had a significant environmental impact at the global or national level. However, at the local level, the rush to bring data centers online is causing problems for local communities.

### Electricity prices ^electricity-prices

The price of electricity is primarily [determined](https://www.congress.gov/crs-product/R48646#_Toc229476249) by the cost of generating electricity and the cost of delivering it to customers through the grid. Data centers could raise electricity prices if local utilities are forced to build new infrastructure to meet increased demand — absent [measures](https://www.whitehouse.gov/releases/2026/03/ratepayer-protection-pledge/) ensuring that data center providers cover the associated costs. On the other hand, they could lead to lower prices if the existing local infrastructure is sufficient to meet the increased demand, with higher electricity sales allowing the utility to reduce rates.

A 2025 Lawrence Berkeley National Laboratory [study](https://www.sciencedirect.com/science/article/pii/S1040619025000612) [found](https://blog.andymasley.com/p/data-centers-and-electricity-part?hide_intro_popup=true) that at the state level, energy load growth was associated with lower average retail electricity prices, and states with the highest concentrations of data center power consumption, such as Virginia, Oregon, and Iowa, often experienced [smaller increases](https://www.construction-physics.com/p/whats-happening-to-wholesale-electricity) in electricity prices [than](https://x.com/MichaelGiberso3/status/1973562781464142085/photo/1) the national average between 2020 and 2025.

However, it’s possible that this is changing. The data center buildout contributed up to a quarter of the 76% increase in wholesale electricity prices in mid-Atlantic and Midwestern states in the first quarter of 2026 compared with the previous year, [according](https://www.monitoringanalytics.com/reports/PJM_State_of_the_Market/2026/2026q1-som-pjm.pdf) to an independent market monitor. Some industry observers [argue](https://newsletter.semianalysis.com/p/are-ai-datacenters-increasing-electric) that these increases are the result of flawed forecasts by the regional transmission organization rather than material increases in energy load due to data centers: Texas, which has also seen significant data center demand but relies less on forecasts in its energy pricing, saw a substantially [smaller](https://www.potomaceconomics.com/wp-content/uploads/2026/06/2025-State-of-the-Market-Report-for-ERCOT.pdf#page=23) price increase, in line with the national average.

### Air pollution ^air-pollution

The gas turbines used to power some data centers emit nitrogen dioxide, a pollutant that can aggravate respiratory diseases. In Memphis, Tennessee, xAI hastily assembled gas turbines, reportedly lacking pollution controls, to power its [Colossus 1](https://epoch.ai/data/ai-data-centers/directory/colossus-1) data center, which was used to train Grok 4. Nitrogen dioxide concentrations in the surrounding area [spiked](https://time.com/7308925/elon-musk-memphis-ai-data-center/) after the construction of the power plants.

This isn’t an issue everywhere. Many data centers are located far from densely populated areas or connected to existing power grids rather than installing their own polluting power-generation facilities “behind-the-meter.”

## The future ^the-future

The overall energy used by AI is growing rapidly, driven by the training of [larger](https://epoch.ai/data/ai-models?view=graph&tab=notable) AI models with improved [capabilities](https://epoch.ai/benchmarks?view=graph&tab=eci) used by an expanding user base. The power required to train a frontier model has roughly [doubled](https://epoch.ai/publications/power-demands-of-frontier-ai-training#:~:text=%3E50%20GW%20in%20the%20US%20is%20plausible%20by%202030%2C%20which%20would%20approach%205%25%20of%20the%20US%E2%80%99s%20total%20power%20generation%20capacity.) every year, leading to a corresponding annual [doubling](https://epoch.ai/data-insights/ai-supercomputers-power-trend) of data center power requirements. By early 2028, the first phase of a new Meta data center is expected to come online, with a power [capacity](https://epoch.ai/data/ai-data-centers/directory/meta-hyperion) of 1.7 GW — approximately [equal](https://feature.wecc.org/soti/topic-sections/load/index.html#:~:text=MW%2C%20compared%20to-,1%2C739,-MW%20in%202020) to Seattle’s peak power consumption.

Improvements in software and [hardware](https://epoch.ai/publications/chips-topic-overview#:~:text=Because%20energy%20efficiency%20%28computation%20per%20watt%29%20and%20cost%2Deffectiveness%20%28computation%20per%20dollar%29%20have%20been%20improving%20at%20roughly%20the%20same%20rate%2C%20these%20trends%20roughly%20cancel%20each%20other%20out%20in%20terms%20of%20the%20watts%20consumed%20per%20dollar%20spent%20on%20AI%20chips.%20So%20if%20cumulative%20spending%20on%20AI) efficiency mean that it is rapidly becoming cheaper — in [financial](https://epoch.ai/trends#model-performance) and energy terms — to train and run a model at a given level of capability. But these savings are outweighed by dramatic increases in model size, which lead to more capable models and, correspondingly, greater customer demand.

Machine learning performance versus power draw of AI accelerators. Chips further to the right are more energy-efficient. Chips higher up are more powerful overall. Newer generations tend to be both. [Explore the Machine Learning Hardware data.](https://epoch.ai/data/machine-learning-hardware?view=graph&sizeCategorization=Power+draw+%28W%29&colorCategorization=Power+draw+%28W%29&leadingMLHardware=true&xAxis=Energy+efficiency+%28GFLOP%2FJ%29)

ChatGPT [grew](https://epoch.ai/data/ai-companies?view=graph&tab=usage) from 50 million weekly users in 2023 to roughly 1 billion in June 2026, and revenues of the fastest-growing frontier AI company grew roughly [10-fold per year](https://epoch.ai/data-insights/anthropic-openai-revenue) over the same period.

Annualized revenue of major AI companies, with fitted growth rates ranging from 2.2x per year (Z.ai) to 10.6x per year (Anthropic). [Explore the AI Companies data](https://epoch.ai/data/ai-companies?view=graph&tab=revenue&logScale=true&plotRegressions=true).

If the trend continues through the end of the decade, the power demanded by US AI data centers could [reach](https://epoch.ai/gradient-updates/is-almost-everyone-wrong-about-americas-ai-power-problem#:~:text=Let%E2%80%99s%20assume%20that%20AI%E2%80%99s%20power%20demand%20grows%20aggressively%2C%20reaching%20100%20GW%20by%202030.2) 100 GW. By contrast, the _entire_ US industrial sector [consumed](https://www.eia.gov/electricity/monthly/epm_table_grapher.php?t=epmt_5_01#:~:text=1%2C493%2C486-,1%2C042%2C217,-7%2C311) an average of 120 GW in 2025.

This growth in energy demand would be significant. The US hasn’t seen anything similar [since](https://epoch.ai/gradient-updates/is-almost-everyone-wrong-about-americas-ai-power-problem#:~:text=We%20haven%E2%80%99t%20seen%20this%20much%20relative%20growth%20in%20electricity%20demand%20since%20the%201980s.3) the 1980s. And 2030 need not be the end of the story: [Epoch AI modeling](https://epoch.ai/publications/announcing-gate) suggests that if AI drives transformative economic growth, demand for compute — and the power to run it — could keep scaling well beyond that.

### Will the US manage to increase energy production to keep up with growing data center demand? ^will-the-us-manage

Probably. US power generation hasn’t [increased](https://situational-awareness.ai/the-free-world-must-prevail/) in decades, but neither has demand, as evidenced by national electricity prices remaining roughly [flat](https://epoch.ai/gradient-updates/is-almost-everyone-wrong-about-americas-ai-power-problem#:~:text=Indeed%2C%20we%20see%20that%20real%20energy%20prices%20have%20been%20basically%20stagnant%20over%20the%20last%20twenty%20years.1) since the early 2000s.

![[attachments/ostrovsky-topic-overview-ai-energy-use-img4-11ed4fdb.png|Line chart of the real US electricity price in USD per kWh from 2000 to 2024, fluctuating between roughly $0.15 and $0.20.]]

Data from the Federal Reserve Bank of St Louis, dividing average electricity prices by the Consumer Price Index (with January 2025 = 100).

There are good [reasons](https://epoch.ai/gradient-updates/is-almost-everyone-wrong-about-americas-ai-power-problem) to think that if demand increases, so will supply. Energy costs are [small](https://epoch.ai/data-insights/ai-datacenter-cost-breakdown) relative to hardware costs; if operators are prepared to pay for chips, they’ll probably be able to pay for power. They could do this by rapidly building natural gas turbines, as xAI demonstrated when it brought [online](https://epoch.ai/data/ai-data-centers/directory/colossus-1) a 140 MW data center [in](https://x.ai/colossus) 122 days.

Solar power is also likely to play an [important](https://epoch.ai/gradient-updates/is-almost-everyone-wrong-about-americas-ai-power-problem#:~:text=2%20GW%20of%20solar%20power%20needs%20as%20much%20space%20as%20all%20of%20Manhattan!7) role, although [intermittency](https://newsletter.semianalysis.com/p/us-grid-constraints-towards-40gw) remains a challenge. Battery storage systems could help, but they are currently limited by the fact that they discharge after a few hours.

There are more innovative proposals still. Data centers are energy-constrained in part because they require high sustained power input, particularly during training. However, if they could reduce their annual energy consumption by 0.25% by partially shutting down during peak times, the grid could recover 76 GW of spare capacity — close to the hypothetical data center power demand in 2030. Of course, if this were easy, data centers would already be doing it. But there are early [proposals](https://www.emeraldai.co/) to solve the significant technical challenges involved.

There are limits to how much energy a single power plant can generate, and therefore how large a single data center can get. The largest US power plant has a total generating capacity of around 7 GW, but training frontier LLMs could require 10 GW by the end of the decade, if trends continue. This is unlikely to deter AI companies, which [could](https://epoch.ai/publications/could-decentralized-training-solve-ais-power-problem) string together multiple data centers connected by fiber-optic cable to train models in a decentralized manner.

### The future is power-hungry ^the-future-is-power-hungry

If the forecasted data center power demand is met and US power generation begins to increase for the first time in decades, the massive buildout would likely begin to have an appreciable impact on climate change.

Consumers won’t necessarily see heightened electricity prices if data center developers pay for the infrastructure required to meet this demand. However, it is possible that the cost of building infrastructure will be passed on to individuals, or that utilities will fail to keep up with electricity demand, leading to power shortages.

So far, popular discourse often overstates AI’s current impact on most individuals’ energy footprints. However, local and regional impacts — such as air pollution and state-level electricity price increases — are beginning to materialize. If trends continue, the AI buildout may significantly reshape the national and global energy landscape.

<hide>

## About the authors ^about-the-authors

Nikita Ostrovsky has written about AI at Epoch, TIME, and Transformer. Previously, he developed AI systems for museums at Axiell and dangerous capability evaluations in collaboration with Google DeepMind researchers at LASR Labs.

</hide>
