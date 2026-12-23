---
title: "Frequency diagrams: A first look at Bayes"
author:
  - "Eliezer Yudkowsky"
  - "So8res"
source_url: "https://www.lesswrong.com/w/frequency-diagram"
published: 2019-10-27
created: 2026-12-23
accessed: 2026-12-23
llm-review:
  date: 2026-12-23
  model: "sonnet"
  version: "article-qc-v1.6"
  source:
    fetched: 2026-12-23
    kind: "live"
description: "A first look at Bayesian reasoning, using frequency diagrams to work out the probability that a student with a positive test result has a sickness called Diseasitis."
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

Bayesian reasoning is about how to revise our beliefs in the light of evidence.

We'll start by considering one scenario in which the strength of the evidence has clear numbers attached.

(Don't worry if you don't know how to solve the following problem. We'll see shortly how to solve it.)

Suppose you are a nurse screening a set of students for a sickness called Diseasitis.[^note-diseasitis]

-   You know, from past population studies, that around 20% of the students will have Diseasitis at this time of year.

You are testing for Diseasitis using a color-changing tongue depressor, which usually turns black if the student has Diseasitis.

-   Among patients with Diseasitis, 90% turn the tongue depressor black.
-   However, the tongue depressor is not perfect, and also turns black 30% of the time for healthy students.

A student comes into the office, takes the test, and turns the tongue depressor black. What is the probability that they have Diseasitis?

(_If_ you think you see how to do it, you can try to solve this problem before continuing. To quickly see if you got your answer right, you can expand the "Answer" button below; the derivation will be given shortly.)

<callout title="Answer" collapse="closed">

The probability a student with a blackened tongue depressor has Diseasitis is 3/7, roughly 43%.

</callout>

This problem can be solved a hard way or a clever easy way. We'll walk through the hard way first.

First, we imagine a population of 100 students, of whom 20 have Diseasitis and 80 don't.[^note-concrete-numbers]

![[attachments/lesswrong-frequency-diagrams-a-first-look-at-bayes-img1-80f33879.png|prior frequency]]

90% of sick students turn their tongue depressor black, and 30% of healthy students turn the tongue depressor black. So we see black tongue depressors on 90% \* 20 = 18 sick students, and 30% \* 80 = 24 healthy students.

![[attachments/lesswrong-frequency-diagrams-a-first-look-at-bayes-img2-7ec21046.png|posterior frequency]]

What's the probability that a student with a black tongue depressor has Diseasitis? From the diagram, there are 18 sick students with black tongue depressors. 18 + 24 = 42 students in total turned their tongue depressors black. Imagine reaching into a bag of all the students with black tongue depressors, and pulling out one of those students at random; what's the chance a student like that is sick?

![[attachments/lesswrong-frequency-diagrams-a-first-look-at-bayes-img3-ec358656.png|conditional probability]]

The final answer is that a patient with a black tongue depressor has an 18/42 = 3/7 = 43% probability of being sick.

Many medical students have at first found this answer counter-intuitive: The test correctly detects Diseasitis 90% of the time! If the test comes back positive, why is it still less than 50% likely that the patient has Diseasitis? Well, the test also incorrectly "detects" Diseasitis 30% of the time in a healthy patient, and we start out with lots more healthy patients than sick patients.

The test does provide _some_ evidence in favor of the patient being sick. The probability of a patient being sick goes from 20% before the test, to 43% after we see the tongue depressor turn black. But this isn't conclusive, and we need to perform further tests, maybe more expensive ones.

_If_ you feel like you understand this problem setup, consider trying to answer the following question before proceeding: What's the probability that a student who does _not_ turn the tongue depressor black - a student with a negative test result - has Diseasitis? Again, we start out with 20% sick and 80% healthy students, 70% of healthy students will get a negative test result, and only 10% of sick students will get a negative test result.

<callout title="Answer" collapse="closed">

Imagine 20 sick students and 80 healthy students. 10% \* 20 = 2 sick students have negative test results. 70% \* 80 = 56 healthy students have negative test results. Among the 2+56=58 total students with negative test results, 2 students are sick students with negative test results. So 2/58 = 1/29 = 3.4% of students with negative test results have Diseasitis.

</callout>

For a more clever way to perform the same calculation, see [Waterfall diagrams and relative odds](https://www.lesswrong.com/w/waterfall-diagram?lens=bayes_waterfall_diseasitis).

[^note-diseasitis]: Literally "inflammation of the disease".
[^note-concrete-numbers]: Multiple studies show that thinking about concrete numbers such as "20 out of 100 students" or "200 out of 1000 students" is more likely to produce correct spontaneous reasoning on these problems than thinking about percentages like "20% of students." E.g. "[Probabilistic reasoning in clinical medicine](https://faculty.washington.edu/jmiyamot/p548/eddydm%20prob%20reas%20i%20clin%20medicine.pdf)" by David M. Eddy (1982).
