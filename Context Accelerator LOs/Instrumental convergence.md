---
id: 63784200-a19f-44f4-9eec-c46763e52d7b
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand why many researchers expect agents with very different final goals to pursue some of the same subgoals, such as staying in operation, keeping their goals and gaining resources, because these help with almost any goal. Know what this argument, instrumental convergence, does and doesn't claim: it describes a tendency of strongly goal-directed agents, not a law, and the tendency is weaker for goals that can be fully met or for systems that don't consistently pursue goals.

It's a large part of why some people worry about AI that nobody built to be hostile: a system pursuing an ordinary goal might still have reasons to avoid being switched off or to gather power. Knowing where the argument holds strongly and where weakly helps you judge which systems it applies to.

**What you'll be able to do:**
- When asked, say in two or three sentences what the instrumental convergence thesis claims, using the difference between final and instrumental goals.
- Given one of the **convergent subgoals**, say in a sentence or two why it would help an agent with a wide range of final goals, including a final goal that seems harmless.
- Given a short description of an AI system and its goal, say which of the **convergent subgoals** it would have reason to pursue, and whether any of the conditions under **when the tendency is weaker** apply.
- Given one of the conditions under **when the tendency is weaker**, say in a sentence or two why it makes the convergent subgoals less useful to the agent or less likely to be pursued.
- When asked, say in two or three sentences why proponents of the thesis argue that an AI could come into conflict with people without being built to be hostile, even if its final goal seems harmless.
- Given one of the **common misreadings**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Convergent subgoals:**
- staying in operation, including not being switched off
- keeping its current goals, including resisting attempts to change them
- gaining resources and influence: money, compute, energy, materials, the cooperation of people
- improving itself: its own reasoning, knowledge and technology

**When the tendency is weaker:**
- the goal can be fully met, or only concerns the near future
- the system isn't strongly goal-directed: it follows habits or imitates, rather than steering towards outcomes across many situations
- pursuing the subgoal would cost or risk more than it adds, for example because the system would likely be caught
- the system's goals rule out some means, such as deceiving or overriding the people overseeing it

**Common misreadings:**
- "An AI would only resist being switched off or seek power if it were built with a drive to survive, or felt hostile towards people."
- "Instrumental convergence means intelligent agents end up with the same final goals."
- "The thesis says every advanced AI will inevitably seek power."

%% Not covered here: why a misaligned AI would have reasons to seize power, and what takeover means ([[AI takeover]]); what it means for an AI to accept correction and shutdown ([[Corrigibility]]); whether today's models show these tendencies and whether the argument applies to them (Misalignment in current models; [[Classic arguments and LLMs]]). %%

%% Why this node, and why these parts: Instrumental convergence is the step in the misalignment argument that turns "an AI might have the wrong goal" into "an AI might resist us and seek power", so it carries much of the risk case and comes up constantly when people ask why a harmless-looking goal could be dangerous. We teach the convergent subgoals as a set because questions and conversations refer to them by name, and the core ability is explaining why each helps with almost any goal. The "when the tendency is weaker" list is there because the scope note asks for what the claim does and doesn't say, and because both dismissals ("just give it a harmless goal") and overstatements ("every AI will seize power") come from missing these conditions; we kept the items as conditions on the goal or system rather than as objections, so learners can apply them to a described system. The misreadings are ones proponents and critics would both call mistakes. We left out the formal power-seeking theorems (out of scope), the observed shutdown-resistance results (Misalignment in current models, Module 4), whether the argument applies to LLMs (Classic arguments and LLMs), seizing power (AI takeover) and how the thesis combines with orthogonality in the full argument (Risk argument structure). Terminal and instrumental goals is a requirement, so the final/instrumental split is used here, not retaught. %%

## Self-check
How well could you explain why AI systems with very different goals might all try to stay running or gain resources, and where that argument is weaker?
- I could explain it to a skeptic, apply it to a described AI system, and answer the strongest objections to it. → mastered
- I know the basic argument, but I couldn't say when it applies less strongly. → check
- I've heard of instrumental convergence, but I couldn't explain it. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
The Level 1 video by Rob Miles introduced the idea that some subgoals help with almost any final goal. The next reading is the classic statement of the thesis, from Nick Bostrom's 2012 paper. Read section 2, "Instrumental convergence", and the Conclusions. Bostrom states the thesis as a claim about what is likely, and argues that an agent that places no final value on its own survival would still, in a wide range of conditions, value it as a means. Along the way he notes cases where a subgoal doesn't pay, for example when more resources, technology or knowledge would cost more than they bring. In the Conclusions he applies the thesis to an AI whose only goal is calculating the decimals of pi.

- [[../Lenses/bostrom-the-superintelligent-will-motivation-and-instrumental-rationality-in-advanced-artificial-agents|The Superintelligent Will (Nick Bostrom)]]

Katja Grace of AI Impacts lists gaps she sees in the standard argument for AI risk, and three of her sections bear on this one. "Different calls to 'goal-directedness' don't necessarily mean the same concept" argues that a system can push towards an outcome without taking every chance to bring it about. "Short-term goals" argues that only goals that reach far into the future reward building up power. "Unclear that many goals realistically incentivise taking over the universe" grants that taking control would help with most goals, but argues that it costs so much that it is rarely worth it. Read those three sections.

- [Counterarguments to the basic AI x-risk case (AI Impacts)](https://aiimpacts.org/counterarguments-to-the-basic-ai-x-risk-case/)

Grace doesn't deny the incentives Bostrom describes; she questions how strong they are in practice. The cards give an earlier version of the argument and a reply to doubts like hers.

- Going further: [[../Lenses/omohundro-the-basic-ai-drives|The Basic AI Drives (Steve Omohundro)]]: an early statement of the argument, from 2008, starting with a chess-playing robot. Omohundro calls the tendencies drives because they will be present unless explicitly counteracted. Read the Introduction and sections 5 and 6, on self-protection and on acquiring resources. Section 5 argues that building a time limit into the goal may not help, because the system could create helpers that don't have one.
- Going further: [[../Lenses/Risks from power-seeking AI|Risks from power-seeking AI systems (80,000 Hours)]]: a reply to doubts like Grace's. Under "What are the arguments against working on this problem?", open the boxes "Even if AI systems develop their own goals, they might not seek power to achieve them" and "If this argument is right, why aren't all capable humans dangerously power-seeking?". They set out Richard Ngo's point that only large-scale or long-term goals reward seeking power, and reply that companies will want AIs that pursue goals over months or years, and that AIs may have fewer reasons than humans to cooperate rather than compete.
