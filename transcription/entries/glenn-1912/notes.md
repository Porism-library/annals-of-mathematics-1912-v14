# Notes: glenn-1912, Theorems on Reducible Quantics (O. E. Glenn)

Printed pages 27–41, PDF pages 29–43.  File: `source/entries/glenn-1912.ptx`.

## What was done

- Pass 1: read every page image (PDF 29–43) beside the OCR (`./scan pagetext`); manifest in
  `manifest.md`.
- Pass 2: prose taken from the OCR and checked sentence by sentence against the page images;
  all mathematics read from zooms (300 dpi, 600 dpi where a subscript was doubtful), in
  `zoom/`.  The OCR of the mathematics was useless (as the survey warned) and was not used.
- Pass 3: `./scan validate` is clean, and every reference has its target.  No HTML or PDF build
  (that is for the worker/reviewer).
- Display count checked page by page against the scan: p.27: 2, p.28: 4, p.29: 3, p.30: 10,
  p.31: 9, p.32: 8, p.33: 4 (+ table), p.34: 6, p.35: 5, p.36: 6, p.37: 6, p.38: 6, p.39: 6,
  p.40: 6 (+ one in footnote, see below), p.41: 2.  The file has the same.

## Structure

- `chapter` with `<author>O. E. Glenn</author>`; four `section`s for § 1–§ 4.
- The italic statement of the Gauss–Eisenstein theorem in § 1 (PDF 29), which has no heading, is a
  `theorem` (standing rule); PreTeXt gives it a heading and a number the original lacks.
- Theorems 1–8 and Corollaries 1–5 are `theorem` / `corollary`.  No "Proof" is printed anywhere,
  so the arguments are plain paragraphs after the blocks.
- Corollaries 1 and 2 (PDF 33) are set in roman type in the original; PreTeXt sets them italic
  like the others (typography).
- Equations (1)–(33) are numbered `md` (multi-line ones hold `aligned`, after the Baker convention);
  (17)/(18) and (27)/(28) are each one `md` of two numbered `mrow`s.  PreTeXt prints its own
  numbers (chapter.n); each printed number is in an `<!-- Original: (n) -->` comment.
- References "theorem (6)", "corollary 4", "Corollary 2", "theorem 8", etc. are `xref`s with PreTeXt's
  default text ("Theorem N.k"), as the skill allows; "[Th. 4, 5]" (PDF 29) keeps the printed words as
  custom link text.  "§ 2" etc. are `xref text="custom"` per the conventions.
- "Philadelphia, Pa." (small capitals, PDF 43) is a closing `p` in § 4.
- The table on PDF 35 has no number or title: a bare `tabular` after the paragraph that introduces it;
  its third column head is two `line`s as printed.

## Renumbered divisions

| Printed | PreTeXt | xml:id |
|---|---|---|
| § 1 | Section (chapter).1 | glenn-1912-section-introduction |
| § 2 | Section (chapter).2 | glenn-1912-section-generalization |
| § 3 | Section (chapter).3 | glenn-1912-section-resolution |
| § 4 | Section (chapter).4 | glenn-1912-section-further-conditions |

The section numbers keep their last component; the chapter prefix is PreTeXt's.  Theorems,
corollaries and the unheaded Gauss–Eisenstein theorem share PreTeXt's block counter, so
"Theorem 1" is not printed as 1 (see the Original comments).

## Notation and judgments for the reviewer

1. **The zero-run subscripts** (PDF 31–34): the author writes a run of k zeros under a small brace with
   k above it.  Rendered with a new macro `\zerorun{k}` = `\overbrace{0\ldots0}^{k}`.  The printed braces
   vary in length ("0…0", "0……0"); this is typography and all are written the same.  In (7) and
   elsewhere a subscript such as "1m+n−1" between two runs is written as printed, without spaces
   (`1m+n-1`), meaning the indices 1 and m+n−1.
2. **φ with subscript x₁/x₂** (PDF 36–42): the coefficient forms are φ_{j x₁/x₂}; the stroke between
   x₁ and x₂ is clear on PDF 37, 41, 42 and in the footnote of PDF 41 ("φ₁x₁/x₂" at full size), but faint or
   invisible on PDF 36 (first term of f₃ₘ, and in (12)).  Written `\varphi_{j\,x_1/x_2}` everywhere,
   on the evidence of the clear places.  Please check PDF 36.
3. **φ_{k−rᵢ}** (PDF 36 on): written as printed, `\varphi_{k-r_i}` (φ_k at x₁/x₂ = −rᵢ, as the text on PDF 37 says).
4. **Zero superscripts** α⁰, β⁰, γ⁰ (PDF 33) and α°, β° (PDF 34): on PDF 34 the superscript looks like a
   small circle rather than a zero; footnote 5 says it is a zero superscript, so all are written `^0`.
5. **Footnote marks on displays**: the mark * after the closing brace of the interval I (PDF 32), after
   the period of Corollary 2's display (PDF 33), and after "(c_{m00} = 1)" (PDF 36) belong to displays; a
   `fn` cannot go inside `md`, so each `fn` follows its display immediately.  For I, the starred c
   inside the braces (*c) is the author's notation and is kept as `{}^*c`; the * after the brace is
   taken to be the footnote mark (the footnote speaks of "the starred number").  Same notation in L (PDF 34),
   which has no footnote.
6. **Footnote with a display** (PDF 42): the centred line "1, 2, 3, ⋯, m − 2, m − 1" inside footnote 11 is
   inline `<m>`, since a footnote can hold no `md`.
7. **Footnote 1** (PDF 29) has three paragraphs; a `fn` holds no `p`, so they are run together.
   Article titles in quotation marks are `<q>`, journals and books `<pubtitle>`.
8. **ν, not v**: in (30) "ν_k q", in (2) etc., and in Corollary 5 "q^ν (ν = 3, …)" (PDF 42, 43), the glyph is
   pointed at the bottom: ν.
9. **τ_{μ0}** in footnote 10 (PDF 41): τ (Greek), consistent with τ_{μk} on PDF 42.
10. **C capital** in (12) and the notation after (14) (PDF 36, 37), against lower-case c_{m00} in the
    display before footnote 7: kept as printed.
11. **Σ with r beneath** in (4) (PDF 30), printed small: written `\sum_r`.
12. **"mod"** written `\ (\mathrm{mod}\ q)` throughout (italic "mod" inside the italic theorems is
    typography).
13. **≢** (three bars crossed, PDF 31–42) written `\not\equiv`.
14. **"4.3", "3.2", "2.1"** in (21): products written with the printed period.
15. The stray mark after "that" in footnote 5 ("that, a number", PDF 33) is a speck under the t at 400 dpi:
    left out.
16. A stray dot in the first binomial of (8) ("p − μ ." in the lower entry, PDF 33) looks like a speck:
    left out.  Please check.
17. A dot below "(mod q)" after (33) (PDF 42) is not a period (the sentence goes on: "is incongruent to
    zero"): left out.
18. "Let" (PDF 36, first letters damaged) and "obtained" (PDF 36, end of Theorem 3, e damaged) are
    transcribed as words; "= ν₁ + ν₂ + ⋯" (PDF 35): the second ν's subscript is damaged, read as 2.
19. "μ ∔ ν" (PDF 32, "for a particular i of the set μ, ⋯, μ + ν"): a speck over the plus; read as +.
20. "−− 5 + β" (PDF 40): a minus sign printed in two pieces; written −5 + β.

## Looks wrong in the original (kept as printed; confirmed on zooms)

- PDF 32: "from the hypothesis of he theorem" (for "the").
- PDF 32: the display "a_{…1m−1…} ≡ (mod q)" has no 0 after ≡.
- PDF 39, (21): "(a_i − k + 2)" with Latin a, where α_i elsewhere in the line (600 dpi zoom: clearly a).
- PDF 39, (20): first line "x^{α_i−1}y" with no subscript i on y (other terms have yᵢ).
- PDF 39 Theorem 8: "if conditions (28)" precedes the two displays (27), (28).
- PDF 42: "each term of (28), k = 1" and footnote "in (28), k = 1": (28) is the condition with κ; kept.
- Corollary headings: "Corollary 3." has a period where the others have a colon (typography, not kept).

## Conventions to add

- `\zerorun{k}` (`\overbrace{0\ldots0}^{k}`) for Glenn's brace-counted runs of zeros in subscripts.
- "(mod q)" written `\ (\mathrm{mod}\ q)` rather than `\pmod{q}` (which adds a wide space).
- ≢ written `\not\equiv`.
- A place-and-date line at the end of an article ("Philadelphia, Pa.") as a closing `p`.
- An untitled, unnumbered table: a bare `tabular` (validates).

## Not settled

Nothing unreadable.  Items 2 and 16 above are the ones most worth a look.

## After the AI review (20 December)

Two AI reviews (Claude, Codex) of PR 9.  Every finding was checked on the scan (400 dpi crops) before
anything was changed.

### Fixes

- PDF 30, (2), the sentence after it and the factorization display: the subscript of f is printed with a
  small low separator between p and N, the same mark as the commas in the summation subscript
  "j₁, …, j_p" on the same line.  `f_{pN}` → `f_{p,N}` (three places).  Checked on the scan.
- PDF 42, (33): five lines with one number and a brace carrying "(mod q)" were an `array`; now
  `\left.\begin{aligned} … \end{aligned}\right\}` inside the numbered `md`, each line starting at the
  left as printed (volume convention: one number, several lines → `md` holding `aligned`).  Checked on
  the scan.

### For the reviewer

- PDF 36, the first term φ_{0 x₁x₂} of the expansion of f₃ₘ and the left side of (12) φ_{r x₁x₂}: at
  high zoom there is no stroke between x₁ and x₂ in either place (the second term φ_{1 x₁/x₂} on the same
  line shows a faint one).  Either the stroke failed to print or it was never set.  Still written
  `x_1/x_2` on the evidence of the clear places (PDF 37, 41, 42).  If the reviewer counts a missing stroke
  as a misprint, these two become `x_1x_2` with an "As printed" comment.
- PDF 33, (8), lower entry of the first binomial "p − μ .": the dot is a round, well-inked mark set
  apart from μ, like a period.  It cannot be told from a speck on the scan; still left out.  If it is a
  printed period, the volume rule would keep it as printed.
- φ: every φ looked at (PDF 36, 42) is the open curly form, so `\varphi` throughout agrees with the
  shape rule; no stroked φ seen.

### Not changed

- The theorem and corollary references ("theorem (6)", "corollary 4", "theorem 8", etc., PDF 30, 37–40,
  43) are `xref`s whose default text gives PreTeXt's numbers: numbering from the shared block counter,
  being settled volume-wide.
- PDF 29, footnote 1: its three paragraphs are run together, since a PreTeXt `fn` holds no paragraphs.
- PDF 42, footnote 11: the centred line "1, 2, 3, ⋯, m − 2, m − 1" stays inline `<m>`, since a `fn`
  can hold no display (both reviews raised this).
