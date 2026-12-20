# Notes: hildebrandt-1912

Entry: Hildebrandt, printed pp. 81–83, PDF 83–85, in `source/entries/hildebrandt-1912.ptx`.

## What was done

- Pass 1: read the three pages with the OCR text; manifest in `manifest.md`.
- Pass 2: prose from the OCR, checked line by line on 260-dpi zooms; every formula and
  relation sign read from zooms (600 dpi for the relation signs and the doubtful places on
  PDF 83–85). Page comments for pp. 81, 82, 83.
- Pass 3: `./scan validate` clean; every reference has its target.
- Displays per page, scan vs file: PDF 83 3/3, PDF 84 6/6, PDF 85 8/8 (the first display
  of PDF 85 is one `md` of two `mrow`s). Footnotes: 7/7.

## Conventions to add

- **Relation printed as a double bar above < or >** (⪙, ⪚; zoom PDF 83 "P ⪚ p_e", "⪙ e/2";
  PDF 84 first display). This article uses it for every "less/greater than or equal" except
  one: the first display of PDF 84 prints an ordinary ≦ (bars below) beside two of the
  bars-above signs, at 600 dpi plainly different glyphs. Since the article prints both, they
  are kept apart: ≦ is `\leqq` (as the conventions say), the bars-above sign is a new macro
  `\eqoverlt` / `\eqovergt` (`\mathrel{\overset{=}{\lt}}`, `\gt`) added to `main.ptx`.
  The reviewer may prefer to fold both into `\leqq`/`\geqq` (same meaning); a book-wide
  decision is needed, and the census's "≦" on PDF 189 should be checked for which form it is.
- **Author's limit sign `L` with `n` beneath** (footnote ‡, PDF 83: "L_{n=∞} by L_n"):
  `L_n` inline, `\mathop{L}\limits_{n}` in displays, as printed.
- A sum set with its index beneath inside a line of text (PDF 85, "∑_p |x_p|^m is
  convergent"): `\sum\limits_{p}`.
- Place and date at the end of an article: a closing `p` "Ann Arbor, Mich., March, 1912."
  (small capitals as ordinary case). No other entry had set a precedent.

## Looks wrong in the original (kept as printed; confirmed on zooms)

- PDF 84, footnote *: "Riess" (for Riesz).
- PDF 85, first display, second line: the last sum has `|x|^m`, with no subscript p
  (the sense wants `|x_p|^m`). Kept.

## Judgments for the reviewer

- PDF 83–85: subscript `e` of `p_e`, `n_e` is several times printed damaged, looking like ι or
  a dot ("p_ι", "n_ι", e.g. PDF 84 "P ⪚ p_1 = p_e", "P ⪚ p_e,"; PDF 85 "n ⪚ n_e"). Read as
  `e` throughout from the undamaged instances.
- PDF 85, second display after (3), right side: the opening bracket before
  `\sum_p |x_p|^m` is printed as a thin upright stroke with no visible serifs; read as a
  damaged `[` (it pairs with the `]^k` that follows).
- PDF 85, last display: the subscript of `x_p` on the right is broken (looks like ν);
  read as `p`.
- PDF 85, first display, second line: a small speck to the upper right of the first Σ;
  taken as a blemish, not a prime.
- PDF 83: a stray mark before "follows" in the second display ("lfollows" in OCR) and a
  dot in "sequence.of" (PDF 83), "on.the" (PDF 84): specks, not transcribed.
- "(1′)" is named in the text but has no display; references to it are `xref`s with the
  printed text "(1′)" to the paragraph that defines it (`hildebrandt-1912-p-extension`).
  References to (2), (3) are plain `xref`s to the numbered displays (PreTeXt prints its
  own chapter-based numbers).
- "the corollary above" (PDF 84) is an `xref` with custom text to the corollary.
- The unnumbered Corollary and Theorems I, II are `corollary`/`theorem` blocks; the
  arguments after them are plain paragraphs (no "Proof" is printed).
- The display on PDF 83 "L Σ |x_np| = Σ |x_p|   follows   L Σ … = Σ …," is one display
  with `\text{follows}`, as printed on one line. The pair on PDF 85 separated by "and" at
  the left margin is two displays with "and" as text between them.
- The inline sums in the prose are printed as a text-size Σ with subscript p: `\sum_p`.

## Renumbered divisions

None (the article has no divisions).

## Unreadable

Nothing.

## After the AI review (20 December)

Two reviews (Claude: no findings; Codex: four). Each place was checked on the scan.

### Fixes

- PDF 84, Theorem II, equation (1): the display ends with a comma and "where m > 0, and
  k = 1/m …" starts at the left margin without indent, continuing the same sentence. The
  paragraph break after (1) is removed; the `xml:id` `hildebrandt-1912-p-extension` (target
  of the references to (1′)) now sits on the merged paragraph. Checked on the scan.
- PDF 84 footnote * ("Riess") and PDF 85 first display, second line (`|x|^m`): the misprints
  were already kept as printed and listed above; they now also carry an
  `<!-- As printed: ... -->` comment in the source. Checked on the scan.

### Points for the reviewer

- PDF 85, first display, second line: the small mark to the upper right of the first Σ
  (Codex: "prime-like"). At 6× it is a small tick at mid-height of the Σ; a prime makes no
  sense there. Still transcribed as a blemish (no prime); please confirm.
- PDF 85, second display after (3), right side: the opening delimiter before
  `\sum_p |x_p|^m` is a thin upright stroke with no arms, unlike the other `[` in the same
  line. Kept as a damaged `[` (it pairs with the following `]^k`); please confirm.

### Not changed

- PDF 83, second display: the dark upright mark before "follows" (Codex, low confidence).
  At 8× it is a stray ")"-like mark standing alone between the two formulas, with nothing
  for it to close; a blemish, already noted above. False alarm.
