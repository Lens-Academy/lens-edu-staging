---
title: "Is neglectedness a reliable criterion for marginal impact?"
author:
  - "Donny Feng"
source_url: "https://forum.effectivealtruism.org/posts/9xbxyHGG8z5Q4jSQs/is-neglectedness-a-reliable-criterion-for-marginal-impact"
published: 2026-04-27
created: 2026-12-23
accessed: 2026-12-23
llm-review:
  date: 2026-12-23
  model: "sonnet"
  version: "article-qc-v1.6"
  source:
    fetched: 2026-12-23
    kind: "live"
description: "Neglectedness should not be treated as a universal metric for marginal impact, because many important areas have increasing or S-shaped rather than diminishing returns."
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

By: Donny Feng

### Executive Summary ^executive-summary

-   The ITN framework (Importance, Tractability, Neglectedness) is widely used in effective altruism to evaluate investments into interventions.
    
-   A key assumption behind using neglectedness as a criterion is that marginal returns are diminishing as more resources are allocated.
    
-   This assumption is plausible in some domains, typically where the benefits of interventions are modular, additive, and independent. Examples include distribution of malaria nets, food aid, and advocacy for animal welfare.
    
-   However, in many important areas involving technological development, infrastructure, and ecosystem-building, returns are increasing or S-shaped.
    
-   In these domains, additional investment can make existing effort more productive due to network effects, high fixed costs, and learning-by-doing.
    
-   I give examples of solar energy and alternative proteins as areas where there are increasing or S-shaped returns.
    
-   We need to reconsider the inclusion of neglectedness in the ITN framework and the misconceptions it could potentially cause.
    
-   A more accurate approach to measuring marginal impact is to consider the returns structure of a domain and which growth phase it is currently in.
    

### 1\. The role of neglectedness in ITN ^1-the-role-of

The ITN framework evaluates cause areas based on:

-   Importance: How much good would solving this problem bring?
    
-   Tractability: What fraction of the problem would we solve if we invested some amount of resources into it?
    
-   Neglectedness: How many resources are already invested in this area?
    

The framework is further explained in this [article](https://forum.effectivealtruism.org/posts/ER4gAtS5LAx2T3Y98/a-framework-for-comparing-global-problems-in-terms-of) from 80000hours.

Neglectedness is considered a key part of the calculation of marginal impact, because under the assumption of diminishing marginal returns, an additional unit of resources is more effective if there are less resources already invested in it.

This is captured in the graph below.

![[attachments/snowman-is-neglectedness-a-reliable-criterion-for-marginal-impact-img1-34caeddd.png]]

The property of this curve is called concavity and this property implies diminishing marginal returns. This is because as you move along the curve to the right (i.e. more inputs are being put in), the gradient of the curve becomes less steep. The gradient is the change in impact over the change in input, which tells you the marginal impact of an additional unit of input, given the number of inputs already put into the area.

This assumption can be justified on the view that people are rational and will exhaust the most productive opportunities before the less productive ones.

If this assumption is true, then neglectedness would be a key piece of information in deciding what is the marginal impact from an additional unit of resources that you invest in an area.

For example, if you were deciding between which country to give some direct cash aid to, and you know country A puts £50 towards poverty reduction per capita while country B gives nothing, then all things being equal, the marginal welfare gain from giving the direct cash aid to the poor in country B would be larger than that from giving it to country A.

A second justification for neglectedness is counterfactual impact: If an area is “neglected”, it is unlikely to receive significant attention or resources from others in the future. This means that any additional resources you invest are less likely to be duplicated, and are thus more likely to generate the high marginal impact you expect at a low level of investment.

This argument is somewhat distinct from diminishing marginal returns and we will address it separately in a later section.

### 2\. Where neglectedness works ^2-where-neglectedness-works

Neglectedness is a valid criterion when diminishing marginal returns apply. This is often true in areas where the benefits of interventions are:

-   modular
    
-   additive
    
-   independent
    

One example is giving bed nets for malaria prevention.

-   Modular:  
    Each bed net protects one household — the benefit from one bed net does not go to other households.
    
-   Additive:  
    The impact of distributing 5 bed nets is the sum of the welfare gains from each additional household protected.
    
-   Independent:  
    Protection for one household does not affect protection for another. Each bed net operates separately in giving benefits.
    
-   If bed nets are distributed in order of marginal benefit (e.g. prioritising high-risk households), then each additional bed net delivers less impact than the previous one. This leads to diminishing marginal returns.
    

Another example would be cage-free advocacy with meat companies. Each additional dollar/person invested in this area raises the probability of a firm making commitments to rear animals without cages, generating expected welfare gains for animals.

-   Modular:  
    Each success corresponds to one firm committing to cage-free sourcing. This can be treated as a discrete unit of impact (one firm → a fixed number of animals affected).
    
-   Additive:  
    The total impact is the sum of animals affected across firms. Securing 5 commitments yields the combined welfare gain from each firm’s animals.
    
-   Independent:  
    The welfare gain of animals from one firm’s commitment does not affect the welfare gained from another firm’s commitment. The benefits of each campaign are largely separable.
    
-   Therefore, if the most productive opportunities are exhausted first i.e. firms with the most animals are targeted first, then diminishing marginal returns arise from increasing advocacy.
    

The reason why we identify 3 characteristics: Modular, Additive, and Independent, is that these generally prevent the occurrence of spillover effects.

### 3\. Where neglectedness fails ^3-where-neglectedness-fails

Diminishing marginal returns may not hold as an assumption when these spillover effects exist. In many areas, we end up observing increasing returns due to the below factors:

-   Network effects/Complementarities:
    

The value of an intervention increases as more people or institutions adopt it. Or, increased volume develops adjacent systems that improve the effectiveness of this intervention. Each additional unit of investment makes previous investments more valuable (e.g. technologies like the Internet, standards like AI safety laws, or social norms becoming more effective as adoption spreads).

-   High fixed costs:
    

Interventions require large upfront investments before any benefits are realised. Early resources invested may generate little to no impact, but additional resources unlock disproportionately large gains (e.g. building infrastructure, developing new technologies, or passing legislation).

-   Learning-by-doing:
    

Effectiveness improves with experience. Early efforts may be inefficient, but over time actors become better at targeting, execution, and scaling, so each additional unit of input produces greater impact than earlier ones.

Just as diminishing returns are associated with concave return functions, increasing marginal returns are associated with convex functions.

![[attachments/snowman-is-neglectedness-a-reliable-criterion-for-marginal-impact-img2-36ed2c67.png]]

This [article](https://forum-bots.effectivealtruism.org/posts/GzJHagyuEbWdxDFjJ/concave-and-convex-altruism) explains concavity and convexity in much greater detail and drives at the point I am trying to make.

In most real-life scenarios, returns follow a logistic/S-shaped curve.

![[attachments/snowman-is-neglectedness-a-reliable-criterion-for-marginal-impact-img3-1656f224.png]]

This is characterised by an initial Lag Phase, a Growth Phase, and Maturity Phase.

1.  Initial/Lag Phase: There is a slow accumulation of impact as progress is limited by scale, the shortage of skilled personnel and effective systems, and other “teething problems”.
    
2.  Growth Phase: Returns grow rapidly as the intervention reaches a critical mass that allows it to operate more effectively or realise significant benefit (e.g. signatures on a petition, factories operating at some minimum profitable capacity). At the same time, there is sufficient volume such that best practices are found and there are highly skilled workers, which increases the returns from investment.
    
3.  Maturity Phase: Returns start to slow as the system approaches its maximum capacity to solve the problem (e.g. a high penetration of solar panels, cage farming mostly abolished). Further gains become increasingly difficult and costly to achieve. Thus, the returns on investment flatten.
    

### 4\. Case studies ^4-case-studies

This section illustrates some examples of real-life areas that do not obey diminishing returns.

1.  Solar Energy Deployment
    

Solar energy deployment follows a well-documented S-shaped return structure.

-   Initial phase: There was limited adoption of solar panels, early panels were manufactured at high cost, causing solar energy to be uncompetitive with fossil fuels. Each additional unit of investment generated low returns.
    
-   Learning-by-doing:  
    As more solar panels are produced, costs fall due to improvements in manufacturing, PV technology, and installation efficiency (illustrated in this [article](https://www.sciencedirect.com/science/article/pii/S2949728023000123)). Costs fall by ~20% for every doubling of cumulative output (IRENA).
    
-   High Fixed Costs:  
    Large upfront investments in manufacturing capacity, grid integration, and R&D are required before solar becomes viable at scale.
    
-   Network effects/Complementarities:  
    As solar penetration increases, complementary investments (e.g. battery storage, grid upgrades, policy support) become more prevalent. This further increases the effectiveness of solar deployment.
    

![[attachments/snowman-is-neglectedness-a-reliable-criterion-for-marginal-impact-img4-d6a7af68.png]]

![[attachments/snowman-is-neglectedness-a-reliable-criterion-for-marginal-impact-img5-83db06fd.png]]

Implications for neglectedness:

Solar energy is not considered neglected from an EA perspective. Global investment in renewable energy, dominated by solar, reached a record $386 billion in the first half of 2025 ([Bloomberg](https://about.bnef.com/insights/clean-energy/global-renewable-energy-investment-reaches-new-record-as-investors-reassess-risks/)). However, solar energy still occupies a small portion, ~7% of global electricity generation ([OurWorldInData](https://ourworldindata.org/renewable-energy)). There is ample room for further deployment especially in the global south where new coal plants are still being opened, as mentioned in the outlook [here](https://www.solarpowereurope.org/insights/outlooks/global-market-outlook-for-solar-power-2025-2029/detail). With high attention from global governments like China and private investors, it is safe to say we are at the start of the “Growth” Phase of solar roll-out.

Using neglectedness as a heuristic may lead to underinvestment at this stage. Even though solar deployment may seem “crowded”, additional investment serves to amplify the effect of other investments by building a new ecosystem of industries that replaces the one dependent on fossil fuel energy: rerouting electricity connections, building grid storage, transforming petrol stations and gas terminals to electric charging stations, changing excise taxes to carbon taxes.

Under the ITN framework, we would favour investing resources in more “neglected” areas, like geothermal deployment, as mentioned in this [article](https://80000hours.org/problem-profiles/climate-change/#reducing-net-greenhouse-gas-emissions-especially-through-green-tech-innovation) by 80000hours. This means missing out on some of the most significant benefits of focusing our investments on select areas by building something of scale. In this area, spreading our investments out over less well-known technologies is not welfare-maximising.

Empirically, additional investment accelerates cost declines, speeds global adoption, and induces changes in adjacent areas that make it even more effective for solar adoption. Solar energy is an example of where investment in a well-known area would be more impactful.

2\. Alternative Proteins

Alternative proteins (e.g. plant-based and cultivated meat) also exhibit an S-shaped return structure.

-   Initial phase: Products are expensive, quality is inferior to traditional meat products. Early investments may not generate large reductions in animal suffering due to limited uptake from consumers.
    
-   Learning-by-doing:  
    The Good Food Institute stresses the importance of scale economies and learning curves [here](https://forum.effectivealtruism.org/posts/rGt4PADp65iN6zupG/scale-up-the-neglected-bottleneck-facing-alternative#Conclusion). This is echoed by private investors in this article [here](https://www.synthesis.capital/insights/new-report-sustainable-synergies-lessons-from-the-adoption-of-electric-vehicles). Product quality improves and costs fall as firms refine production processes and accumulate technical knowledge.
    
-   High Fixed Costs:  
    Significant upfront investment is required in R&D, bioreactor infrastructure, and regulatory approval.
    
-   Network effects/Complementarities:  
    Growth in alternative proteins changes complementary industries (e.g. supply chains, distribution, policy support). It also shifts consumer norms, making adoption more likely as products become more visible and accepted.
    
-   Market observers are expecting the uptake of alternative proteins to follow a similar S-shaped trend as past ingredients like insulin ([article](https://www.synthesis.capital/insights/s-curve-adoption-our-house-view-on-alternative-protein-market-growth)).
    

![[attachments/snowman-is-neglectedness-a-reliable-criterion-for-marginal-impact-img6-90dbb8ba.jpg]]

Implications for neglectedness:

Alternative proteins appear less neglected as compared to other efforts in the cause area like cage-free advocacy due to increasing venture capital and government interest. Over the past few years, advocates have helped secure over $2 billion in public funding ([Coefficient Giving](https://coefficientgiving.org/funds/farm-animal-welfare/alternatives-to-animal-products/)).

However, both market players and non-profit institutes agree that we have not reached the tipping point and we are still currently in the learning phase, where much can be gained from investing in infrastructure to scale-up production and unlock the rapid increase in marginal gains from the “Growth” phase.

If we were to deprioritise resources from this area as a result of the neglectedness metric, we risk delaying the intervention from reaching a critical point to reduce the high welfare costs of animal products.

### 5\. Accounting for counterfactual impact ^5-accounting-for-counterfactual

Counterfactual impact refers to the impact that would occur if you had not invested resources into a particular intervention. In this context, a key consideration is how your investment affects the behaviour of others.

One argument in favour of neglectedness is that investing in less well-known or underfunded areas may have a signalling effect. By directing resources towards a neglected domain, you may draw attention from other donors, increasing the total level of investment in that area. In this case, your contribution does not only generate direct impact, but may also induce additional impact through increased participation from others, creating a multiplier effect.

Conversely, in areas that are already well-funded, additional investment is more likely to be duplicated. Since there is already significant attention and capital allocated, your contribution is less likely to change others’ behaviour or attract further resources, so the multiplier effect is unlikely to be present.

This does mean that our framework has to go beyond thinking about the marginal impact from our own funding, but also how much it affects the deployment of resources to this field as a whole.

### 6\. Talent gaps ^6-talent-gaps

So far, the discussion on neglectedness has focused on the allocation of funding. However, similar reasoning is often applied to career choice, where the question becomes not where to allocate money, but where to allocate people.

In this context, neglectedness is often framed in terms of talent gaps rather than funding gaps.

An area may appear well-funded, but still lack the specific skills or expertise required to make progress. In such cases, additional funding may have limited impact, while additional skilled individuals could generate significant marginal returns. For example, highly technical areas such as AI safety or specialised policy work may be constrained not by capital, but by a shortage of qualified researchers or practitioners.

Conversely, some areas may appear neglected in terms of funding, but this may reflect deeper issues such as low tractability or a lack of scalable interventions. In these cases, increasing the number of people working in the area may not lead to meaningful improvements in outcomes.

There are also important differences between funding and talent. Capital is relatively fungible and can be reallocated quickly, whereas talent is heterogeneous and takes time to develop. This makes mismatches between supply and demand more persistent, and increases the importance of identifying the true bottleneck in an area.

Therefore, applying neglectedness reasoning to career choice requires a more direct analysis of constraints. Rather than asking how many resources are currently allocated, the more relevant question is whether progress in an area is limited by funding, talent, or other factors.

### 7\. Conclusion ^7-conclusion

The aim of this post is not to argue that well-funded areas are more impactful or worth investing in than neglected areas.

Rather, the point is that neglectedness should not be treated as a universal metric for marginal impact, because it is not!

Without proper evaluation, it can mislead people into thinking all areas have diminishing marginal returns, when in fact lots of important areas relevant to EA do not.

A better framework would:

-   Retain Importance
    
-   Look explicitly at marginal returns under Tractability, analysing:
    
    -   the return structure
        
    -   the current stage of development
        
    -   signalling effect on others’ investments
        
    

Ultimately, if the goal of the ITN framework is to guide optimal allocation of resources, then we need to reconsider how neglectedness is used—and whether, in some cases, it is distorting the very decisions it is meant to improve.
