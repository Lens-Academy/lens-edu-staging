---
id: 8ef4ef35-c3e1-4774-8caa-b048a9ce7f9d
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand why the chips that frontier AI runs on pass through so few hands, and why that gives governments a grip on AI. A leading AI chip is typically designed by Nvidia or one of a handful of others, and made by TSMC, mostly in Taiwan, with machines that include some only ASML can build. Know what keeps each step so hard to enter, and what has to stay true for the chain to work as a lever.

Export controls, chip tracking and plans for checking an international agreement all rely on a few points in this chain that governments can reach. Knowing where those points are, and how hard they would be to route around, helps you judge how much such measures can achieve, and for how long.

**What you'll be able to do:**
- Given one of the **stages of the supply chain**, name the firm or firms that lead it (as of late 2026) and say in a sentence what that stage contributes to a finished AI chip.
- Given one of the **reasons for concentration**, say in a sentence or two how it keeps a stage in few hands, and name a stage where it matters most.
- When asked, say in two or three sentences why a supply chain held by a few firms, most of them based in the US or allied countries, lets governments influence who can build frontier AI, and what has to stay true for that to keep working.
- Given a measure that works through chips, such as a ban on selling chipmaking machines to a country or a requirement that exported chips report their location, say which **stage of the supply chain** it relies on and which governments or firms have to go along with it.
- When asked, say in a sentence or two why Taiwan matters to the supply chain, and what a disruption there, such as a blockade, would mean for the supply of AI chips.
- Given a development, such as a new chip factory outside Taiwan, a Chinese firm making advanced chips without the newest machines, or an AI developer switching to chips it designs itself, say which **stage of the supply chain** it affects and whether it makes that stage more or less concentrated, or easier or harder for governments to reach.

**Stages of the supply chain:**
- designing the chips: Nvidia above all, alongside AMD and chips that large AI developers design for their own use, such as Google's TPUs
- making the chips and packaging them with their memory: TSMC, which makes almost all leading AI chips, whoever designs them
- high-bandwidth memory, the stacked memory chips packaged beside the processor: SK Hynix, Samsung and Micron
- the machines that make chips: ASML, the only maker of the extreme ultraviolet (EUV) lithography machines needed for the most advanced chips, and a few US and Japanese firms for most other tools

**Reasons for concentration:**
- cost and scale: a leading-edge chip factory costs tens of billions of dollars, so only firms with the largest sales can pay for each new generation
- know-how: skills built up over decades, much of it learned on the factory floor, which can't be bought or copied quickly
- software lock-in: most AI code is written for Nvidia's CUDA software, so moving to another company's chips takes time and effort

%% Not covered here: governing AI through compute in general, including chip tracking ([[Compute governance]]); controls on chips and chipmaking machines for China, and whether China can make its own ([[Export controls]]); verifying a treaty through chips ([[International AI treaty]]); the data-center buildout (Data centers and energy); the US–China state of play (US–China AI competition). %%

%% Why this node, and why these parts: Compute governance lists "a concentrated supply chain" as one of compute's four properties but doesn't explain it; Export controls, chip tracking and treaty verification all assume it. People working on AI governance hear "Nvidia, TSMC, ASML" constantly and need to know what each does and why it can't easily be replaced, because that is what decides how long a chip-based measure can hold. The stages list is the chain at the level of firms a reader will meet in the news; we added high-bandwidth memory and packaging, which the scope note doesn't name, because a well-informed reader would expect them (memory is under export controls, and packaging and memory have been the bottlenecks on AI chip supply), and put the non-lithography toolmakers into the machines item because they are why US rules reach chipmaking at all. The reasons list gives three distinct mechanisms (money, know-how, customer lock-in) so learners can say which stages are hardest to route around; lock-in mainly protects Nvidia, which is why custom chips matter. The lever ability ties it back to governance without reteaching Compute governance's uses and weaknesses; the measure ability is where the chain meets policy (which chokepoint, whose cooperation). Taiwan is one ability, as the scope note asks: why it matters and what disruption would mean, not cross-strait politics. The developments ability is the Level 3 payoff: reading news (Arizona fabs, Chinese chips, custom chips) for what it does to the chokepoints. We left out executives (scope note), chip design software and raw materials (real chokepoints, below the inclusion bar), process-node detail, market shares as figures (they date fast; questions should test who leads, not percentages), and whether China can build its own chips, which Export controls covers as an argument. %%

## Self-check
How well do you know where AI chips come from, and why that gives governments a handle on AI?
- I could walk through each step of the chain, say why each is hard to replace, and judge how far a rival could get around it. → mastered
- I know the main firms involved, but couldn't say why so few can do each step or what that means for governance. → check
- I know most AI chips come from a few companies, but not much more. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
A few firms make the chips that frontier AI runs on. Yashvardhan Sharma's guide, updated in September 2026, takes the chain stage by stage. Read "Lithography", "Memory and HBM" and "Advanced Packaging" to the end of each chokepoint card, and "Foundries and Fabs" up to "Key evaluation criteria". At each stage, notice what stops a rival catching up.

- [[../Lenses/Chip Supply Chain - How AI Chips Are Made|How AI Chips Are Made (Chip Supply Chain)]]

The guide's "Geopolitics" chapter turns to what governments do with the chain. Read from its start up to "The US export-control campaign, 2018 to today", for why it matters which countries hold each stage.

- [[../Lenses/Chip Supply Chain - How AI Chips Are Made|Geopolitics, from How AI Chips Are Made (Chip Supply Chain)]]

The guide says little about why AI developers stick with Nvidia. If that's new to you, read "Software Ecosystem Gaps" in this July 2025 Epoch AI piece; "Manufacturing Limitations and Export Controls" covers making chips without the newest machines.

- Optional: [[../Lenses/blablov-why-china-isnt-about-to-leap-ahead-of-the-west-on-compute|Why China Isn't About to Leap Ahead of the West on Compute (Epoch AI)]]

If you want to know how far TSMC's Arizona factory has reduced the reliance on Taiwan, read this December 2026 report.

- Optional: [Taiwan Chip Giant's US Factory in the Spotlight Amid Global AI Contest (The New York Times)](https://www.hawaiitribune-herald.com/2026/12/05/nation-world-news/taiwan-chip-giants-us-factory-in-the-spotlight-amid-global-ai-contest/)

The cards add two chapters of the guide that the path skips.

- Going further: [[../Lenses/Chip Supply Chain - How AI Chips Are Made|Chip Design, from How AI Chips Are Made (Chip Supply Chain)]]: the design stage, including the software only three firms sell and the custom chips that large AI developers now design, mostly with Broadcom. Read "Chip Design, EDA and IP" up to "Key evaluation criteria".
- Going further: [[../Lenses/Chip Supply Chain - How AI Chips Are Made|Economics, from How AI Chips Are Made (Chip Supply Chain)]]: what each part of one Nvidia chip costs to make, and which firms along the chain earn most. Read "The Economics of AI Chips" up to "Key evaluation criteria".
