# Notes: veblen-1912

Oswald Veblen, "An Application of Modular Equations in Analysis Situs", printed pp. 86-94
(PDF 88-96).  The entry fills PDF 88 from the heading down and ends at the top of PDF 96
(the rest of that page is blank; Miller begins on PDF 97).

## What was done

- Pass 1: every page image viewed once, OCR text read beside it; manifest written
  (`manifest.md`).
- Pass 2: prose from the OCR checked against the page images; every formula read from the
  image, dense ones zoomed (300-1200 dpi; zooms in `zoom/`).  Fig. 1 cropped as
  `assets/veblen-1912-figure-1` (PDF 89, points 198, 270, 140 × 115; edges checked).
- Pass 3: `./scan validate` is clean, and every reference has its target.

Structure: `<author>Oswald Veblen</author>`; the twelve numbered articles are untitled
`section`s (`<title/>`), ids `veblen-1912-section-1` … `-12`; six numbered equations
(1)-(6); one figure; five footnotes.  Displays per PDF page: 89: 2, 90: 1, 91: 4, 94: 2,
95: 3 (12 in all, 6 numbered); the file has the same.

## Renumbered divisions

PreTeXt prefixes the chapter number: printed articles "1." … "12." print as N.1 … N.12, and
equations (1)-(6) as (N.1)-(N.6) (book-wide numbering).  The printed references "§3", "§6",
"§7", "§11" are `xref`s with `text="custom"` keeping the printed words; references to
"(1)"… "(6)" are plain `xref`s to the equations (as in the Baker entry).

| Printed | PreTeXt | xml:id |
| --- | --- | --- |
| article 1 … 12 | section N.1 … N.12 | veblen-1912-section-1 … veblen-1912-section-12 |

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 89, art. 3: "0 × 1 = 1" (should be 0).  Confirmed at 800 dpi (`zoom/p89-times.png`).
- PDF 95, art. 12: "have only three turns each" (presumably "terms").  Confirmed at 540 dpi
  (`zoom/p95-turns.png`).
- PDF 90, art. 3: the sum tuple ends "x_{α₁} + x_{α₂}′"; the second sub-subscript looks
  like 2 (it differs clearly from the 1 beside it), though α₁ is expected.  Kept as α₂;
  the reviewer should look at `zoom/p90-sol4.png`.
- PDF 92, art. 9: "(ky₁, ky₂, ··· ky_{α₂})" lacks the comma before the last term.
- PDF 92, art. 9: "If the variables y₁ range" (y₁, not y_i, at 1000 dpi, `zoom/p92-yi2.png`).
- PDF 93, "at least one odd cycles"; PDF 91, "The fourth set of equations correspond";
  PDF 95, "the marks i, and i²" (stray comma); "matrixes" (PDF 89); "non intersecting"
  (PDF 91); "Matrix A" with capital M (PDF 91); "the (α₂ − 2) spaces" without hyphen
  (PDF 92, 93).  All as printed.
- PDF 93: "any odd chain C_n" (elsewhere "cycle"), as printed.

## Judgments for the reviewer

1. **Italic statements** (PDF 89, 90 twice, 92 twice, 93, 94 twice): sentences or clauses
   set in italic inside running paragraphs, often after a roman "Hence".  They are `<em>`,
   not `theorem` blocks: they are not set apart as statements, and several begin mid-sentence
   ("Hence *the number of …*").  The strongest candidate for a theorem block is the italic
   pair on PDF 94 ("The map can be colored in four colors if and only if …"); if the
   reviewer wants the standing rule applied to it, it would become a `theorem` between two
   paragraphs.  Equation references and "(3)" in those passages are set roman in the print,
   so the `xref`s stand outside the `em`.
2. **Footnote on the title** (PDF 88, "Read before the American Mathematical Society …")
   hangs on the first words of article 1, "By a map", since PreTeXt allows no footnote in a
   title.
3. **Damaged subscripts** in (1) on PDF 89: "x_a + x_b + x_c" — the first subscript is broken
   in the print (`zoom/p89-eq1b.png`); read as a by comparison with (6) on PDF 94, which
   prints the same expression cleanly.
4. **PDF 90, art. 3**: "(x₁, x₂, ···, x_α)" and "(x₁′, …, x_α′)" print α with no visible
   sub-subscript (at 464 dpi); kept as x_α.
5. **PDF 90 exponent** "2^{α₂−1}": the sub-subscript is tiny; read as 2 (as in the
   surrounding "α₂ − 1").
6. **PDF 94**: "y_i + y_j" — the dot of the first i is lost; read as i (the sentence names
   y_i and y_j just above).
7. Letters: v in (2) and in art. 12 is italic v (rounded bottom), not ν; α in α₀, α₁, α₂
   throughout is α (closed loop, no stem); e on PDF 95 ("an edge, e,") looks slightly heavy,
   taken as italic e.  ≠ in (5) is `\neq` (conventions).
8. Fig. 1 has only the label "Fig. 1." as its caption; the `figure` has an empty `caption`.
   The reference "(cf. Fig. 1)" is an `xref` with custom text.
9. The quoted "1" and "0" in art. 2 are `<q>1</q>`, `<q>0</q>`; "Analysis Situs" and "On the
   Reducibility of Maps" in footnote † are `<q>`; journals and the Encyklopädie are
   `pubtitle`.
10. "(mod. 3)" in the last display of PDF 95 is set as `\qquad (\text{mod. } 3)`, right of
    the formula as printed.

## Conventions to add

- Run-in numbered articles with no titles ("1.", "2." …): untitled `section`s with
  `<title/>` and ids `<entry>-section-N`.
- "(mod. 3)" printed after a display: `\qquad (\text{mod. } 3)`, keeping the period.

## Unreadable

Nothing.
