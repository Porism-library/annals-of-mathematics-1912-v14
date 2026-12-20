# Notes: emch-1912

Arnold Emch, "Involutoric Circular Transformations as a Particular Case of the Steinerian
Transformation and their Invariant Nets of Cubics", printed pp. 57–71 (PDF 59–73).

## What was done

- Pass 1: I read every page image (PDF 59–73) beside `./scan pagetext`. The manifest is
  `manifest.md`. The entry starts at the head of PDF 59 and ends with "University of
  Illinois." on PDF 73. Gronwall starts on a fresh page (PDF 74), so no page is shared.
- Pass 2: wrote `source/entries/emch-1912.ptx`. I checked the prose from the OCR against the
  page images and read all mathematics from zooms (in `zoom/`, at 600 dpi for the doubtful
  glyphs). Page comments are at each printed page; there are `<!-- Original: ... -->`
  comments before the sections, equations, figures, footnotes and unheaded theorems.
- Figures: all five were cropped with `./scan crop` (assets `emch-1912-figure-1` … `-5`),
  then checked by zooming into the same box. Each has an empty `caption` (the original
  prints only "Fig. N.") and a `description`. They are not redrawn.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays per page, counted against the file: 57:1, 58:6, 59:5, 60:5, 61:3, 62:8, 63:1,
  64:6, 65:2, 66:5, 67:0, 68:1, 69:2, 70:1, 71:3. All are present as `md`.
- No macros were added to `main.ptx`.

## Structure and judgments for the reviewer

- **Title footnote** (* "Read before the American Mathematical Society…", PDF 59). PreTeXt
  allows no `fn` in a `title`, so it hangs on the first words, "It is well known".
- **Author** as `<author>Arnold Emch</author>`, as the Baker entry does. The affiliation
  "University of Illinois." (small capitals, PDF 73) is kept as the last paragraph,
  where it is printed.
- **Text before § 1** is the chapter's `introduction`.
- **Eight unheaded italic statements** are `theorem`s (standing rule 8), so PreTeXt prints a
  "Theorem" heading the original lacks: PDF 64, 67, 68 (two), 69 (two), 70 (two).
- **Italic statements inside a paragraph stay `<em>`**, because they are not set off as
  statements: PDF 61 "the curves R₁ = 0, R₂ = 0 and R₃ = 0 are orthogonal among
  themselves."; PDF 63 "The transformation is therefore conformal."; PDF 71 "The net is
  produced by … as a base." A reviewer may prefer a theorem for the last one.
- **Figures moved** to the paragraph boundary nearest their place: Fig. 1 (PDF 63, printed
  inside a sentence before "results.") now comes before the paragraph "From this is seen
  …". Fig. 5 (PDF 72, printed inside a sentence) now comes after the paragraph that holds
  it.
- **Eq. (8)** (PDF 61): a brace stands between "x′ =", "y′ =" and the two fractions. This is
  rendered with an `aligned` for the left sides, then `\left\{` and an `aligned` for the
  fractions.
- **Eqs. (13)–(16)**: the left brace after the number is kept with `\left\{ … \right.`.
- **Eq. (5)** is two lines with one number, in an `aligned` (per the conventions). The
  unnumbered display before it and the `q ≡ …` display (PDF 73) are two `mrow`s each,
  broken where the original breaks.
- **The coefficient table** (PDF 66) is one `md` with an `array` of 3 × 4.
- **"hence" / "and"** (PDF 62) are printed at the left margin with a display after each;
  they are two `md`s with the words between them.

## Glyphs settled on zooms

- **φ, two forms.** PDF 61 prints φ(x, y) closed, with an upright stroke (ϕ), in eq. (7),
  the display "φ(x, y) = 0 and ψ(x, y) = 0", and footnote * of p. 59. I wrote `\phi`.
  PDF 64 and 66 print the curly φ₁, φ₂ of the conics, which I wrote `\varphi` (the book's
  convention). The difference is the printer's, kept.
- **ε** lunate, PDF 64, 66: `\epsilon`.
- **(26), the last term "− ey"** (PDF 73): an italic Latin e, not the lunate ε of PDF 64/66
  (600 dpi zoom `p73-ey`). Written `e`.
- **Projectivity sign** "(T′) ⊼ (S₁) ⊼ (S₂)" (PDF 70): a wedge with a bar over it,
  `\barwedge`.
- **Similarity** "△MY₁Z ∾ △XY₁Y" (PDF 62): `\sim`. Perpendicular `\perp`, parallel
  `T \parallel m` (PDF 71).
- **σ₁, σ₂** (PDF 70–71): σ, with the flat stroke leaving the top.
- **μ** (PDF 71, eq. 24): μ, with a descender on the left.
- **Radical** in (20) is printed with an overline over "a² + bc": `\sqrt{a^2 + bc}`.
- **Damaged subscripts read as 4 / 2.** The denominator "R₄²" of (4) (PDF 60) prints a
  broken 4 that looks like a 1 (zoom `p60-r4`); read R₄ from (3) and the text. The "− b₂" at
  the end of the line on PDF 62 has a damaged subscript like a "z" (zoom `p62-b2`); read b₂.
- **"P ∞"** (PDF 72 and 73, "the polars of P ∞"): ∞ printed at full size after P, not as a
  subscript. Written `P \infty` as printed (it means P_∞).
- **A blot after "T ∥ m."** (PDF 71) is ink specks, not a footnote mark: there is no
  footnote on the page (zoom `p71-mark2`). Not transcribed. There is also a speck before
  "(25)", likewise ignored.

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 60, eq. (5): the first term is "x′y′[(∂R₃/∂x)² + (∂R₃/∂y)²]" (the sense suggests
  x′² + y′²). The text also says "dividing through by R₃".
- PDF 62: the denominator of y′ in the unnumbered display reads "(c₁x₁ − c₂y + d₁)²",
  with a stray subscript on x.
- PDF 62: "independent of c₁, c₂, d₂" (d₁ is not listed).
- PDF 62: the list "α₁, α₂, b₁, − a₁, − a₂, − b₂" is printed with minus signs, though the
  display has + a₁, + a₂, + b₂.
- PDF 64: "the transformation as represented by (14)". (10) is meant, since (14) comes later.
  The xref points to (14) as printed.
- PDF 66: in the table, the first entry of the third row is "δ = d₂ = − a₂", with no subscript
  on δ (zoom `p66-delta`).
- PDF 66, eq. (18): a comma is printed inside the numerator of t, "a₂c₁ − a₁c₂,", as well
  as after the fraction.
- PDF 68: "the real asymptoteis determined" (no space), kept.
- PDF 68: "on a ray through P is concyclic": this P is roman, not italic, and is kept as plain
  text.
- PDF 70: "and its inverse in the real asymptote m" ("is" would make the sense), kept.
- PDF 67, footnote: Study's title opens with a quotation mark that never closes
  ("“Vorlesungen über ausgewählte Gegenstände der Geometrie. Erstes Heft, …"). I wrote it
  as `<lq/>` with no closing mark.

## Titles in footnotes

Journal and book titles are `pubtitle`: Werke, Vierteljahrsschrift Zürich, Wiener Ber.,
Math. Ann., Univ. of Colorado Studies, Geometrische Transformationen, Die Lehre von den
geometr. Verwandtschaften, Introduction to Projective Geometry, and Study's Vorlesungen.
Article titles printed in quotation marks are `articletitle`, which supplies the marks
(Disteli, Weyer, Segre); the printed comma stays inside the title, as the original puts it
inside the quotes. Darboux's "Sur une classe remarquable …" is a book printed in quotation
marks, so it is `<q><pubtitle>…</pubtitle>,</q>`. A reviewer may prefer one form for all
the quoted titles.

## Renumbered divisions

None renumbered in the sense of the conventions. Sections 1–5 keep their numbers; PreTeXt
prints them with the chapter number in front (as in the other entries).

## Conventions to add

- The closed, stroked φ (ϕ) is `\phi`, where an article prints that form (Emch, PDF 61).
  The curly φ stays `\varphi`.
- The projectivity sign (a wedge with a bar over it) is `\barwedge` (Emch, PDF 70).
- The similarity sign ∾/∽ between triangles is `\sim` (Emch, PDF 62).
- A quotation mark that is opened and never closed in the original is `<lq/>` alone.
- A book title printed in quotation marks is `<q><pubtitle>…</pubtitle></q>`, and an article
  title is `<articletitle>` (choice to confirm).

## Unreadable

Nothing.

## After the AI review (20 December)

Claude and Codex each reviewed this entry. Fixes from their findings, each checked on the scan:

- Fig. 3 (PDF 69), image description: T labels the straight ray through P, A and A′ (not a circle); T′ is a circle; the two Q₁ labels mark the two curved branches of the hyperbola Q₁ = 0, not lines.

For the reviewer:

- **φ in two forms.** PDF 61 (§ 1: display (7), the curves φ(x, y) = 0, ψ(x, y) = 0 and the Laplace footnote) prints the stroked φ (closed loop crossed by an upright stroke); PDF 64 and 66 print the open curly φ (φ₁, φ₂). The transcription follows the shape: `\phi` on PDF 61, `\varphi` on 64 and 66. The conventions file says the curly form is the only one; it needs a ruling (keep both by shape, or one form for the volume).
- Figure numbers: figures shared their counter with the theorems (Fig. 1-5 built as 7.1, 7.3, 7.8, 7.12, 7.13). PR #12 gives figures their own counter for the whole volume.

Not changed: the title's footnote sits on the first word (PreTeXt allows no footnote in a title); article titles in `articletitle` (which prints its own quotation marks); the unmatched opening quotation mark before Study's title (PDF 67) is as printed; the comma after the four identities after (10) is already there; figures sit at the nearest paragraph break to where they are printed.
