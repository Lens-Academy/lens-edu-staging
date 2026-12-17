---
id: 2ff0aba0-fb46-4509-bcac-865e530b2d3f
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand why many people working on AI governance see compute, the chips and data centers AI runs on, as an unusually practical handle on frontier AI, and where that handle slips. Unlike data and algorithms, compute is physical, measurable and made by very few firms, so it can be used to see who is building large models, shape who gets compute, and enforce rules. Know the main ways it is weakening, and the risks of using it.

Many proposals for governing the most capable models, including ways of checking a pause or a treaty, assume that compute stays a good guide to who can build what. Knowing where that assumption holds and where it is wearing thin helps you judge how much such a proposal could control.

**What you'll be able to do:**
- Given one of the **properties of compute**, say in a sentence what it means and why data or algorithms lack it.
- When asked, say in two or three sentences why rules often use the compute spent training a model as a stand-in for how capable it is, and what that relies on. For example, as of late 2026 the EU AI Act and California's SB 53 use training-compute thresholds to decide which models or developers their rules for the most capable models cover.
- Given a measure that governs AI through compute, such as one of the examples under **Uses of compute governance**, say which use or uses it serves, and what it would let a government learn or do.
- Given one of the **weaknesses of the lever**, say in a sentence or two how it weakens rules or checks based on compute, and which measures it affects most. For example, distillation can give a small model much of a larger model's ability while its training stays below a compute threshold.
- Given one of the **risks of the lever**, say in a sentence or two what the worry is, and which choices in how a measure is designed make it larger or smaller. For example, rules that reach only the largest training runs touch far fewer people's privacy than monitoring all use of cloud computing.
- Given a proposal that relies on compute, such as checking an agreement to slow down by tracking chips, say which **properties of compute** it depends on and which **weaknesses of the lever** bear on it most.

**Properties of compute:**
- detectable: training frontier models takes large data centers full of chips and drawing a lot of power, which are hard to hide
- excludable: chips are physical goods, so access to them can be granted or denied
- quantifiable: chips and the operations they perform can be counted, so rules can set thresholds
- a concentrated supply chain: only a handful of firms design and make advanced AI chips and the machines that make them

**Uses of compute governance:**
- visibility, knowing who is building what: for example, reporting requirements for training runs above a compute threshold, and know-your-customer checks by cloud providers
- allocation, shaping who gets compute: for example, public compute for academic and safety researchers, or priority for protective uses
- enforcement, stopping development or use that is not allowed: for example, restrictions on selling chips, cloud providers cutting off a customer, tracking where chips are, or mechanisms built into chips that limit what they can be used for

**Weaknesses of the lever:**
- better algorithms: the compute needed for a given capability keeps falling, so models trained below a fixed threshold grow more capable
- distillation: training a smaller model on a larger model's outputs gives it much of the larger model's ability for far less compute
- the shift to inference: more of what a model can do comes from compute spent while running it, such as longer reasoning, which rules based on training compute don't count
- decentralized training: training spread across many smaller sites, which is harder to detect than one large data center
- models already trained: once a model's weights are released or stolen, running or fine-tuning it takes too little compute to control
- smuggling and diversion: chips reaching buyers the rules are meant to exclude

**Risks of the lever:**
- privacy: monitoring who uses compute, and for what, can expose ordinary users and businesses
- concentrating power: control over compute can give governments, or the few firms that make and own the chips, power over who gets to develop AI
- costs to low-risk uses: rules and checks can slow research and business that pose little danger

%% Not covered here: what compute is and how it's measured ([[Compute]]); why the chip supply chain is so concentrated ([[AI chip supply chain]]); controls on chips for China ([[Export controls]]); verifying an international agreement through chips ([[International AI treaty]]); the debate over releasing weights openly ([[Open vs. closed weights]]). %%

%% Why this node, and why these parts: Compute is the lever that much of frontier-AI governance leans on: thresholds in the EU AI Act and SB 53, export controls, the remote-access rule, and proposals to verify a pause or treaty by tracking chips. People working on AI risk need to know why it is used (the four properties, from Sastry et al. 2024, which Level 1 excerpts) and, more important, where it is weakening, since most of the live debate is about that. The scope note says to weight uses and weaknesses, so the properties get one recall ability and the rest goes on uses, weaknesses and applying them to a proposal. The compute-as-proxy ability is there because thresholds are the most common compute-based rule and every weakness on the list is, at bottom, a way the proxy breaks. Weaknesses follow the scope note, plus "models already trained" (released or stolen weights), which a well-informed reader would expect: compute governance reaches the making of new models, not the use of existing ones. Risks of the lever are set out as worries with design choices that change their size, not as reasons against compute governance; we added low-risk costs because Sastry et al. name economic impacts alongside privacy and centralization. We left out the supply chain's detail, China-specific controls and treaty verification to their own nodes, and specific hardware-mechanism designs (location verification methods, on-chip licensing) as technical detail beyond intuition level. %%

## Self-check
How well do you know the case for governing AI through chips and data centers, and where it breaks down?
- I follow compute governance proposals and could say how a new one would hold up against each of the lever's weaknesses. → mastered
- I know why chips are seen as a lever and some of the measures, but not the main weaknesses or risks. → check
- I've heard of compute thresholds or chip tracking, but I couldn't say how they're meant to work. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
Chips and data centers are physical, countable and made by a few firms, which is why many working on AI governance treat compute as a handle on frontier AI. Start with the AI Safety Atlas section on it, which sets out the case, the main measures and the limits. Its US threshold example comes from a 2023 executive order that was revoked in January 2025.

- [[../Lenses/AI Safety Atlas - Governance - Compute Governance|Compute Governance (AI Safety Atlas)]]

Next, go back to the paper by Sastry, Heim and colleagues whose abstract is in this module's first level. Read from "Risks of Compute Governance and Possible Mitigations" up to "Conclusion". It's here for the risks of the lever and the guardrails the authors propose; written in early 2024, it also treats that executive order as current.

- [[../Lenses/sastry-computing-power-and-the-governance-of-artificial-intelligence|Computing Power and the Governance of Artificial Intelligence (Sastry et al.)]]

Neither reading covers the US state laws passed since. If you want to know which laws use compute thresholds as of 2026, read this short piece from ITIF, a pro-innovation think tank, and notice what it would put in place of a fixed threshold.

- Optional: [AI's Frontier Is Moving. Its Legal Definition Should Too (ITIF)](https://itif.org/publications/2026/08/28/ais-frontier-is-moving-its-legal-definition-should-too/)

The cards add Toby Ord on what the shift to inference does to thresholds, a critic of thresholds, and recent news on tracking chips.

- Going further: [Inference Scaling Reshapes AI Governance (Toby Ord, Forethought)](https://www.forethought.org/research/inference-scaling-reshapes-ai-governance): a February 2025 essay on how spending more compute while running models changes AI governance. Read "Breaking the strategy of AI governance via compute thresholds".
- Going further: [On the Limitations of Compute Thresholds as a Governance Strategy (Sara Hooker)](https://arxiv.org/abs/2407.05694): a 2024 critique of compute thresholds by a machine-learning researcher. Read section 3, "Avoiding a FLOP FLOP", and section 5, "The Way Forward".
- Going further: [Nvidia Privately Confirmed It Could Track Chips (MIT Technology Review)](https://technologyreview.com/2026/11/12/1148483/nvidia-chip-tracking): short November 2026 news on the Chip Security Act, a US bill that would require location checks on exported AI chips, and on what such tracking could and couldn't do.
