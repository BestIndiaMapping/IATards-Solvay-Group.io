# Audit: NEST 2018 (Session 1), paper id 2018

## Source and structure
- Source: `/home/user/work/src/2018.pdf`, the official CBT master question sheet ("NEST 2018 Session 1"), 41 pages. Correct options are marked with a green tick and wrong ones with a red cross. The question content is embedded as ~94 ppi images. Everything was transcribed text-first from page renders. No option IDs are printed on the visible pages. Question IDs (in the hidden text layer) were dropped.
- Header (from the text layer): Duration 180, Total Marks 230, Calculator: None, one group of 230 marks. Mode: CBT. No set code. Language: English.
- The sheet prints no candidate instructions and no constants table. `general_instructions_html` and each section's `instructions_html` are built from the sheet's own header, its section header lines and its per-question marking lines. They are marked as such.

| Section | Qs | Numbers | Marking (sheet's per-question lines) | Marks |
|---|---|---|---|---|
| General | 10 | 1-10 (1-5 MCQ, comprehension 6-8 and 9-10) | +3 / 0 | 30 |
| Biology | 15 | 11-20 MCQ, 21-25 MSQ | MCQ +3/-1; MSQ +4/0 | 50 |
| Chemistry | 15 | 26-35 MCQ, 36-40 MSQ | MCQ +3/-1; MSQ +4/0 | 50 |
| Mathematics | 15 | 41-50 MCQ, 51-55 MSQ | MCQ +3/-1; MSQ +4/0 | 50 |
| Physics | 15 | 56-65 MCQ, 66-70 MSQ | MCQ +3/-1; MSQ +4/0 | 50 |

- The General section header says "Number of Questions: 7". It counts 5 MCQs plus 2 comprehension items, which hold 3 and 2 questions, so there are 10 questions and 10 x 3 = 30 marks. `count` is set to 10.
- Count check: 10 + 4 x 15 = 70 questions. The +marks sum to 30 + 4 x 50 = 230, which equals the printed total. validate.py reports no section-sum WARN.
- MSQ partial marking: the sheet gives only "Correct Marks : 4, Wrong Marks : 0" and says nothing about partial credit, so MSQs are all-or-nothing.

## Merit rule
- Set to `general_plus_best_three` (max 180). This is **not printed** on the sheet. The sheet lists all sections as Mandatory, with a total of 230.
- I could not find the NEST 2018 brochure on nestexam.in. That site lists this sheet at https://www.nestexam.in/qnsans/NEST-2018-Session-1.pdf.
- The rule follows the NEST convention for years that had a General section. The NEST 2023 brochure (https://nestexam.in/docs/23/NEST2023-Brochure-Syllabus.pdf) confirms the best-three-sections principle.
- The rule is **unverified for 2018**, and the thread should confirm it.

## Key source and verification
- Keys are the green ticks read from each page render (the PDF page is cited in each `key_source`).
- I solved or checked many against the question myself: 1, 9, 10, 13, 15, 20 (the DNA strands were also checked as exact complements), 24, 30, 41-50, 51-56, 57, 59-61, 64, 66, 69, 70. Every one agreed with the ticks.
- No key looks wrong.

## Non-live questions
- **Q16 (Biology): dropped.** The sheet prints "Note: For this question, discrepancy is found in question/answer. So,this question is ignored for all candidates." No option is ticked.
  - The table lists 4 animals, but every option lists 5.
  - It is encoded with `dropped_award` 0 and Biology `scale` 1, i.e. no marks or penalty for anyone.
  - The sheet does not say whether Biology is rescaled (otherwise its maximum is effectively 47). Thread to decide.

## Flags
- Q16: the discrepancy described above, transcribed exactly.
- Q36: an MSQ with only option A ticked.
- Q55: if x0 = 1, then c_n = 0 and the ratio in option D is undefined. The key A, B, D is kept as ticked.
- Q68: "equlibrium" is a typo on the sheet and is kept.
- Q21: graph labels come from a low-resolution source. They are legible.
- Q22: a colour figure, saved as a palette PNG.
- Q51: the printed hats are on a dotless i and j.

## Images (30 files)
- Passage P2 (polygonal-number dot figure).
- Stem figures: 21, 22, 23, 33 (reaction), 35 (hydrogenation scheme), 39 (TLC and structures), 40 (reaction), 49, 57, 58, 63, 64, 67.
- Option images:
  - 33 A-D and 34 A-D: chemical structures.
  - 37 A-D and 58 A-D: graphs.
- All were cropped from 200 dpi renders of the ~94 ppi originals, trimmed and quantized (each under 70 KB). Each crop was checked by eye.

## Could not verify
- The 2018 merit rule (see above).
- Whether Biology is rescaled after the Q16 drop.
- The figures are only as sharp as the 94 ppi originals.
