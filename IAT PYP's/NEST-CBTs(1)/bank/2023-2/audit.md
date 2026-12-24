# Audit — NEST 2023 Session 2 (paper id 2023-2)

## Source and structure
- Source: `/home/user/work/src/2023-2.pdf`, 73-page CBT master sheet (TCS iON), "National Entrance Screening Test 2023 24th Jun 2023 Shift 2", with "Actual Answer Key: Yes". Correct options carry a green tick, wrong ones a red cross.
- Mode: CBT. Duration: 210 min. Total marks: 200 (Group Marks 200). Language: English. No booklet set.
- Four sections, all mandatory ("No of Optional sections to be attempted: 0"). Each has 17 questions and 50 marks: sub-section 1 has 12 MCQs (Correct Marks 2.5, Wrong Marks 1), sub-section 2 has 5 MSQs (Correct Marks 4, Wrong Marks 0).
  | Section | Q nos. | Count | +marks sum |
  |---|---|---|---|
  | Biology | 1–17 | 17 | 12×2.5 + 5×4 = 50 |
  | Chemistry | 18–34 | 17 | 50 |
  | Mathematics | 35–51 | 17 | 50 |
  | Physics | 52–68 | 17 | 50 |
- **No General section.** Confirmed: the sheet lists exactly these four sections and nothing else. The NEST 2023 brochure also describes four subject sections only.
- Calculator: set to `false`. The sheet header says "Calculator : Normal", but every question line says "Calculator : None". The official brochure says "Use of log tables and calculators inside the examination hall is not allowed." The thread may want to confirm this.
- MSQ marking (brochure): "For multiple correct answer MCQs, one will earn full marks, i.e., 4 marks, by choosing all correct answers and no wrong answers; otherwise, she/he will earn 0 marks." So marking is all-or-nothing, with no partial marks and no negative marks.
- `general_instructions_html` and the section instructions are built from the brochure plus the sheet's own Correct/Wrong Marks lines. The CBT sheet prints no instruction text. This is stated in the field.
- `constants_html` is empty because the sheet prints no constants.

## Merit rule
- `best_three_of_four`, general = null, max = 150.
- Source: the official NEST 2023 Information Brochure, https://www.nestexam.in/docs/23/NEST2023-Brochure-Syllabus.pdf : "The merit list of NEST 2023 is prepared using the best three qualifying scores out of four sections, and the section with the worst score is omitted. As merit list calculation will be performed on marks obtained in the best three sections, the 'total' marks for NEST 2023 becomes 150." The sheet does not print this rule. (The brochure's SMAS per-section qualifying cut-off is not modelled here.)

## Answer keys
- All 68 keys come from the green ticks on the sheet. They were extracted programmatically: in PDF drawing order, each option image was paired with its tick icon (green tick = image object 5289, red cross = 5290). Every question has exactly 4 option images, 4 icons and 4 option IDs.
- Where an option's image falls on the next page from its tick row (for example Q25 and Q38/Q39 on pp. 33–35 and 48–49), I checked the pairing against page renders. The ticked option IDs match the keys.
- I independently solved all questions I could solve with confidence, and the key agrees in each case. These include Q1, 2, 8, 10, 15, 23, 24, 25, 30–35, 37–43, 45–51, 53–63, 65, 68 and others.
- Option and question IDs were removed. Options are labelled A–D in the order shown on the sheet. Note the sheet says "Option Shuffling: Yes", so a candidate's live order may have differed; the master order is used.

## Status
- All 68 questions are `live`. None are dropped, nokey or held, and no section is rescaled.

## Flags
- Q19 opt C: "silcone" is a typo on the sheet; kept as printed.
- Q36: the key may be incomplete. Since t is only required to be real, t<0 with θ = 5π/4 (option C) also satisfies the equation. Official key A (principal argument, t>0) is kept.
- Q47: the stem says a, b > 0 but options A and D use F(0, ·). Printed as on the sheet; the key is unaffected.
- Q52: "desribed" is a typo; kept.
- Q64: the official key (A, C) looks doubtful. It appears to neglect the tangential friction component mαR/2. Strictly, static friction is not purely radial for t > 0, and slipping starts slightly before (1/α)√(2μ_s g/R). Official key kept.
- Q66 opt B: refers to "the lens" although the figure has no lens; kept as printed.
- Q67: typos "is passing flowing", "arrangment", "when the its" are kept.

## Images
- 25 questions use images (47 image files, all PNG, largest ~88 KB):
  - Diagrams, graphs and figures in stems: Q3 pedigree, Q5 restriction sites (colour, red arrows), Q8 schematic (colour), Q9 graphs, Q11 life cycle, Q12 graph, Q14 autoradiographs, Q16 flow-cytometry plot (colour), Q17 graphs, Q26 reaction (structures), Q27 Fischer projections, Q29 reaction scheme, Q31 vapour-pressure plot, Q33 structures P/Q, Q34 reactions, Q56 capacitor ladder, Q58 tubes, Q59 slab and drop, Q66 interference set-up.
  - Options that are drawings: Q2 trees, Q4 growth curves (colour), Q20 radius graphs, Q25 Arrhenius plots, Q26 and Q28 structures, Q52 tension–time graphs (colour).
- All other text, maths, chemistry and tables (Q2 distance matrix, Q7 kinetics table, Q8 parameter table) are transcribed as HTML/LaTeX.
- All crops were viewed after cropping. Crops come from the embedded original images (native resolution), so nothing is cut off and no neighbouring content bleeds in.

## Verification
- `validate.py`: OK (68 questions; 17 per section; +marks sum 50 per section; total 200).
- `proof.js`: no MathJax errors.
- I compared every proof PNG side by side with the original question and option images: text, numbers, signs, sub- and superscripts, option order, keys and marks. No discrepancies remain.

## Not verified
- Keys for opinion- or interpretation-based biology items (Q3–7, 9, 11–14, 16, 17) were only checked for plausibility, not derived from first principles.
- The calculator setting (see above).
