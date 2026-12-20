# Notes: lefschetz-1912, "Two Theorems on Conics" (S. Lefschetz)

Printed pages 47–50, PDF 49–52. Transcribed by Claude (claude-opus-5-5).

## What was done

- Pass 1: read the four page images with the OCR text; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked line by line against zooms at 260–300 dpi; every
  display read from zooms; doubtful glyphs at 390–490 dpi. Written to
  `source/entries/lefschetz-1912.ptx`, with page comments for printed pp. 47–50.
- Pass 3: `./scan validate`: clean, every reference has its target.
- Display count: PDF 49: 6 displays (2 numbered); PDF 50: 7; PDF 51: 6; PDF 52: 0. The file
  has the same, 19 `md` in all.
- No macros added to `main.ptx`; no figures.

## Renumbered divisions

The five untitled numbered articles are `section`s with an empty title, so PreTeXt prints
them with the chapter's number prefixed (the article's chapter number, then 1–5):

| Printed | PreTeXt | xml:id |
| --- | --- | --- |
| 1. | ⟨chapter⟩.1 | `lefschetz-1912-section-introduction` |
| 2. | ⟨chapter⟩.2 | `lefschetz-1912-section-first-theorem` |
| 3. | ⟨chapter⟩.3 | `lefschetz-1912-section-invariant-relation` |
| 4. | ⟨chapter⟩.4 | `lefschetz-1912-section-second-theorem` |
| 5. | ⟨chapter⟩.5 | `lefschetz-1912-section-another-proof` |

The article never cites its own articles by number. The equations (1), (2) also get
chapter-prefixed numbers; the three references to them ("the equations (1) and (2)",
"substituting in (1)") are `xref`s.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 51, § 3: "inscribed to Γ": the conic has been called Σ throughout; the page plainly
  prints a capital Gamma (zoom at 487 dpi). Kept as `\Gamma`.
- PDF 52, top: "the polar of c going through B and c₁": the first c has no subscript (zoom at
  390 dpi). Kept as `c`.
- PDF 51, § 4, second case: "S is tangent to Bb₁, Bb₂, Cc₁": printed so; kept.
- PDF 52, § 5: "among the conics tangent to Aa₁ in a₁, and to Bb₁ and b₁": printed so
  ("Bb₁ and b₁", probably "Bb₁ in b₁" meant); kept.
- PDF 49: "the tangent from the point a′" (singular, against "the tangents from the point b′"):
  printed so; kept.
- PDF 51: σ² + 2 (14J − 3)/(10J − 1) σ + 1 = 0 prints parentheses round the numerator only;
  kept as `\frac{(14J - 3)}{10J - 1}`.

## Judgments for the reviewer

- The two italic statements run in after "The first theorem is the following:" (PDF 49) and
  "The second proposition can be stated thus:" (PDF 51) are marked up as `theorem` and
  `proposition` (standing rule), the introductory words left as a paragraph before each.
  The arguments that follow are plain paragraphs (no "Proof" printed).
- The footnote † hangs on the end of the proposition's statement, where the page puts it.
- "Hence the relation desired is *": the footnote mark follows "is" directly, before the display.
- Squared subscripted letters θ₁², Δ₁², θ₁³ are written `\theta_1{}^2` etc., since the page
  sets the exponent after the subscript, not above it (PDF 51).
- The two-line display on PDF 51 (4θ₂Δ₁ = … / 8Δ₂Δ₁²/θ₁ = …) is staggered on the page, with
  no common alignment; written as two unaligned `mrow`s. The long equation on PDF 50 (second
  line set flush right) is two `mrow`s, the second indented with `\qquad`.
- Small fractions ¼, ⁵⁄₄ (PDF 50, 51) are `\tfrac`.
- Points with coordinates, "the point a (0, 1, λ)", are written as two `m`s: `a` and `(0, 1, \lambda)`.
- Line-end hyphens joined: "propo-sitions", "Simi-larly", "inter-section", "equi-valent".
  "self-/polar triangles" (PDF 52) is broken at the hyphen at a line end; kept as "self-polar"
  (the hyphen could be the line break's alone; the proposition on PDF 51 prints "self polar").
- The place and date (PDF 52) are a chapter `conclusion` with one paragraph; the page sets them
  on two lines, the place in small capitals.
- Footnote titles: Poncelet's *Traité* and Basset's *Treatise* are `pubtitle` (printed in roman),
  Rowe's paper is `articletitle` (printed in double quotes with the comma inside, kept inside),
  the *Transactions* `pubtitle`.
- Greek κ (kappa) throughout § 2 is x-height with no ascender: `\kappa`, not k.

## Conventions to add

- Untitled numbered articles ("1.", "2.", …) as `section` with `<title/>` (if the book wants
  a single rule for this).
- A closing place and date as a chapter `conclusion`.
- A squared subscripted letter printed with the exponent after the subscript: `\theta_1{}^2`.

## Unreadable

Nothing.

## After the AI review (20 December)

Two reviews (Claude, Codex) of commit 0dc0a9e. Claude found nothing. Codex raised five minor
points; each was checked on the scan (PDF 49, 51, 52). The scan confirms none of them as an error,
so the source is unchanged.

### Fixes

None needed.

### Points for the reviewer

- Closing place and date (PDF 52, checked on the scan): the page sets "Lincoln, Nebr.," and
  "November 28, 1911." on two lines, the second indented, the place in small capitals. The
  transcription has one `conclusion` paragraph with an XML comment recording the two-line,
  small-capital layout. PreTeXt has no line break or `sc` inside `p`. Splitting it into two
  paragraphs would claim two paragraphs. A volume-wide rule for datelines would settle this;
  it is listed under "Conventions to add" above.
- φ: the article has no φ, so there is no `\phi` / `\varphi` mix to report.

### Not changed

- Poncelet footnote, "T. 1, § 568." (PDF 49): a plain-text reference to another work, not an xref.
- Basset, "p. 111" (PDF 51): a plain-text reference to another work, not an xref.
- Rowe, "Vol. 12, p. 309." (PDF 51): a plain-text reference to another work, not an xref.
- Rowe's title (PDF 51, checked on the scan): false alarm. It is already `<articletitle>`, which
  prints its own quotation marks, with the printed comma kept inside as on the page. No `<q>`
  should be added.
