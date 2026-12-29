# Language Tutor Lesson Content

Public lesson files for the Language Tutor app. This repository contains lesson
Markdown, the versioned manifest, and the authored navigation directory.

The app retrieves `lesson_manifest.json` over ordinary HTTPS. Lesson paths and
`directoryFile` are relative to that manifest. Navigation comes from the authored
directory, not physical folders.

## Flashcard content draft

[Everyday Spanish — Starter](Drafts/Flashcards/everyday-spanish-starter.md) is the
initial 60-card set: practical short expressions, clear English cues, one Spanish
answer per card, and provisional Foundation/Everyday labels. It includes a
suggested ten-card first tryout. The Markdown is editable content for the planned
flashcard feature, not an executable lesson pack. Flashcard mode still needs
implementation; this draft is not listed in the active app catalog.

## Lesson names and curriculum

Verb Practice contains Present & Past, Future, and Mixed Tenses. Unit Reviews,
Situational Practice, and Archive are separate folders. Flashcards have their
own catalog. Older release notes below use the names in effect at publication.

Use directory `displayTitle` for a two-digit position and the verb with its
meaning or use. Put the forms in `displaySubtitle`. Number within each folder.
Use a distinct use for repeated verbs. Keep the canonical ID, pack title,
version, file, and checksum stable when renaming or moving an entry. A saved
run compares the entire lesson definition, including its embedded title.

Each lesson in the manifest carries a `curriculum` object. These fields support
future browsing and have no effect on grading or the Easy, Medium and Hard steps.

| Field | Meaning |
| --- | --- |
| verbs | Lowercase Spanish infinitives. Reviews can list several. An empty array means no single verb focus. |
| level | Provisional CEFR estimate for the material. It does not assess the learner. |
| focus | Grammar or communication objective |
| unit | Provisional grouping key. The eight verbs from Dar through Llegar share core-3 with the first review. |
| sequence | One-based position in the current folder. The directory controls navigation. |
| theme | Everyday context or communicative purpose |
| archived | True for originals kept for history and replay |

Keep archived and current versions independent. For another way to browse the
same lesson, reference its existing ID with a unique directory entry ID.
Increment both catalog revisions together for navigation or metadata edits.

### Second refresh batch — Estar, Hacer, Poder, Ir and Dar

The November 19 refresh worked well for the learner. This batch continues that
approach with five more lessons, placed immediately after refreshed 1Y.1 Tener.
Their original entries move from Present & Past to the existing archive, in the
same order. The first refresh batch, future lessons and Unit Review 1 are unchanged.
The introductory Poder packs remain available; this refresh replaces 1AB.1's
position in the active list, not every lesson containing poder.

| Lesson | Present / preterite focus | Situations |
| --- | --- | --- |
| 1Z.1 — Estar | estoy / estamos; estuve / estuvimos | Library visits, rooftop skies, a post office queue, rehearsals, readiness and tiredness |
| 1AA.1 — Hacer | hago / hacemos; hice / hicimos | Crosswords, copies, thread bracelets, compost, videos and shopping lists |
| 1AB.1 — Poder | puedo / podemos; pude / pudimos | Moving furniture, offline maps, hearing birds, reaching shelves, sewing and small print |
| 1AC.1 — Ir | voy / vamos; fui / fuimos | Parcels, swimming, a flower market, boats, haircuts and exploring the town center |
| 1AD.1 — Dar | doy / damos; di / dimos | Feeding fish, handing over keys, hugs, game instructions, thanking someone and second chances |

All five titles end with **Refreshed**. Each has 44 attempts and 38 distinct
sentences: 6 Spanish Easy, 6 English Medium, 8 short English Hard, 12 recombined
English Hard, 6 new Spanish Easy connections, and those connections once more
in a different fixed English Hard order. Only the six longer sentences repeat.
The four focus forms are visible before recall, and Medium hides only the focus
form. Each phrase retains one tracked primary target and one canonical answer.

The first Hard sections recombine supported vocabulary. Light stretches are
familiar question/negative words, time cues such as sábado/todavía, demonstratives,
and number/gender changes such as cansados, copia/contratos and roja. Longer
additions receive a full Easy preview. In Dar, `para que entre` is one supported
contextual stretch, not a new subjunctive lesson or independently graded target.
Estar uses completed past visits or bounded experiences; it does not imply that
all past states require the preterite. Poder cues distinguish current ability
from successful past attempts and past inability; `was able to hear` is used
where `managed to` would imply an unnecessary struggle. Ir focuses on movement
and destinations, with familiar `ir a nadar`, not a new future-tense unit. Dar
includes conventional expressions translated by meaning, such as `dar de comer`
(feed) and `dar las gracias` (thank). The masculine speaker adjectives in Estar
follow the existing canonical-answer convention; they are not separate targets.

Catalog 24 adds five new canonical IDs at version 1, preserving all 31 earlier
manifest entries and hashes, all existing navigation references, and unrelated
folders. The original files stay at their published paths. Validation uses the
production parser, validator, grader, runner, library and cache: masks, target
metadata, prior focus exposure, repetition limits, 220 canonical answers, 660
wrong-focus substitutions, three pause/resume cases per new lesson, completion,
and folder navigation. Release verification also checks the ordinary HTTPS
update from catalog 23 and reconstruction from cache with no network access.
This does not simulate live speech recognition or transfer old progress to the
new lessons.

### First refresh batch — Traer, Poner and Tener (catalog 23)

| Lesson | Focus | Situations |
| --- | --- | --- |
| 1W.1 — Traer: present and past | traigo / traemos / traje / trajimos | Books and blankets for a shelter, guitars, team fruit, card games, packing boxes |
| 1W.2 — Traer: purposes and connections | Bringing something for a purpose or reason | Making a poster, a vegetable garden, insects and a magnifying glass, sharing bread, tying branches |
| 1W.3 — Traer: short stories and tense switching | Contrast completed actions with today | A bicycle and its receipt, a lamp repair, a puzzle and its pieces |
| 1X.1 — Poner: present and past | pongo / ponemos / puse / pusimos | Charging phones, jar labels, alarms, laundry, music, storing vegetables |
| 1Y.1 — Tener: present and past | tengo / tenemos / tuve / tuvimos | A dentist appointment, a power outage, cold and thirst, event tickets, costume ideas |

Each title ends with **Refreshed**. Each pack has 44 attempts, 38 distinct
sentences, and the recent six-stage progression: 6 Easy → 6 Medium → 8 Hard →
12 Hard → 6 Easy → 6 Hard. The first 32 sentences appear once. The last six get
one supported preview and one recall in a different fixed order. All four focus
forms are shown in Easy before recall; Medium hides only the focus form. The
first Hard section uses short phrases before the recombined section. The three
Traer packs retain distinct purposes instead of becoming identical core-form
drills. Both later Traer packs now include Medium and Hard practice.

Each phrase has one primary target and one canonical answer. In mixed-tense
Traer sentences, another correctly used form is context and is excluded from
the competing-form list. Context words still participate in whole-sentence
coverage; these packs do not introduce independent grading of multiple verbs.

Key vocabulary is supported before recall. Deliberate light stretches in early
Hard include familiar negatives/questions, plural or gender changes (juegos,
lupas, frascos, equivocado), the familiar imperfect context forms estaba/tenían,
and closed versus open (cerrada/abierta). Longer additions such as caber,
devolver, missing puzzle pieces, and acabar de receive a complete Easy preview.
These are context, not new tense targets. Tener's past cold/thirst examples
describe bounded past experiences rather than claiming the preterite is the
only possible tense for those states. Poner expressions are translated by
meaning: set an alarm, put a phone on charge, run the washing machine.

Pre-publication checks use the production parser, validator, grader, runner,
library, and cache: 220 canonical answers, 649 wrong-focus substitutions,
mask/exposure/repetition checks, three pause/resume positions per lesson,
completion, and navigation through all four folders. All 26 original manifest
entries and file hashes, and every existing navigation reference, are preserved.
Publication also requires real HTTPS bootstrap refresh and fresh offline cache
reconstruction. These checks do not simulate live microphone recognition.

## Publishing changes

1. Author and validate the Markdown pack with the app’s existing lesson validator.
2. Keep the canonical lesson ID when editing an existing lesson. Increment its
   `lessonVersion` in the pack and manifest when its content changes.
   If retaining the original as a separately playable archive, give the refreshed
   replacement a new canonical ID instead; preserve the original ID and version.
3. Calculate the SHA-256 of the exact Markdown bytes (for example,
   `shasum -a 256 Lessons/venir-01.md`) and update its manifest entry.
4. Add or update directory references. Cross-listed entries share a canonical
   lesson ID and use distinct entry IDs.
5. Increment `catalogRevision` in both JSON files to the same higher number.
6. Commit and push the complete content set, then use Refresh Lessons in the app.

The app activates only a fully validated catalog and retains its prior local copy
when a download or validation fails. Learner progress stays local to the app.
To roll back content, publish the restored content with a new higher catalog
revision and correct hashes rather than lowering the revision.

## Bootstrap URL

https://raw.githubusercontent.com/sdeparis12-stack/language-tutor-content/main/lesson_manifest.json

## Lesson 1W series

All three lessons appear together under **Verb Practice**. Each item has one
canonical Spanish answer; repeat that answer exactly. Traer is the primary focus.
Venir, decir, object pronouns, and embedded imperfect forms are context rather
than separately tracked targets; the app still checks the complete sentence.

- **1W.1 — Traer: present and past**: original items 1–30, plus the supported coat
  vocabulary repair (31 steps). This existing lesson is unchanged.
- **1W.2 — Traer: vocabulary and connections**: original items 31–58 (28 steps).
  Spanish Easy introduces each group; English Medium hides the traer form only.
  Covers dessert, luggage, photographs, and combinations with venir and decir.
- **1W.3 — Traer: stories and tense switching**: original items 59–76, with six
  Spanish Easy exposures before the 18 English Hard recall items (24 steps).
  The support covers phone/only, later, “todo lo que necesitábamos,” “quería tomar
  fotos,” and “esta vez.” The full original answers for items 66 and 67 are the
  canonical answers; shorter alternatives and Voice Mode directions are omitted.

When a sentence contains both present and past traer forms, its past form is the
single tracked primary target. Other correctly expected traer forms are excluded
from competing-form metadata. The final mixed challenge retains its original
sentence order, wording, and full-sentence recall requirement.

Catalog revision 5 adds 1W.2 and 1W.3 without changing earlier lesson IDs, versions,
content, or progress. Publication was checked with the app's production parser,
validator, grader, runner, cache, and content-sync path. All 52 new steps were
checked for exact source wording, masks, canonical-answer success, and rejection
of a wrong primary traer form. These checks do not simulate live speech recognition.

## Lesson 1Y.1 — Tener: present and past

Follows 1X.1's six-stage, 44-step structure exactly, using tengo / tenemos and
tuve / tuvimos as the four primary forms. Practice includes meetings, appointments,
time, car problems, luck, and doubts. New content vocabulary first appears in
supported Spanish; familiar present forms and time markers are used for switching.

| Stage | Prompt and support | Steps |
| --- | --- | ---: |
| Supported past introduction | Spanish Easy | 6 |
| Simple past recall | English Medium; only the tener form hidden | 6 |
| Short past switching | English Hard | 8 |
| Present/past switching | English Hard | 12 |
| Supported cumulative mix | Spanish Easy | 6 |
| Cumulative past recall | English Hard | 6 |

Each sentence has one canonical answer and one primary tener target. Venir, decir,
traer, and poner reappear as context in the final mixed section; they do not gain
separate target tracking. The whole sentence still needs to match the displayed
canonical answer. There are 32 phrase-bank entries and 44 total attempts, including
26 Hard attempts. The lesson appears directly after 1X.1 under Verb Practice.

Catalog revision 8 adds this lesson without changing existing packs or their
versions. Validation uses the app's production parser, grader, masks, runner, and
catalog checks, including 44 canonical answers and 132 wrong-form checks. Live
speech recognition remains a device-level check.

## Lesson 1Z.1 — Estar: present and past

Follows 1Y.1's six-stage, 44-step structure with estoy / estamos and
estuve / estuvimos. Practice focuses on where you are today and where you were
during a completed past visit. Locations include the office, museum, pharmacy,
station, home, and park. New content vocabulary appears in supported Spanish
before recall; familiar present forms and time markers support tense switching.

The progression is 6 Spanish Easy introductions, 6 English Medium attempts with
only the estar form hidden, 8 short English Hard switches, 12 present/past
English Hard switches, 6 Spanish Easy mixed sentences, and 6 English Hard mixed
recall attempts: 32 phrase-bank entries and 44 attempts, including 26 Hard.

Each sentence has one canonical answer and one primary estar target. Venir,
traer, decir, and tener return as context in the mixed section; the app still
checks the whole canonical sentence. The lesson follows 1Y.1 under Verb Practice.

Catalog revision 9 adds this lesson without changing earlier packs or versions.
Validation uses the app's production parser, grader, masks, runner, and catalog
checks, including all 44 canonical answers and 132 wrong-form checks. Live speech
recognition remains a device-level check.

## Lesson 1AA.1 — Hacer: present and past

Follows 1Z.1's six-stage, 44-step structure with hago / hacemos and hice / hicimos.
Practice covers making meals, making plans and reservations, asking questions,
and exercising. New content vocabulary appears in supported Spanish before
recall; present forms and familiar time markers support tense switching.

The progression is 6 Spanish Easy introductions, 6 English Medium attempts with
only the hacer form hidden, 8 short English Hard switches, 12 present/past
English Hard switches, 6 Spanish Easy mixed sentences, and 6 English Hard mixed
recall attempts: 32 phrase-bank entries and 44 attempts, including 26 Hard.

Each sentence has one canonical answer and one primary hacer target. The final
section revisits venir, traer, decir, poner, tener, and estar as context, while
the app still checks the whole canonical sentence. In combinations such as
"vine temprano e hice la cena," e means "and": y becomes e before the initial
/i/ sound in hice and hicimos. These combinations appear with Spanish support
before recall. English translations use natural phrasing, so hacer una pregunta
is "ask a question" and hacer ejercicio is "exercise."

The lesson follows 1Z.1 under Verb Practice. Catalog revision 10 adds this lesson
without changing earlier packs or versions. Validation uses the app's production
parser, grader, masks, runner, and catalog checks, including all 44 canonical
answers and 132 wrong-form checks. Live speech recognition remains a device-level
check.

## Lesson 1AB.1 — Poder: present and past

Follows 1AA.1's six-stage, 44-step structure with puedo / podemos and pude /
pudimos. Practice covers finishing work, reservations, getting to meetings,
buying tickets, opening a door, and finding keys. Positive past examples use
"was/were able to" for achieved actions; negative examples practice no pude /
no pudimos. The infinitive after poder stays unchanged.

The progression is 6 Spanish Easy introductions, 6 English Medium attempts with
only the poder form hidden, 8 short English Hard switches, 12 present/past
English Hard switches, 6 Spanish Easy mixed sentences, and 6 English Hard mixed
recall attempts: 32 phrase-bank entries and 44 attempts, including 26 Hard.
New content vocabulary appears in supported Spanish before recall.

Each sentence has one canonical answer and one primary poder target. Familiar
venir, tener, traer, estar, hacer, and decir forms return in the mixed section
as context; the app still checks the complete canonical sentence.

The lesson follows 1AA.1 under Verb Practice. Catalog revision 11 adds it without
changing earlier packs or versions. Validation covers the app's parser, grader,
masks, runner, and catalog checks, including 44 canonical answers and 132
wrong-form checks. Live speech recognition remains a device-level check.

## Lesson 1AC.1 — Ir: present and past

Follows 1AB.1's six-stage, 44-step structure with voy / vamos and fui / fuimos.
The focus is going to places: the supermarket, station, pharmacy, museum, office,
and park. Destination phrases reinforce a la and al. All uses of fui / fuimos
in this pack mean "went"; the shared ser forms are not introduced here.

The progression is 6 Spanish Easy introductions, 6 English Medium attempts with
only the ir form hidden, 8 short English Hard switches, 12 present/past
English Hard switches, 6 Spanish Easy mixed sentences, and 6 English Hard mixed
recall attempts: 32 phrase-bank entries and 44 attempts, including 26 Hard.
New content vocabulary appears in supported Spanish before recall.

Each sentence has one canonical answer and one primary ir target. Hacer, tener,
poder, traer, decir, and estar return as context in the final section. Other
verbs are not separate primary targets; the app still expects every word of the
canonical sentence under its existing word-coverage grading.

The lesson follows 1AB.1 under Verb Practice. Catalog revision 12 adds it without
changing earlier packs or versions. Validation covers the app's parser, grader,
masks, runner, and catalog checks, including 44 canonical answers and 132
wrong-form checks. Live speech recognition remains a device-level check.

## Lesson 1AD.1 — Dar: present and past

Follows 1AC.1's six-stage, 44-step structure with doy / damos and di / dimos.
Practice covers giving answers, tips, gifts, and explanations, alongside the
common expressions dar un paseo (take a walk) and dar las gracias (say thank you).
The supported gift sentence introduces le with an explicit recipient, mi hermana.

The progression is 6 Spanish Easy introductions, 6 English Medium attempts with
only the dar form hidden, 8 short English Hard switches, 12 present/past
English Hard switches, 6 Spanish Easy mixed sentences, and 6 English Hard mixed
recall attempts: 32 phrase-bank entries and 44 attempts, including 26 Hard.
New content vocabulary appears in supported Spanish before recall.

Each sentence has one canonical answer and one primary dar target. Ir, tener,
hacer, estar, decir, and poder return as context in the final section. Other
verbs are not separate primary targets; the app still expects every word of the
canonical sentence under its existing word-coverage grading.

The lesson follows 1AC.1 under Verb Practice. Catalog revision 13 adds it without
changing earlier packs or versions. Validation covers the app's parser, grader,
masks, runner, and catalog checks, including 44 canonical answers and 132
wrong-form checks. Wrong-form substitutions match whole words so di does not
alter dije. Live speech recognition remains a device-level check.

## Lesson 1AE.1 — Ver: present and past

Follows 1AD.1's six-stage, 44-step structure with veo / vemos and vi / vimos.
Practice covers movies, museum exhibitions, family, friends, trip photographs,
and phone messages. Seeing a specific person uses the personal a, introduced
in supported phrases before recall. Ver una película is translated naturally
as "watch a movie." Each prompt has one canonical Spanish answer.

The progression is 6 Spanish Easy introductions, 6 English Medium attempts with
only the ver form hidden, 8 short English Hard switches, 12 present/past
English Hard switches, 6 Spanish Easy mixed sentences, and 6 English Hard mixed
recall attempts: 32 phrase-bank entries and 44 attempts, including 26 Hard.
New content vocabulary appears in supported Spanish before recall.

Each sentence has one primary ver target. Ir, tener, hacer, estar, dar, and poder
return as context in the final section. Other verbs are not separate primary
targets; the app still expects every word of the canonical sentence under its
existing word-coverage grading.

The lesson follows 1AD.1 under Verb Practice. Catalog revision 16 adds it while
preserving all 14 previous lesson entries, including Visiting Friends version 2.
Validation covers the app's parser, grader, masks, runner, and catalog checks,
including 44 canonical answers and 132 whole-word wrong-form checks. Live speech
recognition remains a device-level check.

## Lesson 1AF.1 — Decir: present and past

Follows the established six-stage, 44-step structure with digo / decimos and
dije / dijimos: 12 Spanish Easy, 6 English Medium, and 26 English Hard attempts.
Decir previously appeared as context; this is its first dedicated Drill pack.
Practice includes telling the truth, saying names and addresses, brief remarks,
saying nothing, and communicating a meeting time.

The six longer sentences deliberately vary their structure: a why-question, a
negative with a reason, a time phrase before reported speech, a contrast with
pero, a message report, and an embedded where-clause. They revisit poder, ver,
ir, dar, traer, and poner in a different order. New words and structures first
appear in Spanish Easy. Final Hard recall uses the fixed mixed order p30, p27,
p32, p28, p31, p29 rather than replaying the exposure order. Each sentence still
has one canonical answer and one primary decir target.

Authoring preference for subsequent lessons: vary the longer sentence openings,
clause structures, situations, maintenance verbs, and yo/nosotros order. Avoid
repeatedly using "Tuvimos tiempo," "Pudimos salir," or "Estuvimos" as a template.
Use deliberate variety with supported exposure; keep published sequence order
stable for resume and progress. This is authored variety, not runtime shuffling.

Catalog revision 17 appends the lesson after 1AE.1 in Verb Practice and preserves
all 15 prior lesson entries, including Visiting Friends version 2. Validation
covers 44 canonical answers, 132 wrong-form checks, masks, full completion, and
next-lesson navigation. Live speech recognition remains a device-level check.

## Lessons 1AG.1–1AK.1 — Five-verb practice batch

| Lesson | Focus | Present: yo / nosotros | Preterite: yo / nosotros |
| --- | --- | --- | --- |
| 1AG.1 | Querer | quiero / queremos | quise / quisimos |
| 1AH.1 | Saber | sé / sabemos | supe / supimos |
| 1AI.1 | Hablar | hablo / hablamos | hablé / hablamos |
| 1AJ.1 | Salir | salgo / salimos | salí / salimos |
| 1AK.1 | Llegar | llego / llegamos | llegué / llegamos |

Querer and salir refresh the learner's earlier Voice Mode practice. Each pack
keeps the six-stage structure: 12 Spanish Easy, 6 English Medium, and 26 English
Hard attempts. The batch supplies 220 attempts, including 130 Hard attempts.
Each sentence has one canonical answer and one primary target; other verbs
provide context, while the app still expects the whole canonical sentence.

Saber contrasts knowing now with finding out in the past: sé / sabemos versus
supe / supimos. Querer practices bounded past wants, with no quise / no quisimos
translated as refusal in the selected examples. These are contextual meanings,
not universal word-for-word substitution rules.

Hablamos, salimos, and llegamos share their present and preterite surface forms.
Time cues distinguish the intended readings, and target metadata keeps their
person and tense separate. A shared surface form is never listed as its own
competing answer. Background imperfect forms había and hacía in the supported noise and weather
sentences are context, not new primary targets.

The longer sections vary questions, reasons, contrasts, time clauses, reported
information, destinations, and everyday situations. New vocabulary appears with
Spanish support before English recall. Each final Hard section uses a distinct,
fixed mixed order so practice is less predictable while resume stays stable.

Catalog revision 18 appends all five after 1AF.1 in Verb Practice, preserving all
16 existing lesson entries, versions, and files, including Visiting Friends v2.
Validation covers 220 canonical answers, 528 wrong-form substitutions, masks,
target tense and person, full completion, and navigation between lessons. These
checks do not simulate live speech recognition.

Suggested follow-up: two unit reviews, one mixing irregular verbs and another
combining verbs in everyday situations. Those reviews are not part of this batch.

## Unit Review 1 — Mixed Verbs: Present & Past

The first cumulative review is listed directly after 1AK.1 under Verb Practice.
Its title starts with **Unit Review 1** so it is distinct from individual verb
lessons. The subtitle is **Easy → Medium → Hard · 48 exercises**. Future reviews
should use the same `Unit Review N —` prefix and stable `unit_review_NN_...` ID.

Version 2 gives the review a gentler progression: 16 selected phrases, each
practiced in Easy, Medium, and Hard. Two rounds keep the supported practice close
to recall. Each round mixes verbs, and each support level uses a different fixed
order so the next answer cannot be inferred from the preceding sequence.

| Round | Spanish Easy | English Medium | English Hard |
| --- | ---: | ---: | ---: |
| Short mixed foundations | 8 | 8 | 8 |
| Contrasts and connections | 8 | 8 | 8 |

Easy shows the complete Spanish sentence. Medium hides only the primary verb
form while leaving the rest of the sentence visible. Hard hides the full Spanish
sentence. Every Hard sentence in this revision has already appeared in both
Easy and Medium within the same round. There are 48 attempts, including only
16 Hard attempts, rather than the original jump from 6 Easy to 26 Hard.

The main focus remains querer, saber, hablar, salir, and llegar, with dar, ver,
and decir as reinforcement. Knowing versus finding out, wanting versus refusing,
and present/past nosotros forms return in separate rounds. Each sentence has one
canonical answer and one primary tracked target. Other verbs provide context;
the app still checks full-sentence word coverage. Shared present/past surface
forms use time cues and distinct target metadata and never compete with themselves.

Authoring preference for future lessons and reviews: preview the focus forms and
key learning vocabulary in Easy or Medium before Hard. Exact sentence previews
are useful but not mandatory everywhere. Familiar vocabulary substitutions and
occasional new material are welcome as stretch goals. Keep the overall progression
supportive; do not treat this preference as an absolute ban on novelty in Hard.
This revision deliberately previews every complete sentence to ease back into recall.

Catalog revision 20 updates this existing review to lessonVersion 2, retaining its
canonical ID, title, directory entry, and all other lesson files and versions.
The app retains history under the same lesson ID. A saved run from version 1 cannot
resume against the new sequence; the app asks for a restart and keeps earlier results.

Validation covers 48 canonical answers, 123 wrong-form substitutions, Medium masks,
prior Easy/Medium exposure for every Hard phrase, target metadata, two resume cases,
full completion, and navigation after 1AK.1. Download and offline loading use the
production content path. Live speech recognition remains a device-level check.
Dynamic retries and Unit Review 2 are future work.

## Lesson 1AL.1 — Tomar: present and past

Practices tomo / tomamos and tomé / tomamos through cycling, a bus ride to a game,
drawing and music classes, gardening, and walking the dog. The six uses are
drinking water, taking a bus, taking notes, taking a break, making a decision,
and taking a route. Translations follow the expression: tomar una decisión is
"make a decision," while tomar agua is "drink water."

| Stage | Support | Attempts |
| --- | --- | ---: |
| New settings and all four target slots | Spanish Easy | 6 |
| Guided variations | English Medium; only the tomar form hidden | 6 |
| Short mixed recall | English Hard | 8 |
| Recombined present/past practice | English Hard | 12 |
| New longer connections | Spanish Easy | 6 |
| Mixed challenge in a different order | English Hard | 6 |

There are 44 attempts and 38 distinct sentences. The first 32 sentences appear
only once; six longer sentences each appear once with support and once in Hard.
Medium varies the supported situations instead of replaying Easy sentences.
The earlier Hard sections recombine previously supported forms and vocabulary.
All four person/tense targets appear visibly in Easy before recall. New content
words used in Hard appear first in Easy or Medium; familiar a and del are assumed.
The shared tomamos form uses time cues or a clear past narrative, with separate
present and preterite metadata. Each sentence has one primary target and one
canonical answer. Other verbs remain context under full-sentence word coverage.

### Ongoing authoring preference: vary the surrounding language

Rotate everyday settings, objects, activities, and sentence structures across
lessons. Avoid repeatedly centering dinner, breakfast, meetings, reservations,
and museums. Rehearse the learning focus through different supported contexts;
do not default to repeating every full sentence in all three difficulty levels.
Longer or more demanding sentences can benefit from a full supported preview.
Keep new focus forms and key vocabulary supported, while allowing familiar word
substitutions and occasional novelty as stretch goals. These are flexible
teaching preferences, not a ban on any topic or an exact-preview requirement.

Catalog revision 21 appends 1AL.1 after Unit Review 1 in Verb Practice. It preserves
all 22 existing lesson entries, versions, files, and navigation entries, including
Unit Review 1 version 2. The review itself is unchanged pending further discussion.
Validation covers canonical and wrong-form grading, Medium masks, supported focus
forms/vocabulary, full completion, resume, navigation, and download/offline loading.
Live speech recognition remains a device-level check.

## Future sequence — 1AM.1, 1AN.1, and 1AO.1

These three lessons extend familiar verbs into future meaning before expanding
the verb inventory. Practice them in catalog order after 1AL.1:

| Lesson | Learning focus | Main forms |
| --- | --- | --- |
| 1AM.1 — Hablar: future plans | Going to speak/talk | voy a hablar / vamos a hablar |
| 1AN.1 — Salir: yesterday, today & tomorrow | Switch among completed actions, current actions, and plans | salí / salimos; salgo / salimos; voy a salir / vamos a salir |
| 1AO.1 — Tomar: simple future | Will take/have, with a little going-to reinforcement | tomaré / tomaremos |

Each pack has 44 attempts and 38 distinct sentences: 6 Spanish Easy foundations,
6 English Medium variations, 8 short English Hard prompts, 12 recombined English
Hard prompts, 6 Spanish Easy connections, and those 6 connections recalled in a
fixed mixed Hard order. Only the longer connections repeat once. Medium hides only
the primary target token. All tracked forms appear visibly in Easy before recall;
Hard vocabulary is previewed in Easy or Medium, with familiar infinitive tomar
assumed from 1AL.1. There are 132 attempts across the sequence, 78 of them Hard.

Hablar uses neighbors, noise, a move, a video call, a sports coach, and a book club.
Salir uses swimming, shopping, rain boots, the cinema, and a walk in the woods.
Tomar uses a terrace coffee, coastal trains, window measurements, pottery, running,
and traffic. Keep rotating surrounding topics in subsequent packs.

Grammar and grading notes:
- The first future construction is present-tense ir + a + infinitive: voy/vamos
  change for the speaker, while hablar/salir stay infinitives. It expresses plans
  and is not restricted to events that are immediately about to happen.
- For these constructions, the single primary target is voy or vamos, with lemma
  ir and tense present. The full expected sentence still includes a + infinitive
  and is checked under the app's existing full-sentence word-coverage grading.
  Do not mislabel the auxiliary as a conjugation of hablar or salir.
- Salir's present and preterite salimos share a surface form; time cues and
  separate target metadata distinguish the intended reading. Present-with-hoy
  examples use current-day contexts; the present can also express arrangements.
- Tomaré/tomaremos use future endings on the infinitive tomar. The lesson teaches
  the regular I/we pattern; irregular simple-future stems are future work.
- Simple future and ir a can overlap in real speech. English cues specify
  "will" or "going to" to establish one canonical answer for this exercise,
  rather than claiming one Spanish form is the only possible translation.

Catalog revision 22 appends the three lessons without changing the 23 existing
lesson entries or files, including Unit Review 1. Canonical answers, wrong focus
forms, masks, metadata, supported vocabulary, pause/resume, completion, navigation,
and real HTTPS/offline loading are validated using production app components.
Live speech recognition remains a device-level check. Dynamic retries are not
included in this content release.

## Words & Expressions starter — December 4, 2026

`Flashcards/everyday-spanish-starter.json` is the version 1 executable deck for the
new basic flashcard mode: 60 practical phrases, ten random distinct cards per
session, English cue, tap to reveal Spanish, then speak. The app bundles the same
JSON for offline use. Open **Words & Expressions → Refresh Cards** to check for
newer deck versions. This feed is separate from the Drill/Scenario manifest.

The editable source is `Drafts/Flashcards/everyday-spanish-starter.md`. Each JSON
card has a stable ID, English cue, Spanish answer, editorial level and optional
English context note. Update the JSON and increment its integer `version` when
publishing changes. Preserve IDs for typo corrections; use a new ID for a
materially different expression. Both starter levels are mixed; adaptive
reinforcement and difficulty selection are future app features.

## Situational flashcard folders — December 7, 2026

The folder-capable app reads `Flashcards/catalog.json`: the unchanged 60-card
Everyday Spanish starter, plus Making plans, At the restaurant, and Asking for
directions with 24 cards each. The three new pools add 52 expressions and reuse
20 existing card IDs, for 112 distinct cards across the catalog.

Choose a folder in Words & Expressions and start ten cards; Another 10 stays in
the same folder. All folders work offline from the bundled catalog. Refresh Cards
checks for newer catalog versions. Installing the new app is necessary to see
the picker; older apps retain the unchanged starter-only feed.

Edit `Drafts/Flashcards/situational-first-batch.md` and the catalog together. The
catalog embeds ordered decks and their cards. Increment its version on updates
and increment an affected deck's version when changing its content. Reused card
IDs must have identical definitions in every folder. Grocery, trains and banking
remain future additions, along with weighted reinforcement and phrasing difficulty.

## New verb batch — December 9, 2026

Catalog revision 25 adds **1AP.1 — Llevar**, **1AQ.1 — Encontrar**, and
**1AR.1 — Pensar**, all present and past, under **Verb Practice → Present & Past**.
Tap **Refresh Lessons** in the app; no installation is needed.

Each lesson has 44 attempts and 38 distinct sentences. Finish a 22-attempt present
block before a 22-attempt past block; each has Easy, Medium and Hard support.
Only the six longer connections repeat once. Contexts center on practical errands,
people, missing items, useful places and plans. All prior lessons and archives
remain intact. See [authoring notes](Drafts/VerbPractice/2026-12-09-llevar-encontrar-pensar.md)
for forms, intentional stretches, validation and tuning guidance.
