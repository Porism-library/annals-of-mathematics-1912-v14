# Notes: rice-1913

L. H. Rice, "Continuant Expressions for √(a²+b) and (√(a²+b)+a)ⁿ", printed pp. 139–142,
PDF 141–144.  File: `source/entries/rice-1913.ptx`.

## What was done

- Pass 1: I looked at all four page images, read the OCR (`./scan pagetext 141 144`) and
  the library's OCR at the uncertain places, and wrote `manifest.md`.
- Pass 2: I checked the prose against zooms of every paragraph. I read every display
  from zooms at 260–300 dpi, and the Ramus footnote at 430–600 dpi.
- Pass 3: `./scan validate` is clean, and every reference has its target. I did not
  build HTML or PDF.
- Displays per page, original against file: PDF 141: 3 = 3; PDF 142: 5 = 5;
  PDF 143: 5 = 5; PDF 144: 0 = 0.
- No macros were added to `main.ptx`. There are no figures.

## Renumbered divisions

None: the article has no divisions. The labels of its equations change, though:

| Printed | PreTeXt | `xml:id` |
| --- | --- | --- |
| (1) | chapter.1 | `rice-1913-equation-expansion` |
| (A) | chapter.2 | `rice-1913-equation-continuant-power` |
| (B) | chapter.3 | `rice-1913-equation-continued-fraction` |

Every reference to them is an `xref`: "(1)" twice on PDF 143, and "equation (B)" on PDF 144.

## Judgments for the reviewer

1. **Radical overlines** (all pages): the scan's vinculum is faint and breaks off at
   different points. Sometimes it seems to stop over b, sometimes it seems to run past
   "+ b" (for example, the title on PDF 141 and the first line of (A) on PDF 143). In every
   place the radicand is read as a²+b (a²+4b in the Ramus display, PDF 142), and it is
   written `\sqrt{a^2+b}`.
2. **Dot after b in (A)** (PDF 143, the fourth row of the continuant of order n+1): the
   page prints a centred dot after "b", in the column of the last dot of the row of dots
   below it. It is kept as `\cdot` in a sixth column. It may be a printer's mark of
   continuation or a speck. Please check it on the image.
3. **Stray mark after b** (PDF 143, the a < 0 display, the third row of the first
   continuant): a tiny comma-like speck sits low after "b". It is read as a blemish and
   left out.
4. **Position of the row of dots** in each continuant: cells were picked to put the
   dots roughly where the page prints them (under the last two entries of the row above,
   and one beyond). This is typography and approximate.
5. **The long fraction** (PDF 142): the numerator is set on two lines, the second set to
   the right, as `\begin{array}{r}`. The "= …/2," line is a second `mrow`, aligned after
   the end of the fraction.
6. **(1) and (A)** each have one number for two lines, written as `aligned` inside a
   numbered `md` (the conventions' rule). The first display on PDF 141 (unnumbered, two
   lines) uses two `mrow`s.
7. **Continued fraction (B)**: written in the old notation as printed,
   `\frac{b}{2|a|+}\,\frac{b}{2|a|+}\,\cdots`.
8. **The italic statement** on PDF 141 ("if the positive integral powers … positive or
   negative") is in the middle of a sentence ("We shall first show that …"). It is not set
   as a theorem, so it is marked `<em>`, with the mathematics outside the `em`.
9. **Title**: the final period after (√(a²+b)+a)ⁿ is dropped. The `$…$` of the
   placeholder became `<m>`. Validation asked for a `shorttitle` (a title containing
   math), so I added `<shorttitle>Continuant Expressions</shorttitle>`. The original does
   not print it; its running head is the full title.
10. **Closing place and date** (PDF 144): printed on two lines, "Syracuse University,"
    in small capitals, then "October 29, 1912". It is set as one plain paragraph in
    ordinary case, with a comment recording the layout.
11. **Footnote asterisks**: the Ramus mark is printed after the comma ("Ramus,*"), and
    the `fn` is placed there. The Muir mark follows "Muir".
12. **"Anvendelse"** (PDF 142, footnote): at 600 dpi the last letter looks much like
    a c. In this worn type it is the same shape as the final e of "convergerende" on the
    same line, so I read it as e. The library's OCR also reads "Anvendelse".
13. **Chrystal reference** (PDF 144): the image shows "Exs. XXXI" (the Tesseract OCR
    reads XXXII). Transcribed XXXI.

## What looks wrong in the original (kept as printed)

- PDF 142, Ramus footnote: **"hoven"**. The Danish title has "Loven" (the law). The
  zoom shows a clear h.
- PDF 142, Ramus footnote: **"Brōker"**, an o with a straight bar over it, where Danish
  has "Brøker" (the same footnote prints "Kjøbenhavn" with ø). It is kept as ō. A reviewer
  may prefer ö, if the bar is two fused dots: at 600 dpi it looks like one straight bar.

## Unreadable

Nothing.

## Conventions to add

- **Continuants**: `\left|\begin{matrix}…\end{matrix}\right|_{k}`, with the order as a
  subscript on the closing bar and the trailing ". . ." as a row of `\cdot` cells.
- **Lettered equation labels** (A), (B): numbered `md`s, with
  `<!-- Original: (A) -->`. PreTeXt numbers them in sequence with the numbered equations.
- **Place and date at the end of an article**: one plain `p` in ordinary case, with a
  comment recording the original's line layout and small capitals.
- **Title with mathematics**: validation requires a `shorttitle`. Use the title's words
  up to the first formula.
