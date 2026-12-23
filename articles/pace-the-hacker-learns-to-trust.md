---
title: "The Hacker Learns to Trust"
author:
  - "Ben Pace"
source_url: "https://www.lesswrong.com/posts/36fxiKdEqswkedHyG/the-hacker-learns-to-trust"
published: 2019-06-22
created: 2026-12-23
accessed: 2026-12-23
llm-review:
  date: 2026-12-23
  model: "sonnet"
  version: "article-qc-v1.6"
  source:
    fetched: 2026-12-23
    kind: "live"
description:
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

_This is a linkpost for some interesting discussions of info security norms in AI. I threw the post below together in 2 hours, just to have a bunch of quotes and links for people, and to have the context in one place for a discussion here on LW (makes it easier for [common knowledge](https://www.lesswrong.com/posts/9QxnfMYccz9QRgZ5z/the-costly-coordination-mechanism-of-common-knowledge) of what the commenters have and haven't seen). I didn't want to assume people follow any news on LW, so for folks who've read a lot about GPT-2 much of the post is skimmable._

## Background on GPT-2 ^background-on-gpt-2

In February, OpenAI wrote [a blogpost announcing GPT 2](https://openai.com/blog/better-language-models/):

> We’ve trained a large-scale unsupervised language model which generates coherent paragraphs of text, achieves state-of-the-art performance on many language modeling benchmarks, and performs rudimentary reading comprehension, machine translation, question answering, and summarization—all without task-specific training.

This has been a very important release, not least due to it allowing fans to try (and fail) to [write better endings to Game of Thrones](https://towardsdatascience.com/openai-gpt-2-writes-alternate-endings-for-game-of-thrones-c9be75cd2425). Gwern used GPT-2 to write [poetry](https://www.gwern.net/GPT-2) and [anime](https://www.thiswaifudoesnotexist.net/index.html). There have been many Medium posts on GPT-2, [some very popular](https://towardsdatascience.com/openais-gpt-2-the-model-the-hype-and-the-controversy-1109f4bfd5e8), and at least one Medium post [on GPT-2 written by GPT-2](https://medium.com/comet-ml/this-machine-learning-medium-post-does-not-exist-c4705215b4a0). There is a subreddit where all users are copies of GPT-2, and they imitate other subreddits. It got too meta when the subreddit imitated [another subreddit about people play-acting robots-pretending-to-be-humans](https://slatestarcodex.com/2019/06/20/if-only-turing-was-alive-to-see-this/). [Stephen Woods](https://medium.com/@ysaw) has lots of examples including food recipes.

Here in our rationality community, we created [user GPT-2](https://www.lesswrong.com/users/gpt2) trained on the entire corpus of LessWrong comments and posts and released it onto the comment section on April 1st (a user who we [warned](https://www.lesswrong.com/posts/cxpZYswq5QvfhTEzF/user-gpt2-has-a-warning-for-violating-frontpage-commenting) and then [banned](https://www.lesswrong.com/posts/7xJiotzeonZaAbgSp/user-gpt2-is-banned)). And Nostalgebraist [created a tumblr](https://uploadedyudkowsky.tumblr.com/) trained on the entire writings of Eliezer Yudkowsky (sequences+HPMOR), where Nostalgebraist picked their favourites to include on the Tumblr.

There was also very interesting analysis on LessWrong and throughout the community. The post that made me think most on this subject is Sarah Constantin's [Humans Who Are Not Concentrating Are Not General Intelligences](https://www.lesswrong.com/posts/4AHXDwcGab5PhKhHT/humans-who-are-not-concentrating-are-not-general). Also see SlateStarCodex's [Do Neural Nets Dream of Electric Hobbits?](https://slatestarcodex.com/2019/02/18/do-neural-nets-dream-of-electric-hobbits/) and [GPT-2 As Step Toward General Intelligence](https://slatestarcodex.com/2019/02/19/gpt-2-as-step-toward-general-intelligence/), plus my teammate jimrandomh's [Two Small Experiments on GPT-2](https://www.lesswrong.com/posts/s9sDyZ9AA3jKbM7DY/two-small-experiments-on-gpt-2).

However, these were all using a nerfed version of GPT-2, which only had 175 million parameters, rather than the fully trained model with 1.5 billion parameters. (If you want to see examples of the full model, see the initial announcement posts for [examples with unicorns and more](https://openai.com/blog/better-language-models/).)

**Reasoning for only releasing a nerfed GPT-2 and response**

OpenAI writes:

> Due to our concerns about malicious applications of the technology, we are not releasing the trained model.

While the post includes some discussion of how specifically GPT-2 could be used maliciously (e.g. automating false clickbait news, automated spam, fake accounts) the key line is here.

> This decision, as well as our discussion of it, is an experiment: while we are not sure that it is the right decision today, we believe that the AI community will eventually need to tackle the issue of publication norms in a thoughtful way in certain research areas.

Is this out of character for OpenAI - a surprise decision? Not really.

> Nearly a year ago we wrote in the [OpenAI Charter](https://blog.openai.com/openai-charter/): “we expect that safety and security concerns will reduce our traditional publishing in the future, while increasing the importance of sharing safety, policy, and standards research,” and we see this current work as potentially representing the early beginnings of such concerns, which we expect may grow over time.

> Other disciplines such as biotechnology and cybersecurity have long had active debates about responsible publication in cases with clear misuse potential, and we hope that our experiment will serve as a case study for more nuanced discussions of model and code release decisions in the AI community.

**Public response to decision**

There has been discussion in news+Twitter, see [here](https://www.skynettoday.com/briefs/gpt2) for an overview of what some people in the field/industry have said, and what the news media has written. The main response that's been selected for by news+twitter is that OpenAI did this primarily as a publicity stunt.

For a source with a different bias than the news and Twitter (which selects heavily for anger and calling out of norm violation), I've searched through all Medium articles on GPT-2 and copied here any 'most highlighted comments'. Most posts actually didn't have any, which I think means they haven't had many viewers. Here are the three I found, in chronological order.

[OpenAI's GPT-2: The Model, The Hype, and the Controversy](https://towardsdatascience.com/openais-gpt-2-the-model-the-hype-and-the-controversy-1109f4bfd5e8)

> As ML researchers, we are building things that affect people. Sooner or later, we’ll cross a line where our research can be used maliciously to do bad things. Should we just wait until that happens to decide how we handle research that can have negative side effects?

[OpenAI GPT-2: Understanding Language Generation through Visualization](https://towardsdatascience.com/openai-gpt-2-understanding-language-generation-through-visualization-8252f683b2f8)

> Soon, these [deepfakes](https://en.wikipedia.org/wiki/Deepfake) will become personal. So when your mom calls and says she needs \$500 wired to the Cayman Islands, ask yourself: Is this really my mom, or is it a language-generating AI that acquired a [voice skin](https://www.americaninno.com/boston/funding-boston/cambridge-voice-skins-startup-modulate-raises-2m-in-seed-funding/) of my mother from that Facebook video she posted 5 years ago?

[GPT-2, Counting Consciousness and the Curious Hacker](https://medium.com/@NPCollapse/gpt2-counting-consciousness-and-the-curious-hacker-323c6639a3a8)

> _If we have a system charged with detecting what we can and can’t trust, we aren’t removing our need to invest trust, we are only moving our trust from our own faculties to those of the machine._

I wrote this linkpost to discuss the last one. See below.

## Can someone else just build another GPT-2 and release the full 1.5B parameter model? ^can-someone-else-just

From the initial OpenAI announcement:

> We are aware that some researchers have the technical capacity to reproduce and open source our results. We believe our release strategy limits the initial set of organizations who may choose to do this, and gives the AI community more time to have a discussion about the implications of such systems.

Since the release, one researcher has tried to reproduce and publish OpenAI's result. Google has a program called TensorFlow Research Cloud that gives loads of free compute to researchers affiliated with various universities, which let someone train an attempted copy of GPT-2 with 1.5 billion parameters. They [say](https://medium.com/@NPCollapse/replicating-gpt2-1-5b-86454a7f26af):

> I really can’t express how grateful I am to Google and the TFRC team for their support in enabling this. They were incredibly gracious and open to allowing me access, without requiring any kind of rigorous, formal qualifications, applications or similar. I can really only hope they are happy with what I’ve made of what they gave me.

> ...I estimate I spent around 200 hours working on this project.... I ended up spending around 600–800€ on cloud resources for creating the dataset, testing the code and running the experiments

That said, it turned out that the copy [did not match up in skill level](https://medium.com/@NPCollapse/addendum-evaluation-of-my-model-e6734b51a830?postPublishedType=initial), and is weaker even than the nerfed model OpenAI released. The person who built it says (1) they think they know how to fix it and (2) releasing it as-is may still be a helpful "shortcut" for others interested in building a GPT-2-level system; I don't have the technical knowledge to assess these claims, and am interested to hear from others who do.

During the period where people didn't know that the attempted copy was not successful, the person who made the copy wrote a long and interesting post [explaining their decision to release the copy](https://medium.com/@NPCollapse/gpt2-counting-consciousness-and-the-curious-hacker-323c6639a3a8) (with multiple links to LW posts). It discussed reasons why this specific technology may cause us to better grapple with misinformation on the internet that we hear. The author is someone who had a strong object level disagreement with the policy people at OpenAI, and had thought pretty carefully about it. However, it opened thus:

> _Disclaimer: I would like it to be made very clear that I am absolutely 100% open to the idea that I am wrong about anything in this post. I don’t only accept but explicitly request arguments that could convince me I am wrong on any of these issues. If you think I am wrong about anything here, and have an argument that might convince me,_ _**please**_ _get in touch and present your argument. I am happy to say “oops” and retract any opinions presented here and change my course of action._

> _As the saying goes: “When the facts change, I change my mind. What do you do?”_

> _TL;DR: I’m a student that replicated OpenAI’s GPT2–1.5B. I plan on releasing it on the 1st of July. Before criticizing my decision to do so, please read my arguments below. If you still think I’m wrong, contact me on Twitter @NPCollapse or by email (thecurioushacker@outlook.com) and convince me. For code and technical details, see_ _[this post](https://medium.com/@NPCollapse/replicating-gpt2-1-5b-86454a7f26af)._

And they later said

> \[B\]e assured, I read every single comment, email and message I received, even if I wasn’t able to respond to all of them.

On reading the initial post I was genuinely delighted to see such pro-social and cooperative behaviour from the person who believed OpenAI was wrong. They considered unilaterally overturning OpenAI's decision but instead chose to spend 11,000 words explaining their views and a month reading others' comments and talking to people. This, I thought, is how one avoids falling prey to Bostrom's [unilateralist curse](https://nickbostrom.com/papers/unilateralist.pdf).

Their next post [The Hacker Learns to Trust](https://medium.com/@NPCollapse/the-hacker-learns-to-trust-62f3c1490f51) was released 6 days later, where they decided not to release the model. Note that they did not substantially change their opinions on the object level decision.

> I was presented with many arguments that have made me reevaluate and weaken my beliefs in some of the arguments I presented in my last essay. There were also many, maybe even a majority of, people in full support of me. Overall I still stand by most of what I said.

> ...I got to talk to Jack Clark, Alec Radford and Jeff Wu from OpenAI. We had a nice hour long discussion, where I explained where I was coming from, and they helped me to refine my beliefs. They didn’t come in accusing me in any way, they were very clear in saying they wanted to help me gain more important insight into the wider situation. For this open and respectful attitude I will always be grateful. Large entities like OpenAI often seem like behemoths to outsiders, but it was during this chat that it really hit me that they were people just like me, and curious hackers to boot as well.

> I quickly began to understand nuances of the situation I wasn’t aware of. OpenAI had a lot more internal discussion than their [blog post](https://openai.com/blog/better-language-models/) made it seem. And I found this reassuring. Jack in particular also gave me a lot of valuable information about the possible dangers of the model, and a bit of insight into the workings of governments and intelligence agencies.

> After our discussion, I had a lot to think about. But I still wasn’t really convinced to not release.

They then talked with Buck from MIRI (author of [this](https://www.lesswrong.com/posts/4QemtxDFaGXyGSrGD/other-people-are-wrong-vs-i-am-right) great post). Talking with Buck led them to their new view.

> \[T\]his isn’t just about GPT2. What matters is that at some point in the future, someone _will_ create something truly dangerous and there need to be commonly accepted safety norms _before_ that happens.

  

> We tend to live in an ever accelerating world. Both the industrial and academic R&D cycles have grown only faster over the decades. Everyone wants “the next big thing” as fast as possible. And with the way our culture is now, it can be hard to resist the pressures to adapt to this accelerating pace. Your career can depend on being the first to publish a result, as can your market share.

> We as a community and society need to combat this trend, and create a healthy cultural environment that allows researchers to _take their time_. They shouldn’t have to fear repercussions or ridicule for delaying release. Postponing a release because of added evaluation should be the norm rather than the exception. We need to make it commonly accepted that we as a community respect others’ safety concerns and don’t penalize them for having such concerns, _even if they ultimately turn out to be wrong_. If we don’t do this, it will be a race to the bottom in terms of safety precautions.

  

> We as a community of researchers and humans need to trust one another and respect when one of us has safety concerns. We need to extend understanding and offer help, rather than get caught in a race to the bottom. And this isn’t easy, because we’re curious hackers. Doing cool things fast is what we do.

The person also came to believe that the AI (and AI safety) community was much more helpful and cooperative than they'd expected.

> The people at OpenAI and the wider AI community have been incredibly helpful, open and thoughtful in their responses to me. I owe to them everything I have learned. OpenAI reached out to me almost immediately to talk and they were nothing but respectful and understanding. The same applies to Buck Shlegeris from MIRI and many other thoughtful and open people, and I am truly thankful for their help.

> I expected a hostile world of skepticism and competition, and there was some of that to be sure. But overall, the AI community was open in ways I did not anticipate. In my mind, I couldn’t imagine people from OpenAI, or MIRI, or anywhere else actually wanting to talk to me. But I found that was wrong.

> So this is the first lesson: The world of AI is full of smart, good natured and open people that I shouldn’t be afraid of, and neither should you.

Overall, the copy turned out not to be strong enough to change the ability for malicious actors to automate spam/clickbait, but I am pretty happy with the public dialogue and process that occurred. It was a process whereby, in a genuinely dangerous situation, the AI world would not fall prey to Bostrom's [unilateralist's curse](https://nickbostrom.com/papers/unilateralist.pdf). It's encouraging to see that process starting to happen in the field of ML.

I'm interested to know if anyone has any different takes, info to add, or broader thoughts on information-security norms.

_Edited: Thanks to 9eB1 for pointing out how nerfed the copy was, I've edited the post to reflect that._
