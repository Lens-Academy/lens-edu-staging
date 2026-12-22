---
id: '468e6e9e-e975-4b3d-8dd9-829d57a65962'
title: "In this module"
tldr: "Counts of AI safety research agendas differ a lot, depending on what is counted. This unit looks at what a research agenda is, where different agendas come from, how maps of the field classify them, and how agendas relate to each other. No classification is the correct one, so ask what you want to use one for."
reading_minutes: 11
tutor_minutes: 0
tags:
  - wip
---
%% Text from intros.docx (21 Dec 2026). %%

#### Text
content::
How many AI safety research agendas do you think there are? 20? 100? 500?

Take a moment to think about it. How would you actually go about counting them? What would you count as a separate agenda? Would everyone else count the same things?

People have tried to do this, and here are some of the numbers they came up with:

- The [Shallow Review of Technical AI Safety](https://shallowreview.ai/) (2025) identifies over 80 research agendas, covering more than 800 papers and posts published within a single year.

- The [AI Safety Agendas Map](https://aisafetyagendas.com/) (2026) identifies 58 research agendas across 12 research areas.

- The [MIT AI Risk Mitigation Repository](https://airisk.mit.edu/ai-risk-mitigations) counts something slightly different: 2,206 proposed ways of reducing AI risks, collected from 47 frameworks.

Why are these numbers so different? What exactly are we counting in each case?

You probably already have the term *research agenda* in your active vocabulary. But there is quite a lot to unpack around this familiar term.

In Unit 4, we will look at four questions: what counts as a research agenda, where different agendas come from, how we can map them, and how we can think about them and their relationships ourselves.

\## 4.1 What even is a research agenda?

When there are hundreds of things to make sense of, it would be nice to have a few categories to put them into.

We did something similar in Unit 1, when we grouped different views on AI development into three categories, and in Unit 2, when we introduced four categories of success. Remember that some interventions contributed to several definitions of success? We knew this would happen. We wanted a frame that was easy to remember and useful to think with.

We start this section with three readings: two short ones, and a ten-minute one on what researchers mean by a research agenda. Then come four examples of research agendas and a discussion of what counts as one.

The first reading introduces a very simple frame. There are two broad things we can do in AI safety: we can try to delay or prevent the development of dangerous AI, and we can try to figure out how to build safe AI.

Can we put all research agendas into these two buckets? Well, some of them already seem to belong in both.

The second reading picks up where we left off in Unit 3. There is a gap between our theoretical understanding of intelligence and what we know from studying existing AI systems. There are different ways to try to close this gap, and researchers disagree on which ones we should prioritise.

To see what these different ways might look like, we selected four examples:

- **The Learning-Theoretic Agenda (2018).** Vanessa Kosoy expects progress to come from developing a general mathematical theory of intelligence. We start with highly idealised models, obtain results within them, and gradually relax their assumptions.

- **Emergent Misalignment (2025).** Remember the paper from Unit 3? Here, we look at what happened after its publication. The researchers had discovered something surprising, and now they had a whole set of questions about why it happens, when it happens, and how far the results generalise.

- **Developmental Interpretability (2023).** What if we try to develop mathematical theory and empirical understanding together from the outset? Here, researchers use phase transitions during neural network training to establish a connection between the two.

- **UK AISI's Alignment Team Research Agenda (2025).** What if we start by asking what evidence we would need to make a convincing argument for the safety of an AI system? The team proposes using safety case sketches to identify missing pieces of evidence and coordinate the research needed to obtain them.

As you read these examples, notice how different the agendas themselves are. They differ in what their authors believe, what they expect to happen, and what they consider worth investigating. But there is something else. What Kosoy calls a research agenda and what the AISI team calls a research agenda are quite different kinds of things.

We spend the final eight-minute reading exploring this observation. What else do people call research agendas? Where are the boundaries of this concept?

This brings us back to classification. When we classify research agendas, we have considerable freedom in choosing what to classify them by. And we can make that choice based on what we want to find out.

Keep this in mind when you encounter different classifications of AI safety research. You can also construct your own, and there are perfectly good reasons to do so.

\## 4.2 Where do different agendas come from?

OK, so how did we end up with hundreds of research agendas that are so different from one another?

We spend about 15 minutes on this question across four short readings.

We start with *Two notes on history*, looking at how research on sparse autoencoders and AI control developed. These are not supposed to be representative examples of how research agendas emerge. We simply want you to see a couple of ways in which it can happen.

We then look at three things that can lead researchers to pursue different research directions.

First, what counts as progress? Think back to Kosoy's agenda. A theorem about a highly idealised learning agent might be a valuable result even if it tells us nothing new about the behaviour of contemporary language models. For someone working on emergent misalignment, a valuable result might look very different. Why?

Second, researchers have different expectations about the future. What risks do they expect to encounter? When do they expect to encounter them? What opportunities do they expect to have to address them? These expectations affect which research questions they consider worth spending time on today.

And even if two researchers agree on which problem is most important, they can disagree on what to do about it. We look at scheming as an example. Should we try to prevent it during training? Detect it? Figure out how to use a potentially scheming model safely?

Remember how many disagreements about fundamental questions we encountered in the previous units. Here, you can see how the consequences of these disagreements propagate through the field. They affect what people investigate, how they investigate it, and what they consider a successful result.

This is a large part of the explanation for why we have so many research agendas and why they are so diverse.

\## 4.3 Maps of the AI Safety research landscape

So, knowing all this, can we still make a useful map of the field?

This section contains three short readings (eight minutes in total) and two interactive resources that you can spend considerably more time exploring.

We start by looking at some of the difficulties you will encounter if you try to classify research agendas. You choose a basis for your classification, start putting agendas into groups, and discover that they overlap. Some of your groups contain very different kinds of things. Some agendas turn out to be parts of other agendas.

Let's see how other people have dealt with this.

We introduce two existing maps:

- The **Shallow Review of Technical AI Safety**, where you can explore technical AI safety research through different classifications based on problems, target cases, and approaches.

- The **MIT AI Risk Mitigation Repository**, where you can explore proposed interventions according to their goals, mechanisms, who can implement them, which risks they address, and other properties.

The estimated reading time for the text introducing these resources is three minutes. But please do follow the links and spend some time exploring them. We would suggest at least 15 minutes. You could easily spend three hours there, though at that point you might want to make yourself stop.

Find a few agendas you already know. See what they are grouped with. Switch between different views. Look at what information the authors thought was worth collecting and displaying. Find a category that seems particularly interesting to you and see what else belongs to it.

We classify things because we want to notice patterns. See what patterns you can notice using these maps.

We finish the section with a short reading on the limitations of maps. In particular, knowing where an agenda sits on a map doesn't necessarily tell you much about why researchers expect it to contribute to AI safety.

Remember the theory of change framework from Unit 2? It works quite well for thinking about research agendas. But many agendas don't have an explicitly articulated theory of change, and for some of them, reconstructing one is surprisingly difficult.

By the way, if you are looking for a project for your mastermind group, consider doing precisely this. Pick an agenda or a group of related agendas, reconstruct their theories of change, check your understanding with the researchers working on them, and publish the result. This is something other people in the field could find genuinely useful.

\## 4.4 Thinking about research agendas

Given everything we have discussed so far, how do we think about research agendas?

In this final six-minute reading, we look at the kinds of relationships that can exist between them.

Some agendas rely on conflicting assumptions. Some complement each other. Some depend on progress within other agendas. Think, for example, about how progress in evaluations could affect what we can do with AI control.

And sometimes it takes quite a bit of work to even establish how two agendas relate to each other. How do we compare research on the objectives of individual AI agents with research on the gradual disempowerment of humanity? The two research programmes describe risks using different conceptual frameworks. Can we establish which of their assumptions are compatible? Can results from one be useful to the other?

These relationships are often not explicitly described anywhere. You might need to reconstruct them yourself, sometimes by piecing together assumptions from several different texts.

This is something we would like you to practise when thinking about the research landscape.

\## What we want you to take away

You probably knew the term *research agenda* before starting this unit. We hope you will notice how much there was to know around this one familiar term.

And, more importantly, what can you now do with this knowledge?

Suppose you want to choose a research project. You have some ideas about which risks are particularly important, but you haven't yet figured out what to work on. You don't want to start in a vacuum. You want to build on existing research and produce something other researchers can build on.

You might find it useful to group existing agendas according to your own expectations about AI development, or according to what kinds of results you think would be particularly valuable. You can do this yourself. You now know some of the difficulties you are likely to encounter and have seen how other people have approached them.

Or you might want to explore an existing map. Perhaps there is a whole group of agendas that, given your expectations about AI, seems particularly important to you. What research is happening within that group? What do these agendas have in common? What distinguishes them?

One thing we would encourage you not to do with the materials in this unit is to try to figure out which classification is the correct one.

Of course, we can come up with a terrible classification of AI safety research agendas. But coming up with a universally good one is much harder. Different classifications help us see different things. Before deciding whether a classification is good, ask yourself what you want to use it for.

And here is something else we would like you to think about. Imagine you could come into the AI safety field and reorganise all its research agendas however you wanted. What would you actually change?

Which aspects of the current structure are unnecessarily confusing? Which ones are inconvenient but exist for a good reason? What would we lose if we tried to put everything into one neat, consistent structure?

Much of this unit is about noticing what there is to see. We hope you will come away with a better idea of what you can know about research agendas, a broader picture of what kinds of research are happening in AI safety, and perhaps a few directions you would like to explore further.
