---
id: '14c4fb12-9ca5-4804-957b-211c96d5bfc4'
slug: context-accelerator-alpha-testing-follow-up-questions
title: "Follow-up Questions"
---
%% Follow-up questions test with the alpha testers (Luc, 5 Dec 2026). Five open questions copied from the week 1 (Level 2) learning outcomes of the Context Accelerator, with their rubrics, so the follow-up AI knows what each question checks. Source of each question in the comment above it. Iris post: https://discord.com/channels/1440725236843806762/1578773489798881392 %%

# Lens: Five questions with follow-ups
id:: 5eb88a38-bffb-461a-882d-f5801dc0adb5
tldr:: Five open questions from week 1 of the Context Accelerator; after an answer, an AI may ask one or two short follow-up questions.
summary_for_tutor:: Alpha test of AI follow-up questions: five open questions from week 1 of the Context Accelerator (alignment vs capability, existential risk, scaling laws, definitions of AGI, automated AI research), then one optional question asking how the follow-ups felt.
#### Text
content::
Here are five questions from week 1 of the Context Accelerator. This time we are testing something new: after you submit an answer, an AI may ask you one or two short follow-up questions about it. Answer those the same way, in your own words. "I don't know" is a fine answer, and you can skip a follow-up.

When the AI has no more questions, it shows a one-word verdict and a short note on your answer. On the next page, one optional question asks how the follow-ups felt to you.

#### Question Set
minimum-questions-answered:: 5
one-at-a-time:: true

%% Source: [[../../Context Accelerator LOs/AI alignment]] %%
##### Question: Open
id:: 6aa0edff-7bbe-4af8-8438-d976df19b137
content:: Someone argues that as AI systems become more capable, they will become safer, because they will make fewer mistakes. AI safety researchers sort AI failures into two kinds: capability failures and alignment failures. For which of the two does this reasoning hold, and for which does it not? Give an example of each, from AI systems. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: It holds for capability failures, where the system is trying to do what was intended but lacks the skill or knowledge, with an example (e.g. a model getting a maths problem wrong, a self-driving car failing to recognise an unusual obstacle, a translation error).
- 50: It doesn't hold for alignment failures, where the system pursues a goal other than the intended one (more capability can just make it better at pursuing that goal); with an example (e.g. a game agent circling to collect points, a coding agent editing tests, a chatbot telling users what they want to hear, a model hiding its abilities). The answer needn't explain why.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It holds for capability failures, like a self-driving car missing an unusual obstacle. It doesn't hold for alignment failures, like a coding agent editing tests to pass them: a more skilled agent just games them better."
followups-and-label-grading:: true

%% Source: [[../../Context Accelerator LOs/Existential risk]] %%
##### Question: Open
id:: 1bb9fa11-6577-4b6c-8005-a702e8cb6115
content:: Compare three outcomes: peace; a nuclear war that kills 99% of the world's people; and a nuclear war that kills 100%. From the standpoint of people who study existential risk, which difference is much greater: the one between the first two outcomes, or the one between the last two? And what makes it so much greater? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 30: The difference between the 99% war and the 100% war.
- 70: The reason: the 100% war ends humanity's entire future (all the generations who would otherwise have lived, and everything humanity could become or achieve), whereas after the 99% war the survivors could rebuild and that future remains possible. Accept any wording that makes the loss of the whole future, or the impossibility of recovery, the reason. Doesn't count if the reason is only the extra deaths among people alive at the time.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Between 99% and 100%: after the 99% war humanity can recover, but the 100% war destroys its whole future, all the generations that would have come."
followups-and-label-grading:: true

%% Source: [[../../Context Accelerator LOs/Scaling laws]] %%
##### Question: Open
id:: c02a9064-b7b6-4847-9712-d6874797b741
content:: A lab plans a training run with ten times the compute of its last language model, built the same way. What can scaling laws predict about the new model before it is trained, and what important thing about it can they not reliably predict? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 50: What they can predict: the model's loss (its error at predicting the next token / test loss, "how good it is at the training objective"), roughly how much lower it will be. Accept "overall performance on the training objective" or "average performance improving smoothly". Doesn't count if the answer says scaling laws can't predict anything useful.
- 50: What they can't reliably predict: which specific abilities or real-world task performance the model will have, or when a particular ability will appear. Don't require or penalise any position on whether abilities "emerge" suddenly.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They predict its loss on next-token prediction quite well, but not which specific new abilities it will have."
followups-and-label-grading:: true

%% Source: [[../../Context Accelerator LOs/AGI and superintelligence]] %%
##### Question: Open
id:: c40c5e6f-648a-4eb0-bfc6-71091c9cc9a2
content:: Two forecasters expect AI capabilities to improve at exactly the same pace, yet one says AGI will arrive around 2028 and the other says not before 2040. Explain how both could be forecasting accurately, and give one concrete pair of definitions of AGI, one for each forecaster, that could produce this gap. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: They are using different definitions of AGI (different yardsticks or thresholds), so the same path of progress crosses one forecaster's line earlier than the other's; the gap is about the word, not about the pace.
- 50: A concrete pair in which the earlier forecaster's definition is plausibly easier to meet than the later one's. Any one of, for example: matching humans across most cognitive tasks, or a low level on a graded scale, for 2028, against outperforming humans at most economically valuable work, changing the world as much as the industrial revolution, or a high level on a graded scale, for 2040; or a contractual milestone against a capability or impact definition, if the answer says why the first would come earlier. It doesn't count if the stricter definition is given the earlier date without a reason.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "They can mean different things by AGI. If the first means AI that matches people on most cognitive tasks and the second means AI that has changed the world as much as the industrial revolution, the same progress hits the first bar years before the second."
followups-and-label-grading:: true

%% Source: [[../../Context Accelerator LOs/Automated AI research]] %%
##### Question: Open
id:: 62643c2f-ab77-4c6f-a4fd-900d991f0089
content:: Suppose a lab's research is done by 10 AI copies, each doing the work of a good AI researcher. A few years later it runs 10,000 such copies, but apart from the chips that run the copies, it has no more computer chips than before. Name the specific way limited compute could keep its research from speeding up much, and give one reply that someone who expects fast automation would make. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The mechanism: research progress depends on running experiments (training runs, tests), which need compute; with fixed compute, the extra AI researchers compete for the same limited number of experiments, so progress is held back by how many experiments can be run, not by how many researchers there are.
- 50: A reply, any one of: AI researchers could use compute more efficiently (smaller or cheaper experiments, extrapolating from small runs, choosing better which experiments to run, fewer bugs and wasted runs); research labour can partly substitute for compute; algorithmic improvements make each run cheaper, freeing compute; more chips keep arriving over time. A reply that only denies compute matters, with no reason, doesn't count.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Every idea has to be tested with experiments that need compute, so with the same chips the extra AI researchers just queue for the same experiments. Optimists reply that AI researchers would use compute far more efficiently, running smaller experiments and picking better which ones to run."
followups-and-label-grading:: true

# Lens: How were the follow-ups?
id:: 6f3e1a52-9b7d-4c18-a0e4-2d85c7b9f361
tldr:: One optional question: how the follow-up questions felt.
summary_for_tutor:: Optional feedback question for the alpha testers about the AI follow-up questions they just answered.
#### Question: Open
id:: ba0eec3c-fdc7-49a8-b8a5-ca37d69dbd85
content:: Did the follow-up questions help you think, or get in the way? Was one confusing, unfair or pointless? If you remember which, say so.
optional:: true
