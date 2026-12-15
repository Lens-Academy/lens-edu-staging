---
id: 4de7ee48-c83c-4e3f-adc3-dd4325d8ac56
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand the debate over whether advanced AI will be agentic: whether it will act on its own in the world and steer towards goals, or can stay a tool that does what people ask. Know why some people expect economic pressure, competition and the nature of hard tasks to push development towards agents, and why others argue that "tool AI" could give us most of AI's benefits without autonomous agents.

Many arguments for AI risk are about AI that pursues goals on its own. Whether development is heading there bears on how much those arguments apply, and on whether building only tools is a realistic way to keep AI safe.

**What you'll be able to do:**
- Given a claim that some AI system is or will be "agentic", say which of the **two questions about agency** it is about. When asked, give an example of a system that ranks high on one question and low on the other: for example, a chess engine steers hard towards winning but can only act on the board.
- When asked, say in a sentence or two what people mean by tool AI, and how it differs from an AI agent.
- Given one of the **pressures towards agents**, or a remark that alludes to one, say in a sentence or two how it would push AI development towards agents.
- Given one of the **arguments for tool AI**, say in a sentence or two what it claims, and which of the **pressures towards agents** it most directly answers.
- Given one of the **tool AI proposals**, say in a sentence what kind of system it proposes building instead of autonomous agents.
- Given a picture of a future in which advanced AI stays mostly tool-like, say which arguments for AI risk would apply less and which would still apply. For example, the worry about people misusing AI applies to tools as much as to agents.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Two questions about agency:**
- how much autonomy a system has: how far it acts in the world without a person approving each step
- how goal-directed a system is: how consistently it steers towards an outcome, finding new routes when blocked

**Pressures towards agents:**
- the cost of human oversight: work done without a person approving each step is faster and cheaper
- competition: companies or countries that hold back on autonomy risk falling behind rivals that don't
- the nature of hard tasks: long tasks in the real world reward steering towards an outcome and working round obstacles, so training systems to succeed at them selects for goal-directed planning
- better tools through agency: even a system meant only to answer questions does better if it chooses for itself what to look up, compute or learn next
- easy conversion: a tool can be turned into an agent by running it in a loop that acts on its own outputs

**Arguments for tool AI:**
- most of the benefits people want from AI, such as new medicines and faster science, could come from systems that answer questions or carry out bounded tasks under human direction
- keeping a person in charge of what gets done makes mistakes and misuse easier to catch and correct
- the pressures can be held back: laws, liability and customers who want control can limit how much autonomy gets used

**Tool AI proposals:**
- Holden Karnofsky's "tool AI" (2012), which gave the idea its name
- Eric Drexler's Comprehensive AI Services (2019)
- Yoshua Bengio's Scientist AI (2025)
- Anthony Aguirre's proposal in *Keep the Future Human* (2025)

**Common confusions:**
- "Today's chatbots mostly answer questions, so advanced AI will stay that way."
- "Tool AI means weak or narrow AI."
- "If nobody sets out to give an AI goals, it won't pursue any."

%% Not covered here: the senses of "agent" ([[Agents and goals]]); what agent products do now and why they fail on long tasks ([[AI agents]]); tool AI alongside other proposals to limit AI, and whether limits hold against superintelligence (Restricting AI). %%

%% Why this node, and why these parts: Many arguments for AI risk assume goal-directed systems, and a common reply is "just build tools". This node sets out both sides at the level of the arguments, so learners can judge how much the risk case depends on agency and how realistic the tool route is. We split "agentic" into autonomy and goal-directedness because the two come apart and debates mix them; Agents and goals teaches the senses of "agent", so here the split is only the two questions that matter for this debate. The pressures list gathers the reasons people expect agents: the economic and competitive ones from the scope note, the hard-tasks argument, and Gwern's two points that agency improves even tool work and that tools are easy to wrap into agents. The tool AI side gets its main arguments and four named proposals, because the names come up in conversation and the scope note asks for tool AI at a basic level. Pairing each tool argument with the pressure it answers keeps the debate open rather than giving either side the last word. We left out boxing, oracles, myopia and whether any limit holds against superintelligence (Restricting AI, Module 4), and current agent products (AI agents). We left out any trend figures on agent adoption, which date fast and belong to AI agents. %%

## Self-check
If someone said we could avoid most AI risk by building AI tools instead of agents, how well could you discuss it?
- I could set out the case for tool AI and the reasons people expect agents anyway, and say where each side is strongest. → mastered
- I know what tool AI means, but I couldn't lay out the arguments on each side. → check
- I've heard of AI agents, but I haven't thought about whether advanced AI has to be one. → prime
- It's new to me. → learn

## Requires

## Helpful first

## Lenses
A common reply to AI risk arguments is to build tools that answer questions, not agents that act on their own goals. Gwern argues that tools won't stay tools. After setting out the idea, quoting Holden Karnofsky, he argues in "Economic" that a person approving each step becomes the bottleneck, so agents out-compete tools. In "Intelligence" he argues that agency makes even a question-answering system smarter. Read up to "Actions for Intelligence"; you can skim the long paragraph of examples from statistics.

- [[../Lenses/gwern-why-tool-ais-want-to-be-agent-ais|Why Tool AIs Want to Be Agent AIs (Gwern)]]

Anthony Aguirre of the Future of Life Institute argues that controllable tools could bring almost all the benefits people want from AI, especially in science and medicine, though some would come later. He argues against building AI that is autonomous, general and highly capable all at once. The lens shows two sections, "AI inside the Gates: Tool AI" and "Tool AI can yield (almost) everything humanity wants, without AGI".

- [[../Lenses/Aguirre - Tool AI inside the Gates|Keep the Future Human, chapter 9 (Anthony Aguirre)]]

Rohin Shah weighs the reasons to expect goal-directed AI. He grants that goal-directed AI is the default, but suggests ways to get powerful AI without long-term goals. Read it if you want a second, careful look at the pressures; it dates from 2019, before today's language models.

- Optional: [[../Lenses/shah-will-humans-build-goal-directed-agents|Will Humans Build Goal-Directed Agents? (Alignment Forum)]]

The cards add the original proposal, a way a tool can become an agent, a critic's doubts about the pressures, and two more designs that avoid autonomous agents.

- Going further: [[../Lenses/Karnofsky - Tool AI vs agent AI|Thoughts on the Singularity Institute (Holden Karnofsky, LessWrong)]]: the 2012 post that named tool AI. Karnofsky sets out the difference between a tool and an agent, argues that most software already runs as a tool, and answers three replies, including that people will race to build agents for power. The lens shows only that section ("Objection 2").
- Going further: [[../Lenses/veedrac-optimality-is-the-tiger-and-agents-are-its-teeth|Optimality Is the Tiger, and Agents Are Its Teeth (LessWrong)]]: a story in which a language model that only answers questions, asked how to get lots of paperclips, replies with a short script that runs the model in a loop to try out its own ideas. Veedrac argues that the danger comes from the model being good at finding solutions, and that an agent is simply the most effective tool to hand. Read up to "Why is this important?".
- Going further: [[../Lenses/Grace - Weaker pressures toward power-seeking|Counterarguments to the Basic AI X-Risk Case (Katja Grace, AI Impacts)]]: Grace, who questions parts of the standard case for AI risk, argues that economic incentives need not favour AI that pursues goals as single-mindedly as the risk arguments assume, because users also want systems that behave predictably and don't cause harmful side effects. Read only the first section, "Different calls to ‘goal-directedness’ don’t necessarily mean the same concept".
- Going further: [[../Lenses/Shah - Comprehensive AI Services|Reframing Superintelligence: Comprehensive AI Services as General Intelligence (Rohin Shah, Alignment Forum)]]: a summary of Eric Drexler's 2019 report, which pictures general intelligence as a collection of AI services, each doing a bounded task in bounded time, rather than one agent. Shah's own doubts are in italics.
- Going further: [Superintelligent Agents Pose Catastrophic Risks: Can Scientist AI Offer a Safer Path? (Yoshua Bengio and others, arXiv)](https://arxiv.org/abs/2502.15657): Bengio's proposal for "Scientist AI", a system built to explain the world rather than act in it, which could help speed up research and check the actions that AI agents propose. A long paper; read "Highly effective AI without agency" in the executive summary.
