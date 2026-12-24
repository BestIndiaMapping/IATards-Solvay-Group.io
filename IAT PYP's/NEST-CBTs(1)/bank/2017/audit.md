# NEST 2017 (Set A) — audit

## Source and structure
- Source: `/home/user/work/src/2017.pdf` (29 pages, text layer; booklet "SET A"). Every question was transcribed from the text dump and checked against page renders (110 dpi review, 300 dpi for crops).
- Mode: OMR (pen and paper). Duration: 3 hours (180 min). Total marks printed: **180**. Language: English.
- Calculator: **not allowed** (General instruction 5: "Calculator, cell phone, log table, etc. are NOT permitted in the examination hall.").
- Constants table ("Some useful constants", cover page) transcribed into `constants_html`.

| Section | Qs | Printed marks | Marking (from that section's instructions) |
|---|---|---|---|
| General (Sec. 1) | 10 | 30 | 1.1–1.10 single correct, +3, wrong 0, unattempted 0 |
| Biology (Sec. 2) | 15 | 50 | 2.1–2.10 single, +3 / −1; 2.11–2.15 one or more correct, +4, all-or-nothing, wrong 0 |
| Chemistry (Sec. 3) | 15 | 50 | same pattern (3.1–3.10 +3/−1; 3.11–3.15 multi +4/0) |
| Mathematics (Sec. 4) | 15 | 50 | same pattern (4.1–4.10 +3/−1; 4.11–4.15 multi +4/0); section also prints "Notation: Let ℝ denote the set of all real numbers." (kept in section instructions) |
| Physics (Sec. 5) | 15 | 50 | same pattern (5.1–5.10 +3/−1; 5.11–5.15 multi +4/0) |

Sum of +marks per section = printed section marks (30, 50, 50, 50, 50). No partial marking for multiple-correct questions: the paper says "Your answer is regarded correct only if you choose all the correct option(s) and no incorrect option(s)" → all-or-nothing.

## Merit rule
`general_plus_best_three`, max 180. Source: cover page General instructions 2–3 ("Section 1 is the General section and is compulsory. This section carries 30 marks." / "Sections 2 to 5 ... Each of these sections carries 50 marks. You should attempt at least three of these four subject sections.") together with "Total Marks: 180" = 30 + 3 × 50. The paper does not spell out how a fourth attempted subject section is counted; best three is inferred from the 180 total.

## Answer key
- Source: "NEST 2017 Keys (Published, as on 27.05.2017; Revised, as on 11.06.2017) [Revised keys are highlighted]", PDF page 29, table **Question Set - A**.
- Set verified: the booklet cover says SET A, and the Set A keys agree with questions I could solve confidently, e.g. 1.3 C (2/7), 1.5 A, 1.6 D, 2.2 B (25%), 2.4 C (48), 2.6 C (16), 3.1 B (Fig. 2, 4/3, 8/3), 3.13 ABC, 4.1 D, 4.2 C, 4.3 D, 4.5 C (3240), 4.6 B, 4.7 B, 4.8 A, 4.10 A, 5.1 A, 5.2 B, 5.4 B, 5.5 D, 5.7 A, 5.8 D, 5.9 C, 5.10 D, 5.12 AD, 5.13 BC, 5.14 AC, 5.15 BD. The Set B table differs (e.g. 1.1 A, 1.2 D, 4.1 C) and does not fit this booklet.
- Revised (highlighted) keys in Set A: **4.13 → AC** and **5.12 → AD**. The revised values are used; noted in those questions' `key_source`. No question is marked dropped/bonus in the key.
- No official key looked wrong on the questions I checked.

## Per-section counts
| Section | live | dropped | nokey | held |
|---|---|---|---|---|
| General | 10 | 0 | 0 | 0 |
| Biology | 15 | 0 | 0 | 0 |
| Chemistry | 15 | 0 | 0 | 0 |
| Mathematics | 15 | 0 | 0 | 0 |
| Physics | 15 | 0 | 0 | 0 |

Non-live questions: none.

## Flags
- **2.14**: the stem says "P and Q respectively are graphs obtained when Af and Su are grown separately. Graph Q is obtained when Af and Su are grown together." The second "Graph Q" is almost certainly a misprint for Graph R (the figure shows both species only in Graph R). Transcribed verbatim, not corrected.
- **3.8**: the figure is low-resolution in the original; the structure labels I–V print as "I", "I[", "I[I", "IV", "V". Cropped as is.
- **5.12**: the wording "with the a rod" is the paper's own; kept verbatim.
- **3.2**: the stem says "figure given on the right" (paper layout); the figure is shown below the stem in the bank. Wording kept.
- Small wording details kept as printed: 2.13 options B and C use "P<sub>i</sub>- <i>lacI</i>" (hyphen) where A and D use "–"; 2.12 "is /are"; 4.2 "x -axis" in option B.

## Images (14 questions, 18 files in `img/`)
All are diagrams, graphs or chemical structures; tables are HTML. Cropped from 300 dpi renders, 16-level grayscale PNG, all ≤ 72 KB.
- 2.8 centrifugation flow chart; 2.11 pedigrees; 2.14 Tilman graphs P, Q, R
- 3.1 four concentration–time plots; 3.2 P–Q–R path diagram; 3.8 aniline resonance structures; 3.9 structures X, Y; 3.10 reaction scheme plus four option structures (A–D, cropped at one common scale); 3.11 disaccharide M; 3.13 six tetrahedral structures; 3.15 separation scheme
- 5.6 diode circuit; 5.12 bar/pivot sketch; 5.15 circuit (a) and V<sub>c</sub>–t graph (b)

## Verification
- `validate.py`: OK, no errors, no warnings (70 questions; per-section counts 10/15/15/15/15 match the headers; +marks sums match printed section marks).
- `proof.js`: no MathJax errors. Every proof PNG was compared with the page image: text, numbers, signs, exponents, subscripts, units, tables, option order, key letters and marks.
- Fixes made during proofing: `<` inside maths is written as `\lt` (a raw `<` before a letter, as in 4.8 and 5.15, was being read as an HTML tag); the 2.8 and 2.14 crops were widened (labels had been cut off); 3.10 options were re-cropped at one scale.
- Display note for the CBT builder: option fractions use `\frac` (inline size) so the option rows do not crowd each other; stems keep `\dfrac` where the paper shows display-size fractions.

## Not verified
- I did not independently solve every key (for example 1.2, 2.10, 3.9, 3.12, 4.9, 4.13, 4.15, 5.11). These use the official revised Set A key unchanged.
- How a fourth attempted subject section is treated for merit is not printed in the paper (see Merit rule).
