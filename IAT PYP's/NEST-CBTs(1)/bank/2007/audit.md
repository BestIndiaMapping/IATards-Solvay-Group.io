# NEST 2007 — audit

## Source
- `/home/user/work/src/2007.pdf`: scanned Question Booklet (A), 32 pages, no text layer. Page images extracted at native 200 dpi with `pdfimages -png` (`pages/n-000.png` … `n-031.png`); every question was read from these, zooming (up to 8x) where a symbol was doubtful.
- Cover: NEST – 2007, Sunday July 29, 2007, 1.00 pm – 4.00 pm. Page 2: Total Marks 200, Time 3 hours. Page 32 is blank.
- **Scan order:** PDF pages 17 and 18 are swapped (PDF p17 = printed p18, PDF p18 = printed p17). Question order in paper.json follows the printed numbering.

## Structure
| Section | Questions | Marking | Marks |
|---|---|---|---|
| General (Part 1, compulsory) | 1.1–1.10, single correct | +2 / 0 | 20 |
| Mathematics (Part 2) | 2.1–2.10 single; 2.11–2.16 multi | +3/−1; +5/0 all-or-nothing | 60 |
| Physics (Part 3) | 3.1–3.10 single; 3.11–3.16 multi | same | 60 |
| Chemistry (Part 4) | 4.1–4.10 single; 4.11–4.16 multi | same | 60 |
| Biology (Part 5) | 5.1–5.10 single; 5.11–5.16 multi | same | 60 |

Total 74 questions. Max = 20 + 3×60 = 200 (matches printed total). Duration 180 min. Calculators: **not allowed** ("Pocket calculators, log tables, cell phones, etc. are not permitted"). Mode OMR (Answer Folder). No constants table printed.

Multi-correct rule (verbatim in every subject part): "more than one of the 4 options are correct. Your answer is regarded correct only if you choose all the correct options and no incorrect options. A correct answer will earn 5 marks, and a wrong answer or an unattempted question will earn zero mark." → all-or-nothing, no partial marks, no negative.

## Merit rule
`general_plus_best_three`, max 200. Source: page 2, Notes and Instructions 1–2: Part 1 General 20 marks Compulsory; Parts 2–5 60 marks each, "Choose any three parts"; "Total = 20 + 3 x 60 = 200 marks"; "Part 1 (General) is compulsory. From parts 2 to 5, please answer any three parts of your choice, that is, please omit any one part from the 4 subjects". (Best-three is the CBT implementation of "omit one part".)

## Answer key
- The PDF contains **no answer key**.
- Searched once for an official NEST 2007 key (WebSearch, general and restricted to nestexam.in). nestexam.in results only exposed keys from 2011 onward (key_setA_11, 2012, 2013, 2023, 2025); no 2007 key. Other hits were coaching/aggregator sites (collegedunia, aglasem, selfstudys), which do not count. nestexam.in itself is blocked by this environment's proxy, so its archive could not be browsed directly.
- Therefore **all 74 questions are `nokey`** with `key: []`. No key was solved or guessed. Set A verification by keyed answers was not possible.

## Status counts
- General 10 nokey; Mathematics 16 nokey; Physics 16 nokey; Chemistry 16 nokey; Biology 16 nokey. live 0, dropped 0, held 0.

## Images
18 questions use images (3.3, 3.4, 3.5, 3.7, 3.11, 3.12, 3.16, 4.2, 4.8, 4.9, 4.11, 4.12, 4.16, 5.2, 5.4, 5.11, 5.12, 5.13), plus 2 passage figures (P1 bell curve, P2 Joule–Thomson T–P curves). All are graphs, circuit/apparatus diagrams, pathway diagrams or chemical structures (4.2, 4.8, 4.9, 4.11 options are drawings, one image per option; 3.16 options A–C are graphs). Everything else is text/LaTeX/HTML tables (1.10 list, 4.15 E° table). Where a figure overlapped stem text (5.2, 5.11) or option labels (4.9, 4.11), the overlapping text was blanked in the crop and kept as text. Labels on 4.2/4.8/4.9/4.11 option crops were removed (letters supplied by the CBT).

## Flags
- **1.5**: Option A: 'nitrozen' is the paper's own misprint for 'nitrogen'; kept verbatim.
- **1.10**: Spellings 'Streptococcus pneumoniac' and 'Merclyn McCarty' are as printed in the paper (misprints of pneumoniae / Maclyn); kept verbatim.
- **2.1**: Scan: the 'r' of 'respectively' is smudged in the original; reading is certain from context.
- **2.11**: Section instructions say 'more than one of the 4 options are correct' and all-or-nothing marking (+5 only if all correct and no incorrect options chosen; otherwise 0). No partial marks.
- **2.12**: The paper prints the cross product as a letter 'x' and the dot product in (A) as a bullet; rendered as \times and \cdot.
- **2.13**: The paper writes the membership sign as a Greek epsilon ('x ε (−∞, ∞)'); rendered as \in.
- **3.1**: The note '[The symbols have the usual meanings.]' is printed after the options in the paper; placed at the end of the stem here.
- **3.2**: The bracketed note defining 'finite' is printed after the options in the paper; placed at the end of the stem here.
- **3.3**: The figure is printed after the options in the paper; placed in the stem here.
- **3.7**: The figure is printed after the options in the paper; placed in the stem here.
- **3.11**: Scan order: the options of 3.11 are on printed page 17, which is PDF page 18 (PDF pages 17 and 18 are swapped in the scan).
- **3.11**: Section instructions say 'more than one of the 4 options are correct' and all-or-nothing marking (+5 only if all correct and no incorrect options chosen; otherwise 0). No partial marks.
- **3.13**: Scan order: the options of 3.13 are on printed page 18, which is PDF page 17 (PDF pages 17 and 18 are swapped in the scan).
- **3.14**: Option C: the unit of frequency is printed as 'ms^-1' in the paper; kept verbatim.
- **3.15**: Option A exponents (7 and 8) are faint in the scan; confirmed by zooming at native 200 dpi. The word 'approximately' is underlined in the paper (rendered as emphasis).
- **3.16**: Option C: 'résistance' is printed with an accent in the paper; kept verbatim.
- **4.11**: The legend line 'P : pressure ... S: entropy.' is printed below the four graphs in the paper; placed in the stem here.
- **4.11**: Section instructions say 'more than one of the 4 options are correct' and all-or-nothing marking (+5 only if all correct and no incorrect options chosen; otherwise 0). No partial marks.
- **4.12**: The six stereoisomer drawings are small and low-contrast in the scan (wedge/hash bonds at ring-fusion H atoms); cropped at native 200 dpi without downscaling. Reviewer should check the wedges against the paper if possible.
- **4.12**: The '+' between benzoquinone and cyclopentadiene in the reaction scheme is very faint in the scan.
- **4.15**: The data table and options of 4.15 are on PDF page 25; the stem starts on page 24.
- **4.16**: The graph's pH axis tick labels are printed at the tick marks only from 1 to 10 although ticks continue; reproduced as printed in the image.
- **5.2**: The figure overlaps the end of the stem text in the paper; the overlapping words were blanked from the crop and kept as text.
- **5.8**: Option B: the paper prints the multiplication sign as a letter 'x'; rendered as \times.
- **5.11**: Section instructions say 'more than one of the 4 options are correct' and all-or-nothing marking (+5 only if all correct and no incorrect options chosen; otherwise 0). No partial marks.
- **5.12**: 'is a shown' in the stem and 'phophofructokinase' in the figure are as printed in the paper.
- **5.13**: The feedback arrows in the figure are drawn ambiguously (which arrowhead from H ends at which inhibition bar); the figure is reproduced as printed rather than interpreted.

## Verification
- `validate.py`: OK (no errors, no warnings; section +marks sums 20/60/60/60/60).
- `proof.js`: 74 rendered, no MathJax errors. Every proof PNG was compared with the page images (text, numbers, signs, exponents, subscripts, option order, figures, marks).

## Could not verify
- No official key (see above).
- Wedge/hash stereochemistry in the 4.12 isomer drawings is low-contrast in the scan; reproduced as scanned.
- Exact intended arrow targets in the 5.13 feedback diagram (reproduced as printed).
