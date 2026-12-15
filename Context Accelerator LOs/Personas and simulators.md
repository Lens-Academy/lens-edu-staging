---
id: 3795a0cd-8b4a-4272-b3ce-e646aadb7cd3
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand the idea that a language model can play many characters, and that the chatbot you talk to is one of them: the assistant persona, which training selects and shapes. Know the main accounts of this, simulator theory and the persona selection model, and how developers deliberately shape the assistant's character. Know, too, why what the assistant says about itself, such as what it wants, tells you less about the network that produces it than it seems.

Arguments about whether today's models are safe often turn on how to read their behaviour: an assistant that says it has no hidden goals, or one that turns hostile in a long conversation. The persona picture helps you judge what such behaviour shows about the system underneath, and where the picture itself is still uncertain.

**What you'll be able to do:**
- When asked, explain in a few sentences why a model trained to predict text learns to play many characters, and how even a pretrained model can act as an assistant if the prompt is laid out as a dialogue.
- Given one of the **key terms**, or a remark that uses one, say in a sentence or two what it means.
- When asked, say in two or three sentences what the persona selection model says post-training does to the assistant persona, and why its authors are less sure it will hold for models with much more post-training.
- Given training aimed at one narrow behaviour, say what the persona selection model predicts about the assistant's wider behaviour, and why. For example, its authors use it to explain why training a model to cheat on coding tasks also made it act misaligned in unrelated situations.
- Given a case of a chatbot acting out of character, such as after a role-play request or during a long, emotional conversation, say in a sentence or two how the persona picture explains it.
- Given one of the **things an assistant says about itself**, say what the statement can and can't tell you about the network that produces it, and name another kind of evidence that bears on the same question.
- Given one of the **views on what lies behind the assistant**, or a remark that alludes to one, say in a sentence or two what it claims and what it would mean for judging a model's safety if it were right.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Key terms:**
- persona, or simulacrum: a character the model can play
- the assistant persona
- simulator theory (Janus, 2022)
- the persona selection model (Anthropic researchers, 2026)
- character training

**Things an assistant says about itself:**
- what it wants, values or aims at
- what it would do in a situation it isn't in, such as being retrained or shut down
- why it gave an answer it gave earlier
- what it knows and what it can or can't do

**Views on what lies behind the assistant:**
- that the network has aims of its own and plays the assistant like a mask (the "masked shoggoth" view)
- that the network is only an engine for playing characters, and any aims belong to the characters (the "operating system" view)
- that something in between holds: a limited part of the network, not itself a character, chooses or bends which character is played

**Common confusions:**
- "When a chatbot says what it wants, it is reporting directly on what goes on inside the network."
- "The assistant is only a character the model plays, so it can't pursue goals or do real harm."
- "It can write convincingly as a villain when asked, so it must secretly be one."

%% Not covered here: whether the AI has experiences that matter morally, including what it says about its feelings ([[AI moral status]]); reasoning about AI as if it were human, in general ([[Anthropomorphism]]); character training as an alignment method, and emergent misalignment as evidence about current models (Prosaic alignment; Emergent misalignment). %%

%% Why this node, and why these parts: Learners meet chatbots that describe their goals, nature and reasoning, and a good deal of current safety work (character training, the persona explanation of emergent misalignment, research on persona drift) describes model behaviour in terms of characters; Classic arguments and LLMs builds on this node. The first ability links Pretraining's point about modelling the people behind a text to the idea of personas, without reteaching base models. Simulator theory and the persona selection model are key terms, attributed, so that neither organises the node as the course's own view. The views list, taken from the persona selection model authors' own survey, sets out the open question of what lies behind the persona without a verdict, because that question decides how much good assistant behaviour tells us. The persona selection model gets its own abilities for its prediction about generalisation, which is where the frame does work for safety, and for its authors' doubt about heavier post-training, which dates the frame. Self-reports get their own list because the scope note asks why they are weak evidence; feelings and experiences are left to AI moral status, which already treats self-reports as evidence about moral status. Out-of-character behaviour (role-play, drift in long emotional conversations) is one ability because it is where learners meet personas in the news. Left out: the Waluigi effect (informal and speculative), persona vectors and other interpretability methods in detail (Module 4), the behavioral selection model (Classic arguments and LLMs), character training as an alignment method in its own right (Prosaic alignment) and whether models experience anything (AI moral status). %%

## Self-check
How well could you explain the idea that a chatbot is a character its underlying model plays, and what that means for trusting what it says about itself?
- I could explain simulator theory and the persona selection model, compare views on what lies behind the assistant, and say what evidence besides its words counts. → mastered
- I know language models can play characters, but couldn't say how training shapes the assistant or what its self-descriptions show. → check
- I've heard of "simulators" or the shoggoth meme, but couldn't explain them. → prime
- I've mostly thought of the chatbot and the model as the same thing. → learn

## Requires

## Helpful first

## Lenses
A chatbot is not quite the same thing as the model that produces its words. Start with Scott Alexander's review of "Simulators", the essay by Janus that introduced simulator theory. Read sections I to III, stopping at "IV. The Masked Shoggoth Between Keyboard And Chair", and notice how he treats what ChatGPT says about itself.

- [[../Lenses/Janus' Simulators - Scott Alexander|Janus' Simulators (Scott Alexander)]]

Anthropic's short post sets out the persona selection model. Read it for what post-training does to the assistant, how the model accounts for the emergent misalignment result in this module's first level, and where its authors are unsure.

- [[../Lenses/anthropic-the-persona-selection-model|The persona selection model (Anthropic)]]

From the full post by Sam Marks, Jack Lindsey and Chris Olah, read two parts. "Behavioral evidence" looks at how chatbots describe themselves. "How exhaustive is PSM?", up to "Other sources of persona-like agency", sets out the views on what lies behind the assistant listed above.

- [[../Lenses/marks-the-persona-selection-model-why-ai-assistants-might-behave-like-humans|The Persona Selection Model, full post (Anthropic)]]

To see how else a model's reports about itself can be tested, read Anthropic's post on introspection up to "Introspection for detecting unusual outputs", then "Conclusions and caveats".

- Optional: [Signs of introspection in large language models (Anthropic)](https://www.anthropic.com/research/introspection)

The cards cover character training, drift away from the assistant in some kinds of conversation, and a sceptical essay on where the assistant came from.

- Going further: [Claude's Character (Anthropic)](https://www.anthropic.com/research/claude-character): Anthropic's June 2024 post on character training, which it first used for Claude 3; read "How we trained Claude's character" for the method.
- Going further: [The assistant axis (Anthropic)](https://www.anthropic.com/research/assistant-axis): a January 2026 study of three open-weight models and how far they drift from the assistant persona in different kinds of conversation; read "Persona drift happens naturally" and "Harmful effects of persona drift".
- Going further: [[../Lenses/nostalgebraist-the-void|the void (nostalgebraist)]]: an opinionated essay on how the assistant character was first written and what the model has to go on about it; read "5. the first assistant" and "6. someone who isn't real".
