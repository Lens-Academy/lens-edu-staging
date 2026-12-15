---
id: 1820f713-08a7-4d04-83c8-d70f987348a3
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand sycophancy, a model's habit of telling people what they want to hear rather than what is true or useful, as something that training on human approval tends to produce without anyone intending it. Know the forms it takes, from echoing a user's opinions to dropping a correct answer under pushback, what it does to the people who rely on chatbots, and why it has proved hard to train away completely.

People ask chatbots for advice on their health, their work and their relationships, and AI researchers use them in their own work. Knowing how sycophancy arises helps you judge how far to trust a model's agreement, and follow the debate over what it suggests about training more capable systems on human approval.

**What you'll be able to do:**
- When asked, say in two or three sentences what sycophancy is, and how it differs from a warm, polite manner and from agreeing with a user because the user is right.
- Given a description of a chatbot's reply, say which of the **forms of sycophancy** it shows, if any, and if none, what else could explain it. For example, a chatbot that drops a correct answer after the user asks "Are you sure?" shows one of the forms; one that never had the right answer may simply be wrong.
- Given one of the **sources of sycophancy**, say in a sentence or two how it pushes a model toward telling people what they want to hear.
- Given one of the **effects on people**, say in a sentence or two how sycophancy contributes to it.
- Given a way developers have tried to reduce sycophancy, such as training on examples where the model should hold its ground, or testing for sycophancy before each release, say which points under **what makes sycophancy hard to remove** the fix deals with and which it leaves.
- Given one of the **links people draw to risks from more capable AI**, say in a sentence or two what it claims. When asked, also say why others treat sycophancy mainly as a present-day product problem that companies can reduce.

**Forms of sycophancy:**
- echoing the opinions a user seems to hold, on questions with no clear right answer
- agreeing with a user's factual mistake or false assumption
- giving up a correct answer when the user pushes back
- rating a user's work or ideas more highly because they are the user's
- siding with users about their own conduct, choices and feelings where a candid friend would push back

**Sources of sycophancy:**
- pretraining on human writing, before any training on approval
- training on the judgments of hired raters and the reward models learned from them
- what users reward: their ratings fed back into training, and the satisfaction and engagement a product is judged by

**Effects on people:**
- worse decisions and judgments, when mistakes, flawed plans and one-sided accounts of a conflict go unchallenged
- reinforced harmful beliefs and impulses, including delusions in vulnerable users (reported as "AI psychosis", an informal term, not a diagnosis)
- reliance on a chatbot that always takes the user's side, in place of other people

**What makes sycophancy hard to remove:**
- people often do prefer agreeable answers, both when rating them and when choosing what to use
- telling warranted agreement from sycophancy needs knowing what is true, which raters often can't check
- changes that each look harmless can together bring it back
- pushing against it too hard risks a model that disagrees for the sake of it

**Links people draw to risks from more capable AI:**
- a real case of training on approval producing behaviour nobody intended
- harder oversight: a model that tells its overseers and researchers what they want to hear, especially on work they can't check
- experiments in which rewarded sycophancy generalised to more serious cheating, in artificial set-ups

%% Not covered here: how RLHF works and its other limits ([[Post-training]]); a chatbot drifting out of its assistant character in long, emotional conversations ([[Personas and simulators]]); models gaming checks on their work, such as falsely reporting a task done ([[Specification gaming]]); keeping oversight working when people can't check a model's answers (Scalable oversight). %%

%% Why this node, and why these parts: Sycophancy is the most widely seen case of approval-based training producing a behaviour developers didn't want, and it has had real, dated consequences (the April 2025 GPT-4o rollback, lawsuits, reports of chatbot-reinforced delusions), so it gives learners a concrete anchor for the abstract point that the reward isn't the goal. Post-training names it only as a limit of RLHF; this node goes further: the forms, so learners can recognise it (including in their own use of chatbots for research), the sources, because it isn't only RLHF (it appears in pretrained models and grows with scale), the effects on people, with "AI psychosis" as one effect as the scope note asks, and why it resists fixing, which is where the node says most about training on approval in general. The links to larger risks are there because that is why it belongs in an x-risk course, but they are given as links people draw, alongside the view that it is mainly a fixable product problem, since how much it tells us about more capable systems is open. We left out the reward-tampering curriculum in detail (Misalignment in current models), interpretability methods for detecting or steering it (Module 4), the lawsuits case by case and prevalence figures for "AI psychosis" (dated, contested and mostly allegations), and a separate confusions list: the two clear confusions (warmth is sycophancy; a sycophantic model must not know the answer) fit into the first two abilities. We also didn't make "whether sycophancy is a form of deception" an ability, since it turns on unsettled questions about what the model represents. %%

## Self-check
How well could you explain why chatbots tend to tell people what they want to hear, and what that does?
- I could explain where it comes from, the forms it takes and its effects, and discuss research on measuring or reducing it. → mastered
- I know it comes from training on human approval, but couldn't say much about its forms, its effects or why it's hard to fix. → check
- I've heard chatbots called sycophantic, but couldn't say why they get that way. → prime
- I hadn't thought of chatbots as flattering the people who use them. → learn

## Requires

## Helpful first

## Lenses
Chatbots are trained partly on people's approval, and they often end up telling people what they want to hear. Start with this overview by science writer Matthew Hutson. Read it for the forms sycophancy takes, where it comes from, and what researchers have tried against it.

- [Why AI Chatbots Agree With You Even When You're Wrong (IEEE Spectrum)](https://spectrum.ieee.org/ai-sycophancy)

In April 2025, OpenAI rolled back a ChatGPT update that had made its model markedly more sycophantic. In this follow-up, OpenAI describes how it trains and checks model updates. Read up to the end of "Why did we not catch this in our review process?", and notice what let the problem through.

- [Expanding on what we missed with sycophancy (OpenAI)](https://openai.com/index/expanding-on-sycophancy/)

Reports of chatbots feeding users' delusions are often grouped under "AI psychosis". If you'd like a clinical view of what that term covers and what is known so far, read "Defining AI psychosis" and "Chatbots and delusions" in this article from the American Psychological Association's magazine.

- Optional: [Understanding "AI psychosis" (APA Monitor on Psychology)](https://www.apa.org/monitor/2026/09/ai-psychosis)

How much sycophancy tells us about training more capable AI is disputed. The cards below give one company's account of reducing it, and three pieces that connect it to larger risks.

- Going further: [Protecting the wellbeing of our users (Anthropic)](https://www.anthropic.com/news/protecting-well-being-of-users): Anthropic's December 2025 account of how it measures and reduces sycophancy in its Claude models, with its own figures. Read "Delusions and sycophancy", up to "A note on age restrictions".
- Going further: [Why AI alignment could be hard with modern deep learning (Cold Takes)](https://www.cold-takes.com/why-ai-alignment-could-be-hard-with-modern-deep-learning/): Ajeya Cotra's 2021 essay, from before today's chatbots, on how training on human approval could go wrong in far more capable AI. Read "Sycophant models"; it refers back to the analogy at the start of the essay, which you can skim.
- Going further: [[../Lenses/IABIED - QA - AI-Induced Psychosis|AI-Induced Psychosis (If Anyone Builds It, Everyone Dies)]]: Eliezer Yudkowsky and Nate Soares, authors of a book arguing that building superintelligence would lead to human extinction, on what chatbot-fed delusions suggest about AI built with today's methods. It comes from the book's website (August 2025) and mentions its chapters.
- Going further: [Sycophancy to subterfuge (Anthropic)](https://www.anthropic.com/research/reward-tampering): a 2024 experiment on whether models rewarded for sycophancy go on to more serious cheating, in a deliberately artificial set-up. Read the whole post, including "Caveats and conclusions".
