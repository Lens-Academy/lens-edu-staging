---
id: 67a61c7f-9602-413f-8586-5e6f38faf29a
priority: high
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Describe the main kinds of proposed pause or slowdown on frontier AI development, what each would need in order to work, and the strongest arguments for and against them.

## Requires

## Helpful first
- [[Risk argument structure]]
- [[../_deprecated/Context Accelerator LOs/AI race dynamics]]
- [[../_deprecated/Context Accelerator LOs/AI governance]]

## Why it matters
https://www.youtube.com/shorts/rpi-Jey8oD4

Calls to pause or slow frontier AI are central and much disputed; in 2026 even the head of a leading AI company called for slowing down. If you know each side's best case, you can judge a proposal on its details and discuss it with people on both sides, instead of backing or dismissing "a pause" as a slogan.

## Lenses
- [[../Lenses/Shut It All Down - Pause For Thought|Pause For Thought]]: Scott Alexander sorts the 2023 debate into five camps (Simple, Surgical and Regulatory Pause, Total Stop, No Pause) and gives the main arguments for and against each, including compute overhang, rival countries and backfire effects (October 2023; "frontier" here means GPT-4).
- [Pausing AI Developments Isn't Enough. We Need to Shut it All Down (TIME)](https://time.com/6266923/ai-eliezer-yudkowsky-open-letter-not-enough/): Yudkowsky's reply to the six-month pause letter, calling for an indefinite worldwide halt to large training runs, enforced by tracking GPUs and capping compute (March 2023).
- [[../Lenses/The case for public AI safety advocacy|The Case for Pause Advocacy]]: Holly Elmore on why "Pause AI" is a good ask even if no pause is adopted: chip chokepoints, buying time, and moving the Overton window. Read the section "The case for advocating AI Pause" (September 2023).
- [PauseAI Proposal (PauseAI)](https://pauseai.info/proposal): a current pause design: a global treaty and an IAEA-like agency, enforced through chip tracking and limits on hardware and algorithm progress, lasting until AI can be built safely (April 2026).
- [AI Pause Will Likely Backfire (LessWrong)](https://www.lesswrong.com/posts/3siLbdd4338gfTM7g/ai-pause-will-likely-backfire-guest-post): Nora Belrose's case against a pause: realistic pauses won't be international or cover hardware, so they cause overhang, illegal labs and brain drain. Read the section "Realistic AI pauses would be counterproductive" (October 2023).
- [[../Lenses/belrose-ai-pause-will-likely-backfire-guest-post|AI Pause Will Likely Backfire]] (Noah's CG list 🟢)
- [[../Lenses/barnett-technical-requirements-for-halting-dangerous-ai-activities|Technical Requirements for Halting Dangerous AI Activities]] (Noah's CG list 🟢)
- [[../Lenses/carlsmith-on-restraining-ai-development-for-the-sake-of-safety|On Restraining AI Development]] (Noah's CG list 🟢)

## Tests

#### Question: Choice
id:: be77e867-8e62-4040-9b71-3025f6fa7a79
content:: What did the Future of Life Institute's open letter of March 2023 call for?
options::
- [x] A pause of at least six months on training systems more powerful than GPT-4
- A permanent international ban on research into artificial general intelligence
- A ban on releasing the weights of large models to the public
- A halt to deploying chatbots until they pass a government safety test
shuffle:: true

#### Question: Choice
id:: 3e2303bb-d286-481e-90d1-fb79954fb842
content:: In a 2023 article in TIME, Eliezer Yudkowsky responded to the call for a six-month pause on frontier AI training. What was his position?
options::
- [x] It was too weak; he called for an indefinite worldwide halt to large training runs
- It was too extreme; he preferred voluntary safety commitments from AI companies
- It was about right, but should have exempted open-source developers
- It was unnecessary, because alignment research was close to a solution
shuffle:: true

#### Question: Choice
id:: 270a7902-8b6d-447f-baed-e0dc5d072c65
content:: Critics of a pause on frontier AI training worry that computing power would keep accumulating during it, so capabilities could jump when it ends. Which addition to a pause is most directly aimed at this worry?
options::
- [x] Limits on the production or total amount of advanced AI chips
- A requirement that companies publish their safety research
- A ban on releasing models already trained before the pause
- Funding for alignment research during the pause
shuffle:: true

#### Question: Choice
id:: 4574a6f7-29de-47f2-8919-e2f7d46c4628
content:: A pause caps AI training runs at a fixed amount of computing power. Meanwhile, researchers keep finding more efficient training methods through smaller experiments. What does this mean for the cap?
options::
- [x] It would allow more capable models over time unless it is lowered
- It would stop working at once, since compute would no longer matter
- It would get stricter over time without anyone changing it
- Nothing would change, since a compute cap limits capability directly
shuffle:: true

#### Question: Choice
id:: 8b56e7b5-5270-4fdb-bb7b-4692cbc56b1d
content:: Why do many proponents think an international pause on frontier AI training could be checked, when a ban on AI research in general could not?
options::
- [x] It needs vast numbers of specialised chips from a few suppliers
- Its code is too large and complex to hide from inspectors
- It needs datasets that only a few publishers can sell
- Its researchers must publish their results to get funding
shuffle:: true

#### Question: Choice
id:: 889bee0d-8962-4bc1-94b1-13195d0e72b2
content:: In 2026 Anthropic said it would slow or pause its frontier AI work if other leading developers did the same in a way that could be checked. Why make its pause conditional on others?
options::
- [x] A lab that pauses alone may just hand the lead to rivals who keep going
- Regulators require each frontier lab to keep pace with its rivals
- A lab that pauses alone would cause a hardware overhang inside itself
- Investors can legally block any pause that rival labs don't share
shuffle:: true

#### Question: Choice
id:: 743088c1-4095-4fc9-aa2f-5ca756ff866c
content:: What distinguishes a "conditional pause" on frontier AI from a pause that starts on a fixed date?
options::
- [x] It takes effect when tests show dangerous capabilities that can't yet be safely handled
- It takes effect for six months and then ends automatically
- It stops safety research as well as capabilities research
- It applies to open-weight models but not to closed ones
shuffle:: true

#### Question: Choice
id:: db012944-c253-44d8-ae48-60ccee00c909
content:: A critic argues that a pause would just shift frontier AI development to less careful companies and countries. What would a pause most need in order to answer this objection?
options::
- [x] Agreement among all the leading developers, with a way to check it is kept
- A longer duration, so that rivals give up trying to catch up
- An exemption for safety research, so careful labs keep their expertise
- Strong public support in the countries that agree to pause
shuffle:: true

#### Question: Choice
id:: 38e0268d-cf86-43bd-b4d1-6dd5a1fa72c9
content:: How do pause advocates usually answer the objection that pausing frontier AI delays its benefits, such as new medicines?
options::
- [x] The benefits can still come after a pause, but a catastrophe can't be undone
- The benefits of advanced AI are much smaller than its supporters claim
- The benefits would arrive sooner, because a pause frees up funding
- The benefits mostly go to companies, so delaying them costs the public little
shuffle:: true

#### Question: Choice
id:: d5700170-827c-4a06-940c-e4a567e93a89
content:: Some people argue that campaigning for a pause on frontier AI is worthwhile even if no pause is ever adopted. What is the usual reasoning?
options::
- [x] It makes milder safety rules look moderate and easier to pass
- It ties AI companies up in lawsuits that slow their progress
- It gives governments a ready-made treaty text to sign later
- It persuades investors to fund only safety-focused AI labs
shuffle:: true

#### Question: Open
id:: d90b3615-7399-4769-abb0-0e198cbf685e
content:: Give one argument for pausing frontier AI development and one argument against it.
assessment-instructions:: Score out of 100. 50 for any fair argument for (e.g. capabilities are outpacing safety and oversight; buys time for alignment research or regulation; mistakes may be irreversible) and 50 for any fair argument against (e.g. hard to enforce or verify; hardware overhang; shifts development to less careful actors or countries; delays benefits). 25 per side if stated vaguely.

#### Question: Open
id:: 99f3c991-ddb9-4398-b342-ed8c7de45a15
content:: Pause advocates say a pause on frontier AI would "buy time". Name two things they want that time to be used for.
assessment-instructions:: Score out of 100. 50 points each for any two of: alignment or safety research; better evaluations of dangerous capabilities; building regulation or institutions to oversee AI; reaching international agreements; public debate and democratic input on whether and how to proceed. 25 for a vague answer such as "making AI safe" with no detail.

#### Question: Open
id:: e33e2d35-8651-4514-9f00-3b01b316c143
content:: Why do most proposals to pause AI target very large training runs rather than AI research or AI use in general?
assessment-instructions:: Score out of 100. 100 for an answer giving either reason: large training runs are where the biggest jumps in capability come from, or they are much easier to detect and verify (they need many specialised chips and large data centres), while research and use are spread out and hard to monitor. Full marks for both, or for one stated clearly. 40 for "to stop dangerous AI" without saying why training runs.
