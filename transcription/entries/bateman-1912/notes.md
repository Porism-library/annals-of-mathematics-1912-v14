# Transcription notes: bateman-1912

## Work completed
Transcribed the complete article from printed pages 51–56 (PDF 53–58), including the byline, all ten footnotes, all mathematics, and the closing institution and date. Read all six page images, compared prose against OCR from `./scan pagetext 53 58`, and inspected dense mathematics in the saved zooms. No figures occur. No macros were needed, and source/main.ptx was unchanged. No HTML or PDF build was run, as directed.

Final `./scan validate`: clean; every reference has its target.

Display audit against the images:

| PDF page | Printed page | Display groups (`md`) | Formula lines |
| --- | --- | --- | --- |
| 53 | 51 | 5 | 6 |
| 54 | 52 | 11 | 11 |
| 55 | 53 | 11 | 12 |
| 56 | 54 | 10 | 10 |
| 57 | 55 | 12 | 13 |
| 58 | 56 | 7 | 10 |
| Total | | 56 | 62 |

There are twelve numbered equations, one unheaded theorem marked as a theorem, and ten footnotes. Equation (9) has two rows sharing one printed number; the number is attached to its second row in PreTeXt.

## Unsettled readings
None. All mathematics was legible in the page images and zooms.

## Apparent errors in the original, retained
- PDF 55 (printed 53), first-derivative display: the third equation prints `m` in the expression for the z derivative, rather than `n`. Confirmed in derivatives.png.
- PDF 55 (printed 53), definition of K: the last coefficient is Greek eta-prime, rather than Latin n-prime. The glyph matches the eta elsewhere in the same zoom (derivatives.png). Kept as eta-prime.
- PDF 57 (printed 55): both bracketed expressions in the pair of real solutions contain a plus between f(z+iρ) and f(z−iρ). Confirmed in halfpowers.png; retained without correction.
- PDF 58 (printed 56): the first toroidal identity has no constant multiplier on its right-hand side. This appears to omit a constant factor, but the transcription preserves the printed identity. Confirmed in toroidal.png. The subsequent transformed expression likewise has no added factor.

## Judgments for review
- PDF 53: title capitalization is normalized from capitals to title case and its terminal full stop is omitted following PreTeXt title conventions. Byline is retained as a paragraph immediately below the title.
- PDF 53: the sole run-in article marker “1.” is retained literally in the opening paragraph, which carries bateman-1912-article-solutions. No section title was invented.
- PDF 54: Forsyth's result, from “Let p, q, r” through the displayed second solution, is marked as an unheaded theorem. PreTeXt will supply its own theorem heading and number. Later results are woven into continuous explanatory prose and remain paragraphs.
- PDF 54: æther is retained with its ligature. Journal and book names in the footnotes use pubtitle, including Ibid.; citations remain footnotes rather than being recast as bibliography records.
- PDF 55: equation (9)'s two rows share a number in the original; native markup places it alongside the second row. The reference targets that row.
- PDF 56–57: coördinates retains the printed diaeresis. Ratios on PDF 56 is italic and marked with em.
- PDF 57: the power of rho in both real solutions is minus one-half; the superscript is resolved in halfpowers.png. Curve coordinates on PDF 56 use lambda, while the examples on PDF 57 use theta.
- PDF 58: the toroidal variables are sigma and psi, and the phase constant is Greek epsilon, as read in toroidal.png. The inline expression `(tanh σ/2)^m` is kept as printed, without inserting extra grouping around σ/2.
- PDF 58: the two final equations are ordinary upright displays, despite the OCR reporting them as sideways text. Both are transcribed in their proper reading order. Closing address and date are retained together in a paragraph, with the typographical line break normalized to a space.

## Renumbered divisions
None. Native book numbering may prefix equation labels and the added theorem heading; original equation labels are preserved in comments.

## Conventions to add
No existing conventions.md was present. Standard `\nabla^2`, `\xi`, `\eta`, `\zeta`, `\rho`, `\phi`, `\sigma`, `\psi`, and `\epsilon` suffice; apostrophes use ASCII source characters so validation remains clean. Square roots use `\sqrt` and stacked one-half exponents use `\frac12`.

## After the AI review (20 December)

### Fixes
- PDF 55 (printed 53), equation (9): one number shared by the two lines. Now a numbered `md` holding `aligned`, as the conventions and the Baker article do; the `xml:id` `bateman-1912-equation-9` moved to the `md`, so both references to (9) still resolve. Checked on the scan.
- PDF 55 (printed 53), equation (11): the last term prints `n δθ/δz`, with a Greek δ in the denominator. Restored as printed (`\delta z`), with an `<!-- As printed -->` comment. Checked on the scan.
- PDF 56 (printed 54), first display (`3 − 2(ξ′ δθ/∂x + …) = M∇²θ`): the first numerator prints δθ. Restored as printed, with a comment. Checked on the scan.
- PDF 58 (printed 56), first display after "we find that": a stray ")" is printed after cos ψ, at the end of the radical's overline, with no opening parenthesis. Restored as printed (`\sqrt{\cosh\sigma - \cos\psi)}`), with a comment. Checked on the scan.
- PDF 53 (printed 51), footnote †: Volterra's article title, printed in quotation marks, now uses `articletitle` in place of `q`. Checked on the scan.

### What looks wrong in the original (additions)
- PDF 55, (11): δz for ∂z in the last denominator.
- PDF 56, first display: δθ for ∂θ in the first numerator.
- PDF 58, first display: a stray ")" under the radical with no "(".

### Points for the reviewer
- PDF 53: the run-in "1." is the only division number in the article (no "2." follows anywhere on PDF 53–58). It is left as text at the start of the opening paragraph, and no section was made for a single division. The Codex review raised this; it does not look clearly wrong, so it is not changed.
- Not raised by either review: the conventions ask for `\varphi` for φ, but this entry writes `\phi` (13 places, PDF 57-58). I have not changed it here; please say whether it should follow the volume rule.

### Not changed
- Numbers from PreTeXt's shared counter (the unheaded theorem on PDF 54, the chapter prefix on equation numbers): being settled across the volume.
