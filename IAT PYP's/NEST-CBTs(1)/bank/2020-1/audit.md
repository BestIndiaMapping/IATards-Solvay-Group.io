# Audit: NEST 2020 Session 1 (paper id 2020-1)

## Source
- `/home/user/work/src/2020-1.pdf`, 42 pages: the official NEST 2020 Session 1 response sheet (CBT, 29 Sep 2020, 9:00 AM to 12:30 PM), printed from a browser. The same file is on the official site as https://www.nestexam.in/qnsans/NEST-2020-Session-1.pdf.
- All candidate data (name, ID, centre, chosen options, marks obtained, status) and all question/option IDs are left out of the bank. I checked paper.json and proof.html for these strings.
- The question and option text is embedded as images. I extracted them with `pdfimages`, mapped each to its question and option by its position on the page (pdfplumber), transcribed it by hand, and checked it against the 150 dpi page renders in `pages/`.

## Structure
| Section | Qs | Types | Marks (provisional) |
|---|---|---|---|
| General | 10 | 10 MCQ (Q6–8 on passage P1 "sunglasses"; Q9–10 on passage P2 "hieroglyphs") | 30 |
| Biology | 15 | Q1–10 MCQ, Q11–15 MSQ | 50 |
| Chemistry | 15 | Q1–10 MCQ, Q11–15 MSQ | 50 |
| Mathematics | 15 | Q1–10 MCQ, Q11–15 MSQ | 50 |
| Physics | 15 | Q1–10 MCQ, Q11–15 MSQ | 50 |
Total: 70 questions, 230 marks. The test window is 3.5 h (210 min). No calculator is shown. Language: English.

Numbering: the sheet restarts at Q.1 in each section. The validator needs unique numbers, so `num` is `G.n`, `B.n`, `C.n`, `M.n` or `P.n`. The number exactly as printed is kept in the extra field `printed_num`.

## Marking scheme: PROVISIONAL (not established from an official 2020 source)
- The 2020 sheet prints no marking scheme and no instructions.
- nestexam.in no longer hosts the NEST 2020 brochure. Its archive page lists only the question papers. The 2026 brochure (https://www.nestexam.in/docs/26/NEST2026_Brochure_Syllabus_Updated_12Jan2026.pdf) describes a different format: 4 sections, 20 MCQ each, +3/−1.
- Best documented scheme: the official NEST 2018 CBT paper (`src/2018.txt`, the nestexam.in qnsans PDF). It has exactly the same structure: General with 7 + 3 comprehension MCQs (30 marks), and four subject sections of 15 questions (10 MCQ + 5 MSQ, 50 marks each), 230 in total. It prints:
  - General MCQ: Correct Marks 3, Wrong Marks 0
  - Subject MCQ: Correct Marks 3, Wrong Marks 1
  - MSQ: Correct Marks 4, Wrong Marks 0
- These values are encoded per question. The section sums match 30/50/50/50/50 (with B.12 counted as 4 in the sum). MSQ is all-or-nothing (+4 only for the exact set of correct options, otherwise 0). Neither source mentions partial marking.
- The provisional status is flagged on G.1, B.1, C.1, M.1, P.1 and B.11, and in each section's instructions_html.

## Merit rule: PROVISIONAL
`general_plus_best_three`, max 180 (30 + 3×50). The 2020 sheet does not print a merit rule. I took it from the general instructions of NEST 2014 and NEST 2016, the last booklets with a General section that print it: "Attempt the General section and any three of the four subject sections." This needs confirmation from the NEST 2020 information brochure, which I could not reach on the official site.

## Keys
- Source: the green ticks on the response sheet. Red crosses mark wrong options. Options are labelled A–D in the order 1–4 shown on the sheet.
- Each tick was mapped to its option by matching the icon object (tick or cross) to the nearest option label. I re-checked every question visually on the page renders.
- Spot-solved and consistent with the key: G.4, G.5, B.2, B.5, M.3, M.7, M.11, P.3, P.6, P.9, P.10, P.11, P.14, P.15, among others.
- Every option is ticked in C.11, C.12 and M.11. These are kept as official keys (A,B,C,D).

## Non-live questions
- **B.12 (dropped)**: printed note: "For this question, discrepancy is found in question/answer. So, This question is ignored for all candidates." No option is ticked. The key is `[]`, `dropped_award` is 0, and scale stays 1. Biology is effectively out of 46. No official rescaling statement was found; see the Biology `scale_note`.

## Flags / doubtful keys (official key kept in every case)
- **C.10**: key A, [Ni(NH3)6]Cl2 with S = 1. Fe(II) and Co(II) hexaammines are normally high-spin (S = 2 and 3/2), which would give a higher S. The key looks doubtful.
- **P.7**: with the on-axis formula, I get about 2.0×10⁻⁴ T (each pair 1.43×10⁻⁴ T, combined in quadrature). The keyed value is 1.7×10⁻⁴ T. Doubtful.
- **C.11**: all four ticked. B ("energy depends on l") is doubtful for a hydrogenic atom.
- **C.12**: all four ticked.
- **M.11**: all four ticked (consistent).
- **C.4**: the stem is kept verbatim, including the printed wording "(The plots are not drawn not to scale.)".
- **M.13**: option B is printed with "AD" lacking |…| bars; reproduced as printed.
- **P.2**: the options are the figure numbers in the sheet's order: 1, 3, 2, 4.

## Images (21 files in img/, all ≤ 112 KB)
- Passages: P1 (polycarbonate structures; napthopyran isomerisation) and P2 (hieroglyph table, colour, with its printed source credit).
- Stem figures: G.4 (cards), B.3 (biome plot), B.10 (gel), B.14 (assemblies), C.2, C.15 and C.12 ×2 (reaction schemes and structures), C.6 and C.11 (plots), P.2 (wavefronts), P.4 (spectra), P.7 (coils), P.10 (capacitor).
- Option images: C.4 A–D (graphs).
- Everything else is text, LaTeX or HTML tables (G.2, B.6, B.12).
- C.6, C.11, P.7, P.10 and B.10 are small in the source, so they were upscaled 2×. No detail was added: C.6's axis tick labels are barely legible in the source too.

## Verification
- `validate.py`: OK, with no ERROR or WARN.
- `proof.js`: no MathJax errors. I read all 70 proof renders against the page images (text, options, order, keys, marks). I fixed a `<` inside math that had broken M.11 option C.
- Counts per section: 10/15/15/15/15. Nominal total: 230.

## Not verified
- The marking scheme and merit rule for 2020 (see above).
- Whether Biology was rescaled after B.12 was ignored.
