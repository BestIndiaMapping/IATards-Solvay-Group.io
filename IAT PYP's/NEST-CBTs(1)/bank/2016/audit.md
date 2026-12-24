# Audit — NEST 2016 (booklet SET A)

Source: `/home/user/work/src/2016.pdf` (30 pages, text layer, iLovePDF). Pages 1–28 = question booklet SET A (p.2, 27, 28 rough work); pages 29–30 = official answer key dated May 28, 2016 (Set A table on p.29, Set B table on p.30).

## Paper structure
- Mode OMR (pen and paper), 3 hours (180 min), Total Marks 200 (as printed), language English.
- Calculator: **not allowed** — General instruction 4: "Calculator, cell phone, log table, etc. are NOT permitted in the examination hall."
- Useful constants table printed on cover page (transcribed to `constants_html`).

| Section | Qs | Marks | Marking (from the section's own instructions) |
|---|---|---|---|
| General | 15 | 50 | 1.1–1.10: +3; 1.11–1.15: +4; single correct; wrong/unattempted 0 (no negative) |
| Biology | 15 | 50 | 2.1–2.10 single, +3 / −1; 2.11–2.15 one-or-more correct, +4 all-or-nothing, wrong 0 |
| Chemistry | 15 | 50 | 3.1–3.10 single, +3 / −1; 3.11–3.15 multi, +4 / 0 |
| Mathematics | 15 | 50 | 4.1–4.10 single, +3 / −1; 4.11–4.15 multi, +4 / 0 |
| Physics | 15 | 50 | 5.1–5.10 single, +3 / −1; 5.11–5.15 multi, +4 / 0 |

Section sums: 10×3 + 5×4 = 50 for every section; total 250 printed in booklet, 200 counted (see merit).
Multi-correct: "Your answer is regarded correct only if you choose all the correct option(s) and no incorrect option(s). A correct answer will earn 4 marks, a wrong answer or an unattempted question will earn 0 marks." → all-or-nothing, no partial marks.

## Merit rule
`general_plus_best_three`, max 200. Source: cover page General instructions 1–2: "This question booklet contains five sections. Each section carries 50 marks." / "Section 1 is the General section. Sections 2 to 5 are for the subjects Biology, Chemistry, Mathematics and Physics, respectively. Attempt the General section and any three of the four subject sections." With Total Marks: 200.

## Answer key
- Official key, **Set A** table, PDF page 29. Booklet confirmed as Set A by the cover ("SET A") and by matching keys against questions solved independently, e.g. 1.1 B (AC ∈ 6..24 → 19 values; Set B has C), 1.5 C (37×73 = 2701), 1.7 A, 1.9 D (120 °M / 245 °M), 2.5 C (600 µm / 150 = 4 µm), 2.7 A, 2.11 BCD, 2.12 ACD, 3.1 D, 3.4 A (SN2 inversion), 3.5 C, 3.9 A (bcc Cr gives 7.08 g cm⁻³), 3.11 AB, 3.12 ACD (x = 10/11), 3.14 ABCD, 4.2 C, 4.3 D, 4.4 B, 4.5 B, 4.8 A, 4.12 ABD, 4.13 AC, 4.14 BCD, 4.15 BCD, 5.1 D, 5.3 D, 5.4 C, 5.6 A, 5.9 B (v = −8.57 cm, magnified), 5.10 C, 5.11 ABD, 5.12 BC (T_f = 200 K, W = 100 MC), 5.13 BCD, 5.14 ABC. All consistent with Set A; none consistent only with Set B.
- No question was dropped/bonus; no footnotes in the key. All 75 questions `live`; every section `scale` = 1.

## Per-section counts
| Section | total | live | dropped | nokey | held | multi | img tags |
|---|---|---|---|---|---|---|---|
| General | 15 | 15 | 0 | 0 | 0 | 0 | 9 |
| Biology | 15 | 15 | 0 | 0 | 0 | 5 | 9 |
| Chemistry | 15 | 15 | 0 | 0 | 0 | 5 | 10 |
| Mathematics | 15 | 15 | 0 | 0 | 0 | 5 | 1 |
| Physics | 15 | 15 | 0 | 0 | 0 | 5 | 4 |

Non-live questions: none.

## Flags
- 1.2 — options are the four drawn figures cropped individually without their printed (A)–(D) captions; figure I in the stem.
- 1.6 — options are the four graph panels cropped individually; the in-panel captions (A)–(D) were blanked so the letter is not repeated.
- 2.7 — option (C) printed as "3’-ttt gtagta gtc …" (two codons run together); reproduced as printed.
- 2.11 — table cells below the diagonal are grey-shaded (not applicable) in the original; left blank. Also carries the all-or-nothing multi-correct note.
- 3.2 — option (C) is a condensed formula with a CH₃ branch drawn under the CH carbon; reproduced with a LaTeX array (Cl–CH(–CH₃ below)–CO–CH₂Cl).
- 5.5 — key (B) is the nearest option: computed Δr = 2.12 × 1.7×10⁻⁵ × 200 = 7.21×10⁻³ cm vs printed 7.00×10⁻³ cm. Official key kept; not marked doubtful.
- Doubtful keys: none. (5.8 key C, 6.4 V = 2V_m/π: a quick simulation of the bridge with the 100 nF ∥ 33 kΩ load gives an average ≈ 6.8 V, so C is the nearest option; no flag raised.)

## Images (33 img tags, 33 files in `img/`)
All are genuinely visual: geometry pieces (1.2: figure I + 4 options), graph panels (1.6: 4 options), pedigree (2.1), carbon-cycle diagram (2.3), germination graph (2.4), immunodiffusion plate (2.8), drug-screening graph (2.9; the "Conditions" list is text), cladogram (2.10), TSD graphs (2.12), food-web diagram (2.14), pigment pathway (2.15), skeletal reaction schemes (3.1, 3.4 + 4 structure options, 3.12, 3.13), PV/RT plot (3.5), P–T cycle (3.7), function graph (4.10), I_m–R plots (5.7), diode circuit (5.8), fish bowl (5.9), field-line figure (5.13). Cropped from 300 dpi renders, trimmed, scaled to ~0.65 (≤ 900 px), 16-level grayscale PNG, all ≤ 30 KB. Tables (1.11/1.12 cricket data, 2.6, 2.11, 3.14, 5.14) are real HTML tables; constants as an HTML table.

## Verification
- `validate.py`: OK, no warnings.
- `proof.js`: 75 rendered, no MathJax errors. Every proof PNG compared with the page renders (wording, numbers, signs, exponents, subscripts, units, option order, numbering, keys, marks).
- Count check: 15 questions per section as printed; section marks 50 each; merit total 200 = printed Total Marks.

## Not verified / notes
- Biology/General knowledge keys (2.3, 2.4, 2.8, 2.9, 2.10, 2.14, 1.2, 1.11, 1.12) checked only for plausibility, not independently derived in full.
- 3.13, 3.15, 4.6, 4.9–4.11, 5.2, 5.7, 5.15 checked by brief reasoning only.
- Passage/data blocks: cricket table and Milgram passage stored once in `passages` (P1, P2) with their "answer questions …" lines; the General-section sentence "For rest of the questions in this section, each correct answer will earn 4 marks." (printed before 1.11) is kept in the General section instructions.
