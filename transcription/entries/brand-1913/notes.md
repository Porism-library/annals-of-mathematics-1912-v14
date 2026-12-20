# Notes: brand-1913, On Infinite Systems of Linear Integral Equations

Louis Brand, printed pp. 101–118, PDF 103–120. Transcribed into `source/entries/brand-1913.ptx`.

## What was done

- Pass 1: read the OCR (`./scan pagetext`) and every page image; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against the page images; every display read from zooms
  (300–600 dpi, in `zoom/`). Page comments `<!-- page N (PDF M) -->` at each printed page.
  The entry runs from the heading on PDF 103 to the date line on PDF 120 (the page ends there;
  Baker begins on PDF 121).
- Pass 3: `./scan validate` clean, every reference has its target.
- Display count per page checked against the file (103:1, 104:3, 105:6, 106:4, 107:5, 108:6,
  109:8, 110:6, 111:6, 112:8, 113:5 + one in a footnote, 114:8, 115:7, 116:7, 117:8, 118:3, 119:5).

## Structure

- Opening two paragraphs → `introduction`; articles 1–9 → `section` with `<title/>`, ids
  `brand-1913-art-N`.  "§§ 2, 3", "§ 6", "§ 4" → `xref text="custom"` with the printed words.
- Theorems 1–15, Pell's unlabelled theorem (PDF 119, marked `theorem` per the standing rule,
  so PreTeXt adds a heading), Corollary (PDF 113), Corollaries 1–2 (PDF 120), three
  Definitions (PDF 111, 115, 118).  The definitions' statements are italic in the original
  and are wrapped in `em` (PreTeXt does not italicize definitions).
- Equations (1)–(41) are numbered `md`s in printed order. (30)′ (PDF 115) cannot be numbered
  with a prime: it is an unnumbered `md` with `xml:id="brand-1913-eq-30prime"`, and its one
  citation (art. 9, PDF 119) is `xref text="custom"` "(30)′".
- Closing "University of Cincinnati, March, 1912." (small capitals) → chapter `conclusion`.
- References to the earlier Bôcher–Brand paper "(I)" (Annals, vol. 13, not in this book), and
  its pages/sections ("p. 171 of (I)", "(I), § 7", "equation (30) of (I)"), are plain text.

## Renumbered divisions

Articles 1–9 keep their numbers as section numbers (brand-1913-art-1 … -art-9); none renumbered.
Theorem-like blocks share PreTeXt's block counter, so printed "Theorem 9" etc. do not equal
PreTeXt's numbers; the printed numbers are in `<!-- Original -->` comments and every reference
is an `xref`.

## Kept as printed (checked on zooms; reviewer please confirm)

- PDF 103, footnote †: Riesz's title printed "Systeme integrierbare Funktionen" (not "integrierbarer").
- PDF 105: `∫ξξ = ∫|ξ|²` — no conjugate bar visible on either ξ in "∫ξξ" at 600 dpi.
- PDF 106, eq. (4): first row's last entry `∫φ₁η` without bar; last row has `∫φₙη̄`.
- PDF 107, eq. (10): last row's `∫φₙη − bₙ` without bar; first row has `∫φ₁η̄ − b₁`.
- PDF 109: `∫|Σc₁φ̄ᵢ|²` (subscript 1 on c) and `norm ξ₀ ≧ Σcb̄ᵢ` (no subscript on c).
- PDF 110: `a_{nn} = √(G_{n−1}/G_n)`: corrected after the AI review (see below); the overline
  reaches over G_n.
- PDF 112, eq. (22): right side printed `φψ` with no integral sign.
- PDF 113, footnote *: `∫φᵢφ̄ⱼ + ∫φᵢφⱼ = 0` — second term shows no bars at 650 dpi (small type;
  a lost bar is possible).
- PDF 116: "Thus θ̄ − σₙ, which is…" (σ unbarred) beside "θ̄ − σ̄ₙ gives Iₙ" later.
- PDF 119: "a system of function {φₙ}" (singular). "adjoint" has a damaged i (OCR "adjojnt"):
  transcribed "adjoint".
- PDF 120: Theorem 15 has `Π ∫|φₙ|²`, Corollaries 1 and 2 `Π |φₙ|²` without ∫.

## Judgments for the reviewer

- ψ with and without conjugate bar (PDF 110–114): this fount's ψ has a top serif that looks like
  a short bar. Compared on PDF 112 (eq. 21 ψₙ vs. eq. 22) at 600 dpi; I read (19), (21)–(23) as
  plain ψ, and bars only where a separate stroke stands clear above (∫φψ̄dx on PDF 110,
  G(φ, ψ̄) on PDF 111, ψ̄ₙ on PDF 114, ψ̄ⱼ on PDF 118).  Eq. (19) (PDF 111) is the least certain:
  `|∫φψ|`.
- Faint absolute-value and determinant bars (PDF 106 (4), 107 (10), 111 last display, 114):
  where one side of a pair is faint or broken in the scan, the pair is transcribed; all Gramian
  determinants are `vmatrix`.
- Exponent ½ printed small on brackets (PDF 111): `^{\frac{1}{2}}`.
- Pell's theorem (PDF 119) runs on after "a theorem due to A. J. Pell:*" — split into a paragraph
  and an untitled `theorem`.
- Footnote on Theorem 12's heading (PDF 116) hung on the first word of the statement; footnote
  on the article number "5.*" (PDF 111) hung on "proceed".
- Footnotes of two paragraphs (PDF 111 †, PDF 112 †, PDF 116 *) merged into one `fn` (an `fn` holds
  no `p`). The display in PDF 113's footnote * is inline `<m>` (no `md` in `fn`).
- "3° serie" (PDF 104, footnote ‡) written with `<degree/>`, as the validator asks.
- Gram's article title (PDF 116 footnote) is printed roman without quotes: left plain; "Crelle"
  as `pubtitle`.
- Definition statements: whole statement in `em`, as printed in italics.

## Conventions to add

- Conjugate: `\bar{x}` for the printed short bar over a single letter (φ̄, η̄, ξ̄, b̄, c̄, θ̄, σ̄, H̄, Φ̄, ψ̄).
- Gramian / bordered determinants with rows of dots: `vmatrix` with `\cdot` cells for each dotted row.
- An equation number with a prime ((30)′): unnumbered `md` with an `xml:id`, cited by
  `xref text="custom"` with the printed label.
- Capital Greek Π used as a product sign with limits in text: `\Pi_{n=1}^{\infty}`.

## Not done

No HTML/PDF build (left to worker/reviewer). No figures in this entry.

## After the AI review (20 December)

Findings from the Claude and Codex reviews of PR 6, each checked on the scan.

### Fixed

- PDF 110, inline after (16): `a_{nn} = \sqrt{G_{n-1}}/G_n` → `\sqrt{G_{n-1}/G_n}`. A thin
  overline runs from above the subscript of G_{n−1} across the slash to the end of G_n (its
  left end, next to the radical sign, is faded), so the radicand is the whole quotient, as
  in (16). Checked on the scan (enhanced 12× crop).
- PDF 111, last display: the opening bar of `|φ − φₙ|²` after ≦ is not on the page: the scan
  is blank white between ∫ and φ even at high contrast, while the closing bar is clear. Now
  kept as printed (`\int \varphi - \varphi_n|^2`) with an `<!-- As printed -->` comment.
  Checked on the scan.  (The transcription had supplied it.)
- Article titles printed in quotation marks (PDF 103 Riesz, Schmidt; PDF 104 Lebesgue;
  PDF 111 Fischer; PDF 112 Weyl, Plancherel; PDF 116 Byerly; PDF 119 Pell): `<q>` →
  `<articletitle>`, the comma moved outside. Checked on the scan (PDF 112, 116).

### What looks wrong in the original

- PDF 111, last display: missing opening absolute-value bar in `[∫ φ − φₙ|²]^½` (see above).

### Points for the reviewer

- PDF 111 bar: there is no ink at all where the bar belongs, but a sort that failed to print
  and a bar that was never set look the same on a microfilm scan. Kept as printed by the
  volume rule; please confirm, or rule that a wholly missing bar is supplied.
- PDF 110 radical: the left half of the overline is gone in the scan; the visible part covers
  G_n, which settles the extent.

### Not changed

- PDF 103 `(i = 1, 2, ⋯),`, PDF 110 `(i ≠ n),`, PDF 117 `(n = 2, 3, ⋯).` (Codex): false alarms;
  the file already has exactly the printed punctuation (checked on the scan).
- PDF 108 "THEOREM" in the footnote is in small capitals in running text; PreTeXt has no small
  capitals inside `p`, so it stays `<em>theorem</em>`.
- PDF 115 label (30)′: printed in the margin of an unnumbered display; PreTeXt md allows no
  `\tag`, so the display stays unnumbered with its `xml:id` and the custom xref in § 9.
- PDF 111 "5.*" and PDF 116 "Theorem 12.†": footnote mark printed after the heading/number;
  PreTeXt allows no fn in a title, so the fn stays on the first word.
- PDF 111 †, PDF 112 †, PDF 116 *: second paragraphs of footnotes merged (a PreTeXt fn holds no
  paragraphs).
- PDF 113 footnote *: the displayed relation stays inline `<m>` (no `md` in an fn).
- PDF 104 equation numbers with a chapter prefix, PDF 111 unnumbered Definitions and Corollary
  numbered by the shared block counter: being settled volume-wide.
- Plain-text references (Riesz, l. c., § 1/§ 2/§ 9; (I), p. 171, p. 173, pp. 179, 180,
  p. 182, § 5, § 7): references to other works, not xrefs.
- PDF 112 "Sur la convergence en moyenne, l. c." and PDF 116 Gram's title: printed roman
  without quotation marks, so left plain (an `articletitle` would add quotes).
