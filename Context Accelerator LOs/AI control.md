---
id: c95eae55-f09e-486c-be44-f53243126796
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand AI control: keeping a model from causing a catastrophe even if it is misaligned and trying to, by limiting and watching what it can do instead of relying on its goals. Know the main techniques, how they are tested against a model working to get past them, and what a lab can do once it catches one. Understand the plan behind the agenda, where it stops working, and the main criticisms of it.

Some plans for getting through the next few years rely on putting AI to work, including on safety research, before anyone can check its goals. Knowing what control can and can't guarantee helps you judge how much weight such a plan can bear, and how far to trust companies' accounts of watching their own models.

**What you'll be able to do:**
- When asked, say in two or three sentences what AI control aims at, and how it differs from alignment and from corrigibility: it is meant to keep a model safe even if the model's goals are bad and it is trying to get around the safeguards, without needing its cooperation. Some writers put this as controlling the model's options rather than its motivations.
- Given one of the **control techniques**, say in a sentence or two what it does, what it is meant to catch or prevent, and one way a model might get past it. For example, a copy of the same model acting as monitor might stay quiet when it recognises an attack by its twin.
- When asked, say how a control evaluation works: a red team stands in for the model and tries to get a bad outcome past the safeguards, and the result shows how often one gets through and how much useful work the safeguards cost. Say why the result can be trusted only if the red team's attacks are at least as good as the model's would be.
- When asked, say what it means to catch an AI red-handed, give two things a lab could do with a caught attempt, and say why simply retraining the model on it could make later attempts harder to catch.
- When asked, say in two or three sentences what control's theory of change is, and what has to hold for it to reduce risk. For example, the time and AI labour it buys help only if they are used to make later, more capable models safe.
- Given one of the **limits of control**, say what it is and how it bears on how much safety control can provide.
- Given a claim about how AI companies use control (for example, "labs check every action of their agents before it runs"), say whether it fits **control in use, as of late 2026**, and what it gets right or wrong.
- Given one of the **criticisms of control**, or a remark that alludes to one, say what it claims and one reply that people who work on control make.

**Control techniques:**
- trusted monitoring: a weaker model, trusted because it is thought too weak to be scheming, rates how suspicious each action is
- untrusted monitoring: another copy of the capable model checks the work, with measures to stop the copies colluding
- replacing suspicious actions: asking the model for a fresh attempt, or having the trusted model edit or redo the step
- human auditing: people check the most suspicious actions, since they can review only a small share
- limited permissions: giving the model only the access and abilities its task needs, for example by running it in a sandbox

**Limits of control:**
- the trusted monitors and human reviewers fall further behind as models get more capable, so control is expected to work only up to some level of capability
- a control evaluation measures safety only against the attacks the red team thinks of, and a model could hide what it can do while it is being tested
- harm spread over many actions that each look harmless, such as quietly weakening safety research, is harder to catch than one dangerous action
- it costs useful work and money, so companies have to choose to adopt it and keep it up under competitive pressure

**Control in use, as of late 2026:**
- the leading AI companies run AI monitors over many of the agents they use internally, and the monitors see the agent's whole transcript, including its chain of thought
- most of this monitoring reviews what an agent did after it acted, rather than checking each action before it runs
- people look only at the small share of transcripts that the monitors flag as most serious
- the classifiers that block agents' actions as they happen are not designed to stop a capable model that is deliberately trying to get past them
- a government team that attacked companies' monitors from outside found ways past them

**Criticisms of control:**
- that the main danger from early transformative AI is not a model scheming against us but work that looks right and is subtly wrong, such as flawed alignment research, which control isn't aimed at
- that by making powerful AI safer to use, control speeds up AI development more than it helps make AI safe
- that catching misbehavior quietly inside a company removes the visible warning shots that could have pushed the world to act

%% Not covered here: older proposals to make AI safe by limiting it, such as boxing, oracles and tool AI ([[Restricting AI]]); watching a model through its chain of thought ([[Chain-of-thought monitoring]]); testing what a model can do ([[AI evaluations]]); safety through control as one of the broad strategies ([[Endgame strategies]]). %%

%% Why this node, and why these parts: Control is one of the main safety agendas, and many plans for the next few years lean on it: Redwood's plans and several labs' roadmaps assume we will use early transformative AI, including for alignment research, before we can verify its goals. The node gives the idea (control vs. alignment and corrigibility, with option vs. motivation control as a line), the five techniques the scope note names as a list of protocol parts, each tested with one way round it, since knowing how a safeguard fails is what makes it understood. Control evaluations and catching red-handed each get one ability because they are the agenda's distinctive moves: safety measured against a model that is trying, and a caught attempt as evidence and as training data, with the warning that retraining on it can teach the model to hide (from Redwood's own post). The theory of change is one ability that asks what has to hold, so the "buys time" claim isn't taken as the whole story. Limits get a list built from the scope note's three (capability ceiling, knowing what the model can do, adoption), plus diffuse low-stakes harms such as research sabotage, which the control literature treats as a separate hard case; the high-stakes/low-stakes distinction is taught only through that item. We added a dated list on control in use, not in the scope note, because by late 2026 the main companies run monitors over their internal agents and "control is only a research idea" and "labs check everything" are both now wrong; questions should test kinds of practice, not figures. The criticisms are three published ones (slop rather than scheming; speeding AI up; hiding warning shots), unnamed in the list and sourced in the notes file, so no side reads as the course's; we left out the "superintelligence makes it moot" criticism as a separate item because the capability-ceiling limit and the theory-of-change ability carry it. We left out the protocol details (thresholds, resampling schemes, collusion signals), the history of the agenda (Level 1), and whether control could wrong the AIs themselves, which turns on unsettled questions about AI moral status. %%

## Self-check
How well could you explain how AI control tries to stop a possibly misaligned AI from causing harm, and where it falls short?
- I could sketch a control setup for an AI agent, say how I'd test it, and argue both sides on how far to rely on control. → mastered
- I know the idea and some of the techniques, but I couldn't say how they're tested or where they stop working. → check
- I've heard of AI control, but I couldn't say how it differs from alignment. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
AI control asks how to get useful work out of a model that might be working against you. Start with Robert Miles's walk-through, from late 2024, of the experiment that started the field. Watch to 29:39 ("If you're wondering how"), skipping 5:12 ("Now, I say 'a nice dataset'") to 8:34 ("Now on to catastrophic actions"), where he reads out sample problems. Notice how each protocol fares once the red team responds.

- [[../Lenses/robert-miles-ai-safety-using-dangerous-ai-but-safely|Using Dangerous AI, But Safely? (Robert Miles)]]

Next, Ryan Greenblatt and Buck Shlegeris of Redwood Research on what a lab can do once it catches a model in the act. Read the opening, up to the heading "What’s “catching”?", then the section "6. Small sample count ML", on what to train with a caught attempt.

- [[../Lenses/shlegeris-catching-ais-red-handed|Catching AIs red-handed (Redwood Research)]]

Last, a critic. John Wentworth argues that control is aimed at the wrong failure. Read up to "Failure To Generalize", and notice what he thinks early transformative AI most needs to get right.

- [[../Lenses/The Case Against AI Control Research|The Case Against AI Control Research (LessWrong)]]

The cards below add what AI companies say about monitoring their own agents, a kind of harm that is harder to catch, and a second criticism.

- Going further: [An overview of frontier AI company monitoring practices in mid 2026 (LessWrong)](https://www.lesswrong.com/posts/E4Jpmo3igPnGnXtL4/an-overview-of-frontier-ai-company-monitoring-practices-in): Francis Rhys Ward's October 2026 reference list of what OpenAI, Anthropic and Google DeepMind have published about monitoring their internal agents. Read the seven claims in bold, and the quotes under them where you want the evidence.
- Going further: [[../Lenses/hebbar-how-can-we-solve-diffuse-threats-like-research-sabotage-with-ai-control|How can we solve diffuse threats like research sabotage with AI control? (Redwood Research)]]: Vivek Hebbar on sabotage spread over many actions that each look like honest mistakes, and why it needs different defences. Read up to "Sabotage strategies".
- Going further: [[../Lenses/AI Control May Increase Existential Risk|AI Control May Increase Existential Risk (Alignment Forum)]]: Jan Kulveit's short argument that control could raise risk by changing which incidents the world gets to see. Read it all.
