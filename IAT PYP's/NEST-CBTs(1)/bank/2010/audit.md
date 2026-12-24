# NEST 2010 – audit

## Source
- `/home/user/work/src/2010.pdf`: 30 pages, pdfTeX text layer (p1 cover, p2 general instructions, p3–30 questions). The booklet asks candidates to check they have "Answer Sheet A", so `set` is "A". There is only one booklet version in the PDF.
- Mode OMR (pen and paper). Duration 3 hours (180 min). Total marks 200. Calculators not allowed (general instruction 9: "Calculators, log tables, cell phones, etc. are not permitted"). No constants table (`constants_html` is "").

## Structure (counts and marks as printed, all verified by validate.py)
| Section | Qs | Marking | Marks |
|---|---|---|---|
| General | 22 | 1.1–1.16: +3; 1.17–1.22: +2; no negative marks | 60 |
| Biology | 20 | 2.1–2.15 single correct: +3/−1; 2.16–2.20 one or more correct: +5/0, all-or-nothing | 70 |
| Chemistry | 20 | same pattern (3.1–3.15 / 3.16–3.20) | 70 |
| Mathematics | 20 | same pattern (4.1–4.15 / 4.16–4.20) | 70 |
| Physics | 20 | same pattern (5.1–5.15 / 5.16–5.20) | 70 |

Total: 102 questions. 60 + 2 × 70 = 200. Multiple-correct questions are all-or-nothing: "Your answer is regarded correct only if you choose all the correct option(s) and no incorrect option(s)." The paper gives no partial marks. A wrong answer earns 0 there.

## Merit rule
`general_plus_best_two`, max 200. **This is a new rule value. The schema's examples list only general_plus_best_three / best_three_of_four / all_sections, so the thread must implement it.** Source: general instructions, page 2: "Section 1 General 60 marks Compulsory … [Sections 2–5, 70 marks each] Choose any two sections. Total = 60 + 2 × 70 = 200 marks". Items 2–3: "Section 1 is a General section and is compulsory." and "Choose any two. That is, omit any two of the four subject sections." The paper does not say how it scores a candidate who attempts more than two subject sections. Best two is the reading that fits the 200 total.

## Answer key
- The PDF contains **no answer key**.
- One look for an official key, on 2026-12-22. A web search for "NEST 2010 answer key official nestexam.in", then the same search limited to nestexam.in. The official site serves the question booklet at https://www.nestexam.in/qnsans/NEST-10.pdf. Fetching it showed it is the question booklet only, with no answer table. The official key files the search found begin with 2011 (qnsans/key_setA_11.pdf) and later years. No official 2010 key was found. Coaching and forum keys were not used. Direct download of nestexam.in from the shell was blocked by the proxy, so the comparison was done through the fetch tool's reading of the page.
- So **all 102 questions are `status: "nokey"` with `key: []`**. No key was solved or guessed. Because no key exists, no key checks were possible.

## Per-section status counts
| Section | live | dropped | nokey | held |
|---|---|---|---|---|
| General | 0 | 0 | 22 | 0 |
| Biology | 0 | 0 | 20 | 0 |
| Chemistry | 0 | 0 | 20 | 0 |
| Mathematics | 0 | 0 | 20 | 0 |
| Physics | 0 | 0 | 20 | 0 |

## Flags (text kept exactly as printed)
- 1.7: stem has "…probability of getting 10 be q" (the "be q" is repeated), as printed.
- 2.5: "Messelson" spelt as printed.
- 2.7: the gel is the PDF's embedded low-resolution raster (150×207 px), upscaled 2×. Bands and labels are legible.
- 2.10: option B "whiles", as printed.
- 2.16: the figure is the embedded raster (825×341). The stem has F<sub>o</sub>-F<sub>1</sub>, but options C and D print "Fo-F<sub>1</sub>" with a plain o. Kept as printed.
- 4.18: "I<sub>1</sub>, I<sub>2</sub> I<sub>3</sub>" (missing comma), as printed.
- 5.12: "more" is underlined in the paper. It is rendered with `<em>` because `<u>` is not an allowed tag.
- 5.19: option B "If there there was", as printed.
- 5.20: "P and T represent its pressure and volume", as printed (T is presumably temperature).
- Technical: every `<`/`>` inside LaTeX was written as `\lt`/`\gt`. Otherwise the browser read things like `\(10<a<b\)` as HTML tags. The first proof run exposed this and it is fixed. 2.13 "l << a" is written as two `\lt` signs, as printed.
- Cosmetic: in the proof sheet, the display fractions in the stacked options of 4.2, 4.4, 4.15, 5.2 and 5.4 crowd each other vertically because of the proof page's line height. Content is correct.

## Images (25 files in img/, 324 KB total, largest 51 KB)
Images are used only for figures:
- 1.11 curve; 1.13 four grid figures; 1.16 cube net and cubes.
- 2.7 gel (embedded raster); 2.11 four option graphs; 2.16 experiment diagram (embedded raster); 2.17 osmolality graph.
- 3.8, 3.11, 3.12 (stem plus four option structures), 3.19, 3.20: chemical structures. 3.17: cycle diagram.
- 5.6 incline and the four f–θ graphs; 5.9 P–V diagram and the four V–T graphs; 5.13 tube and manometers.

All vector figures were cropped from 300 dpi renders, trimmed and checked by eye. The 2.20 table is a real HTML table, and all maths is LaTeX.

## Verification
- validate.py: OK, no errors, no warnings. Section +marks sums are 60/70/70/70/70.
- proof.js: 102 questions rendered, no MathJax errors. Every proof PNG was compared with the original page images: text, numbers, signs, subscripts, units, option order, figures, and per-question marks. Fixes made after the comparison: `<` inside math, the 1.15 summation style, the 2.20 table header, and smaller sizes for some images.

## Not verified / open
- Keys: none exist in the source and none were found officially. The whole paper is nokey.
- How scoring works when a candidate attempts more than two subject sections is not stated in the paper.
