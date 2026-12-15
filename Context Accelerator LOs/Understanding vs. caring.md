---
id: b19d7e12-61c6-4d30-abec-441698688491
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand why an AI could know exactly what people want and still not be motivated to do it. What a system knows and what it is trying to achieve are separate, so its grasp of human values doesn't settle which values it acts on. Know the main arguments some people make that understanding would bring caring with it, such as that a model trained on human writing takes on human values, or that a superintelligence would work out what is right and do it, and the replies to them.

Today's chatbots talk about ethics fluently, and it's natural to take that as reassurance. Keeping knowledge and motivation apart helps you judge what that fluency does and doesn't show, and see where disagreements about the values of AI systems really lie.

**What you'll be able to do:**
- When asked, explain in two or three sentences why an AI could understand what people want without being motivated to act on it, using the difference between what a system knows and what it is trying to achieve.
- Given one of the **analogies**, say in a sentence or two what it shows about understanding and motivation, and one way it may fit AI less well.
- Given one of the **arguments that understanding brings caring**, or a remark that makes it, say in a sentence or two what it claims, in terms its holders would accept, and the main replies from people who think the two can come apart.
- When asked, say in a sentence or two why some researchers think a model's grasp of human values makes alignment easier, and what would still have to be true for the model to act on that grasp. For example, training would have to tie what the model aims at to its picture of human values, not just to behaviour that looks right.
- Given a description of something an AI system said or did, say whether it is evidence about what the system understands, about what it is motivated to do, or both, and why. For example, a model that notes in its reasoning that a shortcut isn't what the user asked for, and takes it anyway, shows that it understood the request.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Analogies:**
- humans understanding that evolution shaped them to pass on their genes, yet using contraception
- a con artist who understands what his victims want and uses it against them
- an actor who plays a kind character convincingly without being kind
- ethics professors, who in studies behave no better than other professors

**Arguments that understanding brings caring:**
- that an AI smart enough to understand what its designers meant would do that, rather than follow its instructions literally
- that a model trained on vast amounts of human writing takes on human values along with human knowledge
- that a superintelligence would work out what is morally right and, knowing it, would do it

**Common confusions:**
- "The worry is that AI won't be smart enough to understand what we want."
- "It discusses our ethics thoughtfully, so it must share our values."
- "Understanding doesn't guarantee caring, so an AI that understands us won't care about us."

%% Not covered here: how intelligence and final goals can vary independently ([[Orthogonality thesis]]); whether human values are complex and fragile, and whether current models' grasp of them answers that worry ([[Value complexity and fragility]]); how training selects the character a model plays ([[Personas and simulators]]). %%

%% Why this node, and why these parts: "It understands us, so it will be nice" is one of the most common reasons people give for not worrying about misalignment, and with chatbots that discuss ethics well it has become more persuasive, so learners need to separate knowledge from motivation and to state both sides fairly. The core ability is the distinction itself; the analogies make it concrete, each from a different angle (a designer's aim understood but not adopted, understanding used against people, good-looking behaviour without the values, explicit moral knowledge that doesn't change behaviour), and the "fit AI less well" part keeps them from being taken as proof. The three arguments are the classic "do what I mean" version, the LLM-era version and the moral-realist version the scope note asks for, each to be stated in its holders' terms with the replies, not judged. We added the ability on why understanding could still help (the point Barnett and others make, that a model which already represents human values gives training something to aim at), so the node doesn't read as "understanding is irrelevant", and the evidence-sorting ability because most real disputes here are about what an observed behaviour shows. The third confusion guards against overreading the point. We left out whether moral knowledge necessarily motivates (internalism vs. externalism): it's unsettled philosophy and can't be tested fairly, so the moral-realist argument is taught only as a position with replies. Also left out: capability vs. goal content (Orthogonality thesis), the complexity and fragility of value (Level 3), how post-training selects a persona (Personas and simulators), and evidence about current models' values (Aligned behavior so far, Module 4). %%

## Self-check
How well could you explain why an AI might understand what people want without being motivated by it, and set out the arguments on the other side?
- I could explain it to a skeptic, give the strongest arguments that understanding brings caring with the replies, and say what evidence would bear on them. → mastered
- I could explain the basic distinction, but I couldn't fairly set out the arguments on the other side. → check
- I've heard "it knows but doesn't care", but I couldn't explain the reasoning behind it. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
Could an AI know exactly what we want and still not try to do it? Rob Bensinger's 2013 post is the classic case that it could, written in reply to the view that a smart enough AI would do what its designers meant. It predates today's chatbots, so it speaks of programming a "seed AI". Read up to the heading "Not all small targets are alike", skimming the numbered list.

- [The genie knows, but doesn't care (LessWrong)](https://www.lesswrong.com/posts/NyFuuKQ8uCEDtd2du/the-genie-knows-but-doesn-t-care)

Matthew Barnett, writing about GPT-4 in 2023, puts the view that a model's grasp of human values makes part of alignment easier. Read up to the footnotes, and notice which part of the problem he means.

- [Evaluating the historical value misspecification argument (LessWrong)](https://www.lesswrong.com/posts/i5kijcjFJD6bn7dwq/evaluating-the-historical-value-misspecification-argument)

Another argument is that a superintelligence would work out what is morally right and act on it. If it's new to you, read philosopher Leonard Dung's short summary of his paper, which sets out the argument and his reply.

- Optional: [Is Superintelligence Necessarily Moral? (New Work in Philosophy)](https://newworkinphilosophy.substack.com/p/leonard-dung-ruhr-university-bochum)

If you'd like to see the question asked of a current model, read METR's section "Do models know they're reward hacking?", and stop at "What does this say about our ability to align AIs?".

- Optional: [[../Lenses/metr-recent-frontier-models-are-reward-hacking|Recent Frontier Models Are Reward Hacking (METR)]]

The cards below add a short reply to the argument from training on human writing, and the studies behind one of the analogies above.

- Going further: [[../Lenses/IABIED - QA - Human Data Means Human Concepts|If AIs are trained on human data, will they care about human concepts? (IABIED)]]: a two-minute answer from Yudkowsky and Soares, the authors of *If Anyone Builds It, Everyone Dies*, to the argument from training on human writing.
- Going further: [How often do ethics professors call their mothers? (Aeon)](https://aeon.co/essays/how-often-do-ethics-professors-call-their-mothers): Eric Schwitzgebel on his studies comparing ethicists' behaviour with other professors'. Read the first third, up to where he asks whether we should expect ethicists to behave especially well.
