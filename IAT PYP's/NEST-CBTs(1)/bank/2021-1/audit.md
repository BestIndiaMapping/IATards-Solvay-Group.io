# Audit: NEST 2021 Session 1 (id `2021-1`)

Source: `/home/user/work/src/2021-1.pdf`. It is a 70-page print of one candidate's online response sheet, scanned through Acrobat Paper Capture. This bank leaves out everything about that candidate: name, ID, centre, chosen options, marks obtained and status. The PDF's own page renders and the raw image extracts are kept outside the output folder, in `/home/user/scripts/2021-1/`, because every page shows the candidate's chosen option and marks.

## Paper structure
- Mode: CBT. Test date 14/08/2021. Test time 9:00 AM to 12:30 PM, so `duration_min` = 210. This matches the 3 h 30 min in the NEST 2023 brochure.
- **No General section.** The sheet has four sections in this order: Biology (PDF p.1–18), Chemistry (p.19–35), Mathematics (p.35–52) and Physics (p.52–70).
- Each section has 17 questions, numbered Q.1–Q.17 again in every section. The ids use a prefix (B.n, C.n, M.n, P.n) and the printed number is kept in `printed_num`.
- In each section, Q.1–12 are `Question Type : MCQ` (single correct) and Q.13–17 are `MSQ` (one or more correct).
- Marks: 12 × 2.5 + 5 × 4 = 50 per section, so 200 in total. The sheet does not print a total; this one is derived.
- Calculator: false. The sheet shows no calculator, and the 2023 brochure says calculators are not allowed.
- No constants table and no passages.

| Section | Count | Marks | Live | Dropped | Nokey | Held | Multi |
|---|---|---|---|---|---|---|---|
| Biology | 17 | 50 | 17 | 0 | 0 | 0 | 5 |
| Chemistry | 17 | 50 | 17 | 0 | 0 | 0 | 5 |
| Mathematics | 17 | 50 | 16 | 1 (M.9) | 0 | 0 | 5 |
| Physics | 17 | 50 | 17 | 0 | 0 | 0 | 5 |

## Marking scheme and where it comes from
The sheet prints no instruction text. I took the scheme from the sheet's own per-question `Question Type` and `Marks` fields, which I cross-checked against the tick and cross marks on all 68 questions. I used the candidate's data only for this check, and none of it is stored.
- MCQ: a correct answer gets 2.5, a wrong answer −1, and no answer 0. There are no exceptions on the sheet.
- MSQ: an exact match gets 4. Every other response gets 0, including responses that picked only some of the correct options. So there is **no partial marking** and no negative marking, and MSQs are all-or-nothing.
- This agrees with the official NEST 2023 Information Brochure (https://nestexam.in/docs/23/NEST2023-Brochure-Syllabus.pdf): "2.5 marks for each correct answer, -1 for each wrong answer"; for multiple-correct, "full marks, i.e., 4 marks, by choosing all correct answers and no wrong answers; otherwise … 0 marks".

## Merit rule: `best_three_of_four`, max 150. Provisional.
The rule is not printed on the sheet. I found no NEST 2021 brochure on nestexam.in: site-restricted searches turned up only the 2021 Session 1 sheet (https://www.nestexam.in/qnsans/NEST-2021-Session-1.pdf) and the brochures for 2023–2026.

I took the rule from the official NEST 2023 brochure: "The merit list of NEST 2023 is prepared using the best three qualifying scores out of four sections". That paper has the identical 4 × 17-question, 50-mark pattern. **No 2021-specific document confirms it.**

## Answer key
- Source: the green ticks (correct) and red crosses (wrong) printed beside each option on the sheet.
- I extracted them programmatically: a 16×16 tick icon versus a 31×21 cross icon, each matched to its option label "1."–"4." on the same row. Options 1–4 map to A–D in the order shown.
- I also checked every key by eye against the page images.
- For many questions I confirmed the key independently by solving them, and all agreed: B.3, B.7 (two *Cfr*10I sites and one *Ban*II site, so 4 fragments), B.11, B.17, C.3, C.5, C.9, C.10, C.12, C.17, M.1, M.3, M.4, M.5 (brute force gives 30), M.6, M.7, M.8, M.10 (numeric minimum √5), M.11, M.12, M.14, M.15, M.17, P.1, P.2, P.6, P.7, P.11, P.12, P.13 option A (numeric 0.82 J), P.14, P.16, P.17.

## Questions not live
- **M.9, dropped.** The sheet prints: "Note: For this question, discrepancy is found in question/answer. So, This question is ignored for all candidates." No option is ticked or crossed.
  - Encoded as `key: []`, `dropped_award: 0`, section scale 1, so Mathematics is effectively out of 47.5.
  - The sheet does not say whether the section was rescaled.
  - For context, the standard result sin((α+β)/2) = 4/5 is not among the options.

## Flags
- **B.5, doubtful key.** The official key A treats the protein bound for the nucleoplasm (Z) as crossing two bilayers. Nuclear import actually goes through the pores. The key is kept as ticked.
- C.7: the stem ends "The drug is -", with a stray dash. Kept as printed.
- M.6: "nummbers" is misspelt on the sheet. Kept as printed.
- M.15: "Mőbius" is printed with a double acute accent. Kept as printed.
- M.9: dropped, as described above.

## Images
15 image files across 13 questions. All other text is transcribed as HTML/LaTeX, and tables are real `<table>` elements (B.8, B.11, B.12, C.15).

| Question | Image | What it shows |
|---|---|---|
| B.9 | growth curve | dual axis, coloured |
| B.12 | breath-hold graph | colour is essential to the question |
| B.13 | pedigree | |
| B.14 | microscopy panels | JPEG |
| B.15 | three lac-operon graphs | |
| B.17 | VNTR schematic and Southern blot | |
| C.17 | two kinetics graphs | |
| P.5 | stacked balls | |
| P.8 | four option sketches | options A–D |
| P.9 | coaxial shells | |
| P.10 | lens and mirror layout | |
| P.13 | P–V loop | |

The figures are cropped from the embedded original question images, which are only about 150–210 ppi, so some figures (B.9 in particular) are small but readable. Chemical schemes in C.15 and C.16 are written as mhchem/LaTeX, not images.

## Verification
- `validate.py`: OK, with no errors or warnings. Section +marks sums are 50 each.
- `proof.js`: no MathJax errors.
- I read all 68 proof PNGs against the page images. Two fixes came out of that:
  - The B.15 crop had lost the graph titles; it was re-cropped.
  - A raw `<` inside math in M.13 and M.15 broke the HTML; it is now `\lt`.

## Not verified
- The merit rule is from 2023 only, not a 2021 document.
- The handling of M.9 (0 to everyone, as against rescaling) is not officially documented.
- I did not independently solve these keys, and they rest on the official ticks: M.2 (I checked the upper bound only), M.13, M.16, and the biology and chemistry conceptual items not listed above.
