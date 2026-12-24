# NEST 2009 — audit

## Source
- `/home/user/work/src/2009.pdf`: scanned, 48 pages, no text layer. Page images are embedded JPEGs at only 96 dpi (794×1123 / 788×1114 / 816×1123 px); PDF page 1 is a 150-dpi cover. Rendering at higher dpi adds no detail, so I read the native images (`raw/`) and zoomed 2–3× (Lanczos) wherever a symbol was uncertain.
- PDF pages 1–24 = **question booklet A** (p1 cover "A", p2 notes and instructions, p3–24 printed pages 1–22).
- PDF pages 25–48 = **booklet B** (p25 cover "B", p26 instructions, p27–48), the same questions in a different order within sections. All English. No other language and no blank or rough-work pages. The bank was built from booklet A; booklet B was used only to cross-check.
- No answer key anywhere in the PDF.

## Structure (cover page + section headers)
- OMR, 3 hours, total 200 marks, 5 sections × 50 marks. Calculators, log tables and cell phones are **not permitted**. No constants table.
- General: 22 questions, single-correct, no negative marking. 1.1–1.6 earn +3 and 1.7–1.22 earn +2 (6×3 + 16×2 = 50).
- Mathematics, Physics, Chemistry, Biology: 14 questions each. x.1–x.10 are single-correct, +3/−1. x.11–x.14 are "more than one may be correct", +5/0, all-or-nothing ("correct only if you choose all the correct option(s) and no incorrect option(s)"); no partial marking. 10×3 + 4×5 = 50.
- Count check: 22+14+14+14+14 = 78 questions. Marks per section = 50 each (validate.py shows no WARN), total 200.

## Merit rule
`general_plus_best_three`, max 200. Source: cover "Notes and Instructions" items 1–3: "This question booklet contains 5 sections. Each section carries 50 marks. First section is a general section and it is compulsory. Sections 2 to 5 are subject sections (mathematics, physics, chemistry and biology). Choose any three. That is, omit any one of the four subject sections."

## Answer key
- None in the PDF.
- One search for an official key (WebSearch, including one restricted to nestexam.in): official keys on nestexam.in/qnsans start at 2011 (key_setA_11, key_setAB_12, key_setA_13…). Nothing for 2009. Coaching and aggregator copies (collegedunia, selfstudys, indcareer etc.) do not count and were not used.
- **All 78 questions: status `nokey`, key []**. No keys were solved or guessed.

## Flags
- 1.1, 1.2: the bracketed note on symbols is printed below the options on the paper; it was moved into the stem.
- 1.17: option D printed "hydrochloride acid." (sic).
- 4.2: stem prints "metylcyclopentane" (sic).
- 4.6: option B printed "Na2+" (sic).
- 5.14: stem prints "galacose" (sic).
- 3.13: the corner-coordinate labels in the cube figure are tiny at 96 dpi. The regions are fully defined in the text.
- 4.9: option graphs are low-resolution crops. The curve shapes are clear.
- 4.14: the "+" of "1M Ag+" in the diagram is barely visible in the scan.
- 5.11: graph tick labels are small and blurry in the scan. The A and B curves are clear.
- Other verbatim oddities kept without flags: "Eulers formula" (1.19), "The molecule /ion" (4.4), "thermolabile" (5.11B). "Bronsted" (4.12A) appears without diacritics.

## Images (33 files, all PNG palette, largest 42 KB)
- Figures needed for the question: 1.6, 1.7, 1.8 (groups + options), 1.11 (groups + options), 3.3, 3.5, 3.7, 3.10, 3.13, 4.1, 4.3, 4.9 (main figure), 4.11 (reaction scheme), 4.13, 4.14, 5.8, 5.11, 5.13, 5.14.
- Options that are drawings: 4.2 A–D (structures), 4.9 A–D (graphs), 5.5 A–D (graphs).
- 5.12's table is a real HTML table.
- Crops were cut from the native 96-dpi scan, upscaled 2×, and levels-cleaned to remove bleed-through from the reverse page. Every crop was checked visually, and no neighbouring text bleeds in. Image quality is limited by the 96-dpi source.

## Verification
- `validate.py`: OK, no warnings.
- `proof.js`: 78 rendered, no MathJax errors. Every proof PNG was compared with the page images: words, numbers, signs, sub/superscripts, option order and marks.

## Not verifiable
- Keys: none official, so every question is nokey.
- Fine figure labels limited by the 96-dpi scan (see flags).
