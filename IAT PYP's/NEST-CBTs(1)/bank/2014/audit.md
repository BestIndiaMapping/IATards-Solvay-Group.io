# NEST 2014 (Set A): audit

## Source
- `/home/user/work/src/2014.pdf`, 27 pages, text layer (LaTeX-typeset booklet, vector figures). Pages 1–22 are the Set A question booklet, pages 23–25 are rough-work pages, and pages 26–27 hold the official key tables "NEST 2014 Keys (Revised, as on 14.06.2014)" for Question Sets A, B, C and D.
- The booklet copy in the PDF also prints a **bold** answer highlight on one or more options of nearly every question. These bold marks were used only as a cross-check. They are not reproduced in the bank.

## Paper structure
- Total marks: 200. Time: 3 hours. Mode: OMR (pen and paper). Calculators: NOT permitted (General instruction 4). Language: English.
- Booklet code: SET A, printed on the cover.

| Section | Qs | Marking | Section marks |
|---|---|---|---|
| 1 General | 18 | 1.1–1.14: +3; 1.15–1.18: +2; wrong/unattempted 0; single correct | 14×3 + 4×2 = 50 |
| 2 Biology | 14 | 2.1–2.10 single: +3 / −1; 2.11–2.14 one-or-more: +5 / 0 (all-or-nothing) | 30 + 20 = 50 |
| 3 Chemistry | 14 | same as Biology | 50 |
| 4 Mathematics | 14 | same as Biology | 50 |
| 5 Physics | 14 | same as Biology | 50 |

The multiple-correct questions are all-or-nothing: "Your answer is regarded correct only if you choose all the correct option(s) and no incorrect option(s)". The paper allows no partial marks.

Useful constants (g, h, R, ε0, e) and an atomic-mass table are printed on page 1. Both are in `constants_html`.

## Merit rule
`general_plus_best_three`, max 200. Source, cover page General instructions 1–2: "This question booklet contains five sections. Each section carries 50 marks." and "Section 1 is the General section. Sections 2 to 5 are for the subjects Biology, Chemistry, Mathematics and Physics, respectively. Attempt the General section and any three of the four subject sections."

## Answer key
- Source: the official key table "Question Set - A" (Revised, as on 14.06.2014), PDF page 26. All 74 questions have an official key. No question is dropped or awarded as a bonus.
- **How the set was verified:** (1) The cover says SET A. (2) The bold answer highlights in this booklet match the Set A table on 71 of 73 comparable questions. Q5.1 has no bold mark because its options are figures. The other Set tables (B, C, D) disagree widely. (3) Questions solved independently agree with the Set A key: 1.4 (2n), 1.7 (C), 1.9, 1.11 (ratio 63/9 = 7), 1.12 (3 mol), 1.13, 2.12 (band union checks P1×P2 = F1-1 and P3×P4 = F1-4), 3.3 (a√2/4 = 0.148), 3.7, 3.13(A) (0.03 mol × 58.8 = 1.76 g), 4.3, 4.7 (n = 25, 26, 27), 4.10 (sin θ = 1/2), 4.14, 5.3, 5.5, 5.7, 5.9, 5.12 (Q = 2I0T/π = 20 C, average 100 kA), 5.14.
- **Where the bold highlight and the official key differ.** The official key is used in every case:
  - Q1.7: bold A, key C. Logic gives C (statements II and IV). The bold mark is wrong.
  - Q1.12: bold D, key C. The key sheet highlights this entry in yellow as revised. Stoichiometry gives 3 mol (C).
  - Q3.11: bold B and C, key BD. The key sheet highlights this entry in yellow as revised.

## Non-live questions
None. All 74 are `live`.

## Flags
- 1.7, 1.12, 3.11: booklet bold highlight differs from the official revised key, as above.
- 1.18: official key C (Granite). Deccan Trap rock is actually basalt, which is not offered as an option. The key is kept as official.
- 2.12: the DNA-fingerprint band diagram is reproduced as an HTML table: 12 band rows × 10 lanes, "—" = band. Band positions were read from the PDF's vector text coordinates and checked against the page render.
- 3.11(C): the electron-dot drawing (X with 3 dots above and 3 on each side, 9 dots) is rebuilt in LaTeX as `\vdots\overset{\cdots}{\mathbf{X}}\vdots`.
- 3.13: Fe atomic weight is printed as 58.8 (real value 55.8). It is kept as printed. The keyed option A (1.76 g) is consistent with 58.8.
- 5.5: **figure partly reconstructed.** The field marks use a ZapfDingbats ✕ glyph that is not embedded in the PDF, so it renders as "NO GLYPH" boxes. The text layer confirms 40 ✕ characters in 10 columns × 4 rows. The boxes were removed from the 300-dpi render, an × was drawn at each glyph position from the PDF coordinates, and the upper half of the circle was redrawn from a circle fitted to the lower half. The script is `/home/user/scripts/2014/fix55.py`. Nothing else in the figure was changed.
- Typos in the paper are kept as printed: "Permitivity" (constants), "replaced the 3rd letter" (1.6), "desease" (2.14), "the the point" (5.10), and \(N_c\) beside \(N_C\) (5.13).
- 3.1: the reaction scheme (As → X → Y, with X → Z via LiAlH4 drawn vertically) is typeset as a LaTeX array, not as an image.

## Images
34 PNG crops are used across 18 questions. All are line art or graphs, cropped from 300-dpi renders, grayscale, 16-colour PNG, and each is under 45 KB.
- Stem figures: 1.8 (contour map), 2.11 (four AP/input graphs), 2.13 (dialysis-tube set-up), 2.14 (scatter plot), 3.9 (reaction with curved arrows), 3.12 (numbered naphthalene), 3.14 (ΔG–T plot), 5.2, 5.5, 5.8, 5.10, 5.11, 5.12, 5.14.
- Option figures: 3.2 (4 graphs), 3.6 (4 structures; the ", Major"/", Minor" label is kept as text after each image), 3.9 (4 structures), 3.10 (4 structures), 5.1 (4 field-line drawings; the option letters printed inside the figure area were removed).

## Verification
- `validate.py`: OK, with no errors and no warnings. Section +mark sums are 50 each, and the total is 200.
- `proof.js`: no MathJax errors. Every proof PNG was compared with the page renders. Three fixes came from this review: literal `\u2212`/`\u2019`/`\u201c` escapes in raw strings, `<` in maths breaking the HTML (now `\lt`), and the arrows in the 3.1 scheme.
- Count check: 18 / 14 / 14 / 14 / 14 match the section headers.

## Not verified / caveats
- Keys for opinion- or knowledge-type items (e.g. 1.10, 1.14, 1.15, 1.16, 2.x biology statements, 3.12, 3.14) were not solved independently. For these, the only check is that the official Set A key and the booklet's bold highlight agree.
- The 5.5 figure is a faithful reconstruction, not a pixel copy. The drawn × size and stroke are approximate.
