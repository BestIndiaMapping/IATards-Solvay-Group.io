# Audit: NEST 2020, Session 2 (id `2020-2`)

## Source
- `/home/user/work/src/2020-2.pdf`: 52 pages. This is the official NEST 2020 Session 2 CBT response sheet (the same file is published as https://www.nestexam.in/qnsans/NEST-2020-Session-2.pdf), printed from the browser. Nothing about the candidate (identity, centre, chosen options, marks, status) has been copied into the bank.
- The question and option text is embedded as raster images. I extracted the images at native resolution with `pdfimages` (`/home/user/scripts/2020-2/raw/`), split them into questions with `seg.py` and transcribed everything by hand.
- Test date/time on the sheet: 29/09/2020, 2:30 PM to 6:00 PM, so `duration_min` = 210.

## Structure (as on the sheet)
| Section | Qs | Types | Marks |
|---|---|---|---|
| General | 10 (Q.1 to Q.10) | MCQ | 10 × 3 = 30 |
| Biology | 15 | Q.1 to 10 MCQ, Q.11 to 15 MSQ | 10×3 + 5×4 = 50 |
| Chemistry | 15 | same | 50 |
| Mathematics | 15 | same | 50 |
| Physics | 15 | same | 50 |

- The sheet restarts numbering at Q.1 in every section. To keep each `num` unique I prefix it with the section letter: G.n, B.n, C.n, M.n, P.n. The number after the dot is the printed one.
- Mode: CBT. Language: English. `set`: null (there is no booklet set).
- `calculator`: false. The sheet shows nothing about a calculator. NEST 2017 says calculators are not permitted; this is not verified for 2020.
- `total_marks`: 180. No total is printed on the sheet. I used 180 = 30 + 3 × 50, following the NEST convention of that period: NEST 2017, with the identical section structure, prints "Total Marks: 180". The sum of all five sections is 230.
- `general_instructions_html` and `constants_html` are empty because the response sheet has no general instructions and no constants table.
- Passages: P1 (eye/retina) for G.6 to G.8 and P2 (Moore's law) for G.9 and G.10. The CBT repeats the passage with every question; the bank stores it once.

## Marking scheme (not printed on the sheet: reconstructed and FLAGGED)
- General: +3 / 0. Subject MCQ (Q.1 to 10): +3 / −1. Subject MSQ (Q.11 to 15): +4 only if exactly all the correct options are chosen, otherwise 0. No partial marks and no negative marking on MSQ.
- Evidence 1: the official NEST 2017 paper (`src/2017.txt`) has the same 10/15/15/15/15 layout and states exactly this scheme. Quotes: "For this GENERAL section, a wrong answer or an unattempted question will earn 0 marks"; "a correct answer will earn 3 marks, a wrong answer will earn (−1) mark"; "Your answer is regarded correct only if you choose all the correct option(s) and no incorrect option(s). A correct answer will earn 4 marks, a wrong answer or an unattempted question will earn 0 marks."
- Evidence 2: I aggregated the sheet's own per-question "Marks" column, without recording any candidate data. The only values that occur are:
  - General MCQ: 3 or 0.
  - Subject MCQ: 3, −1 or 0 (0 only when unattempted).
  - MSQ: 4, or 0 for any other answer. This includes answers that were a strict subset of the correct options, which confirms there are no partial marks.
- I found no official NEST 2020 information brochure on www.nestexam.in (searched Dec 2026); the site lists only the question papers. The section `instructions_html` are my reconstruction and are labelled as such.

## Merit rule: FLAGGED as unverified for 2020
- `general_plus_best_three`: General plus the best three of the four subject sections, max 180.
- Source: the NEST 2017 general instructions ("Section 1 is the General section and is compulsory… Each of these sections carries 50 marks. You should attempt at least three of these four subject sections." and "Total Marks: 180"). Neither the 2020 sheet nor any official 2020 document I could reach states the rule.

## Answer key
- Source: the green ticks on the response sheet. The tick and cross icons are two distinct embedded images (PDF objects 14 and 9), so I read every key mechanically from the icon object. I then checked every key visually against the page.
- Consistency: every MCQ has exactly one tick. MSQ ticks: 2 to 4 per question.
- Sanity check: I solved these questions independently and agreed with the key on all of them: G.2, G.5, G.7, G.9, G.10, B.1, C.1, C.4, C.6, C.9, C.10, M.1, M.2, M.3, M.4, M.6, M.8, M.9, M.11, M.15, P.2, P.3, P.5, P.6, P.7, P.8, P.9, P.10, P.12 (C, D), P.14, P.15.

| General | G.1:B, G.2:A, G.3:C, G.4:A, G.5:A, G.6:D, G.7:A, G.8:A, G.9:B, G.10:D |
| Biology | B.1:B, B.2:A, B.3:A, B.4:D, B.5:D, B.6:C, B.7:A, B.8:C, B.9:D, B.10:D, B.11:BD, B.12:BCD, B.13:BCD, B.14:AD, B.15:BD |
| Chemistry | C.1:C, C.2:B, C.3:A, C.4:C, C.5:C, C.6:C, C.7:B, C.8:B, C.9:B, C.10:C, C.11:BD, C.12:BC, C.13:ACD, C.14:ABD, C.15:ABD |
| Mathematics | M.1:C, M.2:B, M.3:C, M.4:B, M.5:B, M.6:B, M.7:C, M.8:D, M.9:C, M.10:D, M.11:ABCD, M.12:BD, M.13:BC, M.14:BC, M.15:BC |
| Physics | P.1:D, P.2:B, P.3:C, P.4:B, P.5:A, P.6:A, P.7:A, P.8:D, P.9:C, P.10:D, P.11:BD, P.12:CD, P.13:BC, P.14:ABCD, P.15:ABC |

## Status
All 70 questions are `live`. None are dropped, nokey or held.

## Flags
- **C.15, doubtful key (kept as official A,B,D):** option C ("the reaction in which one of the products has one carbon atom less than the reactant is I") looks true, because the Hofmann degradation of the amide in (I) loses one carbon. The key probably treats C as wrong because (IV), the ester hydrolysis, also gives a product with one carbon fewer, so (I) is not unique.
- **P.15:** the sheet does not say the gas is monatomic. The keyed values in A and B (11/2 P_A V_A, 15.4 %) need C_v = 3R/2.
- **C.11:** "aq. neutral KMNO4" is printed as-is (sic) inside the scheme image.
- **G.10:** "log" is printed in italics; kept as printed.
- **M.14:** "continous" / "discontinous" are misspelt on the sheet; kept.
- **P.8:** a stray "." on its own line after the stem has been omitted.
- **B.4:** the options are ribbon drawings. A and D differ only in the handedness of the helix, so the crops must stay at full detail.
- Minor reviewer note on B.13 (no flag set): key C ("insects have lost Q after fish have evolved") is kept as official.

## Images
There are 35 image files, 656 KB in total, and the largest is about 62 KB. Each was cropped from the embedded originals, white margins trimmed, and every crop checked by eye.
- Figures and diagrams: G.1 (classification diagram), B.6 (U-tubes), B.7 (action potential), B.8 (pathway), B.9 (food web), C.1 and C.10 (reaction schemes with structures), C.7 (P-V isotherm), C.11 (synthesis scheme), C.12 (four plots), C.13 (P-V diagram), C.14 (dimer structure), C.15 (four reactions with structural formulas), P.3, P.8, P.11, P.15, and the passage figures P1 (absorbance spectra) and P2 (Moore's law plot).
- Photos: G.2 (cards), B.14 (petri plate), B.15 (maize and petunia photos; leaves P and Q).
- Image options: B.4 (protein conformations), C.7 (n_G plots) and C.10 (structures).
- All tables are real HTML: P1 cone table, B.11, B.12, B.13 and C.14.

## Verification
- `validate.py`: OK, 0 errors, 0 warnings. Section +marks sums are 30/50/50/50/50 and match.
- `proof.js`: 70 rendered, no MathJax errors.
- I compared every proof PNG side by side with the original question images. Errors fixed during this pass:
  - M.1 options B and C: the middle term must be ln x / x.
  - M.13: a raw "<" in the math was breaking the HTML; now \lt.
  - C.7 and C.10 option crops had black padding.
  - P.15 figure had text residue at the top.
- Not verifiable: the 2020 merit rule, the 2020 marking scheme (the per-question figures corroborate it, but no official 2020 statement exists), the calculator policy and the official total marks.
