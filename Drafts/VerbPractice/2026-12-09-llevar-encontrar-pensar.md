# New verb practice — December 9, 2026

## Scope and choices

Add three dedicated verb lessons after 1AO.1. The prior catalog's primary-target
lemmas are dar, decir, estar, hablar, hacer, ir, llegar, poder, poner, querer,
saber, salir, tener, tomar, traer, venir, and ver. Llevar, encontrar and pensar
have not had dedicated packs, although supporting vocabulary may have appeared.
These choices occur in common-verb lists, including
[SpanishDictionary's 50-verb list](https://www.spanishdict.com/lists/5057119/50-most-common-verbs).
There is no single authoritative “top 50”; practical usefulness governs this batch.
Catalog coverage is not a claim of learner mastery.

| Lesson | Tracked present | Tracked preterite | Everyday uses |
| --- | --- | --- | --- |
| 1AP.1 — Llevar: present and past | llevo / llevamos | llevé / llevamos | Carry essentials, take people and packages, wear clothes, handle a return |
| 1AQ.1 — Encontrar: present and past | encuentro / encontramos | encontré / encontramos | Find missing belongings, useful places, a price, an error or a solution |
| 1AR.1 — Pensar: present and past | pienso / pensamos | pensé / pensamos | Think about people or choices; state intentions; describe a past plan |

## Sequence and support

Each pack has 44 attempts and 38 distinct Spanish sentences. Steps 1–22 stay in
the present; steps 23–44 stay in the preterite. Each block has 3 Spanish Easy
foundations, 3 English Medium variations, 4 short English Hard prompts, 6 fresh
English Hard combinations, 3 Spanish Easy connections, then the 3 connections
recalled in order 3, 1, 2. Totals per lesson: 12 Easy, 6 Medium, 26 Hard.
Only six longer connections repeat, once each. All other sentences appear once.
Medium hides only the focus verb, after both persons have appeared in Easy.
All focus forms are visibly previewed before recall. The sequence is fixed for
stable pause/resume; no runtime randomization or extra retry injection is added.

Ordinary Hard prompts reuse supported content. The only tokens appearing in
Hard before any visible preview in their own pack are familiar carryovers:

- Llevar: cuando, no, o, siempre, viernes, y.
- Encontrar: a, de, dónde, los, niños, pero, veces (including the familiar
  expression a veces, split into separate words by the token audit).
- Pensar: no, otro.

These are intentional light recombinations, not new focus grammar. Longer/newer
connections get a full Easy preview before their later recall. Examples include
car trouble, a missed bus, missing paperwork, sending an address again, comparing
prices, finding work, asking for help, sharing a taxi and requesting information.
Supporting verbs and forms are not separate primary targets. Some, such as
faltaba, perdió, guardo, decidimos and pedí, are deliberate supported stretches.
Avoid niche hobby vocabulary; surrounding nouns should earn their practice time.

## Meaning and canonical answers

- Llevar covers take/carry and wear. It does not introduce duration constructions
  such as llevo dos años, or attempt a traer/llevar contrast lesson. Taking people
  includes the personal a. Clothing examples use natural wear translations.
- Encontrar focuses on finding things/places/solutions, not reflexive encontrarse.
  No encuentro is naturally cued as “I cannot find”; no separate poder target is
  implied. Encuentro changes its stem; encontramos and the preterite do not.
- Pensar en + noun means think about; pensar + infinitive expresses an intention.
  Pienso changes its stem; pensamos and the preterite do not. Past intentions are
  cued as “planned to”; they do not establish whether the action happened. The
  longer pensé salir example explicitly contrasts intention with an interruption.
  Lo pensé is previewed in full as “I thought it over.” Opinion + que and the
  subjunctive are not the learning focus of this pack.
- Each nosotros surface form is shared across present and preterite. Distinct
  target IDs preserve metadata, and past nosotros prompts use clear time cues.
  The existing app may still pool summaries by surface form.
- These are single canonical practice answers, not claims that other natural
  translations are wrong. Correct accents and function words stay intact.

## Validation and publication

Candidate catalog revision 25 adds these three packs and directory entries at
Verb Practice → Present & Past. Existing lesson versions, hashes, IDs, archives,
review, future lessons and flashcard feeds are unchanged. No app install is needed.

Validated with the current production LessonPackLoader, LessonContentCache,
AttemptGrader, LessonRunner, LessonProgressStore and LessonLibrary:

- Complete catalog load and integrity checks; 44 steps/38 distinct phrases each.
- Both tense blocks, Easy previews, Medium target masks and full Hard masks.
- All 132 canonical sequence answers accepted; 228 whole-token competing-form
  substitutions rejected, excluding identical present/past surface forms.
- Full completion; 21 persisted resume points around support, tense and repeated
  sentence boundaries; navigation into, between and after the new lessons.
- Only the intended new entries are added; all prior pack identities/hashes remain.

Device microphone recognition is not covered by deterministic content checks.
Production HTTPS refresh and offline reconstruction are verified after publication.
