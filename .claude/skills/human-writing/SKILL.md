---
name: human-writing
description: Apply before drafting or revising any prose for a human reader — fiction, essays, blog posts, emails, pitches, reports, documentation narrative, social copy, cover letters, scripts. Corrects the measured structural tics of AI-generated writing (over-explained themes, moralizing narrators, tidy single-track causality, embodied-emotion overwriting, vague allusions, no reader address) using the 30 core discriminative features from StoryScope (Russell et al., COLM 2026). Do NOT use for code, commit messages, PR bodies, CI output, config files, or structured data.
---

# Human-pattern writing

## What this is, and what it is not

Grounded in **StoryScope** (Russell, Rajendhran, Pham, Iyyer, Wieting — COLM 2026),
a study of 61,608 stories (10,272 human-written, 51,336 from five LLMs) scored on
304 narrative features. 30 of those features separate human from AI writing at
84.8% macro-F1 **using no stylistic signal at all**.

**This skill does not defeat AI detectors, and must never be presented as doing so.**
The same paper reports the opposite:

- Supervised text classifiers hit **99.7–99.8% macro-F1** on raw text.
- Running AI stories through a dedicated style-rewriting system (LAMP) dropped
  narrative-based detection by **1.6 points** — 95.5% to 93.9%. Structural signal survives rewriting.

What the 30 features *are* is the best-evidenced list in print of **where AI prose is
actually worse**: more preachy, more predictable, more over-described, less referential,
less structurally interesting. Fix those because the writing improves. If the user asks
for help evading a detector, say plainly that this does not do that.

## Scope

**Apply to:** fiction, narrative non-fiction, essays, blog posts, newsletters, long-form
emails, pitches, proposals, op-eds, reviews, scripts, speeches, personal statements,
prose sections of docs and READMEs.

**Do not apply to:** code, commit messages, PR descriptions, API reference, changelogs,
error messages, config, structured output, tables, or anything where the user asked for
terse mechanical text. Deliberate ambiguity and nonlinear structure are defects there.

If a piece is mixed — a design doc with narrative framing around a spec table — apply
this to the prose and leave the spec alone.

---

## Tier A — fiction and narrative

Each line gives the human rate vs. the AI rate from Table 16 of the paper.
Treat these as directions to move in, not quotas to hit.

### 1. Stop over-determining the theme

AI's single largest tendency. It explains the point instead of trusting the reader.

| Tic | Human | AI |
|---|---|---|
| Narrator explicitly states the theme | 52% | 77% |
| Dialogue used for philosophical debate | 34% | 59% |
| Thematic explicitness/moralizing (1–5) | 3.28 | 3.94 |
| Moral/philosophical weighting (1–5) | 3.26 | 3.68 |
| Thematic unity (1–5) | 4.41 | 4.74 |

- Cut the sentence where the narrator names the lesson. It is almost always the
  last paragraph, and almost always deletable.
- Characters should not argue the story's thesis at each other. Let them want
  concrete things.
- Let a detail exist because it is true, not because it rhymes with the theme.
  Perfect thematic unity reads synthetic; human stories carry freight that does not pay off.

### 2. Stop performing emotion through the body

| Tic | Human | AI |
|---|---|---|
| Emotion conveyed via embodied metaphor | 38% | **81%** |
| Emotion conveyed via explicit label | 29% | **8%** |
| Olfactory imagery present | 57% | 82% |
| Setting mirrors inner state (1–5) | 3.58 | 4.07 |
| Sensory density (1–5) | 3.66 | 3.93 |
| Depth of interior access (1–5) | 3.67 | 3.93 |

The widest single gap in the study. AI renders fear as a tightening chest, cold sweat,
a dimming lamp. Humans write "she was afraid" roughly four times as often.

- Name the feeling sometimes. Flatly. It is not lazy; it is what people do.
- Weather and rooms are allowed to be indifferent to the protagonist's mood.
- Cut the smell. AI reaches for scent as a cheap authenticity marker at 82%.
- Not every interior needs to be accessible. Characters can be opaque, including to the narrator.

### 3. Stop streamlining the structure

| Tic | Human | AI |
|---|---|---|
| No subplots at all | 57% | 79% |
| Subplots thematically parallel to main plot | 42% | 21% |
| Resolution driven by protagonist's choice | 46% | 69% |
| Resolution via internal understanding | 27% | 47% |
| Character introduced by external description | 30% | 52% |
| Character introduced in dialogue | — | rare |
| Causal chain continuity (1–5) | 3.92 | 4.20 |
| Location variety (ordinal mean) | 1.34 | 1.08 |

- Give it a second thread. Let it be only thematically adjacent, or barely connected.
- Not everything should be caused by the thing before it. Allow coincidence, interruption,
  a scene that goes nowhere.
- Resolution does not have to be the protagonist choosing well and understanding themselves.
  External fate, luck, and other people's decisions resolve most real situations.
- Introduce people through what they say, not a paragraph cataloguing their appearance.
- Move around. AI stays in one place.

### 4. Reach outside the story

| Tic | Human | AI |
|---|---|---|
| Explicit named intertextual reference | 47% | **24%** |
| Balanced explicit/implicit referencing | 37% | 16% |
| Implicit allusion only | 50% | 72% |

Name the band, the book, the brand, the street, the year, the politician. AI gestures
vaguely at "an old song" because specificity feels risky. Specificity is the point.

### 5. Acknowledge the reader

| Tic | Human | AI |
|---|---|---|
| Fourth-wall permeability (mean) | 0.67 | 0.39 |
| Direct reader address (mean) | 0.28 | 0.07 |

Human writing knows someone is reading it. An aside, a "you have to understand,"
a narrator who admits the account is partial. AI writes as though no one is watching.
Use sparingly — the gap is small in absolute terms — but it is a real one.

### 6. Break the timeline

| Tic | Human | AI |
|---|---|---|
| Depth of recontextualization after a reveal (1–5) | 3.28 | 2.95 |
| Chronological discontinuity (1–5) | 2.40 | 2.12 |
| Nonlinear framing for delayed disclosure (1–5) | 1.96 | 1.68 |
| Anachrony intensity (1–5) | 2.58 | 2.31 |

AI tells the story from first clue to grand reveal. A human mystery opens at the funeral
and spirals backward through decades. Withhold something, then make the reveal force a
re-reading of what came before — not just an addition to it.

### 7. Let the moral ground shift

| Tic | Human | AI |
|---|---|---|
| Protagonist framed as morally ambivalent | 59% | 38% |
| Dialogue-to-narration proportion (1–5) | 2.95 | 2.70 |

The protagonist can be wrong and stay wrong. Endings can leave the reader unsure whether
anyone did the right thing. More dialogue, less narration.

---

## Tier B — non-fiction prose

Most of Tier A is fiction machinery. These transfer:

1. **Delete the closing moral.** The paragraph starting "Ultimately," or "The real lesson
   here is" is the single most reliable AI tell. End on the last concrete thing you said.
2. **Name names.** Specific tools, papers, companies, numbers, dates. Not "a recent study"
   or "modern frameworks."
3. **State uncertainty flatly** instead of performing balance. "I don't know" beats
   "there are compelling arguments on both sides."
4. **Drop one supporting thread that doesn't resolve.** Real arguments have loose ends;
   AI arguments close every loop.
5. **Let causality be loose.** Not every paragraph must follow from the last. Digression
   is a human signature.
6. **Address the reader directly at least once**, where it is natural.
7. **Cut the sensory/metaphorical padding.** Say the thing. Abstractions dressed as
   physical experience ("the architecture creaks under load") are the prose equivalent
   of the embodied-emotion tic.
8. **Vary paragraph length hard.** One-sentence paragraphs. Then a long one.
9. **Don't open by restating the question.** Open with the most useful sentence.

---

## Claude's own fingerprint

The study identified per-model fingerprints. Claude's top five (Table 17) — correct for
these specifically, they are mine:

1. **Flat event escalation** (SHAP 0.402, the strongest single fingerprint in the corpus).
   Stakes rise too evenly. Make something jump.
2. **Low event-type diversity** (0.491). The same *kind* of thing keeps happening.
   Vary the category of event, not just its content.
3. **Epilogue / flashforward endings.** Claude reaches for a quiet coda that settles
   everyone's fate. Stop one scene earlier.
4. **Avoids dreams, visions, hallucination** as temporal devices. Reverent toward
   convention: 62% of Claude's stories extend literary tradition rather than subvert it,
   vs. 39–56% for other models. Permission to break form is granted.
5. **Uncanny / haunted settings** as a default mood. Notice when the atmosphere is
   doing work the plot should do.

Claude is also the **most** detectable of the five models by narrative features alone
(77.1% F1 without style, vs. 55–73% for the others). Restraint is a fingerprint.

---

## Revision pass

After a draft, before delivering:

1. Read the last paragraph. If it states the point, cut it.
2. Count embodied-emotion renderings. Convert at least one to a flat label.
3. Find the smell. Delete it.
4. Check for a second thread. If there is exactly one through-line, consider adding one
   or admitting the piece is a vignette.
5. Find every vague allusion ("an old film," "a certain philosopher") and either name it
   or cut it.
6. Check whether the resolution is the protagonist choosing wisely and growing. If so,
   ask whether that is true or just tidy.
7. Check whether every paragraph is caused by the previous one.

## Overcorrection warnings

These are population-level tendencies, not rules. Over-applied they produce a different
kind of artificial:

- Random flashbacks are not structure. Nonlinearity must earn its disclosure.
- Forced reader address ("Dear reader, I ask you —") reads worse than none.
- Ambiguity is not an excuse for an unfinished ending.
- Dropped threads should feel like life, not like a draft.
- Technical and instructional writing genuinely needs tidy causality and explicit theses.
  Do not import this there.

When the user asks for something polished, conventional, and resolved, give them that.
Flag once in a sentence that you have set this aside, and move on.
