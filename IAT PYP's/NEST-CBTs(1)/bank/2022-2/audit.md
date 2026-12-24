# Audit: NEST 2022 Session 2 (paper id 2022-2)

## Source
- `/home/user/work/src/2022-2.pdf`, 44 pages. This is the CBT master sheet "NEST2022 18th June 2022 Shift 2" (Centre For Excellence In Basic Sciences). Every question and option is an embedded image at about 96 ppi. The text layer holds only the headers, the option IDs and the marks lines. Everything was transcribed from the images: pages rendered at 110 dpi, with the raw images extracted and enlarged wherever a symbol needed checking.
- The same file is on the official site as https://www.nestexam.in/qnsans/NEST-2022-Session-2.pdf.

## Structure (from the sheet header)
- Duration 210 min. Total Marks 200 (Group Marks 200). Mode: CBT. Language: English.
- Calculator: the sheet header says "Calculator : Normal", so `calculator: true`. Each question's own line says "Calculator : None". This is ambiguous, so the thread may want to review it.
- **There is no General section, confirmed.** The paper has exactly four sections, each marked "Mandatory", with 17 questions to be attempted and Section Marks 50:

| Section | Qs | Sub-section 1: MCQ (single correct) | Sub-section 2: MSQ (one or more correct) | +marks sum |
|---|---|---|---|---|
| Biology | 1–17 | 1–12: +2.5 / −1 | 13–17: +4 / 0 | 50 |
| Chemistry | 18–34 | 18–29: +2.5 / −1 | 30–34: +4 / 0 | 50 |
| Mathematics | 35–51 | 35–46: +2.5 / −1 | 47–51: +4 / 0 | 50 |
| Physics | 52–68 | 52–63: +2.5 / −1 | 64–68: +4 / 0 | 50 |

- The marks come from each question's "Correct Marks / Wrong Marks" line. The sheet says nothing about partial marks for MSQ, so MSQ is all-or-nothing (wrong = 0).
- `general_instructions_html` is a reconstruction from the header and marks lines, because the sheet prints no candidate instructions. There is no constants table.

## Merit rule: NOT printed, UNVERIFIED
- The sheet never says "best three of four". It only gives Total Marks 200 and lists all four sections as Mandatory.
- I could not get the NEST 2022 information brochure from the official site. The home page https://www.nestexam.in/ lists only the 2022 question papers, and https://www.nestexam.in/docs/22/NEST2022-Brochure-Syllabus.pdf returned a client error. I used no unofficial copies, per the brief.
- So `merit.rule = "all_sections"`, max 200, which is what the sheet supports. Caution: NEST brochures of other years count the best three of the four subject sections. If the thread confirms that rule for 2022, change it to `best_three_of_four` with max 150.

## Answer key
- Source: the green ticks on the sheet, which match the option-ID text colour (green 0,0.502,0 = correct; red = wrong).
- The keys were extracted programmatically from the colour of the option IDs with pdfplumber (`/home/user/scripts/2022-2/keys.py`) and cross-checked against paper.json: 0 mismatches. I also checked them by eye on every page render.
- Option letters A–D follow the order on the sheet. The numeric option IDs and question IDs were stripped.
- Spot-checked by solving: Q1, 2, 5, 6, 9, 14, 19, 23, 24, 29, 31, 32, 36, 37, 39, 41, 43, 44, 46, 47, 48, 50, 51, 54, 58, 59, 62, 63, 66, 68. All are consistent with the key.

## Not live
- **Q12 (Biology), dropped.** The sheet prints: "Note: For this question, discrepancy is found in question/answer. So,this question is ignored for all candidates." No option is marked. The sheet does not say whether the 2.5 marks were awarded to all candidates or the section was rescaled, so `dropped_award = null` and the Biology `scale` stays at 1, with an explanatory `scale_note`. The thread must decide how to score it. The obvious choice is to exclude it, giving Biology a maximum of 47.5.

## Flags and doubtful keys
- **Q64 (Physics), key doubtful but kept as official (A, B, D).** For a height h above the surface, hydrostatics gives P = ρg(H−h). Options A (P = ρGMh/R²), B and D follow from P = ρgh, so they hold only if h is read as depth below the top of the atmosphere.
- Q20 option C: the typo "possibile" is kept as printed.
- Q55: the stem's "she" is verbatim from the paper.

## Images (35 files in img/)
All crops come from the embedded originals at native resolution (about 96 ppi), so some labels are small, for example in Q60 and the Q25 structures. That is the source quality.
- Biology: Q3 options A–D (DNA duplex structures); Q5 primer diagram; Q6 pedigree; Q10 actogram; Q11 histogram; Q13 schematic; Q15 pyramids; Q16 restriction map and vector; Q17 cladogram.
- Chemistry: Q20 orbital boxes; Q21 isomer drawings; Q25 reaction scheme and option structures A–D; Q31 reaction scheme; Q32 structure X; Q33 absorbance plot and option plots A–D.
- Physics: Q55 option plots A–D; Q56 cylinder; Q60 prism and mirrors; Q61 circuit; Q66 bead and charge; Q68 tube and hemisphere.
- Mathematics: no images, all LaTeX.
- Q26's reactions, Q7's statement list and all formulae are given as text or LaTeX.

## Verification
- `validate.py`: OK. 68 questions, 17 per section, +marks sum 50 per section, total 200.
- `proof.js`: no MathJax errors. I read every proof PNG against the page renders and fixed the issues found: the lost y-axis in the Q11 crop (the crops are now unquantized), the Q31 −NO₂ rendering, and display fractions in Q37, 39, 44, 45 and 50.

## Could not verify
- The 2022 merit rule (see above).
- How Q12 was scored in practice.
- Whether an on-screen calculator was actually shown.
