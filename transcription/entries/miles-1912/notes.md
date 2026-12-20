# Notes: miles-1912

E. J. Miles, "Determination of the Constants in Euler's Problem Concerning the Minimum
Area Between a Curve and its Evolute", printed pp. 14-26, PDF 16-28. The article starts at
the top of PDF 16 and ends on PDF 28, which it has to itself. No neighbour's text was
involved.

## What was done

- Pass 1: read every page image beside the OCR text (`./scan pagetext 16 28`). Wrote
  `manifest.md` (divisions, equations, statements, figures, tables, footnotes, ids).
- Pass 2: wrote `source/entries/miles-1912.ptx`. The prose comes from the OCR, checked
  sentence by sentence against the page images. Every formula, table entry and italic
  passage was read from zooms (in `zoom/`). Page comments mark each printed page.
- Figures: cropped all five with `./scan crop` (`assets/miles-1912-figure-1` … `-5`). Each
  crop was looked at, and Figs. 3 and 4 were cropped again so the β label and the right-hand
  arrowheads were not cut off. Not redrawn. Each has a `description`. The original captions
  are only "Fig. N.", so the `caption` is empty and PreTeXt supplies "Figure 2.N".
- Pass 3: `./scan validate` is clean, and every reference has its target. Displays counted
  page by page against the scan: 2, 3, 4, 3, 0, 6, 5, 3, 4, 4, 1, 1, 1 on PDF 16-28
  (37 in all). The file has the same number.
- No macros added to `main.ptx`.

## Structure and numbering

- The untitled opening (PDF 16-17, with Fig. 1) is the chapter's `introduction`. The text of
  § 2 before Case I is that section's `introduction`.
- The title's footnote "*" ("Reported to the Chicago section …") is hung on the first words,
  "The evolute problem", because PreTeXt allows no footnote in a title.
- The closing address "Sheffield Scientific School, Yale University." (small capitals,
  PDF 28) is a plain last paragraph of Case II. A chapter has no other place for it after
  its sections.
- Equations: the book's numbering counts within the chapter, so (1)-(15) print as
  (2.1)-(2.15). PreTeXt cannot print primed numbers, so (10′), (11′), (13′), (14′), (13″),
  (14″), (15″), (13‴), (14‴), (15‴) get the next sequential numbers (2.16)-(2.25). Each
  keeps its printed number in an `<!-- Original: -->` comment. Every reference to an
  equation is an `xref`, so text and display agree.
- The publication file has no `figures distinct="yes"`, so figures, tables and theorems
  share one counter (for example Fig. 1 is Figure 2.1, Table A follows as 2.x). That is the
  book's publication file, which this job may not change. A reviewer may want `distinct`.
- Tables A-D are `table`s titled "Table A" … "Table D", so the letter the text cites stays
  visible. The text's "table B", "the table C", "the tables D" are `xref`s with the printed
  words. On PDF 27 the C and D are italic in "the table C" and "the tables D", so they are
  set as `<m>C</m>` and `<m>D</m>`. In "table B" (PDF 24) the B is roman.

## Renumbered divisions

| Printed | PreTeXt | xml:id |
|---|---|---|
| § 1 | Section 2.1 | miles-1912-section-no-cusps |
| § 2 | Section 2.2 | miles-1912-section-n-cusps |
| Case I | subsection (unnumbered at the book's division depth; "Case I." kept in the title) | miles-1912-subsection-case-positive |
| Case II | subsection (likewise) | miles-1912-subsection-case-negative |

The references "§ 1", "§ 2", "§1" (PDF 17, 21) are `xref`s with the printed text.

## Judgments for the reviewer

1. **Unheaded italic statements as `theorem`** (standing rule). There are seven: PDF 20 (two),
   22, 23, 26, 28 (two). Four of them start mid-sentence after a roman lead-in: "Hence,"
   (PDF 22 and 23), "We therefore conclude that" (PDF 28), and "… that for a negative δ,"
   (PDF 28). The lead-in stays roman as the paragraph before the theorem, and the theorem
   begins with the lower-case italic words as printed. The PDF 26 statement ("Hence the
   following statements can be made: *If n = 1 …*") is done the same way. In the original,
   Fig. 5 falls in the middle of that statement; here the figure follows it. The italic
   question on PDF 16 ("*Is it possible to join …*") is a question, not a statement, and is
   `<em>`.
2. **A turned ≧ used for ≦** (PDF 19, 22, 25). In the inline inequalities
   "−π/2 ≦ u ≦ π/2 − δ" (PDF 19), "0 ≦ δ ≦ π", "α₁(0 < α₁ ≦ π/2)",
   "α₂(−π/2 ≦ α₂ ≦ π/2)" (PDF 22) and "−π/2 − δ ≦ u ≦ π/2" (PDF 25), the sign is printed
   with the double bar *above* a "<", like a ≧ turned upside down (600-dpi zoom
   `zoom/p19-ineq.png`). It is read as ≦ and written `\leqq`, the same as the ordinary ≦ the
   article prints elsewhere (PDF 16, 17, 21, 23, 24, 26). Please confirm.
3. **Region names.** "I" is printed italic in the prose (PDF 20, image *I*, region *I*, and
   the footnote), so it is `<m>I</m>`. "II" and "III" are printed roman in the text
   (PDF 24, 27, 28) and are plain text. Inside a theorem, PreTeXt will set the roman "III"
   of PDF 28 in italic.
4. **Equation (2) (PDF 17), (10) (PDF 21), (10′) (PDF 23), and the cycloid C (PDF 16)** are
   set as `\left\{ aligned \right.`. For C, the two "=" columns are aligned as printed.
5. **PDF 22 first display**: two lines, the second starting with "=", indented as printed.
6. **PDF 27, "(−π, 0),."** and **"(−π/2, −π/2),."**: a speck follows each comma. It is
   taken as dirt and dropped.
7. **Table signs.** In Table B the third column prints "− .969" etc. with a space for
   alignment. These are written `-.969`.

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 19, Table A, second row of δ: **.755**. Every other table has .785 (π/4) here.
  Zoomed at 600 dpi (`zoom/p19-755b.png`): the page prints .755.
- PDF 22, first display: **"sin u sin (u + δ)"** at the start. Equation (12) has
  "sin δ sin (u + δ)". Kept as printed.
- PDF 22, italic statement: **no period after "≦ π/2)"** before "Then from the relation".
- PDF 23: **"amd"** for "and", and **"preceeding"** (also noted in the survey).
- PDF 27: **"(−π/2; π/2)"** with a semicolon.
- PDF 27: "**the tables D**" (plural) for the single Table D.
- PDF 24, Table B: the heading of the third column is "β₁ = α₂", where Tables A, C and D
  have "α₂ = β₁". The second column runs 1.356, 1.329, 1.353 for δ = 1.228, 1.309, 1.396,
  which is not monotone. Both kept as printed.
- Table A values for δ = .755 (.472, .283) do not agree with formulas (7) and (8) at either
  .755 or .785, as far as a rough check goes. Kept as printed. This is not settled; it is
  only a pointer for the reviewer.

## Conventions to add

- The turned-≧ glyph used for ≦ (item 2 above) is written `\leqq`, the same as ≦.
- Primed equation numbers (10′) and so on get sequential PreTeXt numbers, with the printed
  number in the comment.
- Lettered tables ("Table A") keep the letter as the table's `title`.

## Unreadable

Nothing.
