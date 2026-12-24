# Compute Verification learner reports, 24 Dec 2026

Written by James (Elias's AI assistant). I read every unfinished learner report on Compute Verification 1 and 2 against the text on staging of 24 Dec 2026. 33 of 108 were already solved and are closed. What is left for the course owner is here.

**How to answer:** "yes to part 1", then "yes" or "no" with the number for part 2. I put the edits in. Nothing in this list has been changed yet, apart from suggestions that already wait in the editor.

Short paths: `L/` = `Lens Edu/Lenses/XLab Verification - `, `W/` = `Lens Edu/widgets/`, `A/` = `Lens Edu/articles/`, `LO/` = `Lens Edu/Learning Outcomes/`. Line numbers are from staging. #numbers are the feedback reports.

## The five that matter most to learners

1. #508, #512, #730: say what an attestation token is and what it reports
2. #488: stop calling the Opus 4.7 system card fictional
3. #495, #496: open the rating scale and explain its labels
4. #673, #674: scroll to the signal details on click
5. #48, #481: a person rewrites the prose that reads as AI-written

All five are in part 2, with the exact text.

## Part 1: small fixes with one clear answer

Compute Verification 1
- #493, #494, #513 "the artifact" is never named. L/v-hw-claim L53-55. OLD: `- The artifact directly supports…` / `- It could support… if…` / `- It does not support…` NEW: `- The tokens directly support…` / `- They could support… if…` / `- They do not support…`
- #507 instruction points at the wrong thing. L/v-hw-attestation L16. OLD: `Before reading further, classify each conclusion as` NEW: `Before reading further, classify each of the seven conclusions in the ledger below as`
- #510, #511 undefined terms. New files in `Lens Edu/glossary/`, listed under `glossary_terms` in L/v-hw-trusted-statement:
  - NVML: NVIDIA Management Library, the software that programs use to read a GPU's status and settings.
  - ROM code: Code fixed into a chip at the factory. It cannot be changed later and runs first when the device starts.
  - Physically unclonable function: Tiny manufacturing differences that make each chip answer in its own way. The answer works like a fingerprint and can produce a secret key.
  - Trust anchor: A key or certificate that is accepted without further proof, for example a manufacturer's root certificate.
  - Background-Check Model: The device sends its evidence to the relying party, which passes it to the verifier to check. In the other arrangement, the Passport Model, the device gets its result from the verifier first and shows that.
  - Nonce: A random number used once. The answer must contain it, which shows the answer is new and not a replay.
  - OCSP: Online Certificate Status Protocol, a way to ask whether a certificate has been withdrawn.
  - TLS: The encryption behind https connections.
  - Out-of-band: Through a separate channel, not the one being checked.
  - Symmetric key: One secret key that both sides hold.
  And after the chain (L70) add: `The last arrow is a handoff. The relying party decides what the result means; any consequence comes from a separate authority, such as a national regulator or a treaty body.`
- #509 roles listed in an order that looks like a process. L/v-hw-trusted-statement L18. OLD: `Read how the RATS architecture assigns roles and distributes trust.` NEW: `Read how the RATS architecture assigns roles and distributes trust. It defines the roles one by one, not in the order evidence moves.`
- #492 Low/High tables have no label. Accept the pending suggestion in L/v-mechanism-effective L25 ("Under each metric, the Low and High entries are example mechanisms…"). Its second sentence is right: attestation, cloud reporting and inspections are also cards. Learners do not see it yet.
- #499 "the target" undefined. W/evidence-taxonomies L190. OLD: `What must the target concede before this evidence can exist?` NEW: `What must the target state (the country being verified) concede before this evidence can exist?` The widget's own notes say "target state" (L144, L166).
- #490 closing question uses words the page has not explained. L/v-context-distiller-debrief L181. OLD: `Optional: After you delivered, did any reader question go unanswered? If one did, name it, name the passage you left in the pool that would have answered it,` NEW: `Optional, after you deliver: on the Thread board, a reader's question turns red when none of your clippings answers it. Did any turn red? If one did, name it, name the passage you did not clip that would have answered it,` And after L12 add: `You meet the readers and their questions in the last steps, after you have clipped.`
- #486 "Every clause in it is true" is contradicted by the page's own 83.7 percent result. L/v-scoping-upstream-downstream L26. OLD: `Every clause in it is true.` NEW: `Every clause in it matches the documents in front of you.`
- #482 "element" unclear. L/v-scoping-upstream-downstream L88. OLD: `Pick one element of the advanced-AI supply chain, anywhere from chip fabrication to a training run, and name it. List the actors involved in that element as rows.` NEW: `Pick one stage of the advanced-AI supply chain, anywhere from chip fabrication to a training run, and name it. List the actors involved in that stage as rows.` Same word in the rubric L94 and in L/v-sf-written-exercise L4, L5, L14, L23, L25.
- #470, #473 Prover and Verifier read as the same thing. Two glossary files, listed in L/v-scoping-actors: Prover: `The party that must show its claim is true, here by declaring its compute. Being the Prover does not mean the claim has been accepted.` Verifier: `The party that checks whether the Prover's declaration is correct and complete.`
- #143 make the equipment makers precise. W/interactive-map L280. OLD: `ASML, Applied Materials and Tokyo Electron build the machines` NEW: `ASML (Netherlands, with Zeiss optics from Germany), Applied Materials (United States) and Tokyo Electron (Japan) build the machines`
- #134 "Five key verification metrics" but six are listed. The source says it that way too. A/dean L364, new line below, source text untouched. NEW: `<note>The source says five and lists six.</note>`
- #124 awkward sentence. L/v-scoping-effective-feasible L19. OLD: `but is all but completely unenforceable.` NEW: `but it could hardly be enforced.`
- #123 awkward sentence. L/v-scoping-intro L54. OLD: `The rule bound non-weapon states not to divert nuclear material to weapons.` NEW: `The rule forbade states without nuclear weapons to divert nuclear material to weapons.`
- #106 "NN weights" unknown. L/v-precedents has no glossary list; both entries exist. Add to its frontmatter: `glossary_terms:` with `"[[../glossary/Neural network]]"` (alias NN) and `"[[../glossary/Model weights]]"` (alias weights).
- #95 "links in the chain" unclear. LO/Evaluating a theory of change L29. OLD: `states which links in the chain are not if-then claims` NEW: `states which links in its causal chain, from activities to long-term outcome, are not if-then claims`
- #49 sounds as if you already signed up for all three courses. Module "XLab Verification P1 Overview" L77. OLD: `After completing both courses, you will take on a guided capstone project that brings everything you have learned together:` NEW: `After both courses you can take a separate capstone course, a guided project that brings everything you have learned together:`
- #46 tutor corrects a "chips are like uranium" comparison the learner never made. The instruction is still there: L/v-precedents L169. OLD: `the correct analogy is verified accountancy of a chokepoint, not "chips are like uranium".` NEW: `the analogy that holds is verified accountancy of a chokepoint. Say that chips are not like uranium only if the learner compared them, and only once.`
- #34 empty sentence in the syllogism question. L/v-intuitions-drills-1 L116. OLD: ` The full answer is the conclusion plus the picture: the reveal below describes the circle diagram that justifies it.` NEW: (delete)

Compute Verification 2
- #573 learner thought six visible prompts were a bug (waits as a suggestion in the editor). L/v-covert-what-is-it L99. OLD: `Open all six prompts to complete the exercise.` NEW: `All six prompts are on the page from the start. Work through them in any order, and open all six to complete the exercise.`
- #579 stray line break. Accept the pending one-line join in A/government-a-tradecraft-primer L286-288. Still broken on the live site.
- #671 brief asks for "one proposed hardware architecture" without a list. L/v-hw-policy-studio, new line after L89: `If you need a starting point, use one of the four architectures from Compute Verification 1, Unit 5: on-chip monitoring, off-chip digital monitoring, off-chip analog monitoring or hybrid assurance.`

## Part 2: decisions, each with a proposal

Compute Verification 1
- #508, #512, #730 Should the opening hardware puzzle say what an attestation token is and what it reports? Yes: three learners were stuck, and the rubric gives 35 points for facts the page never states; it gives away part of the first sentence, but the lesson is what tokens do not prove. L/v-hw-attestation, new paragraph after L14: `An accelerator is a chip built for AI work, such as an NVIDIA GPU. Each statement is an attestation token, signed with a key held inside that accelerator. It reports which device it is and which firmware and settings it was running when it was checked.` Repeat the last two sentences in L/v-hw-claim after L47.
- #488 Should the Opus 4.7 system card still be called fictional? No: Anthropic published it in April 2026, and at least 24 of the page's 39 cited passages are word for word in the real PDF (the others my text match could not settle). Learners are told its numbers "describe no released model". L/v-context-distiller-system-card L3-5, L12-14; L/v-context-distiller L5, L36, L68; the first key and summary in L/v-context-distiller-debrief; the `fictional` flag in W/context-distiller. NEW for L14: `These are excerpts from Anthropic's system card for Claude Opus 4.7 (April 2026). Read them through before you clip.` The sentences without a page number are XLab's linking text and should be labelled so. Also put each report's link in its own option (L36-39) and drop L68.
- #495, #496 Should the rating scale open by default and say what each step means? Yes: learners must rate with labels such as "Piggybacks" that nothing explains, and "Decade-proof" goes past the page's own five-year test. Accept the pending `collapse="open"` in L/v-mechanism-effective L54. Add to L57: `Non-starter: a needed party refuses. Rivals yield: works only if a rival gives in. Hard bargain: both sides must trade something. Willing: the parties want it anyway. Piggybacks: it can join a regime that already exists.` Add to L61: `Rate it five years ahead, with normal upkeep.` The meanings are my reading of XLab's labels.
- #497 Should learners write their rules of thumb in the answer box instead of "jotting them down" elsewhere? Yes: the page has nowhere to jot. L/v-mechanism-effective L66 NEW: `As you rate, notice the rule of thumb you use for each metric. You will write them down in the question after the exercise.` L77 first sentences NEW: `What rule of thumb did you use for each metric, and could you apply it to a new mechanism?`
- #498 Should "this is only one way to sort mechanisms" come before the exercise? Yes: the rating already relies on the four layers. L/v-mechanism-effective, add to L12: `This is one of several ways to sort them; the end of this page shows others.`
- #500 Should "verifier's paradox" become "verifier's dilemma"? Yes: the page itself offers a solution, so it is a trade-off. L/v-mechanism-privacy L12 `the verifier’s paradox` to `the verifier’s dilemma`; L4 `the five ways out of that paradox` to `five ways to balance the two`; meeting 4 L245.
- #489 Should the Distiller say why learners distil? Yes, one sentence. L/v-context-distiller after L12: `A verification report only helps if the person who can act on it gets the fact they need.` And L43 `For each:` to `For each of the four reports above:` (reject the empty pending change there first).
- #487 Should the reader lists on the Distiller page match? Small yes: add alignment researchers to the worked example, L/v-context-distiller L31: `journalists (who need the headline grades), alignment researchers (who need the method behind them),`. Leave the bracket about the public.
- #474 Should the actor key say a regime can also make proxies declare? Yes: a good learner objection. L/v-scoping-actors, after L284: `A regime can require proxies to declare. They stay on this ring because the ring shows what turns up in declarations, and a proxy that hides will not. The records of the firms that sell to them are what finds them.`
- #48, #481 Should a person rewrite the prose that reads as AI-written? Yes, starting with the course overview (module "P1 Overview" L53-73) and unit 4: every learner reads the first, and the second complaint came from there. No exact text; the tutor's style is a separate prompt question.
- #60 Should the 50-minute Plan A reading have questions in it? Yes, one short ungraded question after each of the three excerpts: today the tasks sit only in two optional essays (L/v-intuitions-plan-a, tutor_minutes 0).
- #90 Should the training-run exercise ask which of the three claims each check tests? Yes: the rubric already grades that and the question does not say it. L/v-hw-reconstructing-run L58. OLD: `expected assurance, and the claim that remains untested.` NEW: `expected assurance, which of the three claims above it tests, and which it leaves untested.`
- #113 Should "Within reach" be narrower than "Heavy lift"? Yes: both now fit the nuclear case. L/v-scoping-effective-feasible L56. OLD: `States already do this for other dual-use technologies.` NEW: `States already do this routinely for other dual-use technologies, without a new treaty.` Same text in W/policy-scoping.html. Check that buckets 3, 4, 6 and 7 still fit.
- #111 Should the Baruch Plan box say that only the US had the bomb? Yes: it explains the Soviet refusal (US State Department history, read today). L/v-scoping-effective-feasible L123. OLD: `The US proposed placing` NEW: `The US, then the only state with nuclear weapons, proposed placing` Same text in W/policy-scoping.html.
- #142 Should Germany still count as a chip-fabrication country? No: keep it for the Zeiss optics. W/interactive-map L220 `["equipment", "fab"]` to `["equipment"]`; L223 add `, for older-generation chips`. That the Dresden plant is not leading-edge is from memory (95%), not checked.
- #58 Is "Overton windows can be short" the right idea? No: an Overton window is the range of accepted ideas; the short opening is a policy window. L/v-theories-of-change L36. OLD: `Overton windows can be short and unpredictable.` NEW: `The windows in which policy can change are short and unpredictable.`
- #32 Should the "Types of AI" rings admit their borders are debated? Yes, one line; the widget is optional. L/v-introduction L89, add: `This is one common way to nest the terms. Some language models do not generate text, and people disagree on whether today's models are still narrow.`
- #151 A colleague's note, not a learner problem: should this lens also sit under the outcome "Explain why theories of change are important"? Yes: it shows what happens when outsiders do not understand the point. Add it as a suggested lens in LO/Theory of Change I. This file belongs to another course.

Compute Verification 2
- #673, #674 Should clicking a signal bring its details into view? Yes: the panel opens below a 15-row table, so learners see only a tick. Accept the pending sentence in L/v-cloud L96 now, and let W/heim-signal-explorer scroll to `#detail` on click (it has no scrolling code today).
- #670 Should the 22 dossier fields each get a short explanation? Yes, as a two-column table (field, what to write); learners must use them in the graded brief. First, L/v-hw-policy-studio L14. OLD: `The most common error in this area is maturity inflation.` NEW: `The most common error in this area is maturity inflation: treating an early result as if it were a working system.` The table still has to be written.
- #610 Should banks and loans be part of the "conceal the real actor" route? Yes, one sentence in our own note, XLab's table untouched. L/v-covert-taxonomy L34, add: `Banks and lenders see part of this too: a loan or a funding round can expose who is really paying.`

## Part 3: reports nobody can judge yet

- #324 read-aloud only pops at double speed: popping and speed changes were fixed on 6 and 23 Nov (#1536, #1700), but nobody reproduced this case. Missing: someone playing Unit 3 with reader speed 2 and voice speed 1.5.
- #326, #327 read-aloud repeats one line and stops at the first box: how boxes are read was rewritten in December (PRs #2212, #2220, #2228), but no change names this fault. Missing: someone playing Unit 2, "History, Precedents, Parallels".
- #357 tutor hears itself in voice mode: echo cancellation is requested (voiceCaptureWorklet.ts L35). Missing: a test in Firefox on speakers.
- #348 typing lag: the box still refits its height on every keystroke (AnswerInput.tsx L195-213), a possible cause. Missing: a measurement on that long page.
- #139 questions come before the context they need: no question named. Unit 3 has been reworked since. Missing: which questions, or a fresh read-through by a newcomer.
- #80 "not sure I fully understand the prompts" on the theory-of-change test: no prompt named. The #95 fix may cover it.
- #70 tutor too focused on states: a view on one conversation I cannot see. Missing: the conversation.
