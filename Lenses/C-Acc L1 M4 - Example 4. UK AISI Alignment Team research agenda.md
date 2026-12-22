---
id: 'a428ac17-0de4-4a12-9b63-f09e5d6d3611'
title: "Example 4. UK AISI's Alignment Team: Research Agenda"
tldr: "The UK AISI Alignment Team builds its agenda from safety case sketches: arguments that a system is safe, with gaps left for future research. Coordinating theoretical, empirical and engineering work then becomes part of the agenda itself."
reading_minutes: 6
tutor_minutes: 0
tags:
  - wip
---
#### Text
content::
The previous examples illustrate different ways in which researchers might expect theoretical and empirical knowledge to accumulate.

There is also a broader problem concerning the relationship between research programmes across the field.

Imagine that a group of theorists develops a formal result about the conditions under which a particular alignment method should work. Meanwhile, another group discovers an interesting regularity in the behaviour of neural networks, and a third develops a technique for modifying that behaviour.

How do we establish whether these results can contribute to a common solution? How do the theorists know which assumptions are worth investigating? How do the empirical researchers know which properties would be particularly informative to measure? How do the engineers know what properties their techniques need to preserve?

Progress on each of these research directions could leave important gaps in our ability to make justified claims about AI safety.

In May 2025, researchers at the UK's AI Security Institute published a description of how their Alignment Team intended to organise its research. Their approach starts with the question of what we would need to establish to make a convincing argument for the safety of an AI system in general.

One of the interesting things about this agenda is that it addresses a coordination problem between different kinds of research. Their agenda includes a mechanism for generating new research questions, establishing relationships between them and identifying people with the expertise needed to investigate them.

#### Article
source:: [[../articles/hilton-uk-aisis-alignment-team-research-agenda]]
from:: # 1\. Why safety case-oriented alignment research?
to:: to solve resulting alignment subproblems.

#### Text
content::
The AISI agenda thus rests on several expectations:

- Promising alignment proposals can be decomposed into sufficiently explicit arguments about system safety.
- Gaps in these arguments can be formulated as scientific and engineering problems.
- Researchers with different kinds of expertise can make progress on many of these problems in parallel.
- Different sources of evidence can be combined to support a stronger safety argument.

There is an important distinction between this approach and the one we encountered in developmental interpretability.

Developmental interpretability attempts to establish a productive relationship between mathematical theory and empirical investigations within a particular scientific research programme.

The AISI team is concerned with a broader coordination problem: how can we identify, commission and integrate the pieces of research needed to support an argument for the safety of an AI system?

Addressing the gap between theoretical, empirical and engineering research becomes part of the agenda itself.

<callout title="More on what research agendas can look like" collapse="closed">
#### Text
content::
[**Developmental Cognitive Interpretability: A Research Agenda for Modelling Generalisation and Predicting Agent Behaviour**](https://www.lesswrong.com/posts/oCcGiDzWYQeJkhhZY/developmental-cognitive-interpretability-a-research-agenda-1), Jason R. Brown and Edward James Young.

The authors propose developing theories of how cognitive properties emerge during training and how these properties might allow us to predict behaviour in unfamiliar environments. Particularly interesting are the explicitly articulated assumptions behind the agenda and the challenge of establishing whether its theoretical constructs remain useful when applied to LLMs.

[**Research agenda update**](https://www.lesswrong.com/posts/DkfGaZTgwsE7XZq9k/research-agenda-update), Steven Byrnes (2021).

An example of an individual researcher articulating their research priorities and the relationships between their research questions. The update added five months later illustrates how a researcher's actual work can diverge from their previously articulated agenda.

[**Open Problems Create Paradigms**](https://www.lesswrong.com/posts/whXFkYEDiDk8tSBqH/open-problems-create-paradigms), John Wentworth (2020).

If you are interested in the relationship between research agendas and the scientific maturation of AI safety, read this post together with the comments by Ruby and Alex Altair. The discussion explores how sharing research context can facilitate collaboration, and whether articulating a common set of research problems is sufficient for establishing a scientific paradigm.
</callout>

<callout title="Key takeaways" collapse="closed">
#### Text
content::
Consider how much information would be lost if we reduced the four agendas above to lists of open research questions.

We would lose much of the explanation for why these particular questions were selected, what researchers expect to learn by answering them, and how the results are supposed to fit together.

An agenda can therefore communicate considerably more than someone's current research priorities. It can expose a structure of scientific conjectures, methodological commitments and expectations about how knowledge might accumulate.

This is particularly useful in a field where researchers cannot always rely on an established paradigm to supply that structure.

It also explains why reading an unfamiliar research agenda can sometimes be quite demanding. Understanding it might require learning something about the researcher's conception of the problem, the scientific tools they consider promising, and the assumptions that connect their work to AI safety.
</callout>
