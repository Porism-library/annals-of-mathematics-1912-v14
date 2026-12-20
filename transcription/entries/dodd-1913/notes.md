# Notes: dodd-1913

Edward L. Dodd, "The Probability of the Arithmetic Mean Compared with that of Certain Other
Functions of the Measurements", printed pp. 186-198, PDF 188-200. Root element `chapter`,
id `dodd-1913`.

## What was done

- Read `job.yml`, the skill (SKILL.md, scans.md, pitfalls.md, identifiers.md),
  `transcription/conventions.md`, `survey.yml`, and the baker-1913 entry for the book's habits.
- Pass 1: `manifest.md` (divisions, items, footnotes, displays per page, figure).
- Pass 2: the whole entry in `source/entries/dodd-1913.ptx`. Prose from `./scan pagetext`,
  checked against the page image and zooms (260-600 dpi) of every paragraph with mathematics,
  every footnote, and every display. Page comments where printed pp. 186-198 begin.
- Figure: cropped with `./scan crop 191 318 137 110 86 1` → `assets/dodd-1913-figure-1.pdf/.svg`
  (checked: whole diagram, no text from the paragraph beside it). Not redrawn.
- Pass 3: `./scan validate` is clean; every reference has its target.
- Counts in the file: 6 sections; 14 numbered equations ((1)-(14), all present); 7 theorems;
  1 definition, 1 example, 1 corollary (unnumbered in the original); 3 proofs; 9 assumption
  items in 3 `dl`s; 16 footnotes; 1 figure. Displays per page checked against the scan
  (manifest § 3).
- No macros added to `main.ptx`.

## Could not settle (reviewer, please look)

- **a or α at script size (PDF 190-198).** The subscript of P (printed beside P, prime
  above it), and the small letters in limits and exponents (upper limit of the first integral
  in (2), PDF 190; the limit √2hα of the second integral in (2); the limits ±2α − x of the
  double integral, PDF 190; the exponent [a(1 − b) + α]² on PDF 195; the limits ±α of (14),
  PDF 197; the limit under "lim", PDF 198) are too small on this microfilm to tell a from α
  by shape, even at 600 dpi. At full size the two are clear everywhere in the article. I have
  set α in all these places, since every one stands for the interval half-width the text
  calls α (P_α "the probability ... less than α"; the full-size Θ(√2hα) beside the limit
  √2hα in (2)). This is the one reading that rests on the sense rather than on the glyph.
  Survey note: "In Dodd, a (italic) is the true value and α (alpha) is the interval
  half-width."
- **PDF 195, P_α′ > (2α/b)(h/√π)e^{−h²[a(1−b)+α]²/b²}:** no slash is visible between "]²" and
  "b²" in the exponent, only a gap; the same exponent three lines below prints "/b²". Slashes
  are faint everywhere on this scan (2α/b, a/b, 1/2 on PDF 195-197 show only a trace). Set
  with the slash. Likewise the exponents θ/12ν (PDF 197, a faint trace visible) and
  θ/24ν − θ′/6ν (PDF 198).

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 190: "anom-malies" across a line break, i.e. "anommalies": kept.
- PDF 192: "the first quadraut": the n is a turned letter (u), 600 dpi zoom. Kept "quadraut".
- PDF 188, footnote ¶: Kries, "Die Prinzipien der Wahrscheinlichkeitsrechnung (1886): opening
  quotation mark with no closing one. Set as `<lq/>` before the `pubtitle`. (The year reads
  1886 on the image; OCR said 1836.)
- PDF 192 and 193: "an amount not greater than 3/[80(ha)³]" but the Q.E.D. line has
  "1/80(ha)²": exponents 3 and 2 both confirmed at 600 dpi.
- PDF 198: "the integral with y fixed and not zero—will be less": a lone dash: kept.
- PDF 200: "H² = nh²" has no final punctuation: kept.

## Judgments

- Title: printed in capitals; transcribed in title case as in `survey.yml`, final period
  dropped; section titles likewise. Author as chapter `<author>`.
- § 3's title has m, bm, M, bM as math (they are italic in the bold heading).
- Assumptions 1.-9. (PDF 188-189) are labels the text cites ("h in 2.", "a in 1.", "From 6.",
  "see 5."), so they are narrow `dl` items titled 1-9 (`dodd-1913-assumption-N`), cited with
  `xref text="title"` followed by the printed period. The list is split in three because
  prose (equation (1); "This does not prevent ...") stands between items 3 and 4 and 4 and 5.
- "Definition.—", "Example.—", "Corollary.—" (italic run-in heads) are `definition`,
  `example`, `corollary`; PreTeXt adds a number the original lacks. "Proof.—" is `proof`;
  "Theorem k." is `theorem` (PreTeXt numbers them N.k).
- The example (PDF 196) holds only the paragraph that begins "Example.—"; "But the difference
  of 39.37 ..." is taken as the author's own discussion after it (it starts a new indented
  paragraph and argues generally).
- The proofs end where Q.E.D. is printed (Th. 1, PDF 193; Th. 3, PDF 196) or, for Th. 2
  (no Q.E.D.), at the end of its paragraph. "Q.E.D." is kept as text at the end of the display
  line, as printed; PreTeXt adds its own end-of-proof mark too.
- Paragraphing: a line beginning flush left after a display (e.g. "Then", "But", "For the
  interval", "Take α ≦ ..." at the top of PDF 196) continues the paragraph.
- PDF 190, footnote †: the two integrals are printed as a display inside the footnote.
  PreTeXt allows no `md` in `fn` (validation refused it), so they are one inline `m` with
  `\displaystyle`. Typographic difference only.
- The figure (PDF 191) is unlabelled and uncaptioned: `<caption/>`, with a description.
  "the figure" (PDF 193) and "see figure" (PDF 198) are `xref`s with custom text "figure".
- Radicals, following the conventions: a short sign with no overline takes the single symbol
  after it (√2h → `\sqrt{2}h`, √3hα, √π); where an overline is printed it is followed
  (√(c + d), √(2πν), √(m₁m₂), the root-mean-square). √n with the bar over n only
  (√nh, √nα): `\sqrt{n}h`. "√2·3" and "√(r − 1)r" (PDF 194, no visible bar) are set over the
  whole denominator, `\sqrt{2\cdot 3}`, `\sqrt{(r-1)r}`, as the only sensible extent; and the
  footnote ‖ (PDF 188) radical over a built-up fraction is `\sqrt{\frac{n-1}{2\Sigma v^2}}`.
- "½" exponent of M′ (PDF 194) as `\frac{1}{2}`; "½Θ" in footnote (PDF 190) as `\frac{1}{2}\Theta`.
- "lim" with "α = 0" beneath (PDF 198): `\lim_{\alpha=0}` (conventions: as printed).
- ν (PDF 197-198) read by shape (pointed bottom), as against the residuals v₁, v₂ (PDF 194)
  and v in footnote ‖, read as Latin v. κ in the footnote integrals (PDF 190): x-height, no
  ascender.
- "co-ordinates" (PDF 198) is split at a line end as "co-|ordinates"; elsewhere the article
  writes "coördinates". Kept "co-ordinates" with the hyphen (the hyphen could be the line
  break's only; reviewer may prefer "coordinates").
- "a posteriori" (PDF 189 footnote) is roman in the print: no `em`. Book and journal titles
  in footnotes and text are `pubtitle` (Theorie der Beobachtungsfehler, Calcul des
  Probabilités, Mathematische Annalen, Wahrscheinlichkeitsrechnung, Logic, Die Prinzipien
  der Wahrscheinlichkeitsrechnung, Encyklopädie, Traité des Assurances sur la Vie,
  Jahresbericht der Deutschen Mathematiker-Vereinigung). Dodd's own article title is a `q`
  so that the printed comma stays inside the quotation marks.
- "1/2" in text (PDF 197) and similar fractions with a solidus: `1/2`, `w/n`, `2a/b`.
- Degree sign: `<degree/>`.

## Renumbered divisions

None. Sections 1-6 are the chapter's sections 1-6 (PreTeXt prints N.1 ... N.6):
dodd-1913-section-introduction, -root-mean-square, -m-and-bm, -median, -geometric-mean,
-weighted-mean. The article makes no reference to its own sections.

## Conventions to add

- A labelled list of assumptions or axioms that the text cites by number: narrow `dl`,
  titles without the period, cited with `xref text="title"` + the printed period.
- A display printed inside a footnote: inline `m` with `\displaystyle` (no `md` in `fn`).
- An unbalanced quotation mark in the original: `<lq/>` / `<rq/>`.
- Script-size a/α that the scan cannot resolve: as in this entry, read as the letter the
  full-size text uses for the same quantity, and list it for the reviewer.

## References to other entries

None.

## After the AI review (20 December)

Two reviews (Claude: no findings; Codex: 13 findings). Every point checked on the scan.

### Fixes

- PDF 190, after (2): "This is not a new theorem." begins flush left after the display, so it
  continues the opening paragraph of § 2; joined into the paragraph before (checked on the scan).
- PDF 192, after (8): "Now, if (7) did not need to be satisfied" begins flush left; joined into
  the paragraph before (checked on the scan).
- PDF 199, footnote †: Dodd's article title, "The Least Square Method grounded with the aid of
  an Orthogonal Transformation," is now `articletitle` instead of `q` (the printed comma kept
  inside) (checked on the scan).
- PDF 190 "anommalies" and PDF 192 "quadraut": already kept as printed; added
  `<!-- As printed: ... -->` comments (checked on the scan: "anom-" ends the line and "malies."
  begins the next; the n of "quadraut" is a turned letter, unlike the u earlier in the word).

### Points for the reviewer

- PDF 195, first display after "the integrand for P_α′ is least": at about 2400 dpi there is
  still no visible slash between "]²" and "b²" in the exponent of e, only a gap; the same
  exponent three lines below shows "/b²". The slash may have faded (slashes are faint across
  this scan) or may be missing in print. Left with the slash (`/b^2`); please decide.

### Not changed

- PDF 190 "anommalies", PDF 192 "quadraut" (Codex: read "anomalies", "quadrant"): false alarms;
  the print has the double m and the turned n. Kept as printed (listed above under "What looks
  wrong in the original").
- PDF 190, footnote †: the two integrals are a display in print; a PreTeXt `fn` cannot hold a
  display, so they stay inline with `\displaystyle`.
- PDF 188, footnote ¶: the unpaired printed quotation mark before the Kries title stays `<lq/>`.
- PDF 189 Definition, PDF 196 Example, PDF 200 Corollary acquiring numbers; PDF 191 figure
  getting a generated label; PDF 199 xref to Theorem 3 printing the book's number: numbering
  from PreTeXt's shared block counter, being settled volume-wide.
