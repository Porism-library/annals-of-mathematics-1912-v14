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
- PDF 110: `a_{nn} = √G_{n−1}/G_n` inline with a short radical: by the volume convention the
  radicand is the single symbol after the sign, `\sqrt{G_{n-1}}/G_n`. The display (16) has a full
  overlined radical over the fraction.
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
