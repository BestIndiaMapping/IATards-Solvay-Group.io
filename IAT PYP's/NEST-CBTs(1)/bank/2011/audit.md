# NEST 2011 — audit

## Source and set
- Source: `/home/user/work/src/2011.pdf` (27 pages, text layer). Pages 1–25 question booklet, pages 26–27 official key.
- Booklet set **A**: cover page (p.1) shows a boxed "A"; general instruction 6 says "Ensure that you have received Answer Sheet A." The key is headed **"KEY TO SET : A"** (p.26). Only one key table is printed, so paper and key are the same set.
- Set match verified by solving these and comparing with the key (all agree): 1.1, 1.3, 1.4, 1.7, 1.9, 1.10, 1.11, 2.2, 2.4, 2.6, 2.12 (D false), 3.4, 3.5, 3.8, 3.9, 3.11, 3.13, 4.1, 4.2, 4.3, 4.4, 4.5, 4.8, 4.11, 4.12, 4.13, 4.14, 5.1, 5.3, 5.4, 5.6, 5.8, 5.12, 5.14.

## Structure (as printed)
- Mode OMR (pen and paper), 3 hours (180 min), total 200 marks, English. Calculators **not** permitted (general instruction 9). No constants table.
- Section 1 General: 19 Q, 50 marks. All single-correct. 1.1–1.12: +3, 1.13–1.19: +2. No negative marking ("a wrong answer or an unattempted question will earn 0 mark").
- Sections 2 Biology, 3 Chemistry, 4 Mathematics, 5 Physics: 14 Q each, 50 marks each.
  - x.1–x.10 single correct: +3, wrong −1.
  - x.11–x.14 one or more correct: +5 only if all correct options and no incorrect option are chosen; wrong or unattempted 0 (all-or-nothing, no partial marks, no negative).
- Count check: 19 + 4×14 = 75 questions. Marks: 12×3 + 7×2 = 50; 10×3 + 4×5 = 50 per subject. Total counted = 50 + 3×50 = 200.

## Merit rule
- `general_plus_best_three`, max 200. Source: p.2 general instructions 1–3: Section 1 General "Compulsory"; Sections 2–5 "Choose any three sections"; "Total = 50 + 3 × 50 = 200 marks"; "Sections 2 to 5 are subject sections … Choose any three. That is, omit any one of the four subject sections." (Best three is the CBT implementation of the candidate's choice of three.)

## Keys
- All 75 keys from the official "KEY TO SET : A" tables (General on PDF p.26; Biology, Chemistry, Mathematics, Physics on p.27). Mapped by question number; stray spaces such as "( C)" ignored.
- Status: 75 live, 0 dropped, 0 nokey, 0 held. No footnotes about dropped/bonus questions in the key.

## Flags
- **4.6 (doubtful key + reconstructed line)**: the condition line is overprinted in the PDF (vector arrows and letters collide: "a⋆ (b⋆ c)= (a⋆ b)⋆ c then"); reconstructed as \(\vec a\star(\vec b\star\vec c)=(\vec a\star\vec b)\star\vec c\), then. Expanding gives (b·c)²[(a·c)b − (a·b)c] = (a·b)²[(a·c)b − (b·c)a]; with non-coplanar a, b, c this forces two of a·b, b·c, a·c to be zero. D (|a·b| = |b·c|) follows only if a·c ≠ 0; the case a·c = b·c = 0, a·b ≠ 0 satisfies the condition and violates D. Official key D kept.
- **5.7 (doubtful key)**: with absorbed heat ∝ T⁴ × area × time and heat capacity ∝ volume, ΔT scales by 2⁴ × 4 × ½ ÷ 8 = 4 → 20 K (option D). Official key B (5 K) kept.
- 5.10 (minor): relative period of ComSAT over P ≈ 2.68–2.69 days, so the third return falls on Jan 9 at about 8:10–8:40 P.M. (sidereal vs solar day), just after 8 P.M.; B is clearly the intended answer. Key kept.
- 3.3 (minor): key A (27 and 27 kJ/mol) treats ΔH ≈ ΔU; strictly ΔH = ΔU + RT ≈ 29.6 kJ/mol. A is the only option with both positive. Key kept.
- 3.12: option C symbol "ΔU°" is overprinted in the PDF; read from the text layer, consistent with "internal energy change".
- 2.4: the pedigree is the embedded original image; it is clipped at its right edge in the source itself (affected first-generation female on the right is partly cut), still recognisable.
- 2.5: option A spelling "Prostista" is as printed.
- Not flagged but noted: 4.9 key D (any real number) is consistent only via degenerate A (e.g. A = 0); 2.14 key includes D, a debatable statement. Keys kept as official.

## Images (28 files, used in 16 questions)
- Embedded originals (pdfimages, native resolution): 2.4 pedigree, 2.12 bar chart, 2.13 glucose graphs.
- Cropped from 300 dpi renders (vector art): 1.11 graph; 3.1 Boltzmann graph; 3.3 U–V plot; 3.8 four option structures; 3.9 reaction + four option structures; 3.11 reactions (a)–(d); 3.13 compounds I–IV (text line above masked out); 5.3 coaxial cable; 5.5 clock + four option graphs; 5.8 flask; 5.9 four option graphs.
- Reason: graphs, chemical structures and diagrams. Tables (1.5, 1.12) are HTML tables; all formulas are LaTeX/mhchem.

## Verification
- `validate.py`: OK (no errors, no warnings).
- `proof.js`: 75 rendered, no MathJax errors. Every proof PNG compared with the page renders (wording, numbers, signs, sub/superscripts, units, option order, figures, keys, marks). Fixed during review: 4.11 option B (`<a` parsed as HTML → now `\lt`).
- Could not verify: nothing outside the paper was consulted; 2.14, 4.9 and 3.11(C) keys accepted as official without independent proof.
