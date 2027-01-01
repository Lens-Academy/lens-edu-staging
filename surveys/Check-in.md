---
id: 'c0cf8f04-84f3-45f3-b8ab-212eae819185'
tags:
  - wip
title: Check-in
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
  ASI: >-
    **Superintelligence (ASI)** goes far beyond TED-AI: it is far smarter than the best humans in almost every domain. ASI is to humans as humans are to chimpanzees.
---

#### Text
content::
This check-in asks how you have been, how you spend your time, and what you think will happen. There are no right or wrong answers. We want to understand what you think and feel, not what you hear others say. It takes about 7 minutes.

- Your answers never affect your progress or score.
- Lens admins can read them, to improve the course. They see your name if you are signed in, or if you sign in later in this browser.
- Your navigator can't read them, unless they are also an admin.
- They are never used to select people for programmes or jobs.

#### Text
content::
We will first ask you how you have been in general.

#### Text
content::
**Over the last 2 weeks, how often have you been bothered by the following problems?**

#### Question: Choice
key:: phq4_nervous
content:: Feeling nervous, anxious or on edge
fold:: true
options::
- Not at all
- Several days
- More than half the days
- Nearly every day

#### Question: Choice
key:: phq4_worry
content:: Not being able to stop or control worrying
fold:: true
options::
- Not at all
- Several days
- More than half the days
- Nearly every day

#### Question: Choice
key:: phq4_interest
content:: Little interest or pleasure in doing things
fold:: true
options::
- Not at all
- Several days
- More than half the days
- Nearly every day

#### Question: Choice
key:: phq4_down
content:: Feeling down, depressed, or hopeless
fold:: true
options::
- Not at all
- Several days
- More than half the days
- Nearly every day


#### Page

#### Text
content::
The rest of this check-in is about AI risks.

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

#### Question: Choice
key:: feel_sad
content:: Sad
fold:: true
options::
- Not at all
- Several days
- More than half the days
- Nearly every day

#### Question: Choice
key:: feel_motivated
content:: Motivated to do something about it
fold:: true
options::
- Not at all
- Several days
- More than half the days
- Nearly every day

#### Question: Choice
key:: feel_angry
content:: Angry
fold:: true
options::
- Not at all
- Several days
- More than half the days
- Nearly every day

#### Question: Choice
key:: feel_interested
content:: Interested
fold:: true
options::
- Not at all
- Several days
- More than half the days
- Nearly every day

#### Question: Choice
key:: feel_powerless
content:: Powerless
fold:: true
options::
- Not at all
- Several days
- More than half the days
- Nearly every day

#### Question: Choice
key:: feel_grief
content:: Grief
fold:: true
options::
- Not at all
- Several days
- More than half the days
- Nearly every day

#### Question: Choice
key:: feel_guilty
content:: Guilty about not doing more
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
key:: risks_worry
content:: I could not stop or control worrying about AI risks.
fold:: true
options::
- Not at all
- Several days
- More than half the days
- Nearly every day

#### Question: Choice
key:: risks_hurt_sleep
content:: My concerns about AI risks made it difficult for me to sleep.
fold:: true
options::
- Not at all
- Several days
- More than half the days
- Nearly every day

#### Question: Choice
key:: risks_hurt_fun
content:: My concerns about AI risks made it hard for me to have fun with my family or friends.
fold:: true
options::
- Not at all
- Several days
- More than half the days
- Nearly every day

#### Question: Choice
key:: risks_hurt_work
content:: My concerns about AI risks interfered with my ability to get work or study done.
fold:: true
options::
- Not at all
- Several days
- More than half the days
- Nearly every day


#### Page

#### Question: Choice
key:: field_matters
content:: How much do you think the efforts of the AI Safety field will matter for how things turn out with AI?
fold:: true
options::
- Not at all
- A little
- A moderate amount
- A lot
- A great deal

#### Question: Choice
key:: confident_contribute
content:: How confident do you feel that you can find a way to contribute to reducing AI risks?
fold:: true
options::
- Not at all confident
- Slightly confident
- Moderately confident
- Very confident
- Completely confident

#### Text
content::
**How true is this for you?**

#### Question: Choice
key:: purpose_search
content:: I am looking for a sense of purpose in AI Safety.
fold:: true
options::
- Not at all true
- A little true
- Moderately true
- Mostly true
- Completely true

#### Question: Choice
key:: purpose_presence
content:: Spending time on AI Safety gives me a sense of purpose.
fold:: true
options::
- Not at all true
- A little true
- Moderately true
- Mostly true
- Completely true

#### Text
content::
We will now ask you about your time.

#### Question: FillBlank
key:: hours_ai_safety
content::
In the last 7 days, approximately how many hours did you spend on AI Safety in total?
{{number min 0 max 100 step 0.5}} hours

#### Question: FillBlank
key:: hours_lens
content::
Of those, approximately how many hours were on Lens Academy?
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

#### Question: Choice
key:: top_risks
content:: Which risks from AI do you personally care about the most?
ranked:: boxes
description:: Drag up to 3 into the boxes, the one you care about most at 1. Or tap a risk to add it.
max:: 3
shuffle:: true
options::
- Human extinction from AI takeover
- Power concentration / authoritarianism
- AI-enabled bioterrorism
- Effects on how people think, relate and live together
- Unfairness: who gains from AI and who is left behind
- Job loss
- Misinformation and deepfakes
- Scams and manipulation
- freeform:: Something else
- aside:: None of these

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

#### Page

#### Text
content::
The next question asks about timelines and uses the following two terms:

#### Text
content::
**Without a coordinated slowdown, how likely do you think it is that TED-AI is built by the end of 2027, 2030, and 2040?**

#### Question: Choice
key:: top_expert_no_slowdown_by_end_2027
content:: By the end of 2027
fold:: true
options::
- Almost impossible (under 1%)
- Very unlikely (1–10%)
- Unlikely (10–33%)
- About as likely as not (33–66%)
- Likely (66–90%)
- Very likely (90–99%)
- Almost certain (over 99%)

#### Question: Choice
key:: top_expert_no_slowdown_by_end_2030
content:: By the end of 2030
fold:: true
options::
- Almost impossible (under 1%)
- Very unlikely (1–10%)
- Unlikely (10–33%)
- About as likely as not (33–66%)
- Likely (66–90%)
- Very likely (90–99%)
- Almost certain (over 99%)

#### Question: Choice
key:: top_expert_no_slowdown_by_end_2040
content:: By the end of 2040
fold:: true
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
The next question uses one more term:

#### Question: Choice
key:: superintelligence_10y_no_slowdown
content:: If TED-AI is built, how likely do you think it is that ASI follows within 10 years (without a coordinated slowdown)?
options::
- Almost impossible (under 1%)
- Very unlikely (1–10%)
- Unlikely (10–33%)
- About as likely as not (33–66%)
- Likely (66–90%)
- Very likely (90–99%)
- Almost certain (over 99%)

#### Question: Choice
key:: slowdown
content:: How likely do you think it is that a coordinated slowdown happens before we reach TED-AI?
options::
- Almost impossible (under 1%)
- Very unlikely (1–10%)
- Unlikely (10–33%)
- About as likely as not (33–66%)
- Likely (66–90%)
- Very likely (90–99%)
- Almost certain (over 99%)

#### Page

#### Text
content::
The next questions are about the chance of an existential catastrophe.

#### Question: Choice
key:: catastrophe_no_slowdown_by_end_2040
content:: If there is no coordinated slowdown, how likely do you think it is that AI causes an existential catastrophe by the end of 2040?
fold:: Catastrophe without a slowdown
options::
- Almost impossible (under 1%)
- Very unlikely (1–10%)
- Unlikely (10–33%)
- About as likely as not (33–66%)
- Likely (66–90%)
- Very likely (90–99%)
- Almost certain (over 99%)

#### Question: Choice
key:: slowdown_in_time
content:: How likely do you think it is that a coordinated slowdown happens in time and in a way that meaningfully reduces risks?
fold:: A coordinated slowdown
key:: catastrophe_with_slowdown_in_time_by_end_2040
content:: If such a slowdown happens, how likely do you think it is that AI causes an existential catastrophe by the end of 2040?
fold:: Catastrophe with the slowdown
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
In the next questions, we will ask you for your all-things-considered view. With this, we mean your overall estimate, taking into account all the ways you think things could go, with or without a coordinated slowdown.

#### Question: Choice
key:: cause_takeover_by_end_2040
content:: All things considered, how likely do you think it is that **AI takeover** causes an existential catastrophe by the end of 2040, if nothing else causes one first?
fold:: AI takeover
options::
- Almost impossible (under 1%)
- Very unlikely (1–10%)
- Unlikely (10–33%)
- About as likely as not (33–66%)
- Likely (66–90%)
- Very likely (90–99%)
- Almost certain (over 99%)

#### Question: Choice
key:: cause_bioterrorism_by_end_2040
content:: All things considered, how likely do you think it is that **AI-enabled bioterrorism** causes an existential catastrophe by the end of 2040, if nothing else causes one first?
fold:: AI-enabled bioterrorism
options::
- Almost impossible (under 1%)
- Very unlikely (1–10%)
- Unlikely (10–33%)
- About as likely as not (33–66%)
- Likely (66–90%)
- Very likely (90–99%)
- Almost certain (over 99%)

#### Question: Choice
key:: cause_power_by_end_2040
content:: All things considered, how likely do you think it is that **power concentration / authoritarianism** causes an existential catastrophe by the end of 2040, if nothing else causes one first?
fold:: Power concentration / authoritarianism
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
