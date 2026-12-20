# Notes: veblen-1913, "Manifolds of N Dimensions" (O. Veblen and J. W. Alexander, II)

Printed pp. 163–178, PDF 165–180.  Transcribed in `source/entries/veblen-1913.ptx`.

## What was done

- Pass 1: read all 16 page images beside the OCR (`./scan pagetext 165 180`); manifest in
  `manifest.md`.
- Pass 2: prose from the OCR, checked line by line against zooms of the page images;
  every formula, subscript and superscript read from zooms (300–600 dpi where dense).
  Page comments `<!-- page N (PDF M) -->` at each printed page start.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Counts checked against the scan: 19 footnotes (PDF 165: 5, 166: 1, 168: 2, 169: 2,
  170: 2, 173: 1, 176: 3, 177: 1, 178: 1, 179: 1); 44 displays (per page: 165: 4,
  166: 4, 167: 1, 168: 1, 170: 1, 171: 4, 172: 4, 174: 2, 175: 6, 176: 6, 177: 5,
  178: 2, 180: 4), and the file has the same counts.
- Figure: one unlabelled diagram (PDF 168), cropped as `assets/veblen-1913-figure-1.pdf/.svg`
  (`./scan crop 168 258 188 210 204 1`), with an empty caption (the print has none) and a
  description.  Not redrawn.
- No macros added to `main.ptx`.

## Structure (judgments to check)

- The article has nine unnumbered centred headings and nineteen articles numbered 1.–19.
  continuously through them (cited "§ 4", "§§ 17, 18").  The headings are `section`s,
  and each article is a `paragraphs` titled with its printed number, so the printed
  article numbers survive exactly and every "§ N" is an `xref` (text="custom") to
  `veblen-1913-art-N`.  PreTeXt prints numbers for the sections that the print does not
  have; this is the one numbering difference.
- Equations: the first occurrences of (1)–(9) are numbered `md`s in print order, so
  PreTeXt's sequence matches the printed tags (as a chapter-prefixed number, by the
  book's publication file).  Displays tagged with labels PreTeXt cannot number,
  "(X_{i−1, i})" (PDF 170) and "(A_{i−1, i})" (PDF 174), and the repeated tags "(5)"
  (PDF 172), "(2)", "(3)", "(6)", "(7)" (PDF 176), have their printed label written at
  the start of an unnumbered display, so the reader still sees it.  References to the
  repeated equations go to their first occurrence.
- The systems (6) (PDF 172) and (7) (PDF 175) are one numbered `md` each, holding
  `aligned`; the two rows of dots are written as rows of `\cdot`.  In (7) the closing
  pair of lines with "or" at the left and a right brace is a nested `aligned` inside
  `\left. … \right\}.` preceded by `\text{or}`.
- The cell table of § 4 (PDF 167) is a display `array`, with rows of dots as `\cdot`.
- The two incidence matrices of § 6 (PDF 168) are one display with two `mrow`s, each an
  `array` with row and column labels; the print sets them at the left with the diagram at
  the right.
- The footnote of the title ("Read before American Mathematical Society…") is hung on the
  first words of § 1, "A complete classification" (PreTeXt allows no footnote in a title).
- The † footnote whose mark ends the display (X_{i−1, i}) (PDF 170) follows the `md`
  directly (a footnote cannot go inside mathematics).
- The italic statement on PDF 179, "We thus have the theorem that *every complex may be
  subdivided …*", runs inside a sentence with no heading or separate setting; it is kept
  as `em` in the paragraph rather than made a `theorem` block.
- Condition lists: "(1) … (2) …" of § 4 is `ol marker="(1)"`; "1. That … 2. That … 3. That"
  of § 9 is `ol marker="1."`.
- Two authors are two `author` elements; the chapter has a `shorttitle` (plain "N") because
  the title holds `<m>N</m>`, as validation asks.
- The closing "Princeton, 1913." (place in small capitals) is one paragraph, per the
  conventions.
- Journal titles in the footnotes (printed roman) are `pubtitle`, as the standing rules
  ask; *Annals* (printed italic) likewise.  In the Encyklopädie reference the italic
  section letters "*A*, *B*" are `em`.

## References to other entries

- "pp. 86–94 of this volume" (PDF 166 footnote, PDF 170 footnote †): `xref` to
  `veblen-1912` with the printed words.
- "On page 87 of this volume of the Annals" (PDF 168): printed words, with
  `<!-- XREF: page 87 (PDF 89), veblen-1912, the matrices of the tetrahedron -->`.

## Renumbered divisions

None renumbered in the sense of the conventions: the printed article numbers 1–19 are
kept exactly as `paragraphs` titles.  The nine headed sections (unnumbered in print) are
numbered by PreTeXt 1–9:

| printed heading | PreTeXt section | xml:id |
|---|---|---|
| Introduction | 1 | veblen-1913-section-introduction |
| The Cell and the Complex | 2 | veblen-1913-section-cell-complex |
| Description of a Complex By Means of Matrices | 3 | veblen-1913-section-matrices |
| Manifolds | 4 | veblen-1913-section-manifolds |
| The Generalized Euler Formula and the Constants R | 5 | veblen-1913-section-euler-formula |
| The Notion of Sense | 6 | veblen-1913-section-sense |
| Relation between the Numbers R and P | 7 | veblen-1913-section-relation-r-p |
| Regular Subdivision | 8 | veblen-1913-section-regular-subdivision |
| Dual Complexes | 9 | veblen-1913-section-dual-complexes |

Article § N is `veblen-1913-art-N` (N = 1…19); equations (1)–(9) are `veblen-1913-eq-N`.

## Unreadable

- PDF 169, § 9, "x_l^{n−?}'s" (line 14 of the page): the figure after the minus sign in the
  superscript is broken in the print (only a dot shows at 600 dpi).  Transcribed as
  `x_l^{n-}` with an UNREADABLE comment; the sequence x^n, x^{n−1}, … suggests 2.

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 165, § 1: "althought" (for "although").
- PDF 165, § 1: "on account of to their close resemblance" (extra "to").
- PDF 166: a footnote mark * after "the duality theorem." at the top of the page, but the
  page has only one footnote *, which belongs to the mark after "modulo 2." in § 2.  The
  stray mark is not reproduced (it could not be a footnote with no text); a comment marks
  the place.  Reviewer: decide whether it should be shown otherwise.
- PDF 166, § 2: "the generality and simplicity of the relations (3) and (4)": the relations
  just stated are (4) and (5).  Kept, with xrefs to (3) and (4) as printed.
- PDF 172, system (6): the line for α_{n−2} reads "ρ_{n−2, n−3}" on the right (the
  pattern gives ρ_{n−2, n−1}).
- PDF 172: "which is the same as (5), § 1": (5) is in § 2.  Kept; xrefs to eq. (5) and to § 1.
- PDF 173, § 13: "The sensed arc x_i^1 will be denoted by the symbol ± a_i^1": the letter is
  clearly an italic a (600-dpi zoom), not x.
- PDF 178, § 17 and § 18: "the subdivision of C_n" and "the same vertices of C_n" are printed
  without the bar, where the surrounding text has C̄_n.  Zoomed: no bar in either.
- PDF 169 footnote †: "Heegard" (usually Heegaard), as printed.

## Readings for the reviewer to check

- PDF 167, § 4 table, last column: the subscripts of x^0_{α_0}, …, x^n_{α_n} are tiny; read as
  α (consistent with the α_i in the first column and in § 11, PDF 170, x^i_{α_i}), but at
  600 dpi the glyph could also be an italic a.
- PDF 167, § 4 condition (1) "cells x_k^j" and PDF 170, § 11 "the symbols x_i^j": the
  superscript is j (zoomed).
- PDF 169, § 9: superscripts n−1, n−2, n−3 and subscripts i, j, k, l as zoomed.
- PDF 171: the punctuation after "σ_{i−1, i} = ρ_{i, i+1} + (R_i − 1)" is a comma.
- PDF 177: the display "R_i − P_i = …" at the top of the page and (9) are separated by
  "or", as printed.
- PDF 180: primes on α′, ρ′ in the chain display are printed above the subscripts
  (staggered); written α'_{n-i}, ρ'_{…}.
- Damaged type read as the word: PDF 169 heading "Manifo!ds" (OCR) is "Manifolds";
  PDF 178 "subdivide the 3-cells" (broken "the"); PDF 180 "(n − i)-c ll" is "cell".
- Small-capital and spacing typography (e.g. "(− 1)^i" with a space after the minus) is not
  reproduced.

## Conventions to add

- An article whose numbered articles (1., 2., …) run continuously under unnumbered
  centred headings: headings as `section`s, articles as `paragraphs` titled with the
  printed number, cited by `xref text="custom"` with the printed "§ N".
- Display labels that are not plain numbers, and tags printed a second time for an
  equation already numbered: the printed label written at the start of an unnumbered
  `md` (`(X_{i-1, i}) \qquad\qquad …`), references going to the first occurrence.
- C̄ (a capital with a bar) as `\bar{C}`.
