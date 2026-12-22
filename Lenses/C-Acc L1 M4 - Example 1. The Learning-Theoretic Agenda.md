---
id: '72341fac-1276-4cd0-87ee-f2f243549694'
title: "Example 1. The Learning-Theoretic Agenda"
tldr: "Vanessa Kosoy's agenda starts from mathematical theory. She expects progress through a series of models that become less idealised step by step. Experiments help estimate parameters and add a safety check, but confidence in the solution is meant to come from mathematical analysis."
reading_minutes: 6
tutor_minutes: 0
tags:
  - wip
---
#### Text
content::
In 2018, Vanessa Kosoy published [The Learning-Theoretic AI Alignment Research Agenda](https://www.lesswrong.com/posts/5bd75cc58225bf0670375575/the-learning-theoretic-ai-alignment-research-agenda), outlining an approach to alignment based on developing a general mathematical theory of intelligence.

The opening section, *Philosophy*, is particularly interesting for our purposes. Kosoy explicitly articulates the methodological principles and assumptions that guide her choice of research problems.

#### Article
source:: [[../articles/kosoy-the-learning-theoretic-ai-alignment-research-agenda]]
from:: I believe that the solution to AI alignment must rely on a rigorous mathematical theory.
to:: scenario that some error got through the analysis.

#### Article
from:: Moreover, I expect progress on most problems to be achieved by the means of successive approximations.
to:: but we should not despair of that goal.

#### Text
content::
Kosoy expects scientific progress to occur through successive approximations. Researchers begin with highly idealised mathematical models that capture some essential aspects of intelligence and alignment. Once they obtain results within these models, they can examine their assumptions and develop more sophisticated models in which some of those assumptions are relaxed.

This process is expected to eventually produce theoretical results that can inform the design of practical AI systems and support quantitative assessments of their safety.

There are several assumptions and expectations behind this approach:

- Intelligence is amenable to a useful, general mathematical description.
- Highly idealised mathematical models can capture essential aspects of alignment problems.
- Successive refinements of these models can eventually bring them sufficiently close to the practical problems we need to solve.
- Mathematical analysis can provide stronger grounds for confidence in the safety of future AI systems than empirical extrapolation alone.

Empirical research has a place in this programme. Kosoy expects it to help estimate parameters, establish aspects of the physical and human environment relevant to alignment, and provide additional safety checks. However, the primary source of confidence in the eventual solution is expected to come from mathematical analysis.

This has implications for what constitutes progress within the agenda. A theorem establishing an alignment-relevant property of a highly idealised learning agent might be a valuable result even if it does not enable us to make any new predictions about the behaviour of contemporary language models.
