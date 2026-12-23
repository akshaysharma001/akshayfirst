---
name: human-writing
description: Apply before drafting or revising any prose for a human reader — essays, blog posts, emails, reports, pitches, fiction, cover letters, scripts, documentation narrative, social copy. Strips the measured tics of LLM prose at two layers: surface language (significance puffery, AI vocabulary, negative parallelisms, rule of three, participial pseudo-analysis, vague attribution) and narrative structure (over-explained themes, tidy causality, embodied-emotion overwriting, no subplots, no named references). Sources - StoryScope (Russell et al., COLM 2026) and Wikipedia:Signs of AI writing. Do NOT use for code, commit messages, PR bodies, CI output, config, or structured data.
---

# Human-pattern writing

## Read this before using it

Two sources, and both of them warn against the obvious use of this skill.

**Wikipedia:Signs of AI writing** says, in bold, on the page itself:

> Please do not merely treat these signs as the problems to be fixed; that could just make
> detection harder. The actual problems are those deeper concerns.

Its point: the surface tics are symptoms. Puffery marks a sentence that says nothing.
Vague attribution marks a claim with no source. Removing the phrasing while keeping the
emptiness makes worse writing that is merely harder to catch.

**StoryScope** found that running AI fiction through a dedicated style-rewriting system
moved structural detection by **1.6 points** (95.5% → 93.9%), while plain text classifiers
score **99.7–99.8%** on raw text.

So: **this skill does not evade detection, and must never be sold as doing so.** If asked
to defeat a detector, say that plainly. What it does is fix real defects — vagueness,
padding, false balance, over-explanation — which is reason enough.

Both sources also note the detection side is weaker than people assume. One 2025 study
found humans distinguish LLM from human text at **no better than chance**; another got
57%/64%. Detectors have non-trivial error rates and break under paraphrase. Do not
accuse anyone of AI writing on the strength of this list.

## Scope

**Apply to:** essays, blog posts, newsletters, reports, proposals, pitches, op-eds,
reviews, long emails, fiction, scripts, speeches, personal statements, narrative sections
of docs and READMEs.

**Do not apply to:** code, commit messages, PR bodies, API reference, changelogs, error
messages, config, structured data. Tidy causality and explicit theses are correct there.

**Two layers, two genres.** The sources are complementary, not overlapping: the Wikipedia
guide covers *surface language in expository prose* and explicitly excludes fiction tells.
StoryScope covers *narrative structure in fiction* and ignores style entirely. Apply
Layer 1 to everything; add Layer 2 for narrative.

---

# Layer 1 — Surface language (all prose)

## 1. Significance puffery

The dominant tell. LLMs inflate the importance of whatever they describe, because training
data describes notable things in important-sounding language, and the model regresses to
that mean. The specific fact ("inventor of the first train-coupling device") decays into
the generic superlative ("a revolutionary titan of industry").

**Kill on sight:** *stands as · serves as · is a testament to · is a reminder of · played
a crucial/pivotal/vital/significant/key role · underscores its importance · highlights the
significance of · reflects broader · symbolizing its enduring/lasting/ongoing · contributing
to the · setting the stage for · marking a shift · represents a shift · key turning point ·
evolving landscape · focal point · indelible mark · deeply rooted · forms part of the wider ·
has shaped conversations/discussions/debate about*

The test: delete the clause. If nothing factual is lost, it was puffery. It almost always is.

Watch for the hedged variant — conceding the subject is minor, then asserting importance
anyway: *"Though it saw only limited application, it contributes to the broader history of…"*

## 2. Participial pseudo-analysis

The single most mechanical habit. A sentence states a fact, then a trailing `-ing` clause
explains what the fact *means*, adding nothing.

> The population stood at 56,998, **creating a lively community within its borders.**
> Douera enjoys close proximity to Algiers, **further enhancing its significance as a
> dynamic hub of activity and culture.**

**Trailing participles to delete:** *highlighting · underscoring · emphasizing · ensuring ·
reflecting · symbolizing · contributing to · cultivating · fostering · encompassing ·
enhancing · demonstrating · showcasing · offering · providing valuable insights into ·
aligning with · resonating with*

Rule: end sentences on the fact. If the meaning needs stating, give it its own sentence
and make it a real claim someone could disagree with.

## 3. Vague attribution

Opinions assigned to an unnamed collective, and the count of sources inflated.

**Flags:** *Industry reports · Observers have cited · Experts argue · Some critics argue ·
Scholars have noted · researchers and conservationists · modern researchers treat ·
Media outlets have noted · has been frequently mentioned · several sources/publications ·
described in scholarship · such as* (before a list that is actually exhaustive)

Name the person, or cut the claim. One critic is "one critic," not "critics."

## 4. Vague connection

Instead of stating a relationship, gesturing at one.

> "sources identified John Doe as being associated with leadership of ExampleCorp"
> → **"John Doe was CEO of ExampleCorp."**

**Flags:** *in connection with · connected with/to · in association with · associated with ·
particularly associated · widely associated · has been linked to*

Say who did what.

## 5. Negative parallelisms

Three forms, all of which stage a misconception nobody held so the sentence can correct it.

- **Not only X, but also Y** / *It is not just X, it's Y* / *doesn't just X — it Y's*
- **Not X, but Y** / *It's not X, it's Y* / *no X, no Y, just Z*
- **Y rather than X** — the reversal, most common in current output

> "This isn't a sourcing issue — it's a systemic bias."
> "Not a career, not a body of work, not sustained relevance — just an algorithmic moment."
> "Rather than introducing a new decompiler, REA acts as an interface…"

Humans use these. LLMs use them constantly, and in places with no misconception to clear up.
Allow at most one per piece, and only where someone would genuinely assume X.

## 6. Rule of three

*adjective, adjective, adjective.* *short phrase, short phrase, and short phrase.* Used to
make a thin point sound thorough.

> "preserves Nezha's mythological image, magical weapons, and spirit of resistance while
> reshaping them through contemporary values, modern aesthetics, and digital animation"

Give two items, or five. Three is the giveaway, especially in places nobody would bother
with rhetorical structure — a commit message, a subject line, a one-line summary.

## 7. Copulative avoidance

LLMs route around *is* and *has*.

| Instead of | Write |
|---|---|
| serves as / stands as / functions as / operates as / represents | **is** |
| boasts / features / maintains / offers | **has** |
| refers to | **is** |
| holds the distinction of being | **is** |
| ventured into politics as a candidate | **was a candidate** |

> ~~"Gallery 825 serves as LAAA's exhibition space. The gallery features four separate spaces."~~
> "Gallery 825 is LAAA's exhibition arm. There are four gallery spaces."

## 8. AI vocabulary

Era-tagged, because the lists move. These are *literal words*, not categories — a synonym
is not implicated, and context matters (a literal *underscore* is fine).

- **2023–mid-2024:** additionally (sentence-initial), boasts, bolstered, crucial, delve,
  emphasizing, enduring, garner, interplay, intricate/intricacies, key, landscape,
  meticulously, pivotal, tapestry, testament, underscore, valuable, vibrant
- **Mid-2024–mid-2025:** align with, bolstered, crucial, emphasizing, enhance, enduring,
  fostering, highlighting, pivotal, showcasing, underscore, vibrant
- **Mid-2025–mid-2026:** emphasizing, enhance, highlighting, showcasing
- **Mid-2026 on:** challenge, clearer, dependable, echoed, foster, leverage, matters,
  multifaceted, practical, prioritize, quietly, steady, universally — plus short sentences
  held in a narrow 8–20 word band. *(The page marks this list's source unreliable; weight
  it lower than the others.)*
- **Promotional register (2023–2025):** boasts a, vibrant, rich, profound, enhancing,
  showcasing, exemplifies, commitment to, natural beauty, nestled, in the heart of,
  groundbreaking, renowned, featuring, diverse array

One of these is coincidence. Four in a paragraph is a signature. They co-occur.

## 9. The outline-formula ending

> "Despite its [positive thing], X faces challenges, including… Despite these challenges,
> X continues to thrive…"

Headings to never write: **Challenges and Future Directions · Challenges and Legacy ·
Future Outlook · Future Prospects · Legacy and Impact · Awards and Recognition**

Also cut: *In summary · In conclusion · Overall · Ultimately · The real lesson here*

This is the strongest ending tell in both sources. End on the last concrete thing you said.
If the piece needs a conclusion, it should contain information that appears nowhere above it.

## 10. Formatting

- Sentence case in headings, not Title Case.
- No bold inside prose for emphasis. No stray `**asterisks**` in non-Markdown contexts.
- No emoji in headings or list items.
- Straight quotes `"` `'` unless the house style says otherwise — not `""` `''`.
- Don't convert every passage into an inline-header bullet list. Prose is allowed to be prose.
- Correct heading levels. Don't open a document with its own title as an `<h1>` and then
  scatter more `<h1>`s through it.

## 11. Assistant voice

Never leaks into a deliverable: *Of course! · Certainly! · You're absolutely right! ·
I hope this helps · Would you like me to… · Let me know if… · Here is a… · a more detailed
breakdown · I've ensured the text adheres to…*

---

# Layer 2 — Narrative structure (fiction and narrative non-fiction)

Human vs. AI rates from StoryScope's 30 core features (n=61,608 stories). Directions,
not quotas.

## Stop over-determining the theme

| | Human | AI |
|---|---|---|
| Narrator states the theme outright | 52% | 77% |
| Dialogue used for philosophical debate | 34% | 59% |
| Thematic explicitness / moralizing (1–5) | 3.28 | 3.94 |
| Thematic unity (1–5) | 4.41 | 4.74 |

Cut the paragraph where the narrator names the lesson — it is almost always last and almost
always deletable. Characters want concrete things; they don't argue your thesis at each
other. Let details exist without paying off. Perfect thematic unity reads synthetic.

## Stop performing emotion through the body

| | Human | AI |
|---|---|---|
| Emotion as embodied metaphor | 38% | **81%** |
| Emotion named flatly | 29% | **8%** |
| Olfactory imagery | 57% | 82% |
| Setting mirrors inner state (1–5) | 3.58 | 4.07 |
| Depth of interior access (1–5) | 3.67 | 3.93 |

The widest gap in the study. AI renders fear as a tightening chest and a dimming lamp;
humans write "she was afraid" four times as often. Name the feeling sometimes. Let weather
be indifferent. Cut the smell. Let characters stay opaque.

## Stop streamlining

| | Human | AI |
|---|---|---|
| No subplots at all | 57% | 79% |
| Subplots thematically parallel | 42% | 21% |
| Resolution via protagonist's choice | 46% | 69% |
| Resolution via internal understanding | 27% | 47% |
| Character introduced by external description | 30% | 52% |
| Causal chain continuity (1–5) | 3.92 | 4.20 |
| Location variety | 1.34 | 1.08 |

Add a second thread, loosely connected. Allow coincidence and interruption. Resolution does
not have to be the protagonist choosing well and growing — external fate and other people's
decisions resolve most real situations. Introduce people through speech, not appearance.
Move around.

## Reach outside the piece

| | Human | AI |
|---|---|---|
| Explicit named reference | 47% | **24%** |
| Implicit allusion only | 50% | 72% |

Name the band, the book, the brand, the street, the year. "An old song" is the hedge.

## Acknowledge the reader

| | Human | AI |
|---|---|---|
| Fourth-wall permeability | 0.67 | 0.39 |
| Direct reader address | 0.28 | 0.07 |

An aside, a "you have to understand," a narrator admitting the account is partial. AI writes
as though no one is watching. Sparingly — the absolute gap is small.

## Break the timeline, blur the morals

| | Human | AI |
|---|---|---|
| Recontextualization after a reveal (1–5) | 3.28 | 2.95 |
| Chronological discontinuity (1–5) | 2.40 | 2.12 |
| Anachrony intensity (1–5) | 2.58 | 2.31 |
| Protagonist morally ambivalent | 59% | 38% |
| Dialogue-to-narration ratio (1–5) | 2.95 | 2.70 |

AI runs first clue to grand reveal. A human mystery opens at the funeral and spirals
backward. Make the reveal force a re-reading, not just an addition. The protagonist can be
wrong and stay wrong. More dialogue, less narration.

---

# Claude's own fingerprints

Both sources identify me specifically. Correct for these first.

1. **Flat event escalation** — SHAP 0.402, the strongest single model fingerprint in
   StoryScope's corpus. My stakes rise too evenly. Make something jump.
2. **Low event-type diversity** (0.491). The same *kind* of thing keeps happening. Vary
   the category of event, not its content.
3. **Epilogue and flashforward endings.** I reach for a quiet coda settling everyone's fate.
   Stop one scene earlier.
4. **Reverence toward convention.** 62% of Claude stories extend literary tradition rather
   than subvert it, vs. 39–56% for other models. I avoid dreams, visions and hallucination
   as devices. Permission to break form is granted.
5. **Em dashes.** A July 2026 study found that of contemporary models, **only Claude used
   em dashes more than professional writers** — ChatGPT used fewer. Prefer commas, colons,
   parentheses, or a full stop. Note the overcorrection trap: models hard-coded against em
   dashes now produce *less* punctuation variety than humans, which became its own tell.
   The target is variety, not abstinence.
6. **Most detectable of five models** by narrative structure alone (77.1% F1 without style,
   vs. 55–73% for the others). My restraint is itself a signature.

Also mine, per the Wikipedia page's model comparison: Claude and Gemini lean *less* on
broader-context framing than ChatGPT and Grok. The puffery section is a weaker risk for me
than the structural sections.

---

# What to restore

The Wikipedia page lists constructions **more common in human writing** that LLMs strip out
reaching for "formal, neutral tone." Put them back:

- Hedges and intensifiers: *very · perhaps · tends to · fairly · mostly · more or less*
- Wordy constructions that are fine: *as a result of · in order to · all of the · a part of ·
  the fact that*
- Plain *is* and *has*.
- Repeated words. Elegant variation — reaching for a synonym to avoid repeating a noun — is
  measurably an AI trait from the repetition penalty, not good style. Say "the engine" twice.
- Hard variation in paragraph length. One sentence. Then a long one.
- Flat uncertainty: "I don't know" beats "there are compelling arguments on both sides."
- At least one unresolved thread. Real arguments have loose ends.

---

# Revision pass

1. Read the last paragraph. If it summarizes, concludes, or states the point, cut it.
2. Search for trailing `-ing` clauses. Delete or promote each to a real claim.
3. Search *serves as, stands as, boasts, features, represents*. Replace with *is* / *has*.
4. Search *not only, not just, rather than, isn't X — it's*. Keep at most one.
5. Count the three-item lists. Break the pattern in most of them.
6. Find every unnamed authority (*experts, observers, critics, sources*). Name or cut.
7. Find every vague allusion (*an old film, a certain philosopher*). Name or cut.
8. Scan for AI-vocabulary clusters. Four in a paragraph is a rewrite.
9. Check for curly quotes, Title Case headings, bold in prose, emoji in headings.
10. Count em dashes. Vary the punctuation rather than deleting the dashes.
11. *(Narrative only)* Is there a second thread? Is the resolution the protagonist choosing
    wisely and growing? Is every paragraph caused by the previous one?

---

# Do not overcorrect

**The Wikipedia page's own list of indicators that do not work** — do not chase these, and
never treat them as evidence against a human writer:

- **Perfect grammar.** Many people write well.
- **Mixed casual/formal register**, or prose that is both clinical and emotional. Indicates
  a technical writer, youth, playfulness, or neurodivergence as often as a model.
- **"Bland" or "robotic" prose.** LLM output skews positive and verbose, not robotic.
- **"Fancy" or academic prose.** The correlation is to *specific words*, not to formality.

And on the writing side:

- Random flashbacks are not structure. Nonlinearity must earn its disclosure.
- Forced reader address ("Dear reader, I ask you —") reads worse than none.
- Ambiguity is not an excuse for an unfinished ending.
- Technical and instructional writing needs tidy causality, explicit theses, and parallel
  lists. Do not import this there.
- Do not strip a tic while leaving the emptiness it marked. That is the failure mode both
  sources warn about.

When the user asks for polished, conventional, fully-resolved prose, write that. Flag in one
sentence that you have set this aside, and move on.

---

*Sources: Russell, Rajendhran, Pham, Iyyer & Wieting, "StoryScope: Investigating
idiosyncrasies in AI fiction," COLM 2026 (arXiv:2604.03136). Wikipedia:Signs of AI writing,
retrieved December 2026 — a descriptive field guide maintained by WikiProject AI Cleanup,
scoped to informational writing and explicitly not to fiction.*
