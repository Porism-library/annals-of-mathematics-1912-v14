# Notes: osgood-1913, "On the Uniformization of Algebraic Functions" (W. F. Osgood)

Printed pp. 143–162, PDF 145–164.  File: `source/entries/osgood-1913.ptx`.

## What was done

- Pass 1: read the OCR (`./scan pagetext 145 164`) and every page image; manifest in
  `manifest.md`.
- Pass 2: prose from the OCR checked line by line against the page images; all
  mathematics read from the images, with zooms (300 dpi, 600 dpi for doubtful
  subscripts) of every display and of every doubtful inline formula.  The zooms are in
  `zoom/`.  Page comments `<!-- page N (PDF M) -->` at each printed page's start.
- One figure cropped (`assets/osgood-1913-figure-1.pdf/.svg`, PDF 151), with an empty
  caption (the original has none) and a description.
- Pass 3: `./scan validate`: clean; every reference has its target.
- Displays counted page by page against the scan; they agree (PDF 145: 1, 146: 1, 147: 5,
  148: 6, 149: 7, 150: 5, 151: 6, 152: 8, 153: 3, 154: 5, 155: 6, 156: 4, 157: 8, 158: 2,
  159: 4, 160: 7, 161: 10, 162: 8, 163: 8, 164: 5; 109 in all).
- Counts in the file: 2 numbered theorems (I, II), 6 unnumbered theorems, 2 lemmas,
  27 numbered displays, 15 footnotes, 1 figure, 11 sections, 1 `paragraphs`.
- No macros added to `main.ptx`.

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 152 (p. 150): "on a regon of the t-plane" — "regon" is printed.
- PDF 155 (p. 153): "We are thus let to a double array" — "let" is printed ("led" on p. 154).
- PDF 155 (p. 153): "Let (a₁, b₁) (a₂, b₂), ⋯" — no comma between the first two points.
- PDF 155 (p. 153): "x = a₃, etc." — the subscript is damaged; read as 3 (its shape is a
  broken 3, and the sequence a₁, a₂ requires nothing else of the page).  Reviewer: check
  zoom `p155c.png`.
- PDF 156 (p. 154): "every point (a_l, b_l)" — the subscript is a dotless l, not i, at 600
  dpi (`p156c.png`); kept as l.
- PDF 156 (p. 154): "circumferene" is printed.
- PDF 157 (p. 155): "taking as our functions the sct (4)" — printed "sct" (a broken e, most
  likely); kept as the page shows it (`p157b.png`).
- PDF 158 (p. 156): "the function w of § 1 goe. / over into … analytic in Ts / Thus …" —
  the s and the period are transposed at the line ends; kept as printed ("goe." and "<m>T</m>s").
- PDF 161 (p. 159), eq. (1) of § 9: the second term in the braces, |χ′ₙ(z₂)|, has no
  exponent 2 (the first has); confirmed at 600 dpi (`p161e.png`).
- PDF 163 (p. 161): "the maximum value of |f(z₁) − f(z₂)| for any two points of C" — z, not ξ,
  as printed.
- PDF 164 (p. 162): "the length of the image of l_k^{(n)}" — printed l (one expects C);
  kept.

## Judgments for the reviewer

1. **Headings I. and II.** (PDF 145).  The article opens with an unnumbered introduction
   containing two headings in small capitals, "I. The Domain T, Bounded by a Circle." and
   "II. The Domain T, Bounded by the Points of a Discrete Set.", each followed by its
   theorem.  An `introduction` admits no `paragraphs` (validation refused it), and making
   them sections would shift § 1–§ 11 to sections 3–13.  They are therefore paragraphs of
   their own, `<p><alert>…</alert></p>`, inside the introduction (ids
   `osgood-1913-part-circle`, `-part-discrete`).  Text after Theorem II ("Koebe has
   collected…") stays in the introduction.
2. **Theorems I and II** are `theorem`s titled "I" and "II" (PreTeXt prints its own
   number besides).
3. **Unheaded theorems.**  Marked as `theorem` (standing rule): § 3 (PDF 150–151), § 4
   second theorem (152–153), § 5 two theorems (154, 155), § 8 (159–160) — all set in
   italics.  § 2's theorem (PDF 147) is set in **roman**, but the text introduces it as
   "the following theorem" and then says "To prove this theorem"; it is marked as a
   `theorem` too.  Please confirm.
4. **§ 4 lemma** (PDF 151): the section is titled "A Lemma"; its hypotheses ("Consider the
   functions (1) … f′(0) = 1.") are in roman and its conclusion ("These functions remain
   finite … 2𝔣².") in italics.  The whole is one `lemma`, since the conclusion depends on
   the hypotheses.
5. **Italic results left in the prose**: PDF 153 "in the region Σ̄, the functions f(z)
   remain finite" and "In the region Σ̄ the functions f′(z) also remain finite."; PDF 156
   "that ∂uₙ/∂x, ∂uₙ/∂y are finite throughout a circle concentric with C and of smaller
   radius."; PDF 158 "each of these transformations is linear."  They are run into
   sentences of the proof, so they are `em`, not blocks.
6. **§ 5 conditions (a), (b)** (PDF 154) are paragraphs of the theorem's statement
   beginning "(<m>a</m>)", "(<m>b</m>)", not a list, since each holds a display and a
   continuation; "Condition (b)" in the text is plain.
7. **φ in the headings of § 7 and § 10** (PDF 158, 162): the bold heading face prints a
   straight-stemmed ϕ, the text a curly φ for the same function.  Written `\varphi`
   throughout (clarity, one function).
8. **Koebe's constant** (PDF 151 ff.) is a Fraktur lower-case f, `\mathfrak{f}`; the
   algebraic configuration (PDF 145–146) is Fraktur A, `\mathfrak{A}`.  The area symbols
   f₁, fₙ of § 9 (PDF 161–162) are italic f, not Fraktur (compared on the same page).
9. **Bold T** (PDF 158 ff.), the image of T under t = 1/x, is `\mathbf{T}`, distinct from
   italic T.
10. **Determinant** (PDF 149): printed with two rows of five dots between the first and
    last rows; written as a 3-column `vmatrix` with dot rows.  The double arrays (PDF 155,
    156, 157) are aligned `mrow`s, the last a row of dots.
11. **Radical** (PDF 153): ρ = 2√2 h · 2𝔣² = 4√2 𝔣² h: `\sqrt{2}` both times (the first
    radical has a short overline, the second none; both have radicand 2).
12. **Closing** "Harvard University, / October 3, 1912." (PDF 164) is the last paragraph of
    § 11, on one line.
13. **Theorem references** "Theorem I/II", "§ n", "(n)", "(2) of § 7", "lemma of § 7" are
    `xref`s with the printed words as custom text.  The § 9 title holds an `xref` to § 7.
14. The figure has an empty `caption` (none printed).

## Renumbered divisions

None renamed: § 1–§ 11 are sections 1–11 of the chapter (PreTeXt prefixes the chapter
number).  Equations are numbered chapter-wide by PreTeXt, whereas the original restarts at
(1) in each §; references keep the printed labels.

## Conventions to add

- Fraktur capital A (algebraic configuration, Osgood PDF 145): `\mathfrak{A}`.
- Fraktur lower-case f (Koebe's constant, Osgood PDF 151): `\mathfrak{f}`.
- Bold upright capital for a region (Osgood's **T**, PDF 158): `\mathbf{T}`.
- An overbar on a letter (Σ̄, f̄, z̄): `\bar{…}`.
- A primed letter with a parenthesised superscript and a subscript (l′_k^{(n)}):
  `l_k^{\prime(n)}`.
- The heading face's straight ϕ for a function printed φ in the text: `\varphi`.
- A `lim` with "n = ∞" beneath in a heading or inline: `\lim\limits_{n=\infty}`.
- Headings inside an article's unnumbered introduction: a paragraph of their own,
  `<p><alert>…</alert></p>`.

## Not settled

Nothing unreadable.  Items to look at are the judgments 1, 3 and the misprint readings
a₃ (PDF 155) and a_l (PDF 156).
