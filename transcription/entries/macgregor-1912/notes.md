# Notes: macgregor-1912

Entry: MacGregor, "Three-dimensional Chains and the Associated Collineations in Space",
printed pp. 1–13, PDF 3–15. File `source/entries/macgregor-1912.ptx`.

## What was done

- Pass 1: read the OCR (`./scan pagetext 3 16`) and every page image; manifest in `manifest.md`.
- Pass 2: prose from the OCR, checked line by line against the page images; mathematics,
  type symbols, italics and every doubtful word from the images, zoomed where needed
  (zooms in `zoom/`). Page comments `<!-- page N (PDF N+2) -->` at each printed page.
- Pass 3: `./scan validate`: clean, and every reference has its target. No HTML or PDF
  build (not this job's).
- No macros added to `main.ptx`; no figures.

Counts: 2 sections, 14 subsections, 9 subsubsections, 11 propositions (properties I–XI),
2 definitions, 34 theorems, 1 proof, 1 display (PDF 5, two `mrow`), 6 footnotes.
Displays per page: PDF 5 has the one display; no other page has one.

## Renumbered divisions

| Printed | PreTeXt | xml:id |
| --- | --- | --- |
| § 1 | Section 1.1 (if the chapter is numbered 1) | macgregor-1912-section-definitions |
| § 2 | Section 1.2 | macgregor-1912-section-classification |

References to them inside the entry ("(§ 1)", "(§ 2)" on PDF 4; "in § 1" in the footnote on
PDF 7) are `xref`s with `text="custom"` and the printed words.
The unnumbered headings "Fundamental Properties of Three-Chains", "Perspective
Collineations in Space" and the bold run-in "Type …" heads become numbered subsections and
subsubsections (PreTeXt numbers them; the original does not).

## Judgments for the reviewer

1. **Introduction heading (PDF 3).** A chapter's `introduction` cannot carry a title in
   PreTeXt, so the printed heading "Introduction." is not shown. Making it a section
   instead would have pushed § 1, § 2 to sections 2 and 3. Recorded in a comment.
2. **Structure of § 2 (PDF 6–15).** Each bold run-in head "Type […]." / "Type […]h." is a
   division (subsection), since the theorems below it cannot sit in a `paragraphs`. The
   types after the centred heading "Perspective Collineations in Space" (PDF 12), including
   the "remaining types" of PDF 13–15, are subsubsections inside a subsection of that name,
   since the print gives no other heading that ends that group. So run-in heads of the same
   typography are subsections before that heading and subsubsections after it.
3. **Closing summary and address (PDF 15)** form the `conclusion` of § 2.
4. **Fundamental properties I–XI** are `proposition`s titled "I" … "XI" (PreTeXt prints
   "Proposition 1.1.1 (I)"). The citations "(III)", "(VIII)", "(IX)", "(I)" are
   `xref`s with `text="custom"` to them.
5. **"Definitions.—" (PDF 4)** is a `definition` block, so PreTeXt prints the singular
   "Definition". "Definition.—" on PDF 5 likewise.
6. **Italic statements set as theorems.** Every unnumbered italic statement of § 2 is a
   `theorem` (reviewers' standing rule), and the arguments after them are plain paragraphs.
   VIII (PDF 5) has a printed "Proof.—" and is a `proof`. In three theorems the original
   sets the end of the sentence in roman, but it is inside the theorem here, so it is set
   in italic: PDF 6 ", since point and planar chain are dual notions."; PDF 7 "(I)* (cf.
   Theorem II (B))"; PDF 5 and PDF 8 the citations "(B)". On PDF 14 the words
   "(elliptic)", "(about)" are upright in the italic statement.
7. **Type symbols** ([1, 1, 1, 1], [(2, 1), 1], …) and the subtype letters h, e, h-e are
   plain text. In the headings they are bold upright; in italic text, italic; on PDF 9
   ("hyperbolic of Type [2, 1, 1]") and PDF 10 ("under Type [2, 1, 1]h") the digits or the
   letter are italic inside roman text. That typographic detail is not kept.
8. **Italic designations** such as "hyperbolic of Type [1, 1, 1, 1], or Type [1, 1, 1, 1]h"
   (PDF 8–9, 10, 11, 13, 14) are `<em>`, matching the print. On PDF 9 "hyperbolic of Type"
   is roman and is left plain.
9. **References to divisions of this entry** are `xref`s: "Type [(1, 1, 1), 1]" (PDF 13) →
   macgregor-1912-type-111-1; "the corresponding theorem under Type [2, 1, 1]h" (PDF 10) →
   macgregor-1912-type-211-h; "the elliptic collineations of Type [1, 1, 1, 1]" (PDF 11) →
   macgregor-1912-type-1111-e. Type names that only name a kind of collineation are not
   linked.
10. **References (A) and (B)** are to J. W. Young's papers, which are not in this volume:
    plain text, including "(A, p. 42)" and "Theorem II (B)".
11. **Journal titles in footnotes** (`Memorie della R. Accademia delle Scienze di Torino`,
    `Kansas University Quarterly`) are printed in roman but are `pubtitle` by the
    reviewers' rule. *Annals of Mathematics* is italic in print. Quoted article titles are
    `articletitle`, with the final period kept inside, as printed.
12. **Closing address** "University of Kansas, June, 1911." (small capitals, two lines) is one
    paragraph.
13. **Stamp.** A perforated "Stanford Library" stamp crosses the first lines of PDF 4 ("the
    notion …", "by making …", "considers …"); the words are legible through it.
14. **Specks, not misprints.** "ljnear" (PDF 5, last line of the proof of VIII), "contajn"
    and "thaț" (PDF 11, first theorem), "a_three-chain" (PDF 11) come from dirt marks on the
    scan, a dot under or beside an ordinary letter (zoomed at 600 dpi). Transcribed "linear",
    "contain", "that", "a three-chain".

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 3: "Segré" with an accent in the text; the footnote has "C. Segre".
- PDF 8: "a pair of conjugates lines".
- PDF 11: "by the principal of duality" (elsewhere "principle").
- PDF 12: "Type [(1, 1, 1) 1]" in the heading, with no comma after ")"; PDF 13 cites it as
  "Type [(1, 1, 1), 1]".
- PDF 12: "The intersection of P″ and P′Q′ is the point P″": the first P″ probably should be
  the plane lP″.
- PDF 14: "pointwise invarient".
- PDF 14: "a collineation of Type [(1, 1), (1, 1]": the closing parenthesis is missing (600 dpi zoom).
- PDF 15: "[2, 2] [(1, 1), 1, 1]": no comma between the two types.

## Unreadable

Nothing.

## Look-alike letters

α, β (PDF 11, 13, 15) and π (PDF 8, 14) are plainly Greek at this resolution. The Fraktur ℭ
is `\mathfrak{C}`, following the conventions file.

## Conventions to add

- Segre symbols of collineation types ("Type [(1, 1), 1, 1]h") are written as text, not
  mathematics, with the subtype letter as plain text.
- A planar chain written between bars, |QQ′S′A|, is `\lvert QQ'S'A\rvert`.

## After the AI review (20 December)

Two reviews (Claude: no findings; Codex: eleven). Every Codex finding was checked on the scan.

### Fixes

- PDF 13–15: the types after "The results for the remaining types …" (Type [(1, 1), 1, 1]
  through Type [(3, 1)]) were nested under "Perspective Collineations in Space". The
  centred heading introduces only the homology [(1, 1, 1) 1] and the elation [(2, 1, 1)];
  the remaining types are not perspective collineations, and the print sets their run-in
  heads exactly like the earlier Type heads of § 2. They are now subsections of § 2 after
  the perspective subsection (ids unchanged; an XML comment records why). Checked on the scan.
- PDF 4 and PDF 6: "suggested in the introduction" and "cited in the introduction" are now
  `xref`s to the chapter's introduction with the printed words as text, as for "§ N".
  Checked on the scan.
- PDF 7 (twice), PDF 14: the upright "(B)" citations and the upright "(elliptic)", "(about)"
  inside italic statements are now recorded in XML comments (PreTeXt has no upright markup
  inside a statement). Checked on the scan.
- PDF 15: the two-line, small-capital layout of the closing address is recorded in an XML
  comment; the address stays one paragraph. Checked on the scan.

### For the reviewer

- The restructuring above is a reading of the hierarchy (the print has no heading that
  closes the perspective part). Revert to the nested form if you prefer to follow the
  print's silence literally.
- PDF 4: the run-in head is plural, "Definitions.—" (one block defines linearly related
  points, lines, planes and the three-chain); the untitled `definition` shows the singular
  label. A title "Definitions" would print as "Definition 1.1.1 (Definitions)". Left as is.
- PDF 6: in the second "theorem of frequent application" the clause "since point and planar
  chain are dual notions" is roman (the reason, not the statement). It stays inside the
  statement, with the XML comment already there; it could instead be moved out into a
  following paragraph.

### Not changed

- PDF 3, heading "Introduction.": PreTeXt allows no title on a chapter's introduction
  (schema: IntroductionCompanion); the heading is recorded in an XML comment.
- PDF 6–15, run-in "Type …" heads as titled subsections: a structural choice recorded in the
  manifest, so each type can be reached in the HTML.
- PDF 7, "(A, p. 42)": a plain-text reference to another work, not an xref.
