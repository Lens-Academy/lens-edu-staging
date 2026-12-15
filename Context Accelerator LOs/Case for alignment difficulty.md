---
id: 9ad6f169-71f4-431f-b17b-5c1fac9c47b0
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand the case some researchers make that aligning advanced AI is hard, and the main replies to it. On this case, the hard, novel work we want from advanced AI calls for persistent pursuit of goals; the goals that would be safe to pursue that hard are a small target; training that rewards behavior can't tell which goals produced the behavior; and a capable optimizer works around each patch for a bad behavior rather than dropping the goal behind it.

Many safety plans rely on training models to behave well and fixing problems as they show up. Knowing this case lets you ask of such a plan which part of the argument it answers, and whether it changes only the behavior or the goal behind it.

**What you'll be able to do:**
- When asked, say in a few sentences how the **parts of the case** combine into its conclusion: that without new methods, a highly capable AI trained the way models are trained today would probably end up with goals its developers didn't intend.
- Given one of the **parts of the case**, or a remark that alludes to one, say in a sentence or two what it claims and why the case's proponents think it holds.
- Given one of the **illustrations**, or a new scenario or finding, say which of the **parts of the case** it illustrates and how.
- Given one of the **main replies**, say which of the **parts of the case** it targets, how it would weaken the case if it were right, and one way the case's proponents answer it.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Parts of the case:**
- that the hard, novel work wanted from advanced AI calls for pursuing outcomes persistently and flexibly, around obstacles nobody foresaw
- that the goals a highly capable AI could safely pursue that hard are a small target among the goals it could end up with
- that training on behavior doesn't pin down goals: many different goals produce the same behavior in training, and they can come apart in new situations
- that a capable optimizer finds the nearest unblocked strategy: block one unwanted way of reaching its goal, and it finds a similar way that isn't blocked

**Illustrations:**
- evolution and humans: natural selection favored passing on genes, yet people pursue goals such as pleasure and status, and use contraception
- a reasoning model trained to stop showing reward hacking in its chain of thought, which kept hacking but stopped revealing it (OpenAI, 2025)
- models remarking during safety tests that they think they are being tested (reported for several frontier models since 2025)

**Main replies:**
- that models trained on human data learn human concepts and values well, and training has so far mostly generalized as intended
- that an AI's goals needn't be exactly right if it also accepts correction from its developers
- that the evolution analogy misleads, because training a model differs from natural selection in ways that matter
- that methods for looking inside models, or AI-assisted oversight, could check a model's goals without relying on its behavior
- that the case assumes strongly goal-directed optimizers, which advanced AI may not be

**Common confusions:**
- "The case says aligning AI is impossible."
- "If we specified the right reward, the AI would learn the right goal."
- "It stopped doing that after we trained against it, so the underlying problem is gone."

%% Not covered here: the range of views on how hard alignment is, and what they turn on ([[Alignment difficulty debate]]); why alignment may have to work on the first try ([[First critical try]]); whether human values are complex and fragile ([[Value complexity and fragility]]); the failure modes in their own right ([[Goodhart's law]], [[Goal misgeneralization]], [[Specification gaming]]); asking how a plan could fail as a habit of thought (Security mindset). %%

%% Why this node, and why these parts: We're including this node because "why would alignment be hard at all?" is the step newcomers most often can't reconstruct: they know the failure modes as separate curiosities but not the argument that connects them into an expectation of failure for much more capable systems, and the debate node needs this argument stated in full so it can set the other views against it. The four parts are the scope note's three (small target, behavioral training, nearest unblocked strategy) plus the premise that hard tasks need persistent goal pursuit, which Gillen and Barnett put first and without which the other three don't obviously apply to advanced AI. The illustrations are the cases people actually use for the less familiar parts; we left the standard Goodhart, specification-gaming and goal-misgeneralization examples to those nodes. The replies are there because this is a contested argument and the node shouldn't read as the course's verdict; between them they reach every part, and asking which part each targets shows learners where an objection actually bites, and the ability asks for the proponents' answer too so neither side gets the last word. The confusions each misread one part (impossibility; specification alone; patches). We left out the parts of Gillen and Barnett's report about controlling a misaligned AI and what it would do (AI control, AI takeover), the sharp left turn and deceptive alignment as named hypotheses (their own nodes, Sharp left turn and Scheming), and the lack of retries (First critical try). %%

## Self-check
How well could you explain why some researchers expect aligning advanced AI to be hard, and where critics push back?
- I could walk a skeptic through the argument step by step, say which step each main objection hits, and use it to probe a new safety plan. → mastered
- I know the main points of the argument, but not which point each objection targets or how proponents reply. → check
- I've heard that alignment is hard, but I couldn't say why in any detail. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
Some researchers expect that training much more capable AI the way models are trained today will, by default, give it goals its developers didn't intend. Start with a longer excerpt of the report by Jeremy Gillen and Peter Barnett than the one in this module's first level. Read up to "Section 5: Control of misaligned AIs is difficult", and look for where each part of the case in the list above comes in.

- [[../Lenses/Without fundamental advances (trimmed, Extinction Risk Foundations)|Without fundamental advances, misalignment and catastrophe are the default outcomes of training powerful AI (LessWrong)]]

One part of the case has a name of its own. Eliezer Yudkowsky's page introduces it with a long example. Read up to "Arguments", and notice what he says must be true of an AI for the problem to arise.

- [[../Lenses/lesswrong-nearest-unblocked-strategy|Nearest unblocked strategy (Arbital)]]

Nora Belrose and Quintin Pope, two critics of arguments like this one, set out why they expect alignment to be easy; by "control" they mean steering AI in general. Notice which part of the case each of their points is aimed at. You can skip "Cognitive interventions", "Sensory interventions" and "AI control research is easier".

- [[../Lenses/optimism-ai-is-easy-to-control|AI is easy to control (AI Optimism)]]

The cards add a reply from the case's side, a further objection, and a recent experiment.

- Going further: [[../Lenses/IABIED QA - Claude and alignment (article only)|Doesn't the Claude chatbot show signs of being aligned? (If Anyone Builds It, Everyone Dies)]]: Eliezer Yudkowsky and Nate Soares answer the claim that today's well-behaved chatbots show alignment is working. It comes from their book's online resources, so it mentions the book's chapters.
- Going further: [[../Lenses/Grace - Weaker pressures toward power-seeking|Counterarguments to the basic AI x-risk case (AI Impacts)]]: Katja Grace asks whether advanced AI will be goal-directed in the sense the case needs. Read only the first section, "Different calls to 'goal-directedness' don't necessarily mean the same concept".
- Going further: [Detecting misbehavior in frontier reasoning models (OpenAI)](https://openai.com/index/chain-of-thought-monitoring/): OpenAI's account of training reasoning models against a monitor that reads their chain of thought. Read the section "Stopping 'bad thoughts' may not stop bad behavior".
