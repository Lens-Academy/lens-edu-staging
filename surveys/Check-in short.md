---
id: 'd7126921-5bf4-4568-be8f-b35e943a5ab4'
tags:
  - wip
title: Short check-in
prefer-not-to-say: true
closing-note: |
  If you're having a hard time, you don't have to deal with it alone. Talk to someone you trust or to your doctor. If you're thinking about harming yourself, contact your local emergency number or find a helpline at [findahelpline.com](https://findahelpline.com).

  We don't reliably read individual answers, so please don't use this check-in to ask for help.
definitions:
  existential catastrophe: >-
    By an **existential catastrophe** we mean human extinction, or similarly permanent and severe disempowerment of the human species.
  TED-AI: >-
    **Top-expert-dominating AI (TED-AI)** means AI that is better than the best human experts at nearly all work that can be done on a computer, and cheaper. For example, it could replace the best software engineers, run a company like Google or Apple better than its human CEO, and make discoveries worthy of a Nobel Prize.
  coordinated slowdown: >-
    A **coordinated slowdown** means that the leading AI companies and governments together slow down or pause the development of the most advanced AI, stick to it, and start in time to cause a meaningful reduction in risks, such as before the creation of a superhuman AI researcher (SAR) or TED-AI. One company slowing down or pausing on its own does not count.
---

#### Text
content::
This check-in asks how you have been, how you spend your time, and what you think will happen. There are no right or wrong answers. We want to understand what you think and feel, not what you hear others say. It takes about 2 minutes.

- Your answers never affect your progress or score.
- Lens admins can read them, to improve the course. They see your name if you are signed in, or if you sign in later in this browser.
- Your navigator can't read them, unless they are also an admin.
- They are never used to select people for programmes or jobs.

#### Text
content::
**Over the last 2 weeks, how often have you felt each of these about AI risks?**

#### Question: Choice
key:: feel_anxious
content:: Anxious
fold:: true
options::
- Not at all
- Several days
- More than half the days
- Nearly every day

#### Question: Choice
key:: feel_hopeful
content:: Hopeful
fold:: true
options::
- Not at all
- Several days
- More than half the days
- Nearly every day

#### Text
content::
**Over the last 2 weeks, how often has each of these been true for you?**

#### Question: Choice
key:: risks_hurt_work
content:: My concerns about AI risks interfered with my ability to get work or study done.
options::
- Not at all
- Several days
- More than half the days
- Nearly every day

#### Page

#### Question: Choice
key:: confident_contribute
content:: How confident do you feel that you can find a way to contribute to reducing AI risks?
options::
- Not at all confident
- Slightly confident
- Moderately confident
- Very confident
- Completely confident

#### Question: FillBlank
key:: hours_ai_safety
content::
In the last 7 days, approximately how many hours did you spend on AI Safety in total?
{{number min 0 max 100 step 0.5}} hours

#### Question: Open
key:: comment_feelings
optional:: true
max-chars:: 4000
description:: (optional)
content:: Anything else you'd like to share about how you have been or how you spend your time?

#### Page

#### Text
content::
We will now ask you what you think about AI. There are no right or wrong answers. We want to understand what you think and feel, not what you hear others say.

#### Text
content::
The next question uses this term:

#### Question: Choice
key:: concern_catastrophe
content:: How concerned are you about AI causing an existential catastrophe?
options::
- Not at all
- Slightly
- Moderately
- Very
- Extremely

#### Text
content::
The next question asks about timelines and uses the following two terms:

#### Question: Choice
key:: top_expert_no_slowdown_by_end_2030
content:: Without a coordinated slowdown, how likely do you think it is that TED-AI is built by the end of 2030?
options::
- Almost impossible (under 1%)
- Very unlikely (1–10%)
- Unlikely (10–33%)
- About as likely as not (33–66%)
- Likely (66–90%)
- Very likely (90–99%)
- Almost certain (over 99%)

#### Text
content::
The next question is about the chance of an existential catastrophe.

#### Question: Choice
key:: catastrophe_no_slowdown_by_end_2040
content:: If there is no coordinated slowdown, how likely do you think it is that AI causes an existential catastrophe by the end of 2040?
options::
- Almost impossible (under 1%)
- Very unlikely (1–10%)
- Unlikely (10–33%)
- About as likely as not (33–66%)
- Likely (66–90%)
- Very likely (90–99%)
- Almost certain (over 99%)

#### Question: Open
key:: comment_beliefs
optional:: true
max-chars:: 4000
description:: (optional)
content:: Anything else you'd like to share about what you think will happen with AI?
