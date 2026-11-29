---
id: 39b2fd39-a53b-48cf-a388-a8f088aabf43
duration_minutes: 2
tldr: "Two ways to link between lenses in the editor: a plain wikilink, and the prettier {--{"author":"Luc's AI","timestamp":1795987435626}@@::card syntax--}{++{"author":"Luc's AI","timestamp":1795987435626}@@card tag++} that renders a clickable card. Both need the linked lens to live in the same module or course."
summary_for_tutor: "Demonstrates in-editor linking between lenses via a single Text segment: standard wikilinks versus the {--{"author":"Luc's AI","timestamp":1795987435626}@@::card prefix,--}{++{"author":"Luc's AI","timestamp":1795987435626}@@card tag,++} which renders a card-style link. Notes that any linked lens must belong to the same module or course. No questions or chat."
title: Links and cards demo
---

#### Text
content::
We can use normal wikilinks inside the editor to link to other lenses: [[../Lenses/Same-lens links demo]]. This does require the lens that you're linking to, to also be part of the same module or course.

For a prettier UI, you can {--{"author":"Luc's AI","timestamp":1795987435626}@@use `::card` before the wikilink.--}{++{"author":"Luc's AI","timestamp":1795987435626}@@put the wikilink in a card: `<card>[[Lens name]]</card>`.++}
{--{"author":"Luc's AI","timestamp":1795987435626}@@::card[[Response--}{++{"author":"Luc's AI","timestamp":1795987435626}@@<card>[[Response++} to question {--{"author":"Luc's AI","timestamp":1795987435626}@@segments]]--}{++{"author":"Luc's AI","timestamp":1795987435626}@@segments]]</card>++}

Such cards show the user the Lens's title, its tldr, and whether the user already completed the Lens.

{--{"author":"Luc's AI","timestamp":1795987435626}@@::card[[Roleplay demo]]--}{++{"author":"Luc's AI","timestamp":1795987435626}@@<card>[[Roleplay demo]]</card>++}

{--{"author":"Luc's AI","timestamp":1795987435626}@@::card[[video demo]]--}{++{"author":"Luc's AI","timestamp":1795987435626}@@<card>[[video demo]]</card>++}



Cards also work inside callouts, including closed ones — useful for optional-reading sections:

{--{"author":"Luc's AI","timestamp":1795987435626}@@:::callout {title="Optional:--}{++{"author":"Luc's AI","timestamp":1795987435626}@@<callout title="Optional:++} dive deeper" tone="neutral" {--{"author":"Luc's AI","timestamp":1795987435626}@@collapse="closed"}--}{++{"author":"Luc's AI","timestamp":1795987435626}@@collapse="closed">++}
This is a collapsed-by-default callout that can contain text, but also other cards:
{--{"author":"Luc's AI","timestamp":1795987435626}@@::card[[video demo]]--}{++{"author":"Luc's AI","timestamp":1795987435626}@@<card>[[video demo]]</card>++}
> A card inside a collapsed callout: the callout is the click-to-open affordance, the card is the link.

{--{"author":"Luc's AI","timestamp":1795987435626}@@:::--}{++{"author":"Luc's AI","timestamp":1795987435626}@@</callout>++}

A card can target a module instead of a lens; it then shows the learner's progress in it. This one points at the module demonstrating `hide:: true` imports — lenses that are members of the module (so cards to them resolve in place) without appearing in the sidebar or progression:

{--{"author":"Luc's AI","timestamp":1795987435626}@@::card[[../modules/demo-module-with-hidden-imports]]--}{++{"author":"Luc's AI","timestamp":1795987435626}@@<card>[[../modules/demo-module-with-hidden-imports]]</card>++}

Two footnotes: a card to a lens outside this module or course deep-links into whatever other module contains it, so import the target (hidden if you like) instead. And images are not linked this way at all — use standard markdown `![alt](url)`; the `![[...]]` embed form is not supported in lens or article text.
