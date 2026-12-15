---
id: d90c4df2-27f7-4842-adb7-b4a76336ad36
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Have a working picture of what an AI agent is in the engineering and product sense: a language model given tools, memory and permission to act, and run in a loop so that it can work through a multistep task. Know what kinds of work agents were doing as of December 2026, such as coding, web research and operating websites and apps, and why they still tend to go wrong as tasks get longer.

More and more of what people expect from AI, good and bad, depends on systems that take many steps on their own. Knowing how agents are put together and where they break helps you judge reports of what they can do, and how far they can be left to work without a person checking.

**What you'll be able to do:**
- When asked, say in a sentence or two how an AI agent works: a language model run in a loop that chooses an action, sees the result and chooses the next action, until it judges the task done.
- Given one of the **parts of an agent's scaffolding**, say in a sentence or two what it lets the agent do that the model alone can't, with an example of a task that needs it.
- Given one of the **kinds of agent in use**, say in a sentence or two what such agents did as of December 2026, and how far people still directed or checked their work.
- When asked, say why a small chance of error at each step makes long tasks much harder than short ones, and why catching and fixing mistakes matters so much. For example, an agent that gets 99% of steps right will usually go wrong somewhere in a task of a few hundred steps.
- Given one of the **reasons agents fail on long tasks**, say in a sentence or two what goes wrong and why it matters more as tasks get longer.
- Given a description of an agent going wrong on a task, say which of the **reasons agents fail on long tasks** best explains it.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Parts of an agent's scaffolding:**
- the loop: running the model again and again, feeding it the result of each action
- tools: ways to act beyond writing text, such as running code, searching the web, calling other software or using a computer's screen, mouse and keyboard
- memory: ways to keep track of a task beyond what fits in the model's context, such as notes files or summaries of earlier work
- permissions: which actions the agent may take without a person approving them
- sub-agents: handing parts of a task to other copies of the model, each working in its own context

**Kinds of agent in use:**
- coding agents, which write, run and fix code across a whole project
- research agents, which search the web and write sourced reports
- computer-use agents, which operate websites and apps through the screen, for example to fill in forms or book travel
- workflow agents connected to an organisation's own systems, which carry out multistep business processes such as handling support tickets or processing documents

**Reasons agents fail on long tasks:**
- failing to notice and recover from mistakes: missing that a step failed or that something changed, then repeating the error or building on it
- losing track: forgetting instructions, constraints or earlier work as the task outgrows the model's context
- poor planning: breaking the task down badly at the start, in ways that are hard to undo later
- missing context: real tasks often depend on knowledge nobody wrote down, such as what the user actually wants or how an organisation works
- judging its own work poorly where there's no quick check of whether the work is good

**Common confusions:**
- "An AI agent is a different kind of AI from a chatbot."
- "If an agent can do each step of a task, it can do the whole task."
- "An agent that finished a long task once can be left to do tasks like it."

%% Not covered here: the senses of "agent", including the decision-theoretic one ([[Agents and goals]]); how long a task agents can complete, and METR's graph ([[AI time horizons]]); whether economic pressure will make advanced AI agentic ([[Will AI be agentic?]]). %%

%% Why this node, and why these parts: Agents are where today's AI starts acting in the world rather than answering, which is what most near-term risk, automation and timeline arguments turn on, and learners need a concrete picture of what an "agent" product is before Will AI be agentic?, Self-exfiltration and Module 4's control and evaluation nodes. The scaffolding list makes the point that an agent is usually the same model with things built around it, which clears up the commonest confusion and shows where autonomy is a design choice (permissions). The kinds of agent in use give the "what agents do in practice" part at the level of kinds, because figures date within months; how much work is still directed or checked by people is the useful dated fact. The failure reasons and the compounding-error ability carry "why they fail on long tasks": the arithmetic shows why length matters, and the five reasons are the main kinds of breakdown that studies and practitioners report. We left out the senses of "agent" (Agents and goals; only pointed to), task-length measurement (AI time horizons), agents doing AI research inside the labs (Automated AI research), agents gaming their reward or reporting false success (Specification gaming), and prompt injection and other security weaknesses of agents, which belong to the cyber and misuse nodes. %%

## Self-check
How well do you know how AI agents work, what they're used for today, and why they go wrong on long tasks?
- I could explain how an agent is built around a model, say what agents were doing this year, and work out why a given agent run failed. → mastered
- I know what agents are and roughly what they're used for, but I'd struggle to say why they fail on long tasks. → check
- I've used or heard of AI agents, but I couldn't say how one differs from a chatbot. → prime
- It's new to me. → learn

## Requires

## Helpful first
