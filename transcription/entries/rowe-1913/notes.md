# Notes: rowe-1913, "Cusp and Undulation Invariants of Rational Curves" (J. E. Rowe)

Printed pages 199–210, PDF 201–212.  The entry begins at its title on PDF 201 and ends with
the closing "Haverford College, February, 1912." on PDF 212.  It is the last article of the
volume.

## What was done

- Pass 1: read all twelve page images with the OCR text beside them; manifest in
  `manifest.md` (divisions, the 40 displays with identifiers, misprints, judgments).
- Pass 2: wrote `source/entries/rowe-1913.ptx`.  Prose is from the OCR, checked against the
  page image (zooms of every paragraph that has mathematics or italics in it; the rest read at
  page resolution).  Every display and every inline determinant was read on a zoom at 263–300
  dpi, and each doubtful glyph again at 600 dpi (zooms in `zoom/`).
- Pass 3: `./scan validate` reports clean, and every reference has its target.  No HTML or PDF
  was built (that is the worker's and reviewer's job).
- No macros added to `main.ptx`; no figures.

Display count, page by page (scan = file): 201: 2, 202: 6, 203: 7, 204: 6, 205: 1, 206: 3,
207: 2, 208: 3, 209: 2, 210: 5, 211: 2, 212: 1; 40 in all, every one a numbered `md`.

## Equation numbering (reviewer, please check)

The original numbers its displays (1)–(45) at the left margin, with (12′) and (13′).  The
numbers cannot be kept: (9) and (10) are names the text gives (PDF 202) to two cubics that are
never displayed, and (23) and (30)–(33) do not occur at all.  As in baker-1913, each display is
`number="yes"` and PreTeXt numbers it (chapter.n); the printed number is in an
`<!-- Original: (n) -->` comment before each display, and every printed reference to a
displayed equation is a plain `xref`.  The references to (9) and (10) (PDF 202, 203) stay as
printed text, since they have no display to point to.  So the built text will print "(9)" and
"(10)" beside PreTeXt's own numbers for the rest: a reviewer may prefer another treatment.

## Renumbered divisions

The original's six bold headings are unnumbered; PreTeXt numbers them as sections.  No text
refers to any of them by number ("the previous section of this paper", PDF 209, is plain words).

| Printed heading | PreTeXt number | xml:id |
| --- | --- | --- |
| Introduction. | 1 | rowe-1913-section-introduction |
| The Undulation Invariants. | 2 | rowe-1913-section-undulation-invariants |
| The Special Case of the R₂⁵. | 3 | rowe-1913-section-special-case-quintic |
| The Undulation Invariant of the R₂⁶. | 4 | rowe-1913-section-undulation-sextic |
| The Cusp Invariant of R₂ⁿ. | 5 | rowe-1913-section-cusp-invariant |
| Higher Dimensions. | 6 | rowe-1913-section-higher-dimensions |

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 201, (1): the denominator of the binomial coefficient is printed "1 − 2" (for 1·2); the
  minus sign is as long as the one in the numerator (zoom `p201den`).
- PDF 203, (14): the last term is "bde" without determinant bars (`p203bde`).
- PDF 204, (17): the last term is printed t_i, not f_i: no descender (`p204fi2`).
- PDF 204, (21): the fourth sextic begins with a straight ϕ, a different glyph from the curly
  φ used everywhere else (`p204phi`); written `\phi` (everywhere else `\varphi`, as the
  conventions say).  By the symmetry of the system one would expect λ′ there.
- PDF 205, (22): the last entry of the fourth row is printed "0′" (`p205zero`).
- PDF 207: "complimentary determinants" (for complementary); "the R₅²" with the indices
  exchanged (`p207r2`); a speck after "not" in "not. always", taken for a blemish and not
  transcribed.
- PDF 207, footnote: "10cdx" without bars, beside |afx| and 5|bex| (`p207fn2`).
- PDF 208, (35): "3[abf + |acd|]t⁸" and "3[ceg + |def|]t", with abf and ceg unbarred (`p208abf`,
  `p208ceg2`).  Many other bars in (34)–(35) are faint but present.
- PDF 208, footnote: "equation (34) on page 151"; PDF 210, footnote: "on page 8".  Neither
  fits this volume (page 151 is in Osgood's article; this article's sufficiency argument is on
  page 203).  Kept as plain text with an `XREF` comment; the survey also says to keep them.
- PDF 209: "symmetricaly"; PDF 211: "maner".

## Judgments for the reviewer

- PDF 201: the title's footnote * ("Presented to the American Mathematical Society …") is hung
  on the first words of the Introduction ("It would be useful"), since PreTeXt allows no `fn` in
  a title.
- PDF 205, (22): the original sets each row of the 8×8 determinant on two staggered lines
  (columns 1–4, then 5–8).  It is written as one 8-column `vmatrix` with one row per line,
  which keeps the entries and their positions; it is wide and should be looked at in the PDF
  build for an overfull box.  (12) and (13) (PDF 203) are also wide.
- PDF 210: the italic sentence "Hence, the condition for the R₂ⁿ to have a cusp is the condition
  for there to be a set of its fundamental involution which contains an (n − 1)-fold factor."
  is a `theorem` (standing rule; PreTeXt adds a heading the original lacks).  The italic
  phrases on PDF 206 ("in terms of the coefficients of (17) can be obtained by an easy
  substitution") and PDF 207 ("in terms of the three-rowed determinants of", "it may be looked
  upon as a combinant of the three binary forms", "written without binomial coefficients")
  are parts of sentences and are `em`, with the equation references left outside the `em`.
- PDF 210, (42) and PDF 211, (43): the rows of dots are written as `\cdot` entries (three rows
  in (42), four in (43), as printed); the original spaces nine dots across (43).
- PDF 210, (42): "(n − 2) equations." is set beside the column as `\text{}` in the same display.
- (18), (20), (21), (24), (27), (28), (39)–(41): several lines under one number, written as a
  numbered `md` holding `aligned` (or `array` for the tables (20) and (27)), per the
  conventions.
- (40), (41): the right-hand sides are aligned as printed with `\phantom`.
- PDF 205: in this passage the text writes "the Rⁿ" without the subscript 2; kept.
- PDF 209: "invariantsof" in the OCR is a tight space on the page; written "invariants of".
- "In as much" (PDF 202) is two words on the page; kept.
- Greek ν (pointed) in (20)–(22), (27), (28): settled by shape, against the conventions.
- Journal and book titles in the footnotes (Mathematische Annalen, Algebra of Invariants,
  Transactions of the American Mathematical Society, Higher Algebra, Apolarität und rationale
  Curven) are `pubtitle`, though printed roman; "loc. cit." is printed roman and kept plain.
- Closing lines "Haverford College, / February, 1912." (institution in small capitals) are one
  plain paragraph at the end of the last section.

## Conventions to add

- Matrices printed between double bars (Rowe (25), (26), PDF 206): `\begin{Vmatrix} … \end{Vmatrix}`.
- A determinant whose rows the printer broke over two staggered lines: one row per line.
- The closing place-and-date lines of an article: one plain paragraph at the end of its last
  division, words in ordinary case.
- A footnote on an article's title: hung on the first words of the first division.
- Equation numbers that skip or are given to undisplayed formulas: PreTeXt numbering, printed
  number in the comment, references to undisplayed numbers as plain text.

## Unreadable

Nothing.
