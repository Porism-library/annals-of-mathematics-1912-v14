# Notes: reddick-1913

H. W. Reddick, "Systems of Plane Curves whose Intrinsic Equations are Analogous to the
Intrinsic Equation of an Isothermal System", printed pp. 179-185, PDF 181-187. Root element
`chapter`, id `reddick-1913`. The entry fills its pages from the heading on PDF 181 to the
closing line on PDF 187; no neighbour shares a page.

## What was done

- Pass 1: `manifest.md`. OCR text from `./scan pagetext 181 187`; each page image viewed
  once; every dense display read on a 256-300 dpi zoom (PDF 182 eq. (3) and α-δ; PDF 183
  V′-VIII′; PDF 184 (7), (8), F/E, ax, lower displays; PDF 185 (10)-(12) and the "(9)"
  line; PDF 186 (15), (18); PDF 187 (19) and the θ fraction).
- Pass 2: the whole entry in `source/entries/reddick-1913.ptx`, with page comments for
  printed pages 179-185.
- Pass 3: `./scan validate` is clean; every reference has its target.
- Counts: introduction + 5 sections; 19 numbered displays = printed (1)-(19); 2 unnumbered
  displays with roman labels ((I)-(XII); (I′)-(VIII′)); 14 other unnumbered displays;
  1 theorem; 5 footnotes; 1 `dl` of four items. Displays per page, scan vs file:
  181: 2/2, 182: 4/4, 183: 2/2, 184: 11/11, 185: 4/4, 186: 9/9, 187: 5/5.
- No macros added, no figures, no bibliography.

## What looks wrong in the original (kept as printed; confirmed on a zoom)

- PDF 185: "in equations (9)" ends with no period.

## Judgments for the reviewer

- Title: printed in capitals; given in title case as in `survey.yml`, final period dropped;
  section titles also without the final period. Author as chapter `<author>`.
- PDF 181: the footnote * on the title ("Presented at the meeting ...") is hung on the
  first words "If we take" (no `fn` allowed in a `title`).
- PDF 181: the four definitions T = dκ/ds = ..., N, T₁, N₁ (formula at the left, the
  explanation hanging indented) are a `dl` whose item titles are the formulas
  `T = \dfrac{d\kappa}{ds} =` and whose bodies are the words. They are not counted as
  displays.
- PDF 181 footnote †: the Kasner title is in `<q>` with the comma inside, as printed;
  "Bull. Am. Math. Soc." is a `pubtitle` (here and PDF 187); "Differentialgleichungen"
  (PDF 183) is a `pubtitle`. "Riccati" (OCR "Riceati") read on the image.
- Roman labels (I)-(XII) and (I′)-(VIII′) cannot be PreTeXt equation numbers. They are kept
  as text inside unnumbered displays (`\text{(I)}`, `(\text{I}')`), with alignment columns
  approximating the printed two-column layout of (I)-(XII). Each line (mrow) has an id
  (`reddick-1913-system-N`, `reddick-1913-system-N-prime`; for the two-column list the row
  of I also carries VII, II/VIII, ... so "VII" links to row 1, "VIII" to row 2, "IX" to
  row 3, etc.). Every printed reference to a system or equation by roman numeral (System
  I, equations V, VI, VII and VIII, III′, ...) is an `xref text="custom"` to that row; in
  prose a primed numeral is written with U+2032 (III′). Ranges "I–VIII", "IX–XII",
  "V–VIII" link to their first row. Not linked: the roman numerals in section titles.
- The printed equation numbers (1)-(19) become PreTeXt's numbers (shown with the chapter
  number). (3), (9), (14) are one numbered `md` holding `aligned`.
- PDF 184-185: φ is printed with a vertical stroke through a closed bowl (ϕ), not the open
  curly form of the conventions' entry: written `\phi`. Reviewer: confirm on PDF 184 (7).
- Radicals: √2 printed short without overline ("1/√2", "√2 sin λ", "√2c₁") → `\sqrt{2}`
  (the conventions' rule); radicals with an overline (√(cos 2λ), √(1 − 2 sin² λ),
  √(1 − ½ sin² φ), √(1 − k² sin² φ)) over the overlined extent.
- PDF 184: in (7) and (8) "cos² φdφ" kept tight (`\cos^2 \phi d\phi`); thin spaces added
  before dλ, dφ, dx where the print shows a space.
- PDF 184: the semicolon between F(k, φ) and E(k, φ) kept in the display.
- "const." in mathematics as `\text{const.}`; ∞¹, ∞², ∞³ as `\infty^1` etc.; "+ 90°" as
  `+ 90^\circ`.
- PDF 187: the italic statement without heading is a `theorem` (standing rule); PreTeXt
  adds the heading "Theorem".
- PDF 187: closing "Columbia University, / October, 1912." (two lines, small capitals) set
  as one plain paragraph at the end of the last section.
- Words broken at line ends rejoined: "particular", "respectively", "translations",
  "translation", "direction", "hyperosculated", "isogonals".
- The sentence "We have, then, ..." (PDF 185) begins a new page and a new paragraph; the
  parametric solution (9) is placed in it.

## Renumbered divisions

The section headings are unnumbered in print; PreTeXt numbers them. No printed number is
lost, and the text cites no section by number ("the last section", PDF 183, is left as
words).

| printed heading | PreTeXt | xml:id |
|---|---|---|
| (opening text) | introduction | — |
| The Equations of the Twelve Systems | section 1 | reddick-1913-section-twelve-systems |
| Systems of Type III ... | section 2 | reddick-1913-section-type-three |
| Systems of Types V and VI ... | section 3 | reddick-1913-section-types-five-six |
| Systems of Types VII and VIII ... | section 4 | reddick-1913-section-types-seven-eight |
| A Characteristic Geometric Property ... | section 5 | reddick-1913-section-characteristic-property |

## Conventions to add

- φ printed with a vertical stroke (ϕ) → `\phi` (alongside the existing open-φ → `\varphi`).
- Roman equation labels ((I), (I′)): text inside an unnumbered display, each line with an
  id, cited with `xref text="custom"`; a primed numeral in prose with U+2032.
- Closing institution and date: one plain paragraph at the end of the entry.

## References to other entries

None.
