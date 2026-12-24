# Audit — NEST 2012 (paper id 2012)

## Source and structure
- Source: `/home/user/work/src/2012.pdf`, 25 pages, text layer (LaTeX-typeset booklet). Cover shows booklet code **A**. Page 25 is the official "NOTICE" with the final answer keys for Set-A and Set-B (committee meeting of June 5, 2012).
- Mode OMR (pen and paper), 3 hours (180 min), Total Marks 200, English.
- Calculator: **not allowed** — general instruction 4: "Pocket calculators, cell phones, log tables etc. are NOT permitted in the examination hall."
- No constants/data table printed (`constants_html` empty).

| Section | Qs | Marks printed | Marking |
|---|---|---|---|
| 1 General | 19 | 50 | 1.1–1.12: +3; 1.13–1.19: +2; single correct; wrong/unattempted 0 |
| 2 Biology | 14 | 50 | 2.1–2.10 single, +3/−1; 2.11–2.14 one-or-more, +5/0, all-or-nothing |
| 3 Chemistry | 14 | 50 | 3.1–3.10 single, +3/−1; 3.11–3.14 one-or-more, +5/0, all-or-nothing |
| 4 Mathematics | 14 | 50 | 4.1–4.10 single, +3/−1; 4.11–4.14 one-or-more, +5/0, all-or-nothing |
| 5 Physics | 14 | 50 | 5.1–5.10 single, +3/−1; 5.11–5.14 one-or-more, +5/0, all-or-nothing; **scale 50/45** |

Sum of +marks per section = 50 for every section (12×3+7×2; 10×3+4×5). Question counts match the "This section contains N questions" lines. 75 questions, 200 marks. No partial marking anywhere: multi-correct sections say "Your answer is regarded correct only if you choose all the correct option(s) and no incorrect option(s)".

## Merit rule
`general_plus_best_three`, general = "General", max 200. Source: general instructions (PDF p. 2): "1. This question booklet contains five sections. Each section carries 50 marks. 2. First section is a general section and it is compulsory. 3. Section 2 to 5 are subject sections (biology, chemistry, maths and physics). Choose any three, that is, omit any one of the four subject sections."

## Answer key
- Official "Final Answers (Set-A)" table, PDF page 25. Set confirmed as A: cover code A, and Set-A keys match questions I could solve with certainty: 1.11 B (452929 = 673²), 1.8 B (m = 1 is a root), 2.3 B (strand 2 is complementary to the mRNA), 3.7 B, 3.12 AC, 4.1 C, 4.8 B, 4.9 D (area 84), 4.10 A (11/16 > 42/64), 5.1 C, 5.3 C, 5.4 B (6/11), 5.5 C, 5.8 B, 5.12 BC, 5.13 ABC. The Set-B table disagrees on these (e.g. Set-B 1.11 = C, 4.1 = D).
- Further sanity checks consistent with key: 1.2, 1.4, 1.10, 2.1, 2.5, 2.9, 2.11, 2.13, 3.1, 3.3–3.6, 3.8–3.10, 4.2–4.7, 4.12, 5.2, 5.6, 5.7, 5.9, 5.10.
- Note for the thread: the spawning prompt said "Physics 5.13 is marked DROPPED". That is the **Set-B** numbering. In the Set-A booklet transcribed here, the dropped question is **5.11** (the ice/water two-experiment question); Set-A 5.13 (concentric rings) has key ABC, which I verified independently. I encoded Set-A as printed.

## Non-live questions
- **5.11** (Physics) — `dropped`, `dropped_award: null`, key []. Official Set-A key: "DROPPED*", footnote "* The marks for the physics section will be scaled by a factor of 50/45". Encoded as Physics section `scale = 50/45` (1.1111…) with scale_note; the question keeps pos 5 so the printed section total stays 50, and the live maximum is 45 → ×50/45 = 50.

## Flags
- **3.11** (key doubtful, kept): with three equally contributing Kekulé structures the C1–C2 bond is double in two and single in one, giving (2×1.34 + 1.48)/3 ≈ 1.39 Å, so option C looks correct too. Official key ABD kept unchanged.
- **5.11** (dropped): figure does not mark point P used in option D, and curve I (ice at −30 °C) starts above the time axis while II (water at 40 °C) starts below; likely why it was dropped (the notice states no reason).
- Verbatim typos kept: 2.1 option D "none of the these."; 2.9 option C "Ethanol, ATP lactate."; 4.9 "traingle" and "XPQ is a traingle constructed on QR"; 4.11 "roots of \(p_t\)., Then"; 3.6 "closed-pack".
- Notation kept as printed: degrees as superscript o in physics (30^o, 45^o, 4^oC); sans-serif point/event labels in 4.9, 4.10, 4.14 (rendered with `\mathsf`), including the paper's mix of sans X with italic Y in 4.10 options and italic X, Y in 4.14(C); "ln2" italic in 3.12.
- Passage equations (1.4–1.6) are printed in math italic in the PDF; transcribed with `\ce{}` (upright) — content identical.

## Images (22 files, all line art PNG, 16-level grayscale, ≤ 34 KB each; crops from 300 dpi renders, watermark removed by thresholding light grey)
- Stems: 1.7 (HDI vs electricity scatter plot), 1.10 (d_xy orbital), 2.1 (Meselson–Stahl tubes), 2.5 (antibody titre graph), 2.9 (respiration scheme), 2.14 (neuron circuit), 3.8 (skeletal structure), 3.9 (four aryl bromides), 3.11 (naphthalene numbering + phthalic acid), 3.14 (energy profiles Figures X and Y), 4.9 (square + triangle), 5.4 (rod/wires), 5.7 (disk + spring), 5.11 (two temperature–time graphs).
- Options as images: 3.10 A–D (serine structures), 5.6 A–D (E vs r graphs).
- Everything else (tables 2.3, 2.13; 2.10 statement list; 3.14 reaction scheme; all maths/chemistry) is text/LaTeX/HTML tables.

## Verification
- `validate.py`: OK (no errors, no warnings).
- `proof.js`: 75 rendered, no MathJax errors. Every proof PNG compared against the page renders (words, numbers, signs, sub/superscripts, units, option order, numbering, keys, marks); 3.14 reaction scheme re-done after first render showed spacing gaps.

## Could not verify
- Did not independently solve every key (e.g. 1.7, 2.12, 2.14, 3.13, 3.14, 4.11, 4.13, 4.14, 5.14 only partially reasoned); official key used throughout.
