# Notes: gronwall-1912

T. H. Gronwall, "On Analytic Functions of Constant Modulus on a Given Contour",
printed pages 72-80, PDF 74-82. Root `chapter`, id `gronwall-1912`.

## What was done

- Pass 1: read every page image (PDF 74-82) beside `./scan pagetext 74 82`; manifest in
  `manifest.md`. The article starts at the head of PDF 74 and ends mid-page on PDF 82; it
  shares no page with Emch (before) or Hildebrandt (after).
- Pass 2: prose from the OCR checked against the images; every formula read from zooms
  (300 dpi, 600 dpi for the exponents of (15), (21), (21a), (25), (26) and for doubtful
  places). The OCR reads the variable x as z throughout and misreads nearly all
  mathematics; none of it was used for formulas.
- Pass 3: `./scan validate`: clean, every reference has its target.
- Display count per page (scan = file): PDF 74: 2, 75: 7, 76: 3, 77: 7, 78: 7, 79: 10,
  80: 7, 81: 11, 82: 2.
- One macro added to `source/main.ptx`: `\eqqlt` (see below).

## Structure

- § 1-§ 4 are sections 1-4 (`gronwall-1912-section-introduction`, `-preliminary`,
  `-no-essential`, `-general-case`). No division renumbered.
- Printed "§2", "§3", "§4" (PDF 74) are `xref text="custom"` with the printed words.
- Equations: numbered `md`, ids `gronwall-1912-eq-N`; references are plain `xref`
  (PreTeXt prints "(chapter.N)").

## Renumbered divisions

None.

## Judgments for the reviewer

1. **Lettered equations (15a), (16a), (15b) (PDF 79), (16b) (PDF 80), (21a) (PDF 81)**
   are unnumbered displays with ids `gronwall-1912-eq-15a`, `-16a`, `-15b`, `-16b`,
   `-21a` and an `<!-- Original: ... -->` comment: PreTeXt cannot letter an equation
   number, and numbering them would push every later number out of step with the
   original. With them unnumbered, PreTeXt's counter matches the printed (1)-(29). None of
   them is cited in the text.
2. **(15) (PDF 79) and (18) (PDF 80) have no number printed beside them**, but the text
   cites "(15)" (PDF 79, twice, and in the footnote) and "(18)" (PDF 81, "by (18) and
   (22)"). They are numbered, so the citations resolve and the count stays in step; the
   comment before each records that the print omits the label.
3. **The relation sign on PDF 78** (six times: "|x| ≦ R", "|f₂(x)| ≦ K", "|1/f₂(x)| ≦
   1/K" ...) is printed as a double bar *above* "<" (inverted ≦; U+2A99 ⪙ in shape). Its
   sense is "less than or equal to". Kept by shape with the new macro
   `\eqqlt` = `\mathrel{\overset{=}{\lt}}` rather than `\leqq`. All six were checked at
   600 dpi (zoom `p78g`), including the one before 1/K, whose sense one might expect
   reversed: the page prints the same sign. If the reviewer prefers `\leqq`, change the
   macro's use.
4. **Title footnote** ("Presented to the American Mathematical Society Sept. 10, 1912.",
   PDF 74) hung on the first word of § 1, since PreTeXt allows no footnote in a title.
5. **Footnote mark inside a display** (PDF 79, after "(ν = 1, 2, ⋯ n)"): the `fn` is placed
   right after that `md`, in the same paragraph.
6. Arrays of zeros and poles (PDF 79) are `array{ccccc}` in a single display each; the
   λ/ν parameter block on PDF 81 is a left-aligned `array` in parentheses.
7. Volume numbers in the footnotes (70, 35, 4) are italic in print; left plain (not words).
   Article titles in the footnotes are `<q>` with the comma inside, as printed; journals and
   books are `<pubtitle>`.
8. ν (not v) for every subscript ν: pointed bottom, compared at 600 dpi (PDF 80, 81).
   φ is `\varphi` (conventions).

## Looks wrong in the original (kept as printed)

- PDF 76: the second development reads "g (y) = B/(y − a₀)ⁿ + ⋯" (with a gap after g;
  nothing visible in the gap at 600 dpi, zoom `p76b`), and the following lines repeat
  "2φ(y)", "2ψ(y)" for the expansions at a₀. Transcribed as printed: `g(y)`, `2\varphi(y)`, `2\psi(y)`.
- PDF 79: (15) printed without its number; PDF 80: (18) likewise (see above).
- PDF 79: "(ν = 1, 2, ⋯ n)" with no comma before n in the second limit (the first has one).
- PDF 80, (17): written with a'_{νλ} (prime before the subscript), where (15) has a_{νλ}'.
- PDF 81: "corresponding to x = c" with no subscript ν (zoom `p81f`).
- PDF 81, (25): exponent has P_{ν1}(x − c_ν), where (19) has P_ν(x − c_ν) (zoom `p81e`).
- PDF 82: "for" printed with a broken f (reads "ıor"; the OCR gives "1or"). This is damaged
  type, not a different letter; transcribed "for".
- PDF 80, Mittag-Leffler footnote: "indépendante" as printed.

## Not settled / unreadable

Nothing unreadable.

## Conventions to add

- A lettered equation number ((15a), (21a)) that PreTeXt cannot reproduce: unnumbered `md`
  with an id and an `<!-- Original: (15a) -->` comment, so that later numbers stay in step.
- A display whose number the print omits but the text cites: numbered, with the omission
  recorded in the comment.
- The sign "double bar over <" (Gronwall PDF 78): `\eqqlt`.
- Footnote on an article title: hung on the first words of the article.

## After the AI review (20 December)

Two reviews (Claude, Codex) of PR 13. Every finding was checked on the scan before any change.

### Fixes

- Footnotes on PDF 76 (Schwarz), PDF 78 (Blumenthal), PDF 80 (Weierstrass, Mittag-Leffler):
  the four quoted article titles are now `<articletitle>` instead of `<q>`, with the printed
  comma kept inside the element (volume rule; not raised by the reviewers). Checked on the scan.
- Paragraphs that continue flush left after a display are joined to the paragraph before
  (volume rule; not raised by the reviewers). Line starts measured on the scan against each
  page's left margin: "From what we have shown" (PDF 77), "This result is known" (PDF 78),
  "We now form the primary factor" (PDF 79), "It is shown in the classical way" (PDF 80),
  "Now make the conformal representation" (PDF 81), "Now writing" (PDF 82, page top),
  "We have thus solved" (PDF 82). Checked on the scan. No `xml:id` was on any of these
  paragraphs. The indented ones ("Furthermore", PDF 78; "For |x| = R", PDF 79; "Let c₁",
  PDF 80) stay separate paragraphs.

### Points for the reviewer

- PDF 78, the sign printed as a double bar *above* "<" (Claude review, low confidence):
  confirmed at 8x zoom; the macro `\eqqlt` reproduces the printed shape. Keep the macro or
  switch to `\leqq` (meaning ≦)? Not changed; the volume conventions do not cover this form.
- PDF 80, "Now make" (before (17)) is printed flush left, but the line before it ends in
  text ("|x| = R."), not a display. The join rule does not cover this, so it stays a new
  paragraph; it may be a missing indent in the print.
- φ: only the open curly form was seen (`\varphi` throughout); no mix.

### Not changed

- Title footnote hung on the first words of § 1 (Codex, PDF 74): confirmed the * follows
  "CONTOUR." in print; PreTeXt allows no fn in a title.
- Section numbers with a chapter prefix (Codex, PDF 74): volume-wide numbering question.
- Equation numbers and xref text with a chapter prefix (Codex, PDF 74 on): volume-wide
  numbering question.
- "See p. 107 of this paper" (Codex, PDF 76) and "pp. 214–215" (Codex, PDF 78): page
  references inside other works; plain text, not xrefs.
- Footnote after the display "(ν = 1, 2, ⋯ n)" (Codex, PDF 79): confirmed the * stands at
  the end of that display; the fn already follows the `md` directly, the nearest PreTeXt
  allows (no fn in mathematics). False alarm.
- (15) on PDF 79 and (18) on PDF 80 numbered though no number is printed (Codex): confirmed
  blank margins on the scan; they are cited as (15) and (18), so they stay numbered (see
  Judgments 2). Numbering question, volume-wide.
- Lettered labels (15a), (16a), (15b) (PDF 79), (16b) (PDF 80), (21a) (PDF 81) kept only
  in comments (Codex): confirmed printed on the scan; PreTeXt's shared counter cannot letter a
  number (see Judgments 1). Numbering question, volume-wide.
