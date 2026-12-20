# Manifest: rowe-1913, "Cusp and Undulation Invariants of Rational Curves"

Printed pages 199–210, PDF pages 201–212.  Entry before: dodd-1913 (ends on PDF 200).
Entry after: none (last article of the volume; PDF 213 on are the issue wrappers).

## 1. Front matter

- Title (bold capitals), PDF 201: "Cusp and Undulation Invariants of Rational Curves.", with a
  footnote * "Presented to the American Mathematical Society, February 24, 1912."  PreTeXt allows
  no `fn` in a `title`: the footnote is hung on the first words of the Introduction.
- Author: "By J. E. Rowe." → `<author>J. E. Rowe</author>`.
- Closing lines, PDF 212: "Haverford College, / February, 1912." (small capitals for the
  institution) → a closing `p`.
- No abstract, keywords, date line other than the closing one.

## 2. Divisions (all unnumbered bold headings in the original)

| Printed heading | PDF | xml:id |
| --- | --- | --- |
| Introduction. | 201 | rowe-1913-section-introduction |
| The Undulation Invariants. | 201 | rowe-1913-section-undulation-invariants |
| The Special Case of the R₂⁵. | 204 | rowe-1913-section-special-case-quintic |
| The Undulation Invariant of the R₂⁶. | 208 | rowe-1913-section-undulation-sextic |
| The Cusp Invariant of R₂ⁿ. | 209 | rowe-1913-section-cusp-invariant |
| Higher Dimensions. | 212 | rowe-1913-section-higher-dimensions |

PreTeXt numbers these sections; the original does not number them.

## 3. Numbered items

Equations only, numbered at the left margin (1)–(45) with primes (12′), (13′).  Numbers
(9), (10) are names given in the text to cubics that are never displayed; (23) and (30)–(33)
do not occur at all.  So PreTeXt's own numbering (`number="yes"`, as in baker-1913) is used,
with the printed number in a comment before each display.

| Printed | PDF | xml:id |
| --- | --- | --- |
| (1) | 201 | rowe-1913-equation-parametric |
| (2) | 201 | rowe-1913-equation-symbolic |
| (3) | 202 | rowe-1913-equation-line |
| (4) | 202 | rowe-1913-equation-binary-nic |
| (5) | 202 | rowe-1913-equation-fourfold-matrix |
| (6) | 202 | rowe-1913-equation-quartic-parametric |
| (7) | 202 | rowe-1913-equation-quartic-symbolic |
| (8) | 202 | rowe-1913-equation-quartic-matrix |
| (9), (10) | 202 | not displayed: names only, kept as printed text |
| (11) | 203 | rowe-1913-equation-symbolic-product |
| (12) | 203 | rowe-1913-equation-cubic-nine |
| (13) | 203 | rowe-1913-equation-cubic-ten |
| (12′) | 203 | rowe-1913-equation-cubic-nine-reduced |
| (13′) | 203 | rowe-1913-equation-cubic-ten-reduced |
| (14) | 203 | rowe-1913-equation-cubic-third |
| (15) | 203 | rowe-1913-equation-cubic-fourth |
| (16) | 204 | rowe-1913-equation-quartic-undulation |
| (17) | 204 | rowe-1913-equation-quintic-parametric |
| (18) | 204 | rowe-1913-equation-quintic-symbolic |
| (19) | 204 | rowe-1913-equation-quintic-matrix |
| (20) | 204 | rowe-1913-equation-abbreviations |
| (21) | 204 | rowe-1913-equation-four-sextics |
| (22) | 205 | rowe-1913-equation-quintic-undulation |
| (24) | 206 | rowe-1913-equation-apolar-quintics |
| (25) | 206 | rowe-1913-equation-apolar-matrix |
| (26) | 206 | rowe-1913-equation-coefficient-matrix |
| (27) | 207 | rowe-1913-equation-substitutions |
| (28) | 207 | rowe-1913-equation-covariant-line |
| (29) | 208 | rowe-1913-equation-flex-nineic |
| (34) | 208 | rowe-1913-equation-sextic-flex |
| (35) | 208 | rowe-1913-equation-second-nineic |
| (36) | 209 | rowe-1913-equation-member |
| (37) | 209 | rowe-1913-equation-apolarity |
| (38) | 210 | rowe-1913-equation-ratios |
| (39) | 210 | rowe-1913-equation-reduced-parametric |
| (40) | 210 | rowe-1913-equation-new-triangle |
| (41) | 210 | rowe-1913-equation-cusp-form |
| (42) | 210 | rowe-1913-equation-involution |
| (43) | 211 | rowe-1913-equation-involution-matrix |
| (44) | 211 | rowe-1913-equation-sextic-involution |
| (45) | 212 | rowe-1913-equation-sextic-matrix |

Displays per page: 201: 2; 202: 6; 203: 7; 204: 6; 205: 1; 206: 3; 207: 2; 208: 3; 209: 2;
210: 5; 211: 2; 212: 1.  Total 40.

Unnumbered block: the italic statement on PDF 210 ("Hence, the condition for the R₂ⁿ to have a
cusp is …") → `theorem` (standing rule), xml:id rowe-1913-theorem-cusp-condition.

## 4. Numbering scheme

Book-wide publication file (`equations level="1"`): PreTeXt prints chapter.n.  Not changed.

## 5. Macros and notation

- |abc|: three-rowed determinant → `\lvert abc\rvert` (conventions).
- Double bars around the matrices (25), (26) → `Vmatrix`.
- R_d^n: rational curve of order n in d dimensions → `R_d^n`.
- φ curly → `\varphi`; one straight ϕ at the start of the fourth sextic of (21) → `\phi`.
- ν (pointed) in (20)–(22), (27), (28) → `\nu`.
- No new macros.

## 6. Bibliography

None; references are in footnotes (Meyer, Stahl, Grace & Young, Brill, Salmon, Transactions).

## 7. Figures and tables

None.

## 8. Render risks

- The 8×8 determinant (22) is set in the original with each row on two staggered lines; it is
  transcribed as one 8-column `vmatrix`, which may be wide in the PDF.
- (12), (13): rows of 3×3 determinants inside brackets; wide.

## 9. Unreadable

Nothing.

## 10. What looks wrong in the original (kept as printed; each confirmed on a zoom)

- PDF 201 (1): denominator printed "1 − 2" (for 1·2).
- PDF 203 (14): last term "bde" without determinant bars.
- PDF 204 (17): last term "t_i" (for f_i).
- PDF 204 (21): the fourth sextic begins with ϕ (straight form), not φ.
- PDF 205 (22): the last entry of row 4 is printed "0′".
- PDF 207: "complimentary determinants"; "the R₅²" (for R₂⁵); a speck after "not" in "not. always"
  (not transcribed).
- PDF 207 footnote: "10cdx" without bars.
- PDF 208 (35): "3[abf + |acd|]" and "3[ceg + |def|]" with abf, ceg unbarred.
- PDF 208 footnote: "equation (34) on page 151"; PDF 210 footnote: "on page 8" (neither matches
  this volume).
- PDF 209: "symmetricaly"; PDF 211: "maner".
- Equation numbers (23), (30)–(33) are skipped.

## 11. Judgments

- Title footnote moved to the first words of the Introduction.
- Equation numbers by PreTeXt; refs to (9), (10) are plain text.
- The italic sentence on PDF 210 is a `theorem`; the italic phrases on PDF 206, 207 are `em`.

## 12. Advice for the authors

Not applicable (1913).
