---
title: "Physical Intelligence unveils a new robot brain as OpenAI’s Skydive fuels talk of a ‘ChatGPT moment’ for robotics"
author:
  - "Wen Shao"
source_url: "https://fortune.com/2026/12/16/physical-intelligence-unveils-a-new-robot-brain-as-openais-skydive-fuels-talk-of-a-chatgpt-moment-for-robotics/"
published: 2026-12-16
created: 2026-12-23
accessed: 2026-12-23
llm-review:
  date: 2026-12-23
  model: "sonnet"
  version: "article-qc-v1.6"
  source:
    fetched: 2026-12-23
    kind: "live"
description: "The new Physical Intelligence model combines language, reasoning, and motor skills"
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

![A humanoid robot folds clothes.](https://fortune.com/img-assets/wp-content/uploads/2026/12/GettyImages-2291650144_5cd2d5-e1797419000473.jpg?format=webp&w=1440&quality=75)

*Startup Physical Intelligence, which makes AI models to control robots, says its new model can help a robot with complex tasks such as folding clothes. But it debuts just as robotics researchers are beginning to wonder if more specialized robotics models will be necessary at all.* VCG/VCG via Getty Images

Physical Intelligence, a company that has been designing the digital brains to control all kinds of robots, has unveiled its latest AI model, called π1.  
  
The new model learns to reason and act through joint training on language, images, video and robot actions. This enables someone to give instructions to a robot in plain English. The model then reasons about how to carry out a task, like packing a box or tidying a classroom desk, and then translates that process into the motor actions the robot must take. The model is also smart enough to help the robot recover if something goes wrong with its initial attempt.  
  
But π1 is debuting just as a series of experiments with OpenAI’s brand-new product Skydive is raising questions about whether general-purpose AI models will eventually be able to handle much of robotics, potentially obviating the need for foundation models built specifically for robotics such as those from Physical Intelligence.  
  
Skydive is intended to allow someone to use their voice to instruct an AI model to operate a computer at lightning-fast speeds. But since OpenAI introduced it on Monday, developers have been using it to control robots in real time.

Asked whether advances in general-purpose AI had changed the company’s research direction, Physical Intelligence cofounder Sergey Levine told _Fortune_, “If anything, it reinforces it.”

Levine, who also teaches at UC Berkeley, argues that much of what makes humans proficient at physical tasks, whether that is adjusting a bolt with a wrench, pouring a cup of coffee, or folding clothes, comes from physical experience. “This is why physical interaction data — data with actions—is so critical,” he said. “It lets us go beyond tasks that we can describe with language and code, and provide robots with muscle memory.”

He praised recent demonstrations of language models controlling robots through code, while noting that they generally focus on perception and moving objects. More demanding skills, such as neatly folding a shirt or recovering when a tool slips, draw on physical experience, he said. For example, how a robot plans to open a package depends on whether its grippers can hold the package steady, grasp an edge, and pull it apart.

“Critically, this planning has to be grounded in the physical world and the robot’s capabilities, it’s not purely a semantic exercise,” Levine said. Understanding what the words “open the package” mean, in other words, doesn’t tell a robot how to open it with the hands it has.

That said, experiments with Skydive and other LLMs are showing increasing promise.

## How a computer-use agent ended up controlling robots ^how-a-computer-use-agent

When Josh Gruenstein, cofounder and CEO of robotics startup Tutor Intelligence, saw OpenAI’s announcement of Skydive on X, his team asked an AI agent to build a simple web interface for controlling a robot. Twenty minutes later, they were trying it for the first time.

The [video Gruenstein posted on X](https://x.com/joshgruenstein/status/2132690652102037679) showed Skydive controlling a robot by voice. “We had to do almost nothing to make this work,” he told _Fortune_. Other developers have shared experiments using Skydive to [assemble a Christmas box](https://x.com/nikhilabm/status/2132725993974743377) and [draw with a robotic arm](https://x.com/runtimesi/status/2132733325467082883).

The idea of using a large language model to control a robot has been around for years. OpenAI’s GPT-6 Astra, launched in September, demonstrated an ability to reason about three-dimensional space and write code to operate robots. But one of the biggest concerns has been whether these models can respond quickly enough to keep up with a changing physical environment.

Skydive can continuously watch what’s happening on a computer screen, click, type, and adjust its actions as it receives new information. Give it a screen displaying a live camera feed and controls for a robotic arm, and those same capabilities can extend into the physical world.

Phillip Isola, an associate professor at MIT who studies computer vision and robotics, said AI agents can already write fast programs to handle robot movements that require frequent adjustments. The agents themselves are also getting faster every month. “I think most people have expected agents to get faster, but not everyone thought it would happen this quickly,” Isola told _Fortune_.

Robot developers have traditionally spent considerable time and money collecting examples of physical tasks, often by having people remotely operate robots, to teach models how to move and interact with objects. But the advances could change how robotics companies train their AI models.

## Physical Intelligence’s bet on physical experience ^physical-intelligences-bet-on

A common approach to building robot AI involves taking an existing model that understands images and language and teaching it to produce physical actions. With π1, Physical Intelligence aims to develop reasoning and physical skills through joint training.

The company says π1 can follow detailed instructions over extended sequences of physical tasks and control robots it has never encountered during training. It also says the model, whose core understanding component has 8 billion parameters, rivals much larger frontier AI models on tests of spatial understanding and task planning.

As general-purpose AI models become increasingly adept at operating robots, learning to operate robots could itself become a way to develop more general intelligence.

Pete Florence, cofounder of Generalist, a startup developing foundation models for robots, told _Fortune_ that his company has seen abilities emerge from physical training that extend beyond robot control. “To put it more precisely, we are seeing what are very obviously semantic reasoning capabilities emerge from raw physical experience,” Florence said.

Levine expects the most capable AI models of the future to learn from both physical experience and data from the internet. Physical Intelligence plans to increase the size of its model and expand the range of experiences it learns from to see whether it can reliably perform longer and more varied tasks.

“Experiments are interesting because they show how far you can get by bringing broad prior knowledge to a robotics problem,” Levine said. “We want to make full use of that. The research question for us is how to connect that knowledge to physical experience so the model can do more than make a reasonable first attempt.”

For companies that manufacture robots, the rapid progress of general-purpose AI could bring more immediate benefits. “Robot companies still have an advantage in having the actual robots,” Isola said. “With Skydive, and models like it, these robots have suddenly become more capable.”

Agility Robotics, which makes the humanoid robot Digit, regularly tests different foundation models and changes which ones it uses for training as their performance improves, its chief technology officer, Pras Velagapudi, told _Fortune_. He expects better foundation models to reduce the amount of additional data needed to adapt them to Digit and teach it new tasks for customers.

### Is robotics approaching its ChatGPT moment? ^is-robotics-approaching-its

Gruenstein, of Tutor Intelligence, believes general-purpose models already possess the intelligence needed to perform the work people want robots to do across the physical economy. He sees the remaining bottlenecks in hardware, deployment, and further training to make models faster, cheaper, or better suited to specific tasks.

By his definition, robotics has already reached the “ChatGPT moment” that some in the industry are anticipating next year. “The prize here is a robot that you ask to do a task, and it does it, at a performance standard you’d be willing to pay money for,” Gruenstein said. “I think this moment has already arrived.”

But others in the industry think robotics’ “ChatGPT moment” could come as soon as next year. Isola said that was possible, though he cautioned that, like the original ChatGPT, this robotics breakthrough could capture attention without being “all that useful for real work.” Making the approach useful in real products could take much longer.

Guanya Shi, an assistant professor at Carnegie Mellon University who studies robotics and control, has a different bar. For Shi, the clearest sign of a ChatGPT moment would be widespread adoption. Selling several million robots, he told _Fortune_, would demonstrate that enough consumers were willing to pay for what robots could do for them in the physical world.

On X, the debate over how quickly AI could master physical tasks has led to a $1 bet.

Nima Fazeli, an associate professor of robotics at the University of Michigan, listed four things he said no robot today could reliably do: shuffle a deck of cards, fasten a small button, change a diaper, or finely dice an onion.

For those convinced that frontier AI models will soon solve robotics, UC Berkeley professor Jitendra Malik had a challenge. “All of you who believe that frontier LLMs will solve robotics imminently, would you be willing to take a bet on these?” Malik wrote. “Anyone willing to assert that these will all be solved by end of 2027?”

“I’ll take the other side of this bet,” replied Jay Li, founder and CEO of Proception, a startup developing robotic hands. “I think robotics is approaching its ChatGPT/Claude moment,” Li wrote. “You’re extrapolating today’s limitations into tomorrow’s capabilities.”

Li has until Dec. 31, 2027, to show a robot doing all four tasks with the same pair of hands. For each task, it must be able to handle different objects and take no more than twice as long as a human.

“I’ll happily risk my dollar,” Li replied. “I suspect the robotics world will be very different by then.”
