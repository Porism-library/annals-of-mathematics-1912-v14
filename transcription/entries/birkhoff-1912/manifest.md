# Manifest: birkhoff-1912

A Determinant Formula for the Number of Ways of Coloring a Map, by George D. Birkhoff.
Printed pages 42–46, PDF pages 44–48.  The article begins at the top of PDF 44 (its own
title) and ends on PDF 48 with the place-and-date line; Lefschetz begins on PDF 49.

## 1. Front matter

- Title (PDF 44), in capitals: "A DETERMINANT FORMULA FOR THE NUMBER OF WAYS OF COLORING A MAP."
  Written in title case, as `survey.yml` and the placeholder have it, with no final period.
- Author: "By George D. Birkhoff." (small capitals) → `<author>George D. Birkhoff</author>`.
- No abstract, no footnotes, no date in the head.  Closing lines (PDF 48):
  "Princeton University, / May 4, 1912." → one closing paragraph (conventions).

## 2. Divisions

None.  The article is continuous prose with displays; no sections or numbered articles.

## 3. Numbered items

None numbered in the original.  No equation numbers.

| Item | Page | Class | Identifier |
| --- | --- | --- | --- |
| Italic statement "The number of ways of coloring the given map M in λ colors … is given by a polynomial P(λ) of degree n …" (unheaded, introduced by "The following fact will first be proved:") | 42 (PDF 44) | `theorem` (standing rule: unheaded theorem-like statement) | `birkhoff-1912-theorem-polynomial` |

## 4. Numbering

Nothing to mimic.  The theorem receives a PreTeXt number the original does not print.

## 5. Macros and notation

No new macros.  λ `\lambda`, μ `\mu`, σ `\sigma`, ρ `\rho`, κ `\kappa`, lunate ε `\epsilon`
(conventions), α `\alpha`, β `\beta`.  `M^{(i)}`, `(i, k)`, `\neq` for the stroked = (PDF 45).
Determinant: `vmatrix`; substitution: `pmatrix`; row of dots: `\hdotsfor{4}`.

## 6. Bibliography

None.

## 7. Figures and tables

None.  The table of values of (i, k) on PDF 47 is a display of three lines.

## 8. Render risks

`\hdotsfor` in the determinant (amsmath; MathJax supports it).

## 9. Unreadable

Nothing.

## 10. What looks wrong in the original

- PDF 45, determinant: the last column is printed ε_{1n}, ε_{2n}, ε_{μn}, though the
  determinant is of order μ (the text, PDF 46, says so).  Kept.

## 11. Judgments

See notes.md (subscript i of m_i faint; α versus a in M^{(α_1)}; speck over "represents";
theorem markup; italic sentence on PDF 46 kept as `em`).

## 12. Advice for the authors

None (public-domain article of 1912).
