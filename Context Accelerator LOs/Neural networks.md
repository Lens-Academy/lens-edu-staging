---
id: a870343f-bd51-455a-8ecb-9988a941b3f0
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Have a non-technical picture of what a neural network is: many simple units arranged in layers, each passing numbers to the next through connections whose strengths training sets. The design is loosely inspired by the brain, but it isn't a copy of one. Know that "deep learning" means using networks with many layers, and why this decades-old idea only took over AI once there was enough compute and data to train large networks.

Nearly every frontier AI system today, including the language models that most AI risk worries center on, is a large neural network. A rough picture of what that means lets you follow technical talk about AI, and later topics on how models are trained and studied, without leaning on the misleading image of an artificial brain.

**What you'll be able to do:**
- When asked, say in two or three plain sentences what a neural network is, using the **key terms**.
- Given one of the **key terms**, or a sentence that uses it, say in a sentence what it means.
- When asked, name the **reasons neural networks took over**, and say in a sentence or two why the idea existed for decades before it worked well.
- Given one of the **common confusions**, or a new claim that makes the same mistake, say in a sentence or two what is wrong with it.

**Key terms:**
- neural network
- unit (artificial neuron)
- layer
- weights: the strengths of the connections
- deep learning
- architecture, such as the transformer

**Reasons neural networks took over:**
- more compute, especially GPUs
- much larger datasets
- AlexNet's 2012 image-recognition result as the turning point
- results that kept improving as networks and data grew
- one general method replacing many hand-built, task-specific systems

**Common confusions:**
- "Neural networks are simulations of the brain."
- "Neural networks are a recent invention."
- "Deep learning means the AI understands things deeply."
- "Language models are a different kind of AI from neural networks."
- "All AI is neural networks."

%% Not covered here: how training adjusts the weights ([[Machine learning]]); why modern AI is grown rather than programmed ([[Built vs. grown]]); how performance improves with compute and data ([[Scaling laws]]). %%

%% Why this node, and why these parts: We're including this node because nearly all the AI that the course worries about is a large neural network, and Module 3's nodes on training, and later interpretability, assume learners have a rough picture of one; many learners use "neural network" and "deep learning" without being able to say what they are. The key terms are the minimum vocabulary for that picture, at the level of saying what each means, with the transformer only as an example of an architecture since language models are their own node. The reasons for the takeover answer the scope note's "why they took over once there was enough compute and data", and are worth knowing because they show that progress came from scale and general methods more than from new insight into intelligence; we kept them as recall rather than history, so no dates beyond AlexNet. The confusions are the ones that most often distort non-technical talk: the brain analogy taken literally, the idea that this is new, reading "deep" as depth of understanding, and mixing up the categories of AI, neural network and language model. We left out how training works (Machine learning), why nobody fully understands the result (Built vs. grown), and the quantitative link between scale and performance, including the bitter lesson (Scaling laws). %%

## Self-check
How well could you explain to a friend what a neural network is, and why it became the main way to build AI?
- Easily. I could explain how one is put together and how training shapes it, and tell the story of how it took over. → mastered
- I could say roughly what one is, but not why it took over AI. → check
- I've heard of neural networks and deep learning, but I couldn't say what they are. → prime
- It's new to me. → learn

## Requires

## Helpful first
