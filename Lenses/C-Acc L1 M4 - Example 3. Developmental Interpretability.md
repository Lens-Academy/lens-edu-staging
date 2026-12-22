---
id: 'de80ad2f-e712-47ad-9655-9e316d80c567'
title: "Example 3. Developmental Interpretability"
tldr: "Developmental interpretability builds on singular learning theory and studies how structure forms in neural networks during training. Unlike Kosoy's agenda, it tests its mathematical theory against real neural networks from the start, so experiments and theory shape each other."
reading_minutes: 10
tutor_minutes: 0
tags:
  - wip
---
#### Text
content::
In July 2023, Jesse Hoogland, Alexander Gietelink Oldenziel, Daniel Murfet and Stan van Wingerden published [Towards Developmental Interpretability](https://www.lesswrong.com/s/SfFQE8DXbgkjk62JK/p/TjaeCWvLZtEDAS5Ex), outlining a research agenda that grew out of interactions between the singular learning theory and AI alignment communities.

#### Article
source:: [[../articles/hoogland-developmental-interpretability]]
from:: Developmental interpretability is a new alignment research agenda
to:: the sudden onset of (dangerous) capabilities.

#### Text
content::
Like Kosoy, these researchers expect fundamental mathematical advances to play an important role in AI alignment. However, they envisage a different relationship between mathematical theory and empirical investigation.

Their starting point is a combination of two things: existing mathematical results about statistical learning and empirical observations of structural changes occurring during neural network training. Establishing the relationship between the two is itself a central research objective.

#### Article
source:: [[../articles/hoogland-towards-developmental-interpretability]]
from:: In contrast, developmental interpretability:
to:: in development from an embryonic state.[^note-development]

#### Article
from:: # **Why phase transitions?**
to:: relate to universality classes of (second-order) phase transitions in mathematical physics?

#### Article
from:: # **Why Singular Learning Theory?**
to:: ^why-singular-learning-theory

#### Article
from:: These phase transitions can be thought of as a form of
to:: are genuine phase transitions in the sense of SLT.

#### Text
content::
Notice that the researchers have identified both a potentially fruitful mathematical framework and a set of experimentally accessible phenomena. Whether the two are related in the way the researchers conjecture is an open scientific question.

This gives rise to several interconnected kinds of research work: developing mathematical theory, deriving experimentally testable predictions, constructing measurement tools, investigating the behaviour of neural networks, and using the resulting observations to assess the adequacy of the theoretical framework.

Later that year, the authors established Timaeus, describing this methodological commitment in their announcement.

[**Announcing Timaeus**](https://www.lesswrong.com/posts/nN7bHuHZYaWv9RDJL/announcing-timaeus), Jesse Hoogland et al. (2023).

#### Article
source:: [[../articles/hoogland-announcing-timaeus]]
from:: [Timaeus](https://timaeus.co/) is a new AI safety research organization
to:: informed by our research.

#### Article
from:: We believe singular learning theory, a mathematical subject founded by
to:: integrates work from pure mathematics through to machine learning experiments.

#### Text
content::
**How does this differ from Kosoy's agenda?**

Both agendas place considerable emphasis on mathematics. The difference lies in what the mathematics is expected to describe and when its relationship to practically relevant AI systems becomes an object of investigation.

In Kosoy's agenda, mathematical models are progressively refined until they become sufficiently adequate for addressing practical alignment problems. The eventual AI systems informed by this research might differ substantially from contemporary neural networks.

In developmental interpretability, understanding the properties of actual neural networks is already an immediate research objective. Establishing whether the theoretical objects correspond to empirically observable phenomena is an integral part of the research programme from the beginning.

Consequently, a disagreement between theoretical expectations and experimental observations can directly inform the selection of subsequent mathematical research problems.

This is what makes the full-stack approach interesting: it attempts to establish a feedback loop between theoretical and empirical research throughout the development of the scientific programme.
