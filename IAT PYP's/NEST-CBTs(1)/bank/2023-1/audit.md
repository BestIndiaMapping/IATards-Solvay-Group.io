# Audit: NEST 2023, Session 1 (24 Jun 2023, Shift 1), id `2023-1`

## Source
- `/home/user/work/src/2023-1.pdf`: CBT "master sheet" from the exam system (Centre For Excellence In Basic Sciences, 66 pages, created 2023-06-24). Every question stem and option is an embedded image. The text layer has only the headers, question IDs and option IDs.
- The images were extracted at native resolution with `pdfimages`. They were mapped to questions and options by position using pdfplumber (helper scripts in `/home/user/scripts/2023-1/`). The text was transcribed by hand from those images.
- Question IDs (e.g. 4146641135) and option IDs (e.g. 4146644465.) were stripped. Options are labelled A–D in the order the sheet shows them. The sheet notes "Option Shuffling : Yes", so candidates saw options in a shuffled order. The bank uses the master-sheet order, which is the order the key refers to.

## Paper structure (from the sheet header)
- Duration 210 min, Total Marks 200, one group (Group Marks 200), "No of Optional sections to be attempted : 0".
- **No General section** (confirmed): the paper has four subject sections, all "Mandatory", each with "Number of Questions : 17" and "Section Marks : 50".

| Section | Qs | Sub-section 1 (MCQ, single) | Sub-section 2 (MSQ, multiple) | Marks |
|---|---|---|---|---|
| Biology | 1–17 | 1–12: +2.5 / −1 | 13–17: +4 / 0 | 50 |
| Chemistry | 18–34 | 18–29: +2.5 / −1 | 30–34: +4 / 0 | 50 |
| Mathematics | 35–51 | 35–46: +2.5 / −1 | 47–51: +4 / 0 | 50 |
| Physics | 52–68 | 52–63: +2.5 / −1 | 64–68: +4 / 0 | 50 |

- Per-question lines read "Correct Marks : 2.5 Wrong Marks : 1" for MCQ and "Correct Marks : 4 Wrong Marks : 0 Max. Selectable Options : 0" for MSQ. Each section sums to 12×2.5 + 5×4 = 50, and the paper to 200.
- **MSQ marking**: all-or-nothing, with no partial marks. Source: the NEST 2023 brochure says "one will earn full marks, i.e., 4 marks, by choosing all correct answers and no wrong answers; otherwise, she/he will earn 0 marks". This is also noted in Q13's flags.
- **Calculator**: set to `false`. The group header says "Calculator : Normal", but every question header says "Calculator : None". The official brochure states "Use of log tables and calculators inside the examination hall is not allowed."
- Language: English. Set: none (`null`). Constants table: none printed.
- `general_instructions_html` is written up from the sheet's structure and marking lines plus the brochure. The sheet prints no instruction text of its own.

## Merit rule
- `best_three_of_four`, general = null, max 150.
- The sheet does not print the rule. It comes from the official NEST 2023 Information Brochure, https://nestexam.in/docs/23/NEST2023-Brochure-Syllabus.pdf: "The merit list of NEST 2023 is prepared using the best three qualifying scores out of four sections, ... the 'total' marks for NEST 2023 becomes 150." and "The total score of a SMAS-qualified candidate is the sum of the scores of her/his three best scores". The brochure also mentions section-wise minimum qualifying scores (SMAS) and per-session percentiles; neither is modelled here.

## Key source and verification
- Keys come from the green ticks on the master sheet. For every option, the icon (tick image object vs cross image object) was checked programmatically against the colour of the option ID text (green 0,0.5,0 vs red). They agree for all 272 options. One exception: Q55 option B, whose ID sits at the foot of p.54 while its cross icon and text are on p.55; its red ID confirms it is not keyed.
- I solved or checked these keys independently and they agree with the sheet: 6, 10, 16, 18, 19, 20, 21, 22, 24, 25, 26, 27, 28, 33, 36, 37, 38, 39, 40, 41, 42, 43, 44 (numerically), 45, 46, 52, 53, 54, 56, 57, 58, 59, 60, 62, 63, 64, 65, 67.
- Keys: Bio 1C 2A 3C 4A 5A 6B 7C 8A 9C 10C 11A 12D 13AC 14ACD 15AC 16AB 17CD | Chem 18C 19D 20D 21C 22C 23A 24D 25B 26A 27D 28D 29A 30CD 31AC 32ACD 33BCD 34BCD | Maths 35C 36B 37C 38B 39A 40A 41C 42A 43C 44B 45B 46A 47CD 48AB 49CD 50B 51BD | Phys 52B 53A 54B 55D 56A 57C 58D 59D 60A 61B 62C 63A 64BC 65ABD 66AB 67AD 68AB.

## Counts
- Biology 17 (17 live), Chemistry 17 (17 live), Mathematics 17 (17 live), Physics 17 (17 live). Total 68 live; none dropped, nokey or held. No bonus or dropped notes appear on the sheet.

## Flags
- **Q68 (doubtful key, kept)**: the official key is A,B. At x = 0 the resultant is 2E0 cos(k y/√2) cos ωt. The field envelope has period √2λ, but the intensity (fringe) pattern repeats every λ/√2, so A holds only if "periodicity" means the field-amplitude period. The figure's drawn angles also look smaller than the labelled 45°. "interfence" (sic).
- **Q61**: the stem gives no lens geometry or half-angle, so key B cannot be checked from the printed data. Kept as ticked.
- **Q51**: the stem defines f on [0,1] but says "P(f(x)) = 0 for all x ∈ ℝ". Transcribed exactly as printed.
- **Q55**: the option B page split (see above).
- Typos kept as printed: Q17 figure "Tropic level"; Q25 "Rault’s law"; Q54 "neglegible"; Q62 "iand"; Q68 "interfence".
- Q13 flag carries the MSQ all-or-nothing rule.
- Q28 note (not flagged): in pair Q the first structure is H2C=C⁺H–O–CH3 (the charge sits on a skeletal carbon vertex), and the second is ⁺CH2–CH2–O–CH3. Their hydrogen counts differ, so they are not resonance forms. This is consistent with key D.

## Images (33 files in `img/`, used by 21 questions)
- Figures, graphs and diagrams cropped from the native embedded images: 1 (cladogram), 5 (graph), 6 (pedigree), 9 (bar graph), 13 (O2 saturation curves), 15 (ABC-model diagrams, 2 images, colour essential: sepal green / petal orange), 16 (replica plating), 17 (pyramids), 43 (parabolae sketch, upscaled 1.6×), 44 (triangle, upscaled 1.6×), 53 (planet/comet, colour), 55 (four process diagrams), 60 (wires), 63 (four f–t sketches), 64 (train, colour), 68 (wavevectors, colour).
- Chemical structure drawings: 27 (scheme + 4 option structures), 28 (four pairs), 29 (scheme + 4 option structures), 34 (Cannizzaro mechanism).
- Graph options: 21 (four IE₃ graphs).
- Everything else is HTML/LaTeX text.

## Verification
- `validate.py`: OK, with no errors or warnings. Section +marks sums are 50 each.
- `proof.js`: 68 rendered, no MathJax errors. I compared every proof PNG side by side with the native question and option images: wording, numbers, signs, subscripts, options and order, keys and marks all match. Q13's crop was re-done to include the full frame.

## Not verified
- Keys I did not solve independently (mostly the conceptual Biology and Chemistry statements, and Q61) rest on the sheet's ticks alone.
- The candidate-facing option order is unknown because options were shuffled; the master-sheet order is used.
