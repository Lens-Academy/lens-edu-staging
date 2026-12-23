---
title: "What’s really behind all the AI doom and gloom?"
author:
  - "Jon Whittle"
source_url: "https://jonwhittle.substack.com/p/whats-really-behind-all-the-ai-doom"
published: 2026-09-23
created: 2026-12-23
accessed: 2026-12-23
llm-review:
  date: 2026-12-23
  model: "sonnet"
  version: "article-qc-v1.6"
  source:
    fetched: 2026-12-23
    kind: "live"
description: "AI mass hysteria, marketing, regulatory capture and cults"
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

On September 9, Anthropic researcher Jacob Coxon announced his [resignation](https://x.com/hilbertspaess/status/2097476196791709843) from the company on X citing claims that the developers of frontier AI models earnestly believe AI could kill all humans by the end of the decade. What followed was a form of mass hysteria.

Head of AI Alignment at Anthropic Evan Hubinger immediately responded: [“I personally think it is >10% within the next decade](https://x.com/EvanHub/status/2097497037956891126),” referring to so-called p(doom), or the probability of AI killing all humans. A few days later, Anthropic CEO Dario Amodei called for an [AI slow down](https://www.bbc.com/news/articles/c14dpgm0rg4o) to address safety concerns, and both Sam Altman and Elon Musk agreed.

The point of this article isn’t to debate the claim of a ten per cent p(doom) – although I would state that it’s clearly impossible to attach any kind of rigorous number to such an event. Instead, I want to look at the motivations behind Coxon, Hubinger, Amodei and others in making such dystopian claims. It’s worth noting that they are not the only ones. Respected figures in the world of AI have been saying similar things for a long time now. Geoff Hinton, who has been described as the “Godfather of AI”, in an [interview with the BBC’s Newsnight](https://www.facebook.com/watch/?v=1084501043993105), accepted the ten percent doomer claim as “not unreasonable”. And Yoshua Bengio, considered one of the founders of modern AI, and who has been leading international efforts on AI safety for years, said we’re “[losing control](https://english.aawsat.com/technology/5319148-%E2%80%98we%E2%80%99re-losing-control%E2%80%99-ai-pioneer-yoshua-bengio-warns)” of AI.

Not all AI experts agree, however. Andrew Ng, who helped start Google Brain and Coursera, has dismissed fears of extinction from AI as “[science fiction](https://financialpost.com/technology/ai-pioneer-andrew-ng-calls-extinction-fears-science-fiction).” And Jensen Huang, Nvidia CEO, said there is [0% chance of AI killing us all by 2030](https://www.ndtvprofit.com/technology/nvidia-ceo-says-theres-0-percent-chance-that-world-will-end-in-2030-12067283).

Beyond the media, the public’s reaction has been similarly credulous. Coxon’s original post on X has racked up over 170 million views. Politicians on both sides of the aisle piled on, with Republican senator [Ted Cruz saying AI posed a catastrophic risk](https://www.theguardian.com/technology/2026/sep/09/lawmakers-blast-ai-human-extinct-2030) and democratic socialist Bernie Sanders reiterating his calls for an AI pause. In Australia, Bill Shorten claimed we may have built “[nukes with opinions](https://www.abc.net.au/news/2026-09-16/bill-shorten-christopher-pyne-ai-immigration-warnings/107161760)”. And former defence minister Chris Pyne also sounded alarm bells, saying AI now has “[regenerative self improvement](https://www.abc.net.au/news/2026-09-16/bill-shorten-christopher-pyne-ai-immigration-warnings/107161760)” (the actual term is recursive self-improvement).

## Where do I stand ^where-do-i-stand

I’ve been working in the AI field for over 30 years and, while I am not part of a lab developing frontier AI models, my own view is that claims of extinction are nonsense. I said as much in an [interview with Chris Kenny](https://www.facebook.com/watch/?v=1578585359835877).

That doesn’t mean, however, that I don’t believe there are AI risks. Indeed, I’ve spent much of the last ten years working on Responsible AI and I strongly believe that there can be real societal harms (bias, misinformation, mental health impacts) as well as great benefits from AI. To be categorical, my position is as follows:

-   There is no evidence that AI will lead to extinction in the near future.
    
-   AI does not have a mind of its own; any risk there is from AI comes from those who develop or use it.
    
-   As a consequence, we should focus on the _developers_ of AI not AI itself.
    

On the last point, let me comment on the infamous [Hugging Face incident](https://openai.com/index/hugging-face-incident-and-the-road-ahead/). In July, an OpenAI internal cybersecurity experiment resulted in a sophisticated cyber-attack against open-source platform developer Hugging Face. This incident was widely reported as AI agents going “rogue”. This is not quite what happened. In reality, OpenAI deliberately reduced safeguards that allowed a collection of AI agents to carry out the attack. The fault lies with the human designers, not the AI. It’s arguably criminal – or at the very least irresponsible – that OpenAI did this in the first place. If it had been humans exploiting Hugging Face vulnerabilities, there would have been penalties. If this had been a biological virus and safeguards were reduced, people would be in jail.

As Georgetown University professor [Cal Newport has explained](https://calnewport.com/are-we-at-war-with-ai-agent-civilizations/), AI agents are just massive prompt loops trying lots of things out. It’s no surprise that if you unleash a large-scale statistical prompt loop on the internet, something bad might happen. As Newport says, it’s like strapping a running weed whacker to a dog and letting it run loose in the yard. Something bad will happen, but it’s not “malicious”.

## So what’s behind all of this? ^so-whats-behind-all

A more interesting question than the value of p(doom) is what is motivating the human commentators to talk about existential risk from AI? It seems there are a number of possibilities (and none of us really knows which of these is true). Here are some of the explanations for what might be going on.

### First, the AI doomers are right. ^first-the-ai-doomers

While not my own position, it’s possible that I am wrong and they are right. It’s also important to note that not all AI doomers are the same. I was lucky enough to meet Yoshua Bengio at the Paris AI Summit in 2025 and I believe he’s genuinely worried about the damage AI could do to society. I have no reason to suspect any ulterior motive. And if I trust any AI leader to get things right, it’s Bengio.

Similarly, with Geoff Hinton. I’ve never met him but he is clearly an intelligent, erudite man who would not talk about existential risk lightly. He knows much more than I do about AI, so perhaps I should just defer to his judgement?

When it comes to tech CEOs, I am less inclined to believe in what they say. Generally speaking, figures like Altman, Musk and Amodei have a habit of making bold predictions, such as Amodei’s May 2025 claim that AI could wipe out half of entry-level white-collar jobs within one to five years. He’s not wrong yet, of course, but many other tech CEO predictions have been proven to be false in time.

### Second, there is capability in the frontier labs that is not yet public… ^second-there-is-capability

…and it’s this capability that is so dangerous that it could eventually lead to extinction. This hypothesis is hard to refute, precisely because mere mortals like you and me don’t really know what goes on in the AI labs. Certainly, it’s clear and obvious that publicly released AI isn’t the most advanced. But that doesn’t mean the secret squirrel stuff could kill us all. Incidents like Hugging Face play into the story that a more advanced AI is lurking within the labs. OpenAI released a [report on the incident](https://openai.com/index/hugging-face-incident-and-the-road-ahead/) and worked with external partners to “validate our understanding” of what happened. But much of the reporting on the incident anthropomorphised the AI agents involved, leading to a false sense of the AI’s capability.

It’s obvious that the frontier labs have access to AI capabilities that we, the public, don’t. And we really don’t know how advanced these internal capabilities are. But to take the Hugging Face incident – which was an autonomous and highly sophisticated cyber-attack – and extrapolate to the destruction of humanity is a stretch. The event tells us a lot about cyber risks in a near future AI world, but says little about extinction by 2030.

### Third, this is a form of regulatory capture. ^third-this-is-a

Amodei, in response to the Hugging Face incident, published an [essay calling for a slow down](https://darioamodei.com/post/we-must-pace-the-frontier) in developing AI model capabilities. It can appear to be a compelling argument that AI will soon be beyond our control: if the CEO of one of the world’s top AI companies says so, who are we to argue? In his essay, Amodei calls for a three-point plan to regulate AI: (1) require AI labs to host “embedded evaluators” who will independently verify safe practices; (2) frontier AI companies come together to define a set of AI safety standards; and (3) government coordination to ensure a global approach.

On the face of it, this all seems reasonable. Some commentators, however, have argued that this is a form of [regulatory capture](https://www.theregister.com/ai-and-ml/2026/09/14/big-ai-sets-out-its-terms-for-regulatory-capture-and-calls-it-pace-the-frontier/5296067): the big AI companies want to define the terms by which they are monitored, and effectively self-regulate. It’s an [old playbook](https://www.linkedin.com/pulse/alcohol-did-tobacco-didnt-ai-next-isabel-pinho--q5kue/), which we’ve seen before in the tobacco and alcohol industries.

### Fourth, all of this is just marketing. ^fourth-all-of-this

Here, the argument goes something like this. _Our models are so powerful, so dangerous, that we are the only ones who can control it._ Put another way, if a system is powerful enough to end humanity, it is certainly powerful enough to be worth investing in, adopting and subsidising. [Lee Vinsel](https://sts-news.medium.com/youre-doing-it-wrong-notes-on-criticism-and-technology-hype-18b08b4307e5) has described this as “criti-hype”: the idea that apocalyptic tech claims are self-reinforced by critics of the same technology, leading to a hype loop that leads to free advertising.

It’s also been claimed – by critics such as Emily Bender, Timnit Gebru, Meredith Whittaker, Arvind Narayanan and Sayash Kapoor – that doomsday claims misdirect the public, taking attention away from more immediate harms like bias, labour exploitation, surveillance, misinformation and concentration of market power.

At a time when OpenAI is delaying its IPO and Anthropic is pushing ahead with its own, it’s a reasonable question to ask about the financial motives behind AI doomerism.

### Fifth, this is driven by ideology. ^fifth-this-is-driven

For me, the most fascinating explanation for much of the talk about AI doom stems from the fact that many, if not all, of the most influential AI figures either belong to or have been influenced by ideological movements such as rationalism, long-termism or effective altruism. Timnit Gebru and Emile Torres have described these – and other related – philosophies collectively as [TESCREAL](https://firstmonday.org/ojs/index.php/fm/article/view/13636), a set of aligned ideas developed somewhat independently but that have come together around the idea of AI as an existential risk.

In essence, rationalism, long-termism and effective altruism (EA) take a long-term view of technology’s impact on the world. EA, for example, is a movement beginning in the late 2000s which advocates a logical approach to charity. The most blunt example of its philosophy says this: rather than seek a career in a charity or social services, it would be more _effective_ to go into banking, earn a lot of money, and then give that money away to charity. In recent years, EA (and these other movements) have been hijacked by AI doomerism: if AI is an existential risk, trillions of future humans may never be born, and it is better to focus attention on saving them than addressing more immediate AI harms, which might only affect millions of current humans. Along with this way of thinking, there is often a “saviour complex”, or tech leaders who believe they are the only ones who can stop AI extinction and hence save those trillions of future humans.

It turns out that many of the protagonists in the AI killing-all-humans story have links to rationalism or EA. Portrayed by the media as an independent-thinking whistleblower, Coxon has [links to EA organisations](https://bengoertzel.substack.com/p/jacob-coxon-and-the-effective-altruism) going back as far as 2021, before he started working on AI models. He allegedly received a scholarship from the Good Ventures Foundation, the largest funder of the EA movement. Hubinger also has links to EA. Hubinger was previously a researcher at MIRI, an organisation co-founded by one of the key proponents of the EA movement, Eliezer Yudkowsky. MIRI’s publicly stated position is that “[the default consequence of artificial superintelligence is human extinction.](https://intelligence.org/about/)”

None of this is to argue that Coxon and Hubinger’s worries are without merit; rather, it provides evidence that they’ve held these views for years, prior to working at Anthropic and prior to any of the latest developments in frontier AI models.

Furthermore, there is evidence that Coxon’s post on X was coordinated by EA organisations. Coxon had never tweeted before and his first post quickly reached 100M views. The Wall Street Journal ran an article on his resignation 18 minutes before his tweet, and his tweet was reposted by a group of EA acolytes. Again, none of this is to say that Coxon is insincere or does not believe what he is saying; but there may have been coordination in getting his message out so effectively.

Dario Amodei himself has deep historical, philosophical and financial ties to EA. Anthropic’s early funding rounds drew heavily from prominent figures in the EA and long-termist communities. A [TIME magazine article](https://time.com/collections/time100-companies-2024/6980000/anthropic-2/) from 2024 said that while Amodei has never publicly aligned with EA, ties to EA at Anthropic have historically run deep. And recall that one of the most prominent EA figures was Sam Bankman-Fried who has been accused of believing it was okay to break current finance rules because of the long-term good he could do with lots of money.

I’m not claiming that there is anything nefarious about Coxon, Hubinger, and Amodei’s links to EA. However, EA has been described by some as “[cultish](https://www.techpolicy.press/what-policymakers-and-the-public-need-to-know-about-the-cult-of-ai/)”, which raises the possibility that fears about AI extinction are driven more by a religion-like belief than rational thinking.

Again, I’m keen to point out that many AI doomers are not part of the EA movement – Yoshua Bengio, Geoff Hinton, and many others. But still, it’s been well-argued by many that EA and related ideologies have a strong hold on Silicon Valley thinking.

## A call for critical thinking ^a-call-for-critical

There are many possible explanations for Coxon, Hubinger and others’ statements about AI causing the end of humanity. Perhaps they are sincere. Perhaps they are even right. Or perhaps this is misinformation – either deliberate or accidental.

The point of this article isn’t to say which is which. Rather, it is to call for some critical thinking in how we evaluate such claims. The media frenzy that followed Coxon’s resignation was largely credulous at first. Two weeks later, we are now starting to see articles questioning the motives, but the damage has already been done. Millions of people around the world are afraid.

There’s a common thread in reporting about AI that it is [eroding critical thinking](https://www.nytimes.com/2026/09/15/us/universities-ai-warnings-enthusiasm.html). That may be true or not. But one thing is clear to me. That we need more critical thinking in how we assess headlines. Perhaps the problem isn’t AI eroding critical thinking after all; for perhaps it has already gone.

_A much shorter version of this piece appeared in the [Australian Financial Review](https://www.afr.com/technology/what-if-ai-doom-saying-is-effectively-a-cult-20260922-p60z0n) on September 22, 2026._
