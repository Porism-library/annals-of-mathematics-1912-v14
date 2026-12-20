# Notes: miller-1913

G. A. Miller, "Groups which Contain an Abelian Subgroup of Prime Index", printed
pp. 95–100, PDF 97–102.  The article fills its pages alone: it begins at the head of PDF 97
and ends partway down PDF 102, and the rest of that page is blank.

## What was done

- Pass 1: read every page image beside the OCR (`./scan pagetext 97 102`) and wrote
  `manifest.md`.
- Pass 2: wrote `source/entries/miller-1913.ptx`.  The prose comes from the OCR, checked
  against zooms of every paragraph; the mathematics comes from the zooms (600 dpi for the
  relation signs and superscripts).  Three sections (§ 1–3, numbered as PreTeXt numbers
  them), six unnumbered theorems, three footnotes, four displays (PDF 101: 3, PDF 102: 1;
  PDF 97–100 have none).  No figures, no bibliography, no new macros.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Renumbered divisions

None.  § 1, § 2, § 3 are sections 1–3.

## Judgments for the reviewer

1. **Italic theorems in running text (PDF 97, 98, 99, 100 twice, 101–102).**  Under the
   standing rule, each italic statement is a `theorem`.  The paragraph is split at the
   start of the statement ("That is," / "we have proved the theorem:" / "Hence it
   results that" / "As H is the direct product of its Sylow subgroups,"), and the
   paragraph's remainder after the statement, where there is one, starts a new `p`.
   - PDF 97: the statement begins with a lower-case "the", as printed, because it
     continues the sentence "That is,".
   - PDF 99 (`miller-1913-theorem-construction`): the first "G" of the statement is
     roman on the page.  It is included in the theorem because it is the statement's
     subject.
   - PDF 101–102 (`miller-1913-theorem-order-2h`): the statement ends at "divisible by 8."
     on PDF 102.  The next sentence, "Although this theorem was developed …", is in the
     same printed paragraph but begins a new `p` after the theorem.
   - PDF 98: "In a group of order p^m every non-invariant subgroup is transformed into
     itself by at least p of its conjugates" is printed in **roman**, not italic.  It is a
     quoted known theorem, so it was left as prose.  "The theorem in italics" in the next
     sentence refers to the PDF 97 theorem.
2. **ρ on PDF 97.**  The second paragraph prints Greek ρ, ρ′ ("index ρ", "1/ρ′, ρ′ ≦ ρ",
   "ρ′ < ρ"), plainly different from the Latin p of the first paragraph and of the rest
   of the article.  It is kept as ρ.
3. **Relation signs printed with the bars above the angle.**  On PDF 97, "ρ′ ≦ ρ" is a
   double bar over <.  On PDF 101, "α₀ ≧ 3" is a double bar over >.  Both are written
   `\leqq` and `\geqq`, the double-bar forms of the conventions.  The bars are above
   the angle rather than below it, which is a difference of typography only.
4. **Superscript α (PDF 99, and the display on PDF 101).**  On PDF 99, the exponent in
   "order p^α" (printed twice) is too small to tell a from α by its shape.  It is written
   α because the same paragraph goes on to say "it results that α = 1", with a full-size α.
   The exponents in the display h = 2^{α₀}p₁^{α₁}… on PDF 101 are likewise tiny.  They are
   written α₀, α₁, …, α_λ, as the text that follows names them with full-size α.
5. **"3.2^{λ+1}" (PDF 102, in the theorem).**  The page prints a baseline period between
   3 and 2^{λ+1}, meaning a product.  It is written `3 \cdot 2^{\lambda+1}`, because "3.2"
   would read as a decimal.  Please confirm (see Conventions to add).
6. **Fractions in the γ display (PDF 102).**  The coefficients 1 over 2! and 1 over 3!
   are set small, and the fraction bar is hardly visible on the scan.  They are written
   `\frac{1}{2!}` and `\frac{1}{3!}`.
7. **"is α, β, where α > 1" (PDF 100).**  The isomorphism is printed as "α, β" with no
   parentheses, unlike the "(1, α)" in the theorem below it.  It is transcribed as printed.
8. **Dots.**  The dots in "p₁, p₂, · · ·, p_λ" and in the displays are centred, written
   `\cdots`.
9. **Footnote marks.**  The original's asterisks become PreTeXt footnotes.  The two
   journal titles in footnotes are `pubtitle`.
10. **"Introduction" (PDF 100).**  In "the theorem proved at the end of the Introduction",
    the word is an `xref` to `miller-1913-section-introduction`, with the printed word as
    link text.

## Looks wrong in the original (kept as printed)

- PDF 98, § 2: "the order of the cental quotient group of G is ip": "cental" for
  "central", confirmed on the zoom.

The OCR's "preceeding" (PDF 99), "IXvery", "facet", "italies" and the like are its own
errors.  The page prints the right words.

## Conventions to add

- A product printed as a baseline period between numbers ("3.2^{λ+1}", Miller PDF 102):
  `\cdot`.
- ≦ and ≧ printed with the double bar *above* the angle (Miller PDF 97, 101):
  `\leqq`, `\geqq`, like the ordinary double-bar forms.

## Unreadable

Nothing.

## After the AI review (20 December)

Two reviews (Claude, Codex).  Every finding was checked on the scan.  Nothing in the
text needed fixing, so `source/entries/miller-1913.ptx` is unchanged.

### Fixes

None.

### Points for the reviewer

- **⋜ and ⋝ (PDF 97 "ρ′ ⋜ ρ", PDF 101 "α₀ ⋝ 3"; checked on the scan).**  The Claude
  review is right about the shape: both signs have the double bar *above* the < or >
  (U+22DC, U+22DD), not below it as in ≦ and ≧.  conventions.md writes relation signs by
  shape, but amssymb and MathJax have no macro for these two signs.  The options are to
  keep `\leqq`/`\geqq` (same meaning, recorded here) or to write
  `\mathrel{\unicode{x22DC}}` / `\mathrel{\unicode{x22DD}}` (MathJax only; it breaks the
  LaTeX build unless a macro is defined).  They are left as `\leqq`/`\geqq` until you rule
  on this.  The sign may be an ordinary ≦ set upside down.  If it is, it is a misprint to
  keep as printed, which argues for the Unicode form.

### Not changed

- **"the preceding section" (PDF 100, twice; Codex).**  This is a false alarm.  The page
  prints no "§ 2", only the words "the preceding section", and the volume's xref rule
  covers printed "§ N" references only.  The words are left as plain prose, like "the
  preceding paragraph" elsewhere in the article.
