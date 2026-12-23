---
title: "Artificial Intelligence Research Needs Responsible Publication Norms"
author:
  - "Rebecca Crootof"
source_url: "https://www.lawfaremedia.org/article/artificial-intelligence-research-needs-responsible-publication-norms"
published: 2019-10-24
created: 2026-12-23
accessed: 2026-12-23
llm-review:
  date: 2026-12-23
  model: "sonnet"
  version: "article-qc-v1.6"
  source:
    fetched: 2026-12-23
    kind: "live"
description: "After nearly a year of suspense and controversy, any day now the team of artificial intelligence (AI) researchers at OpenAI will release the full and final version"
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

![[attachments/crootof-artificial-intelligence-research-needs-responsible-publication-norms-img1-27850103.jpg]]

Artificial Intelligence (Photo: Pixabay)

After nearly a year of suspense and controversy, any day now the team of artificial intelligence (AI) researchers at [OpenAI](https://openai.com/) will release the full and final version of GPT-2, a language model that can “generate coherent paragraphs and perform rudimentary reading comprehension, machine translation, question answering, and summarization—all without task-specific training.” When OpenAI first unveiled the program in February, it was capable of impressive feats: Given a two-sentence prompt about unicorns living in the Andes Mountains, for example, the program [produced](https://openai.com/blog/better-language-models/) a coherent nine-paragraph news article. At the time, the technical achievement was newsworthy—but it was _how_ OpenAI chose to release the new technology that really caused a firestorm.

There is a [prevailing norm of openness](https://ai-on.org/about/) in the machine learning research community, [consciously created by early giants in the field](http://www.jmlr.org/papers/volume8/sonnenburg07a/sonnenburg07a.pdf): Advances are expected to be shared, so that they can be evaluated and so that the entire field advances. However, in February, OpenAI opted for a more limited release due to concerns that the program could be used to generate misleading news articles; impersonate people online; or automate the production of abusive, fake or spam content. Accordingly, the company shared a small, 117M version along with sampling code but announced that it would not share key elements of the dataset, training code or model weights.

While some observers [appreciated](https://twitter.com/emeshbi/status/1097388867534106626) OpenAI’s caution, many were disappointed. One group of commentators [accused](https://twitter.com/AnimaAnandkumar/status/1096209990916833280) the organization of fear-mongering and exaggerating the dangers of the technology to garner attention; others [suggested](https://twitter.com/amram/status/1096833932446683141) that the company had betrayed its core mission and should rename itself “[ClosedAI](https://twitter.com/WinnerDankie/status/1097200301386412032).” In May, OpenAI released a larger, 345M version of the model and announced that it would share 762M and 1.5B versions with limited partners who were also working on developing countermeasures to malicious uses. Again, some applauded. Others remained [unimpressed](https://twitter.com/deepwhitman/status/1124958125088395264).

Regardless of whether GPT-2 was dangerous enough to withhold, OpenAI’s publication strategy [spurred](https://twitter.com/HorevRani/status/1096097836326780934) a much-needed [interdisciplinary](https://towardsdatascience.com/openais-gpt-2-the-model-the-hype-and-the-controversy-1109f4bfd5e8?gi=dc60fdfb8595) [conversation](https://thegradient.pub/openai-please-open-source-your-language-model/) about principles and strategies for determining when it is appropriate to restrict access to AI research. In the past eight months, OpenAI’s efforts as a norm entrepreneur have already influenced others: The Partnership on AI hosted an event to [discuss](https://www.partnershiponai.org/when-is-it-appropriate-to-publish-high-stakes-ai-research/) the tension between open research and precautionary concerns. The company Hugging Face [limited its release](https://medium.com/huggingface/ethical-analysis-of-the-open-sourcing-of-a-state-of-the-art-conversational-ai-852113c324b2) of a social chatbot, described how the system could be misused, and suggested means of identifying others’ misleading chatbots. When researchers with the University of Washington and the Allen Institute for AI Research revealed GROVER, a GPT-2-style language model, [they decided against releasing a large version of the model](https://arxiv.org/abs/1905.12616)—a decision based in part on OpenAI’s argument. Similarly, AI startup AI21 Labs released a 345M version of their neural text generator, on the grounds that it was “[equivalent in size to the publicly released versions of Grover and GPT-2](https://www.ai21.com/haim-post).” “Curious hacker” Connor Leahy independently replicated OpenAI’s unreleased 1.5B GPT-2 and [planned to publicly release it](https://towardsdatascience.com/gpt2-counting-consciousness-and-the-curious-hacker-323c6639a3a8)—but then decided against doing so precisely to [help forge responsible release norms.](https://medium.com/@NPCollapse/the-hacker-learns-to-trust-62f3c1490f51)

The GPT-2 case sparked a spirited debate within the AI community on whether OpenAI made the right call. Now, the task is to extrapolate out from the GPT-2 case study and develop consensus around responsible AI publication norms.

## A Growing Risk ^a-growing-risk

Like all technological advances, AI has benefits and drawbacks. Image analysis can speed up [medical diagnoses](https://www.annualreviews.org/doi/full/10.1146/annurev-bioeng-071516-044442), but it can also misdiagnose individuals belonging to [populations less well-represented in the dataset](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3347890). [Deep fakes](https://www.youtube.com/watch?v=63QIlGByMqA&fbclid=IwAR1OVQOlcNt28RdMoIAkwfqWxEorNX-Pp2qzMdRxQSZg-YS_7XOnOOoMpZA)—computer-generated realistic video or audio—allow for [new kinds of artistic expression](https://www.youtube.com/watch?v=PCBTZh41Ris), but they also can be [used maliciously](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3213954) to create blackmail material, sway elections or falsely [dispel concerns about a leader’s health](https://www.motherjones.com/politics/2019/03/deepfake-gabon-ali-bongo/) ([or the “well-being” of disappeared individuals](https://twitter.com/RebeccaCrootof/status/1126581750216499202)). Algorithms can assist with financial trading or navigation, but unanticipated errors can cause [economic havoc](https://www.nytimes.com/2011/05/06/opinion/06kaufman.html?auth=login-smartlock) and [airplane crashes](https://www.nytimes.com/interactive/2019/business/boeing-737-crashes.html).

It is heartening that AI researchers are working to better understand the range of harms. Some researchers are [delineating](https://arxiv.org/abs/1606.06565) different kinds of potential accidents and their associated risks. Some are identifying risks from [malicious actors](https://maliciousaireport.com/), ranging from individuals engaging in criminal activity and harassment, to industry exploiting users, to states and others engaged in social and political disruption. Still others are focused on how AI may create long-term, less obvious “[structural risks](https://www.lawfaremedia.org/article/thinking-about-risks-ai-accidents-misuse-and-structure)”—shifts to social, political and economic structures that have negative effects—such as [destabilizing the nuclear deterrence regime](https://www.rand.org/news/press/2018/04/24.html). Many AI governance principles [suggest](http://alanwinfield.blogspot.com/2019/04/an-updated-round-up-of-ethical.html) that researchers attempt to minimize and mitigate these risks throughout the AI lifecycle. Meanwhile, in the wake of AI advances, [multistate and supranational bodies](https://ec.europa.eu/futurium/en/ai-alliance-consultation/guidelines/1), [individual states](https://www.whitehouse.gov/ai/), [industry actors,](https://www.wired.com/story/tech-firms-move-to-put-ethical-guard-rails-around-ai/) [professional organizations](https://ethicsinaction.ieee.org/) and [civil society groups](https://www.accessnow.org/cms/assets/uploads/2018/08/The-Toronto-Declaration_ENG_08-2018.pdf) have been churning out [ethical principles for AI governance](http://alanwinfield.blogspot.com/2019/04/an-updated-round-up-of-ethical.html).

Still, there is no agreement about AI researchers’ publication obligations. Of all the new ethical guidelines, only a few entities explicitly acknowledge that there may be times when limited release is appropriate. The [Malicious Use of AI Report](https://maliciousaireport.com/), [OpenAI’s Charter](https://openai.com/charter/) and the EU High Level Expert Group on Artificial Intelligence’s “[Trustworthy AI Assessment List](https://ec.europa.eu/digital-single-market/en/news/ethics-guidelines-trustworthy-ai)” all discuss situations where limited publishing is preferable. Meanwhile, individual researchers have also [advocated for calculating DREAD scores](https://arxiv.org/pdf/1810.10731.pdf)—which weigh the potential damage, attack reliability, ease of exploit, scope of affected users and ease of discovery—when designing machine learning systems and outlined [questions](https://towardsdatascience.com/should-i-open-source-my-model-1c109188b164) to consider before publishing.

At the time, Stephen Merity, a machine learning researcher, [commented](https://twitter.com/Smerity/status/1096247080941629441) on the OpenAI controversy: “None of us have any consensus on what we’re doing when it comes to responsible disclosure.... This should be concerning for us all, in and out of the field.”

## What Factors Should Be Considered? ^what-factors-should-be-considered

OpenAI modeled one approach to implementing a responsible publication strategy. The company fostered a public debate by discussing and providing evidence of their program’s capabilities, describing what they were and were not releasing, and listing their concerns about potential misuses. By participating in a limited information-sharing regime with trusted participants, OpenAI minimized one problem of closed publication—that it systematically advantages larger research institutions at the expense of smaller ones, risking consolidated control of technological advances.

However, OpenAI was concerned primarily with risks from intentional misuses and implicit bias (such as GPT-2’s tendency to associate males and he/him pronouns with the term “criminal”). In the future, other AI researchers should consider a wider range of factors in weighing obligations for responsible publication. More complete publication norms for AI would weigh and balance a broader range of factors, possibly including the following:

> -   **Source of Harm.** What are the potential accidents? Intentional misuses? Structural risks and other indirect sources of harm? Other negative externalities?
> -   **Harmed Subject.** Who might be harmed? Individuals, groups or societies? Members of vulnerable or disadvantaged populations? Other living entities? The environment? Social, economic or political structures?
> -   **Type.** What form might the harm take? Would it be to physical or mental health? To human rights? To economic stability? To the environment? Will the harm be particularized or diffuse?
> -   **Magnitude.** What might be the damage potential? How many entities are likely to be harmed? Can the kind of harm be measured quantitatively? If not, how to avoid underestimating it?
> -   **Likelihood.** What is the likelihood of this harm occurring? For would-be malicious actors, what resources are required?
> -   **Time Frame.** When might this harm be likely to occur? Will there be time to raise awareness, develop responses or otherwise ward off the worst effects?
> -   **Permanence.** Might the harm be fleeting or long lasting?
> -   **Response.** Is there a means of limiting discovered harm? Can the kind of harm be reversed or corrected? Are there means of insuring against the potential damage?
> -   **Information and Power Asymmetries.** Are harmed entities likely to learn of the injury? Be able to trace it to the source? Report it? Have an effective route of redress? Be well-represented? Be compensated or otherwise have the harm remedied?
> -   **Opportunity Costs.** [Given that not sharing research may create harms](https://nickbostrom.com/papers/openness.pdf), what benefits or opportunities might be foregone by not publishing?

One critical structural question is which entity should be weighing the potential risks of a technology against its potential benefits. The team of researchers? The research institution? An independent board, inside or outside of the institution? A private or government entity? A domestic or international organization? As different institutions will have different strengths and weaknesses, there may be a need for multiple structures to evaluate different kinds of harms.

While there will always be sector-specific concerns, there is no need to reinvent the wheel. Nuclear, life sciences, cryptography and other researchers working on potentially dangerous technologies have long been discussing and developing [responsible release norms](https://www.nap.edu/resource/biotechnology_research/0309089778.pdf) that AI researchers can consider in crafting their own.

## The Pretext Problem ^the-pretext-problem

Granted, responsible publication norms may be used to support pretextual claims: An entity might overstate security concerns or other risks to justify self-interested nondisclosure. But open research can take many forms—including, as Nick Bostrom [observed](https://nickbostrom.com/papers/openness.pdf), “openness about science, source code, data, safety techniques, or about the capabilities, expectations, goals, plans, and governance structure of an AI project.” Without sharing everything, researchers can be transparent about what a system can do and their reasons for nondisclosure, so that others can weigh the commercial and security benefits of the technology against the credibility of the concerns. When proffered reasons don’t pass the laugh test, the researchers can be publicly critiqued—and, in the process, the community publication norms will be further defined, refined and internalized.

Ultimately, all norms enjoy [only limited compliance](https://www.nature.com/articles/d41586-018-07545-0). There will always be researchers who do not engage in good-faith assessments, just as there are now researchers who do not openly share their work. But encouraging the entire AI research community to consider the risks of their research—to regularly engage in [“Black Mirror” scenario-building exercises](https://twitter.com/cfiesler/status/1144405445672497153) to the point that the process becomes second nature—would itself be a valuable advance.

## Pandora’s Box Paralysis ^pandoras-box-paralysis

Additionally, there is the Pandora’s Box problem: Research can always be released at a later date—but, once released, it cannot be reined in. Meanwhile, it is impossible to accurately predict how AI might [adaptively evolve](https://arxiv.org/pdf/1803.03453.pdf) or be misused. The irreversibility of disclosure and the unknowability of potential harms suggest favoring nondisclosure, but adherence to a strong version of the precautionary principle may transform it into [a paralyzing principle](https://pdfs.semanticscholar.org/8eb2/7983f01539937320bec36b460d76accf2e1c.pdf), chilling the development and spread of socially beneficial technologies.

Weighing the benefits of openness against responsible disclosure is no easy task. As is often the case when balancing competing social goals, there will rarely be a clear-cut answer. Precisely because political and market incentives may place undue weight on the scale in favor of immediate, concrete or concentrated benefits over long-term, abstract or diffuse risks, we need to create shared ex ante principles—and, eventually, institutional structures to implement and further develop them. While it will be impossible to fully predict the future, researchers can at least increase the likelihood that these evaluations will be based on considered reasoning rather than (possibly unconscious) self-interested intuitions.

## Incentivizing Adoption ^incentivizing-adoption

Responsible publication norms could be integrated into the AI research process in various ways, ranging from voluntary implementation to more formal requirements. The EU Expert Group is currently testing a “[Trustworthy AI Assessment List](https://ec.europa.eu/digital-single-market/en/news/ethics-guidelines-trustworthy-ai),” which requires researchers to evaluate various kinds of risks posed by their system. Alternatively, researchers might engage in “algorithmic impact assessments” to consider a broader range of potential harms, as Andrew Selbst has [proposed](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2819182) for predictive policing companies and AINow has [discussed](https://ainowinstitute.org/aiareport2018.pdf) in its policy framework. Some researchers are [proposing](https://acm-fca.org/2018/03/29/negativeimpacts/) leveraging the peer review process to encourage such considerations, which will help promote norm internalization. And, of course, law can be used indirectly to [incentivize safety](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2657680) by creating liability for tech-enabled harms for [states](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2930700), [industry](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3342499) and individuals.

Robert Heinlein has observed, “The answer to any question starting, ‘Why don’t they—’ is almost always, ‘Money.’” In thinking about how best to incentivize norm adoption, it is important to recall that regulations can shape technological development by creating carrots as well as sticks. For example, tax incentives can foster research in particular areas, and government contracts and philanthropic research grants could condition awards on thorough risk assessments.

Even though OpenAI will soon be releasing the full model of GPT-2, it is critical that the conversation around thoughtful release continues, informally and formally, until the AI research community develops shared responsible publication norms.

<hide>

_Thanks to Hannah Bloch-Wehba, Miles Brundage, Jack Clark, Evan Selinger and Ram Shankar for conversations that informed this piece. This publication was made possible (in part) by a grant to the Center for a New American Security from Carnegie Corporation of New York. The statements made and views expressed are solely the responsibility of the author._

</hide>
