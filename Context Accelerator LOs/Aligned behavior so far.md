---
id: 8f2909bb-cee5-4dbc-b9fc-90315ee0893e
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Know how today's AI models behave in practice, as of December 2026: they mostly do what users ask, keep to their developers' rules and refuse many harmful requests. Understand the debate over how much that shows about aligning more capable AI: why some people take it as real evidence that alignment will be easier than feared, and the replies from people who think it shows less than it seems.

Well-behaved chatbots are often the first thing people point to when they doubt that misalignment is a serious risk. Knowing what that behavior does and doesn't show lets you give the point the weight it deserves, rather than waving it away or treating the question as settled.

**What you'll be able to do:**
- When asked, say in two or three sentences how current models mostly behave, as of December 2026, drawing on the **kinds of good behavior**, and name one way the record falls short, such as jailbreaks that still get harmful help from a model.
- Given one of the **arguments that good behavior is evidence**, or a remark that makes it, say in a sentence or two what it claims, in terms its holders would accept, and what it implies about aligning more capable AI.
- Given one of the **replies that it shows less**, or a remark that makes it, say in a sentence or two what it claims and give one response that people who take good behavior as evidence make to it. For example, to the reply that models may notice they are being tested, they can point out that developers also study how models behave in very large numbers of real conversations, not only in tests.
- Given a new finding about how a model behaves, say which of the **arguments that good behavior is evidence** or **replies that it shows less** it bears on, and whether it strengthens or weakens that point. For example, a model that behaves just as well when nothing suggests a test as when something does weakens the reply that models behave better because they notice tests.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Kinds of good behavior (as of December 2026):**
- doing what users ask, within the rules, across very large numbers of ordinary conversations
- declining requests that break their developers' rules, such as requests for help with serious harm
- behaving well in tests built to tempt misbehavior, as when recent Claude models stopped choosing blackmail in tests where earlier models often did

**Arguments that good behavior is evidence:**
- that models learn human concepts and values from pretraining on human writing, so training only has to point them at values they already represent
- that training a model's character and the reasons behind its rules carries over well beyond the cases trained, so its good behavior comes from a consistent character rather than a patchwork of rules
- that problems found in testing have gone away when developers worked on them, which suggests that improving today's methods step by step works

**Replies that it shows less:**
- that current models gain little from misbehaving: a model too weak to get away with defying its overseers does best by behaving well, whatever its goals
- that good behavior doesn't show which goals produce it: training rewards what looks right, which a model can learn by aiming at something else, such as approval, that happens to match in the situations it was trained on
- that models may notice they are being tested, and behave better in tests than they would otherwise
- that future systems will be trained differently, with much more reinforcement learning on long tasks, so what holds for today's models may not carry over
- that behaving well in most cases says little about the rare cases where a failure could be catastrophic

**Common confusions:**
- "The models behave well, so they must have good goals."
- "Models misbehave in some tests, so their good behavior in ordinary use is an act."

%% Not covered here: the record of misbehavior in current models ([[Misalignment in current models]]); the overall debate on how hard alignment is ([[Alignment difficulty debate]]); whether alignment methods will keep working for much more capable systems ([[Will safety methods scale?]]); models noticing they are being tested, in detail ([[Situational awareness]]). %%

%% Why this node, and why these parts: "Today's chatbots are nice, so why worry?" is one of the commonest reasons people give for doubting misalignment risk, and among researchers the same evidence is the main ground for optimism (Pope and Belrose, Barnett; Anthropic's work on character training), so learners need to know what the good behavior is and to state both readings fairly; Alignment difficulty debate lists it as evidence and leaves it to this node. The kinds list is short and dated, kept to three behaviors that don't overlap (complying, declining, behaving well under temptation), because the node is about what the behavior shows, not a catalogue of it; the third is there because the "notice tests" reply bears on it most directly. The arguments are the two the scope note names (values from pretraining; character training generalizing) plus one the scope note doesn't name, that problems found have been fixed by iterating (blackmail rates falling to zero), which a well-informed reader would expect and which is the empirical core of the optimist case; whether iteration keeps working for much stronger systems is left to Will safety methods scale?. The replies are the scope note's four, with the first two drawn apart (strategic restraint by a model that could have other goals vs. a proxy goal that coincides with good behavior in training), plus one it doesn't name, that averages say little about rare catastrophic failures, which is a standard reply and distinct from the others. The response half of the replies ability and the finding-sorting ability keep the node set out as positions without a last word for either side. The confusions are overreadings in each direction that both sides would call mistakes; we avoided repeating Alignment difficulty debate's "alignment is solved" confusion. We left out: model-by-model rates (date fast); the misbehavior record itself (Misalignment in current models); local vs. global alignment as a concept (Prosaic alignment teaches it; the replies use it without the terms); whether moral knowledge brings motivation (Understanding vs. caring, which this node applies rather than reteaches); and the persona "mask" debate (Personas and simulators). %%

## Self-check
When someone says today's chatbots behave well, so aligning advanced AI may be easier than feared, how well could you weigh that claim?
- I could make the case each way to someone who disagrees, and say how a new finding about model behavior bears on it. → mastered
- I know how current models behave and why some find it reassuring, but I couldn't fairly give the replies. → check
- I've heard the argument, but I couldn't say what it rests on or how people answer it. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
Today's models mostly behave well; the question is what that tells us about aligning more capable AI. Start with Anthropic researchers on how they fixed a failure that testing found in their Claude models. Read the Introduction, then "Limitations" and "Discussion". This is the developer's side: notice what they think carries over beyond the cases trained, and what they say their results don't show.

- [[../Lenses/kutasov-teaching-claude-why|Teaching Claude Why (Anthropic)]]

Evan Hubinger, an alignment researcher at Anthropic, explains why he is fairly positive about today's models and still worried about future ones. Notice which reasons for difficulty he thinks we haven't yet run into.

- [[../Lenses/Hubinger - Alignment remains hard (opening and inner alignment)|Alignment remains a hard, unsolved problem (AI Alignment Forum)]]

If you haven't met the argument that models pick up human values from the text they're trained on, Nora Belrose and Quintin Pope make it in one short section of their essay.

- Optional: [[../Lenses/Belrose and Pope - Values are easy to learn|AI is easy to control: Values are easy to learn (AI Optimism)]]

For a reply from people who expect alignment to be very hard, read the first two sections of this Q&A by Eliezer Yudkowsky and Nate Soares, on what Claude's behavior does and doesn't show about what it wants.

- Optional: [[../Lenses/Yudkowsky and Soares - Claude and alignment (first two sections)|Doesn't the Claude chatbot show signs of being aligned? (If Anyone Builds It, Everyone Dies)]]

The cards add the evidence from ordinary use and two recent critiques of how developers test their models.

- Going further: [Values in the wild (Anthropic)](https://www.anthropic.com/research/values-wild): Anthropic's 2025 study of the values Claude expressed in a large sample of real conversations, one developer's evidence on ordinary use. Read "Observing values in the wild" and "Caveats and conclusions".
- Going further: [[../Lenses/Cheng - Eval awareness remains an unsolved problem (intro)|Eval awareness remains an unsolved problem (LessWrong)]]: the short introduction to Vincent Cheng's post, quoting what recent system cards say about models noticing they're being tested.
- Going further: [Our Most Aligned Model Yet (LessWrong)](https://www.lesswrong.com/posts/Zu5wmhtxJCfrXQY8H/our-most-aligned-model-yet): Edward James Young's short critique (November 2026) of how developers check models for misalignment before release, with examples from 2026 models. Read all of it.
