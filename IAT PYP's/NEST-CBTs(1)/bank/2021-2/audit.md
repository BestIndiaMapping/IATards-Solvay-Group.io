# Audit: NEST 2021, Session 2 (paper id `2021-2`)

## Source
- `/home/user/work/src/2021-2.pdf`, 70 pages: a printed CBT response sheet (digialm), as also published on the official site (https://www.nestexam.in/qnsans/NEST-2021-Session-2.pdf).
- Page 1 is the cover: "NEST 2021", Test Date 14/08/2021, Test Time 2:30 PM - 6:00 PM, then "Section : Biology". Pages 2-70 hold one question each (68 questions; Biology Q.4 runs onto page 6, which holds nothing else).
- Every question stem and option is an embedded image. All were transcribed by hand from 150 dpi renders and the embedded originals (`pdfimages`). The text layer holds only the sheet furniture.
- Nothing about the candidate (ID, name, centre, chosen options, status, marks obtained) is copied into `paper.json` or this file. The full-page renders were deleted after proofing because they show the candidate's responses. `raw/emb/` holds only the embedded question, option and tick/cross images.

## Structure
| Section | Questions | Printed numbers | Types | Marks |
|---|---|---|---|---|
| Biology | 17 | Q.1-Q.17 | 1-12 MCQ (single), 13-17 MSQ (multi) | 12×2.5 + 5×4 = 50 |
| Chemistry | 17 | Q.1-Q.17 | same | 50 |
| Mathematics | 17 | Q.1-Q.17 | same | 50 |
| Physics | 17 | Q.1-Q.17 | same | 50 |
| **Total** | **68** | | | **200** |

- **No General section.** Only the four headers Biology, Chemistry, Mathematics and Physics appear (pages 1, 20, 36 and 53).
- Numbering restarts in each section, so ids are `B.n`, `C.n`, `M.n` and `P.n`. The printed number is kept in `printed_num`.
- Mode: CBT. Duration is 210 min (2:30-6:00 PM, from the cover). Language: English.
- Calculator: false. The sheet shows none, and the NEST 2023 brochure for the same format says calculators are not allowed.
- Not printed on the sheet: total marks, general instructions and section instructions. `general_instructions_html` and each section's `instructions_html` are reconstructed and labelled as such.

## Marking scheme and its source
The sheet prints no marking scheme, and no NEST 2021 brochure is on nestexam.in. The home page lists only past papers (checked Dec 2026), and a site-restricted web search found no 2021 brochure.

The scheme was established from the sheet itself. Across all 68 questions, the "Marks" field takes only these values:
- MCQ: 2.5, −1 or 0.
- MSQ: 4 or 0.

Two patterns rule out partial credit and negative marks on MSQs:
- MSQs answered with a strict subset of the correct options scored 0, so there is no partial credit.
- MSQs answered with a wrong option scored 0, so there is no negative mark.

This scheme matches the official NEST 2023 brochure (https://nestexam.in/docs/23/NEST2023-Brochure-Syllabus.pdf) for the identical 4 × (12 + 5) format:
- MCQ: "2.5 marks for each correct answer, -1 for each wrong answer" and 0 if unattempted.
- MSQ: "full marks, i.e., 4 marks ... by choosing all correct answers and no wrong answers", otherwise 0.

As encoded:
- **MCQ:** pos 2.5, neg 1.
- **MSQ:** pos 4, neg 0, all-or-nothing. This is flagged on Q.13 of each section.
- Section sums are 50 each and the total is 200. This matches 4 × 50 and agrees with validate.py.

## Merit rule
**Set to `all_sections`, max 200. UNVERIFIED (flagged).**
- The sheet does not state a merit rule, and no 2021 brochure is available.
- The official NEST 2023 brochure, for the same format, says: "The merit list of NEST 2023 is prepared using the best three qualifying scores out of four sections" (the worst section is omitted, max 150).
- Following the brief ("set what the sheet supports"), I recorded all four sections. This is also consistent with the sibling `2022-2` bank.
- If the thread accepts the 2023 wording for 2021, change the rule to `best_three_of_four` with max 150.

## Answer key
- **Source:** the green ticks on the response sheet. Every option carries either a green tick (correct) or a red cross (wrong).
- **Extraction:** read programmatically, by pairing each tick or cross icon (16×16 tick, 31×21 cross) with the nearest option label `1.`-`4.` on its row (`/home/user/scripts/2021-2/keys.py`).
- **Check:** confirmed visually on every page. Options 1-4 map to A-D in the order shown.
- **Sanity check:** I solved every question I could solve with confidence (all Maths, all Physics, most Chemistry and several Biology). All are consistent with the ticks except Physics Q.14 option B (below).
- All 68 questions are `live`. None are dropped, held or `nokey`.

## Flags
- **P.14 (doubtful key, kept):** option B (force 1.25 N on a vertical sheet) is ticked correct.
  - With g = 10 m/s², the jet speed is 10 m/s and the flow rate is 250 cm³/s, which confirms option A.
  - The force should then be ρQ·vₓ = 0.25 kg/s × 7.07 m/s ≈ 1.77 N.
  - 1.25 N equals ρA·vₓ², which uses the wrong mass flow.
  - The official key (A, B) is kept unchanged.
- **B.1:** the table gives T "−" for chlorophyll-a, yet the keyed option D names T as Cyanobacteria (which do have chlorophyll-a). D is still the only option that fits the other rows. Key kept.
- **B.2:** the template sequence is broken across lines with a line-break hyphen ("…CGATC-" / "GATG…"). It was joined, which is consistent with fragment (k).
- **C.13:** option A ("Cu²⁺ acts as a soft acid") is debatable, since Cu²⁺ is usually classed as borderline. Key (A, C, D) kept.
- **C.17:** option A is keyed correct. Aniline with benzenediazonium in base gives diazoaminobenzene rather than the usual azo dye. Key kept.
- **MSQ marking:** all-or-nothing, flagged on B.13, C.13, M.13 and P.13.

## Images
15 image files across 13 questions. All other content is HTML/LaTeX, including tables (B.1, B.2, B.4, C.12) and reaction equations (C.1, C.14, C.17).

| Question | Image | Reason |
|---|---|---|
| B.4 | plasmid map and DNA-X | diagram |
| B.5 | gel | colour gel image; the band colours matter |
| B.13 | pedigree | diagram |
| B.14 | Lineweaver-Burk plot | graph |
| B.15 | gene maps | red mutation marks; colour kept |
| B.17 | plaque growth curve | graph |
| C.7 | two stereo structures | chemical structures |
| C.8 | adsorption isotherm | graph |
| C.9 | four option structures | chemical structures |
| C.15 | emission spectrum | graph |
| P.5 | refraction block | diagram |
| P.15 | source/receiver layout | diagram |

All images were cropped from the embedded originals, checked by eye, and are ≤ 1000 px wide and ≤ 60 KB.

## Verification
- `python3 -I /home/user/scripts/validate.py /home/user/work/bank/2021-2` reports OK, with no errors and no warnings.
- `node /home/user/scripts/proof.js /home/user/work/bank/2021-2` rendered 68 questions with no MathJax errors.
- I read every proof PNG against the original page.
  - One rendering bug was fixed: a `<` inside math (M.13 option C) was read as an HTML tag. `<` inside math is now written as `&lt;`.
- Count check: 17 questions per section and 200 marks in total.

## Not verifiable
- The merit rule and the official marking scheme for 2021 (no 2021 brochure). The scheme is consistent with the awarded-mark values on the sheet and the 2023 brochure.
- Whether any question was later dropped or re-keyed. The sheet shows only the final ticks.
- Several Biology and Chemistry keys are judgement items (e.g. B.6-B.8, B.15-B.17, C.7). They were not independently verified beyond reading them as plausible.
