# NEST 2015 (Set A) — audit

Source: `/home/user/work/src/2015.pdf` (25 pages, text layer; pages 1–23 = question booklet SET A, page 24 rough work, page 25 = official key for Sets A and B).

## Paper structure
- Mode OMR (pen and paper), English, 3.5 hours (210 min), Total Marks 240.
- Calculators NOT permitted (general instruction 4).
- Constants table and an atomic-number table (Sc–Zn) on page 1 → `constants_html`.

| Section | Qs | Marking (from that section's instructions) | Marks |
|---|---|---|---|
| 1 General | 21 | 1.1–1.18: +3; 1.19–1.21: +2; wrong/unattempted 0 (single correct) | 54 + 6 = 60 |
| 2 Biology | 18 | 2.1–2.15 single correct +3 / −1; 2.16–2.18 one or more correct, all-or-nothing +5 / 0 | 45 + 15 = 60 |
| 3 Chemistry | 18 | same as Biology | 60 |
| 4 Mathematics | 18 | same as Biology | 60 |
| 5 Physics | 18 | same as Biology | 60 |

Count check: 21+18+18+18+18 = 93 questions; every section's +marks sum = 60, as printed ("Marks for Section n: 60"). No partial marking is allowed for the multi-correct questions ("Your answer is regarded correct only if you choose all the correct option(s) and no incorrect option(s)").

## Merit rule
`general_plus_best_three`, max 240. General instruction 2: "Section 1 is the General section. Sections 2 to 5 are for the subjects Biology, Chemistry, Mathematics and Physics, respectively. Score of the General section and three best scores out of the four subject sections would be counted towards the total score." 60 + 3×60 = 240 = printed total.

## Answer key
- Page 25 "NEST 2015 Keys (Published on 30.05.2015, 17:30 Hrs) (Revised on 12.06.2015, 17:00 Hrs)" has two side-by-side tables, SET-A (green) and SET-B (orange). The booklet is headed "SET A" and the SET-A table fits it:
  - Set-A Chemistry 14 carries the "dropped due to typographical error" asterisk, and booklet Q3.14 does have a typo (stem lists [Ti(CO)6], option B prints [Ti(CO)6]2−). In Set B the asterisk is on Chemistry 11.
  - Solved checks that agree with Set A and not Set B: 1.16 sum of roots = 3 (C); 1.19 Helium (A; Set B = B); 1.20 Vikram Sarabhai (D; Set B = A); 2.5 beta-carotene (C); 2.15 IgA (D); 4.1 25/63 (C; Set B = B); 4.3 √2 (B); 4.5 √2−1 (B); 4.7 π/6 (A); 4.8 0 (B); 4.14 9 (D); 5.2 ≈3.6 s (C; Set B = D); 5.3 0.8 m (A); 5.4 mC ln(9/5) (B); 5.5 ≈125×10³ J (B); 5.7 13/19 (C); 5.10 ≈700 m/s (B); 5.15 ≈0.13 eV → 0.1 eV (A); 5.16 BCD; 3.17 AD (computed Qx = 12.5 > Kx at constant P; right shift at constant V).
- Keys were mapped by question number and cross-checked programmatically against a transcription of the Set-A table (0 mismatches).
- Footnotes:
  - Red asterisk "Question dropped due to typographical error." → Q3.14: `status: dropped`, no key. The key does not say whether marks were awarded to all or the section rescaled. Encoded as `dropped_award: null`, Chemistry `scale: 1`, with a `scale_note`: the question is simply not scored, so the most you can score in Chemistry is 57. **The thread must choose the CBT treatment.** Options are: award 3 to all, rescale Chemistry by 60/57, or leave it unscored.
  - Black cell "Rectified" → Set-A Chemistry 16 (key BC) is the corrected key from the 12.06.2015 revision. BC is used, and it checks out: BN is an insulator, borazine B is electrophilic, ammonia borane is a solid, and HCl adds rather than giving a hexachloro derivative.

## Non-live questions
- 3.14 — dropped (official key asterisk: typographical error). No key, see above.

## Flags
- 2.11 — species name printed underlined in italics; rendered italic only (no underline tag allowed).
- 3.14 — dropped, scoring treatment unspecified by official source (see above).
- 3.16 — key is the "Rectified" (revised) value BC.
- 5.6 — official key D ("material I is more ductile than material II") looks doubtful: in the figure both materials fracture at the same strain (same dashed vertical line), which would suggest equal ductility. Official key kept.
- 5.14 — the options in the paper are rows of a 3-column table. The table is reproduced in the stem, and each option repeats its row as "current; left force; right force".
- 5.17 — the figure is a low-resolution raster in the PDF (321×485 px), upscaled 1.5×. Labels are legible but soft.
- No other doubtful keys among the questions I could confidently solve.

## Images (51 image references)
- General (12): 1.1 and 1.3 population pyramids (embedded originals); 1.9 triangle figure; 1.13 cube net plus four cube options (option letters cropped out); 1.14 four position-time graphs as option images. The "(A)–(D)" labels inside the graphs were whited out.
- Biology (2): 2.16 Michaelis–Menten graph and 2.17 chloroplast figure (embedded originals).
- Chemistry (29): 3.1 four graph options; 3.4 vapour-pressure graph; 3.5 reaction scheme plus four structure-pair options; 3.7 reaction plus four structure options; 3.8 four structure options; 3.9 reaction plus four structure options; 3.11 four Lewis structures (lone-pair dots are not reproducible in LaTeX); 3.18 halogenation scheme. All other chemistry is in mhchem/`\mathrm` LaTeX.
- Physics (8): 5.1 clock, 5.6 stress–strain, 5.8 E(r), 5.12 source/observer and frequency curves, 5.13 semi-log plot, 5.14 wire and loop, 5.17 phase diagram and T–t plot, 5.18 charge layout.
- Line-art crops come from 300 dpi renders. Embedded rasters were used at native resolution, and all images are grayscale PNGs. The largest is 33 KB and the whole set is about 460 KB. Every crop was viewed for clipping.

## Verification
- `validate.py`: OK, no WARN.
- `proof.js`: 93 rendered, no MathJax errors. Every proof was compared with the page renders: text, numbers, signs, options, order, keys and marks. Crop clipping was fixed in 3.4, 3.7, 3.11C, 5.12 and 5.13.
- Not verifiable from the source: the official scoring treatment of the dropped Q3.14.
- Typos in the original are kept as printed, for example "execept", "devloped", "calender", "insulaters", "transperent", "statment", "dicholoroethylene" and "neglible".
