# Notes: birkhoff-1912

A Determinant Formula for the Number of Ways of Coloring a Map, George D. Birkhoff.
Printed pages 42–46, PDF 44–48.  File: `source/entries/birkhoff-1912.ptx`.

## What was done

- Pass 1: read every page image with `./scan pagetext 44 48` beside it; manifest in
  `manifest.md`.  The article runs from its title at the top of PDF 44 to the
  place-and-date line on PDF 48; nothing of a neighbouring entry shares its pages.
- Pass 2: prose from the OCR, checked line by line against zooms; every formula read off
  zooms (300 dpi, 600 dpi for subscripts and the ≠ sign).  Page comments at each printed
  page (42–46).  No sections; no footnotes; no figures; no bibliography; no macros added.
- Pass 3: `./scan validate` clean; every reference has its target (the entry has none).
- Displays per printed page, scan / file: p. 42: 2/2; p. 43: 3/3; p. 44: 4/4;
  p. 45: 5/5; p. 46: 0/0.
- The second example's values were checked arithmetically: with the printed (i, k) the
  formula on PDF 47 gives exactly λ⁵ − 9λ⁴ + 29λ³ − 39λ² + 18λ, which is
  λ(λ − 1)(λ − 2)(λ − 3)².  This confirms the readings of the table (9, 22, 51, 14, 125,
  150, 1, 45, 176, 150).

## Judgments for the reviewer

1. **Theorem markup (PDF 44).**  The italic sentence "The number of ways of coloring the
   given map M in λ colors (λ = 1, 2, ···) is given by a polynomial P(λ) of degree n,
   where n is the number of regions of the map M." runs on in the paragraph after "The
   following fact will first be proved:".  Under the standing rule it is a `theorem`
   (`birkhoff-1912-theorem-polynomial`).  The paragraph is split around it, and PreTeXt
   prints a "Theorem" heading and number that the original does not have.
2. **Italic sentence kept as `em` (PDF 46).**  "It follows that the substitution
   degenerates into a single cyclic substitution at most, containing the element 1." is an
   italic step in the argument, not a stated proposition, so it is `<em>`, not a block.
   The final "1" is outside the `em`, as mathematics.
3. **α in M^{(α₁)}, …, M^{(αₖ)} (PDF 45, line 3 of the second paragraph).**  At 600 dpi the
   superscript letter is a round loop with no stem, unlike the italic a with a stem in
   M^{(a)} on PDF 47.  Written `\alpha_1`, `\alpha_k`.  Please confirm.
4. **Faint subscript i (PDF 44).**  In "m_i(i = 1, 2, ···, n)" the dot of the subscript is
   lost, so the OCR reads "m.".  The stroke is there at 600 dpi, and the display below
   prints m_i plainly.  Written `m_i`.  The same goes for σ_i on PDF 45 ("the numbers
   σ_i, σ_{i₁}, …").
5. **Speck over "represents" (PDF 45).**  "(i, n − i) represents" shows a mark over the
   second e that looks like an acute accent ("représents").  I took it for a speck in an
   English word and wrote "represents".
6. **Upper limit n − i (PDF 47).**  In the final formula the i of the upper limit n − i
   has lost its dot in the print.  The lower limit of the first sum, i = 1, is the same.
   Written `n-i`.
7. **Display of the (i, k) values (PDF 47).**  Three lines, each an `mrow`, aligned in
   left columns with `\amp … \amp\amp`, to keep the printed columns.
8. **Row of dots in the determinant (PDF 45).**  It is printed as seven dots across the
   row; written `\hdotsfor{4}`.
9. **"(i = 1, 2, ···, μ)" beside the two displays on PDF 45.**  It is set at the right,
   as part of each formula rather than an equation number, so it stays inside the `md`
   after `\qquad\qquad`.
10. **"n !" (PDF 46).**  Printed with a space before the exclamation mark: `n\,!`.
11. **Closing lines.**  "Princeton University, / May 4, 1912." form one paragraph, as the
    conventions require; the layout and the small capitals are recorded in a comment.
12. **Title.**  Printed in capitals with a final period; written in title case with no
    period, as in the placeholder and `survey.yml`.

## What looks wrong in the original (kept as printed)

- **PDF 45, determinant:** the last column is ε_{1n}, ε_{2n}, …, ε_{μn}.  The determinant
  has order μ (stated on PDF 46), so μ would be expected.  At 600 dpi the subscript is
  clearly an italic n.  Kept, with an `<!-- As printed: … -->` comment just before
  the display.

## Unreadable

Nothing.

## Renumbered divisions

None.

## Conventions to add

- A row of dots spanning a determinant: `\hdotsfor{N}` (PDF 45).  This assumes MathJax
  renders it in the HTML build, which the reviewer's build should confirm.
