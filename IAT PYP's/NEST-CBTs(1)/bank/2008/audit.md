# NEST 2008: audit

## Source
- `/home/user/work/src/2008.pdf`: a 32-page scanned question booklet (Toshiba MFP scan, one 1235x1750 JPX image per page at 150 dpi, no text layer). The scan has pen marks (a blot at Q3.14, a stray line at p.21) and edge stains. Page 32 is blank.
- Pages were taken out at native resolution with `pdfimages -png` (`pages/n-000.png` … `n-031.png`). Every question was read from the page images, with 1.5–5x crops (`/home/user/scripts/2008/zoom.py`) wherever a symbol was uncertain.
- Set: the cover is marked Set **B** (recorded in `set`). No key exists, so the set could not be checked against keyed answers.

## Structure (cover and instructions, booklet p.2)
- OMR (pen and paper), 3 hours (180 min), 200 marks, English. Calculators are not permitted ("Pocket calculators, log tables, cell phones, etc. are not permitted"), so `calculator: false`.
- Part 1 General: 10 Qs (1.1–1.10), single-correct, +2 / 0. Section total 20.
- Parts 2 Mathematics, 3 Physics, 4 Chemistry, 5 Biology: each has 16 Qs and 60 marks.
  - x.1–x.10: single-correct, +3 / −1 (unattempted 0).
  - x.11–x.16: "more than one may be correct", all-or-nothing: +5, and a wrong or unattempted answer earns 0. There is no partial credit.
  - Each section's +marks add up to 10×3 + 6×5 = 60, which matches the printed total. General: 10×2 = 20.
- Total: 20 + 3×60 = 200 (printed on the paper).
- Physics carries a "List of Constants" table, transcribed into `constants_html` and into the Physics section instructions.
- Passage P1 (wave theory and 'ether') covers 1.1–1.3.

## Merit rule
`general_plus_best_three`, max 200. Source: booklet p.2, instructions 1–2: "Part 1 (General) is compulsory. From parts 2 to 5, please answer any three parts of your choice, that is, please omit any one part…; Total = 20 + 3 x 60 = 200 marks".

## Answer key
- **No key.** The PDF holds only the question booklet.
- I searched the web for an official NEST 2008 key. The official site, nestexam.in, lists keys only for 2011 onward (`qnsans/key_setA_11.pdf`, `key_setAB_12.pdf`, `key_setA_13.pdf`, `NEST-14.pdf` and later); nothing for 2008 turned up. The other hits were coaching or aggregator sites (collegedunia, selfstudys, aglasem, indcareer, educationobserver forum), which do not count. The nestexam.in host is also blocked by this session's proxy.
- So all 74 questions are `status: "nokey"` with `key: []`. No key was solved or guessed.

## Counts
| Section | Qs | single | multi | live | nokey | marks |
|---|---|---|---|---|---|---|
| General | 10 | 10 | 0 | 0 | 10 | 20 |
| Mathematics | 16 | 10 | 6 | 0 | 16 | 60 |
| Physics | 16 | 10 | 6 | 0 | 16 | 60 |
| Chemistry | 16 | 10 | 6 | 0 | 16 | 60 |
| Biology | 16 | 10 | 6 | 0 | 16 | 60 |
| Total | 74 | | | 0 | 74 | 200 (counted 20+3×60) |

## Non-live questions
All 74 are nokey: no official key exists in the source, and none could be found on nestexam.in.

## Flags
- **1.5**: the text reads "Here [E] denotes the concentration of the enzyme in both its combined and uncombined form i.e. [E]total = [E] + [ER]". This is the paper's own wording and is kept as printed.
- **2.1**: the polynomial is printed as \(x^3+px+qx+r\). This is probably a misprint for \(x^3+px^2+qx+r\). Kept as printed.
- **3.14**: a pen blot covers the second digit of "50%". The visible right edge of the digit is round, and options B (1/9) and D (12.5% = 0.5³) agree with 50%. Reconstructed as 50%.
- **5.6** option C: "class ammalia" (sic). Kept as printed.
- Small fixes: 1.6 option B "(p-1) st power" and the 4.1 formula are kept as printed. Underlines in the paper are rendered with `<em>` because `<u>` is not an allowed tag.

## Images (37 files in `img/`, from 150 dpi native page images)
Every image crop has blue pen ink removed and the paper background whitened; small crops are upscaled 1.2–2x.
- Figures: 1.4 projection, 1.5 rate curve, 3.11 string/cylinder, 3.13 P-V cycle, 3.14 glass plates, 3.15 circuits P and Q.
- Graphs: 4.11 KNO3 solubility, 4.15 oxalic acid distribution, 5.3 HIV course, 5.8 DNA melting, 5.11 water uptake, 5.14 water potentials.
- Diagrams: 5.2 evolution tree, 5.5 and 5.15 pedigrees, 5.6 flow chart.
- Chemistry structures: 4.4 scheme and options A–D, 4.6 compound X and options C/D (structures with a substituent drawn below or above the chain), 4.14 options A–D (stereo drawings), 4.16 compounds I–IV.
- Graph options: 4.7 options A–D (T vs t), 5.10 options A–D.
- All crops were viewed after cropping. No neighbouring option letters bleed into them; the option letters printed next to the 4.7 graphs were masked out.

## Verification
- `validate.py`: OK. There are no WARN lines; the section +marks sums match.
- `proof.js`: 74 rendered, no MathJax errors. Every proof PNG was compared with its page image: text, numbers, signs, exponents, units, option order, numbering and marks.
- Not verifiable: the keys (none exist), and whether the 1.5/2.1 printed oddities were corrected on exam day.
