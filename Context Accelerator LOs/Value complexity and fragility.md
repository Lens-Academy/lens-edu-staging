---
id: ae88b653-e2b4-42ae-9fe8-1b437afe6723
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand two claims about human values that shape how some researchers see the alignment problem: that what people value is complex, with many parts that no short rule captures, and, separately, that it is fragile, so a future shaped by a powerful AI whose goals lose or distort even one of those parts could lose most of what matters. Know the main challenges, including that today's models seem to grasp human values well, and the replies.

Many hopes for safe AI rest on giving it good enough goals, whether by telling it what we want or by relying on what models learn from human writing. These claims help you ask how close to our values an AI's goals would need to be, and whether a given approach could get them that close.

**What you'll be able to do:**
- When asked, state the complexity thesis and the fragility thesis, each in a sentence or two, and say how they differ. For example, values could have very many parts and yet be served well by goals that get most of them roughly right.
- Given one of the **illustrations**, or a new proposal for a simple goal to give a powerful AI, say which of the two theses it bears on and what goes wrong in it.
- When asked, say in two or three sentences why proponents think fragility matters most when a very capable system pushes hard on its goals, and how this connects to Goodhart's law.
- Given one of the **challenges to the theses**, or a remark that makes it, say in a sentence or two what it claims, in terms its holders would accept, and whether it targets the complexity thesis, the fragility thesis, or how much getting values right matters at all.
- Given one of the **replies from the theses' proponents**, say which challenge it answers and how, and one way someone who holds that challenge might respond. For example, to the reply that understanding isn't caring, people who point to models' grasp of values can respond that they never claimed models care, only that values no longer have to be written down by hand.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Illustrations:**
- an "outcome pump" that grants a wish to get someone's mother out of a burning building by blowing the building up
- an AI rewarded for making people happy, which learns to recognise smiling faces and fills the world with tiny smiley faces
- a future that keeps everything people value except boredom, and so replays one best experience forever

**Challenges to the theses:**
- that language models trained on human data already represent human values well, so values no longer need to be specified by hand
- that machine learning captures complex things, such as what faces look like, closely enough, so learned values would be roughly right, and roughly right values needn't be catastrophic
- that an AI's goals needn't match our values closely if it accepts correction, since we could then help it fix its mistakes

**Replies from the theses' proponents:**
- that a model representing human values isn't thereby motivated by them: training still has to make what the model aims at match that picture
- that what a model learns from ordinary cases can fail under hard optimization, as the image a face detector rates most face-like isn't a face
- that accepting correction is itself something training has to get right, and that it pulls against what a capable goal-directed AI would otherwise pursue

**Common confusions:**
- "The complexity of value means people's values differ too much to agree on."
- "The fragility of value means human values are easily changed or corrupted."
- "The complexity of value means an AI could never learn what humans value."

%% Not covered here: why grasping what people want needn't mean being motivated by it ([[Understanding vs. caring]]); why optimizing hard on a proxy widens its gap from the goal ([[Goodhart's law]]); what it takes for an AI to accept correction ([[Corrigibility]]); whose values an AI should serve, and proposals such as coherent extrapolated volition ([[Alignment to whom]]). %%

%% Why this node, and why these parts: "Just tell it to do what's good for us" and "models already know our values" are two of the commonest reasons people give for thinking alignment is easy, and the complexity and fragility theses are the classic answer to the first and the background to the debate about the second. The scope note asks for the two theses as distinct claims, so the first ability asks how they differ, and the example in it (many parts, but roughly right is enough) is the position Grace takes, which is also why the distinction matters. The illustrations are the three standard thought experiments, two for complexity (a wish taken literally; a learned stand-in for happiness) and one for fragility (losing a single part); they are what people cite when they allude to the theses. The Goodhart ability ties fragility to optimization strength, since without that link fragility sounds like a claim that any error is fatal. The challenges are the LLM-era one the scope note asks for (Barnett), the deep-learning-era claim that value isn't fragile (Grace, with the faces example), and the corrigibility route around both (Christiano), because the Alignment difficulty debate leaves "how close to exactly right must goals be" to this node; each gets the matching reply, and the reply ability asks for the challengers' answer too, so neither side has the last word. The scope note's "understanding isn't caring" is the first reply, applied here rather than retaught (Understanding vs. caring owns the distinction). The confusions are definitional misreadings that both sides would call mistakes; the third is one proponents themselves reject. We left out: the historical dispute over what the original MIRI argument claimed (interpretive, hard to test fairly); value learning by observation and assistance games (Russell), which sit between the first and third challenges; coherent extrapolated volition and whose values count (Alignment to whom); disagreement between people's values and moral uncertainty; formal measures of complexity; and evidence on how today's models behave (Aligned behavior so far, Module 4). %%

## Self-check
How well could you explain why some researchers think human values are complex and fragile, and how others challenge that?
- I could explain both claims and how they differ, give the main challenges and replies, and apply them to any proposed goal for AI. → mastered
- I know roughly what the two claims say, but I couldn't set out the challenges to them or the replies. → check
- I've heard that human values are "complex and fragile", but I couldn't explain what that means. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
How close to our values would an AI's goals need to be? Start with Eliezer Yudkowsky's parable of a wish-granting machine, for the first claim, about complexity. Read the note at the top too: he added it in 2024, and it bears on the challenges below.

- [[../Lenses/yudkowsky-the-hidden-complexity-of-wishes|The Hidden Complexity of Wishes (Eliezer Yudkowsky)]]

In a later, shorter post, Yudkowsky makes the second claim, about fragility, with three imagined futures.

- [Value is Fragile (Eliezer Yudkowsky, LessWrong)](https://www.lesswrong.com/posts/GNnHHmm8EzePmKzPk/value-is-fragile)

Katja Grace of AI Impacts asks whether these claims hold for AI trained by machine learning. Read three sections, from "Small differences in utility functions may not be catastrophic" to the end of "Maybe value isn't fragile".

- [Counterarguments to the basic AI x-risk case (Katja Grace, AI Impacts)](https://aiimpacts.org/counterarguments-to-the-basic-ai-x-risk-case/)

Erik Jenner and Johannes Treutlein answered Grace section by section. Read their replies to the same three sections, and stop at "Short-term goals".

- [Response to Katja Grace's AI x-risk counterarguments (Jenner and Treutlein, AI Alignment Forum)](https://www.alignmentforum.org/posts/GQat3Nrd9CStHyGaq/response-to-katja-grace-s-ai-x-risk-counterarguments)

Matthew Barnett's post on language models and this argument is also in Understanding vs. caring. If you haven't read it, read up to the footnotes, for which part of the problem he thinks has got easier.

- Optional: [Evaluating the historical value misspecification argument (Matthew Barnett, LessWrong)](https://www.lesswrong.com/posts/i5kijcjFJD6bn7dwq/evaluating-the-historical-value-misspecification-argument)

The cards below add the post behind the smiley-face illustration, and the case that an AI which accepts correction needn't share our values exactly.

- Going further: [Magical Categories (Eliezer Yudkowsky, LessWrong)](https://www.lesswrong.com/posts/PoDAyQMWEXBBBEJ5P/magical-categories): the 2008 post that answers a proposal to reward an AI for human happiness, recognised from smiling faces. The example is set out near the start.
- Going further: [Corrigibility (Paul Christiano, LessWrong)](https://www.lesswrong.com/posts/fkLYhTQteAu5SinAc/corrigibility): a fairly technical post arguing that accepting correction is a broad target for training. Read the introduction and "Corrigible agents become more corrigible/aligned", skipping "Amplification".
