# Notes: bocher-1912

Bôcher, "A Simple Proof of a Fundamental Theorem in the Theory of Integral Equations",
printed pp. 84–85, PDF 86–87. The article fills both pages: it begins at the top of PDF 86
and ends on PDF 87 with nothing after it.

## What was done

- Pass 1: both page images read with the OCR text beside them; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against zooms of every paragraph; all mathematics read
  from zooms (263–1200 dpi). Written to `source/entries/bocher-1912.ptx`.
- Pass 3: `./scan validate`: clean, every reference has its target.

Displays: PDF 86 has 4 (interval *I*, Gramian element, (1), (2)); PDF 87 has 3 (two
unnumbered inequalities, (3)). The file has the same 4 + 3. Footnotes: 4 (*, †, ‡ on
PDF 86; * on PDF 87), all present. Equations (1)–(3) are `md number="yes"` (ids
`bocher-1912-eq-1` … `-3`), and the six references to them are `xref`s.

## Judgments for the reviewer

1. **Subscript of G<sub>Φ</sub>** (PDF 86, three times; PDF 87 once). The glyph is upright,
   an oval crossed by a vertical stroke that rises above and drops below it (zoom at
   1200 dpi, `zoom/p86-gphi.png`). The article's φ is the curly italic φ (`\varphi`), and an
   upright straight-stroke letter in this face is the capital, so it is written `G_{\Phi}`.
   It could instead be a straight lowercase ϕ (`\phi`); please confirm.
2. **≦ and ≧ with the double bar above the angle** (PDF 86 interval; PDF 87 two
   inequalities and (3)). The scan prints an angle with two bars *over* it rather than
   under it. Same meaning, so written `\leqq`/`\geqq`, as the conventions say for the
   double-bar forms (and as the survey anticipated for Bôcher).
3. **Interval label *I*** (PDF 86). Printed at the left margin of the display
   "a ≦ x ≦ b", naming the interval (cited later as "points of *I*"). Kept inside the
   display as `I \qquad\qquad a \leqq x \leqq b`, since PreTeXt has no label for an
   unnumbered display; a `\tag{I}` was avoided as untested in the builds.
4. **Title footnote** (PDF 86, "* Presented to the American Mathematical Society …"):
   PreTeXt allows no footnote in a title, so it hangs on the first word, "Let".
5. **Theorem** (PDF 87): the italic statement without heading is a `theorem`
   (`bocher-1912-theorem`), per the standing rule; PreTeXt adds a heading. Its footnote
   marker stays on "the theorem*" in the paragraph before.
6. **Dateline** (PDF 87), printed on two lines, "Buntenbock im Harz," (small capitals) /
   "July, 1910.": one closing paragraph, in ordinary case.
7. **Byline** "By Maxime Bôcher." becomes `<author>Maxime Bôcher</author>`, as in baker-1913.
8. Footnote titles (*Archiv der Mathematik und Physik*, *Einführung in die
   Determinantentheorie*, *Mathematische Annalen*) are `pubtitle`, though printed roman.

## Looks wrong in the original (kept as printed)

- PDF 86, the row bordering G<sub>Φ</sub>: "φ̄₁, ⋯, φₙ, 0", with the bar over φ₁ only; φₙ has
  no bar (zoom at 750 dpi, `zoom/p86-row2.png`). One would expect φ̄ₙ.
- PDF 87: "|K²|" with the square inside the bars, as printed.

## Unreadable

Nothing.

## Renumbered divisions

None (the article has no divisions).

## Conventions to add

- ≦/≧ printed with the double bar above the angle (Bôcher, PDF 86–87): `\leqq`/`\geqq`.
- A label printed at the left of an unnumbered display that names a set (Bôcher's *I*):
  kept inside the display before the formula, separated by `\qquad\qquad`.

## OCR errors corrected (not the printer's)

"BécHer" → Bôcher; "¢" → φ throughout; "Einfiihrung" → Einführung; "Sevitien" →
functions; "BunTensocK 1m Harz" → Buntenbock im Harz; "TOW" → row.

## After the AI review (20 December)

Claude and Codex each reviewed this entry. These are the fixes from their findings, each checked on the scan.

- PDF 86–87: the subscript of the bordered determinant is a small straight phi at subscript size (an upright stroke through a closed loop), not a capital Φ, and unlike the curly φ of φ₁, …, φₙ: now `G_{\phi}` (three places).
- PDF 87: the dateline's place is printed in small capitals; PreTeXt has no small-caps element for a paragraph, so it stays plain (the comment above it records the small capitals).

Not changed: the title's footnote stays on the first word (PreTeXt allows no footnote in a title); `|K|` follows the conventions file, which allows plain bars.
