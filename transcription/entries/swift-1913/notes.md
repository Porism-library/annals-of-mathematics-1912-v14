# Notes: swift-1913

Elijah Swift, "Note on the Existence of a Minimum of ∫_{x₀y₀}^{x₁y₁} Pdx + Qdy",
printed pp. 137–138, PDF 139–140.

## What was done

- Pass 1: read both pages and the OCR; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked line by line against zooms; every formula read off
  zooms (300 dpi, 600 dpi for the ≧ sign, the punctuation after "(1), C," and the
  subscripts of J on PDF 140).
- Pass 3: `./scan validate` clean; every reference has its target.
- Displays: PDF 139 has 4 (J = …; (1); δ²J = …; ∂(P_y − Q_x)/∂y ≧ 0), PDF 140 has 3
  (Green's theorem; W = …; "Here …"): 7 in the file.

## Judgments for the reviewer

- **Title** (PDF 139): kept as the placeholder had it (the scan's words and integral), with
  the integral in `<m>` and the final period dropped (PreTeXt titles carry none).
  Validation asked for a `shorttitle` because the title holds math; I gave
  "Note on the Existence of a Minimum", the printed words up to the formula, adding none.
- **Byline** "By Elijah Swift." → `<author>Elijah Swift</author>`, as Baker's entry does.
- **"Princeton, N. J."** (PDF 140, small caps, at the end of the text) is a final plain
  paragraph; no other entry yet gives a precedent.
- **Large parentheses** in J = ∫(P(xy) + y′Q(xy))dx (PDF 139) are printed larger than
  the inner ones: `\bigl( … \bigr)`.  The braces round ∂(P_y − Q_x)/∂y in δ²J are tall
  (`\left\{ … \right\}`); the braces in W = k∫{y² + xyy′}dx (PDF 140) are text-size `\{ \}`.
- **Double integral** on PDF 140 printed as two separate ∫ signs: `\int\!\!\int` rather
  than `\iint` (closer to the print; either is faithful).
- **Subscripts of J** on PDF 140 ("J_C − J_C̄ < 0 or J_C < J_C̄"): printed at subscript
  size, read as italic capital C and C̄, like the integral's subscript "C, C̄" above.
- **"0 and 1"** (PDF 139, the end points) are upright digits: plain text, not math.
- **ε in δ²J** (PDF 139) is lunate: `\epsilon` per conventions.  The η beside it has its
  descender: `\eta`.
- **≧** (PDF 139) is the double-bar form: `\geqq` per conventions.  The two "<" and the
  two ">" on PDF 140 read on zooms as strict signs.
- "the Y-axis" (PDF 139) is hyphenated across the line break as "Y-/axis"; the hyphen is
  the compound's own (cf. "X-axis", PDF 140), so kept.
- "a minimum (maximum)": as printed.
- The sentence "Call the curve defined by (1), C, and assume that …, to use Bolza's
  notation, that P and Q are of class C″ …" is kept exactly as printed (the comma after
  "(1), C" checked at 600 dpi).
- The footnote's book title is set as `<pubtitle>`.

## Looks wrong in the original

Nothing confirmed.  The OCR's oddities ("ease" for "case", "Pdic") are the OCR's; the page
prints "case" and "Pdx".

## Unreadable

None.

## Renumbered divisions

None (the note has no divisions).  Equation (1) is PreTeXt-numbered; both references to
it are `xref`s.

## Conventions to add

- Closing place line ("Princeton, N. J.", small caps) of an article: a final plain `<p>`.
- An entry title containing math gets a `shorttitle` made of the printed words before the
  formula, to satisfy validation.
