# Notes: baker-1913

R. P. Baker, "The Method of Monodromie with Applications to Three Parameter Quartic
Equations", printed pp. 119-136, PDF 121-138. Root element `chapter`, id `baker-1913`.

## What was done

- `./scan pagetext` failed (`transcription/original.txt` is missing), so the OCR text was
  read with `./scan lines N`, page by page. The page images in `transcription/pages/` stop
  at PDF 124, and page-124.png is empty; PDF 124-138 were read from `./scan zoom` renders
  only. Every paragraph and display was read on a zoom (250-600 dpi); prose
  checked against the OCR lines.
- Pass 1: `manifest.md`. Pass 2: the whole entry in `source/entries/baker-1913.ptx`,
  with a page comment where each printed page begins (119-136). Pass 3: `./scan validate`
  is clean, and every reference has its target.
- Counts: 11 sections, 20 numbered equations (all printed numbers (1)-(20) are present),
  no footnotes, figures, tables or bibliography. 7 internal `xref`s to equations, 1 to a
  section.
- No macros added to `main.ptx`. No figures.

## What looks wrong in the original (kept as printed; each confirmed on a zoom)

- PDF 122: "elementary symmetric functions being a₁, a₂, a₃, aₙ": no "···" before aₙ.
- PDF 123: ∂x₁/∂a₁ has x₁^{n−1}, the general formula x_j^{n−k}: kept.
- PDF 126: in 81σ⁴ + σ²(18y² − 4δy + 12) + (y⁴ + δy³ + 24y²) = 0 the two letters are
  printed δ (same glyph as the δ of PDF 124-125; unlike the 8 of "18" on the same line).
  Probably a misprinted 8; transcribed δ.
- PDF 127: "the equation satisfied by this and its conjugates, x₁x₃+x₃x₄=t₂": x₃x₄ (one
  expects x₂x₄, as on PDF 130). Zoomed at 600 dpi: x₃ is printed.
- PDF 128: "the point (ρ = 1, t = 3/2, c = 1 + γ, x = ξ + 1/2 has": no closing parenthesis.
- PDF 128: "x = ξ − 1) is": the "i" of "is" is faint/broken on the scan; read as "is".
- PDF 131: "infinite vaues of x": "vaues" (confirmed at 600 dpi).
- PDF 131: "The approximate form is x² + 2x³ + 2x² + γ²/2·x + γ²/2": the first exponent
  looks like 2, the same glyph as the third term's (perhaps x⁴ meant). Reviewer: look again
  at PDF 131, line "The approximate form is".
- PDF 135: equation (19), first line, "(σ + 4)ξ²" without the square that every other
  factor has: as printed.
- PDF 135: "write p = s The resulting form is": no period after s.
- PDF 136: "a²b − 12b − 6a − 3b = 0": both −12b and −3b printed.
- PDF 137: "ε = − 2(κ² − 2λ − 1)/λ²" has κ in the numerator but α's denominator has λ²:
  κ confirmed by comparing with the λ beside it.

## Judgments for the reviewer

- Title: printed in capitals; transcribed in title case as in `survey.yml` (and the
  placeholder), final period dropped. Section titles likewise without final period.
- Author: a chapter `<author>` element (validates).
- PDF 121: "Traité des Substitutions" is a `pubtitle` (prints italic; the scan has
  roman). "Chrystal's Algebra" and "Weber's Algebra" are left as plain words.
- PDF 122: "Exp" set `\mathrm{Exp}`; "± √ρp" with the radical over ρp; "(m + ½)" as
  `\frac{1}{2}`.
- PDF 123: the row of dots in the system of linear equations is set as an `mrow` of
  spaced `\cdot`s.
- Radicals (PDF 125-137): those printed as a short sign without an overline
  ("4 √2 ξ³", "√2σ", "√Δ", "√α", "√k") are set `\sqrt{2}\xi^3` etc., the radicand being the
  single symbol after the sign. Where an overline is printed (PDF 130, 133) its extent
  was followed: `\sqrt{[-\lambda + \sqrt{(\lambda^2-\kappa^2)}]}`, `\sqrt{p + \sqrt{q}}`.
- Equations (3), (17), (19), (20), several lines with one number, are a numbered `md`
  holding an `aligned` environment, so that they keep one number.
- Unnumbered aligned displays (the linear system on PDF 123, the singular lines with
  "and" between them on PDF 125, the t's and f's on PDF 130) are `mrow`s with `\amp`;
  "and" on PDF 125 is an `intertext`.
- § 11 (PDF 135) has no printed title: `<title/>`.
- § 7's title contains the cycle list "(1), (12) (34), (13) (24), (14) (23)" with the
  printed spacing; G₄ is math in the title (bold upright G in the heading).
- PDF 128 "ρ =|= 0", "c =|= 0" and PDF 133 "m =|= 0": `\neq`.
- PDF 124 "≧" (double bar): `\geqq`.
- ε throughout is the lunate form: `\epsilon`. φ is the open form: `\varphi`. The
  "approximation" equations' letter in PDF 129 (λ, π) read by shape.
- PDF 133, 134: where a G subscript is faint on the scan (it can look like "s") it was
  read as 8; "G₂" on PDF 134 was confirmed at 600 dpi.

## Renumbered divisions

None renumbered in the sense of losing a label: § 1-§ 11 become the chapter's sections
1-11 (PreTeXt prints them with the chapter number in front, e.g. "N.7" for § 7), and the
untitled § 11 is section 11. For the book's conventions:

| printed | PreTeXt | xml:id |
|---|---|---|
| § 1 | section 1 | baker-1913-section-technique |
| § 2 | section 2 | baker-1913-section-effective-determination |
| § 3 | section 3 | baker-1913-section-general-theorem |
| § 4 | section 4 | baker-1913-section-general-quartic |
| § 5 | section 5 | baker-1913-section-alternating-group |
| § 6 | section 6 | baker-1913-section-group-g8 |
| § 7 | section 7 | baker-1913-section-group-g4 |
| § 8 | section 8 | baker-1913-section-reciprocal-quartic |
| § 9 | section 9 | baker-1913-section-quadratic-forms |
| § 10 | section 10 | baker-1913-section-cyclic-group |
| § 11 | section 11 (empty title) | baker-1913-section-jordan-example |

The one printed reference to a section, "(§ 7)" on PDF 136, is
`<xref ref="baker-1913-section-group-g4" text="custom">§ 7</xref>`.

## Conventions to add (no `transcription/conventions.md` existed)

- "=|=" (not equal): `\neq`.
- Double-barred ≧ / ≦: `\geqq` / `\leqq`.
- Lunate ε: `\epsilon`; open φ: `\varphi`.
- Radical without overline: `\sqrt{}` around the next single symbol; with an overline,
  around what the overline covers.
- Roman "Exp" in mathematics: `\mathrm{Exp}`.
- A printed "§ N" reference to a section of the same entry: `xref` with `text="custom"`
  and the printed words as link text.
- A display of several lines with one number: numbered `md` with `aligned`.

## Tool problems

- `./scan pagetext` fails with FileNotFoundError for `transcription/original.txt`.
- `transcription/pages/` holds only page-001 to page-124, and page-124.png is empty.

## After the AI review (19 December)

Claude and Codex each reviewed this entry. These are the fixes from their findings, each checked on the scan.

- PDF 131: "To show that the remaining factors …" begins flush left, so it continues the paragraph before it; the two paragraphs are now one.
- PDF 122 and 125: the cited book titles in "Chrystal's Algebra" and "Weber's Algebra" are `pubtitle`, like *Traité des Substitutions* (the print sets all three in roman).
