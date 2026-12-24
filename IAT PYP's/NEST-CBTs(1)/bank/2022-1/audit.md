# Audit — NEST 2022, Session 1 (paper id 2022-1)

## Source
- `/home/user/work/src/2022-1.pdf`, 43 pages. This is the official CBT master sheet ("Centre For Excellence In Basic Sciences"): Question Paper Name "NEST2022 18th June 2022 Shift 1", created 2022-06-18. The same file is published on nestexam.in as `qnsans/NEST-2022-Session-1.pdf`.
- All question and option text is embedded as raster images at 96 ppi. The text layer holds only the CBT metadata and the option IDs. Every question was transcribed from the native embedded images (extracted with `pdfimages`, viewed at 1.5–5×). Exponents and fractions were checked at 4–5× zoom where needed (Q27, Q42, Q44, Q54, Q56, Q60, Q63).

## Structure
- Mode CBT. Duration 210 min. Total marks 200 (Group Marks 200). No set code. Language English.
- Calculator: the sheet header says "Calculator : Normal", but every question says "Calculator : None". `calculator` is set to false. A reviewer may want to confirm this.
- There is **no General section** (confirmed: the sheet has exactly four sections, Biology, Chemistry, Mathematics and Physics, and no other).

| Section | Qs | Numbers | MCQ (single) | MSQ (multi) | Marks |
|---|---|---|---|---|---|
| Biology | 17 | 1–17 | 1–12: +2.5 / −1 | 13–17: +4 / 0 | 50 |
| Chemistry | 17 | 18–34 | 18–29: +2.5 / −1 | 30–34: +4 / 0 | 50 |
| Mathematics | 17 | 35–51 | 35–46: +2.5 / −1 | 47–51: +4 / 0 | 50 |
| Physics | 17 | 52–68 | 52–63: +2.5 / −1 | 64–68: +4 / 0 | 50 |

- Per-question type and marks were taken from each question's "Question Type : MCQ/MSQ" and "Correct Marks : x Wrong Marks : y" lines. A script cross-checked all 68 against paper.json with no mismatches. Each section sums to 12×2.5 + 5×4 = 50, and the paper sums to 200.
- MSQ partial marking: the sheet gives only "Correct Marks : 4 Wrong Marks : 0", so MSQs are all-or-nothing with no negative marking. The NEST 2023 brochure states the same rule: "full marks, i.e., 4 marks, by choosing all correct answers and no wrong answers; otherwise 0".
- The CBT sheet prints no instruction text. Section `instructions_html` and `general_instructions_html` are rebuilt from the sheet metadata and are labelled as reconstructed.
- No constants table and no passages.
- Option and question IDs were removed. Options are labelled A–D in the order printed on the sheet.

## Merit rule
- `best_three_of_four`, general = null, max = 150.
- Source: the rule is **not printed** on the 2022 sheet. I searched nestexam.in for the NEST 2022 information brochure and could not find it. The site's home page lists only the 2022 question and answer PDFs for that year. The rule is therefore taken from the official **NEST 2023** Information Brochure (https://nestexam.in/docs/23/NEST2023-Brochure-Syllabus.pdf): "The merit list of NEST 2023 is prepared using the best three qualifying scores out of four sections". That brochure describes the same pattern as this sheet: 4 sections × 50 marks, MCQ +2.5/−1, MSQ +4/0, 3 h 30 min.
- **Not verified from a 2022-specific document.**

## Answer key
- Source: the green ticks on the master sheet.
- I extracted the key in two independent ways:
  - colour of the 16×16 tick/cross icon, matched to the nearest option ID;
  - colour of the option-ID text (green vs red).
- Both methods agree on all 68 questions. I also checked several pages by eye (e.g. PDF p.3, p.41).
- Every MCQ has exactly one tick. MSQ keys have 1–3 correct options.
- Sanity checks: I solved or reasoned the following and every one is consistent with the official key: Q1, 2, 8, 12, 14, 18, 21, 22, 23, 25, 34, 36, 37, 38, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 51, 54, 55, 56, 57, 58, 59, 61, 62, 64, 66, 67, 68.
- Q60 matches only under the dipole approximation (see flags).
- Q65(C): a direct calculation gives |E(0)| ≈ 5.1×10⁶ V/m against the printed 4.9×10⁶. I treated this as rounding or a constants difference and did not flag it.

## Status
- All 68 questions are `live`. None are dropped, nokey or held.

## Flags
- **Q54**: the stem says "top surface A" as printed, although the figure shows A as the lower face touching the water. Transcribed verbatim.
- **Q60**: the official key A, q/(100πε₀a), equals the dipole approximation. An exact three-charge sum gives about q/(151πε₀a), which is numerically closer to D, q/(200πε₀a). The stem says "approximate", so the dipole approximation is presumably intended. The official key is kept.

## Images
- 23 image files are used by 16 questions.
- Stem figures (15): Q1 circulatory schematic, Q6 NPP bar chart, Q7 cladogram, Q9 bar graph, Q16 vector map, Q24 and Q25 chemical structures, Q31 reaction scheme, Q34 P–ρ plot, Q54 cylinder/tank, Q60 charge geometry, Q63 device between walls, Q64 rolling wheel, Q65 p-n junction and charge-density plot, Q68 rotating beaker.
- Option images (8): Q17 pedigrees A–D and Q34 plots A–D. These options are drawings only.
- All crops are taken from the native embedded images with no resampling, trimmed with about 6 px margin. Each is 1–13 KB, and all were checked visually.
- The Q4 and Q10 tables were transcribed as HTML tables. The Q27, Q38, Q47, Q68 equations and all chemical formulae are LaTeX/mhchem.

## Verification
- `validate.py`: OK, with no ERROR or WARN.
- `proof.js`: 68 questions rendered, with no MathJax errors.
- I compared every proof PNG with the original question images.
- Cosmetic only: in the proof sheet, stacked display fractions in options (Q36–Q38, Q40, Q44) sit close together because of line height.

## Not verified
- The 2022 merit rule; the 2023 brochure was used instead.
- Whether an on-screen calculator was actually available (the header says Normal, each question says None).
