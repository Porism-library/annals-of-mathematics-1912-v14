# Manifest: hildebrandt-1912

Entry: T. H. Hildebrandt, "Necessary and Sufficient Conditions for the Interchange of Limit
and Summation in the Case of Sequences of Infinite Series of a Certain Type", printed pages
81–83, PDF 83–85. Begins at the head of PDF 83 (Gronwall ends on PDF 82); ends at the foot
of PDF 85 (Bôcher begins on PDF 86).

## 1. Front matter

- Title (PDF 83), set in capitals; transcribed in title case as in `survey.yml`.
- Byline "By T. H. Hildebrandt." (PDF 83) → `<author>`.
- Place and date at the end (PDF 85): "Ann Arbor, Mich., March, 1912." (small capitals for
  the place) → a closing `p`.
- No abstract, no acknowledgements.

## 2. Divisions

None: the article is undivided. Root `chapter` `hildebrandt-1912`.

## 3. Numbered items

| Original | PDF | Class | xml:id |
| --- | --- | --- | --- |
| Theorem I | 83 | theorem | hildebrandt-1912-theorem-one |
| Corollary (unnumbered) | 84 | corollary | hildebrandt-1912-corollary |
| Theorem II | 84 | theorem | hildebrandt-1912-theorem-two |
| (1) | 84 | md number="yes" | hildebrandt-1912-equation-inequality |
| (1′) (named in text, no display) | 84 | paragraph | hildebrandt-1912-p-extension |
| (2) | 84 | md number="yes" | hildebrandt-1912-equation-pointwise |
| (3) | 85 | md number="yes" | hildebrandt-1912-equation-uniform |

Display count per page (all `md`): PDF 83: 3; PDF 84: 6; PDF 85: 8 (the first of two lines).

Footnotes: PDF 83 *, †, ‡, §; PDF 84 *; PDF 85 *, †. Seven in all.

## 4. Numbering

The book's publication file (blocks and equations at level 1). Theorem I, II become
chapter-numbered theorems; (1), (2), (3) become chapter-numbered equations.

## 5. Macros and notation

- `\eqoverlt`, `\eqovergt` (added to `main.ptx`): the relation printed as a double bar
  *above* < or > (⪙, ⪚). The article also prints an ordinary ≦ (bars below) once, PDF 84
  first display, so the two are kept apart; ≦ is `\leqq`.
- `L_n` (inline) and `\mathop{L}\limits_{n}` (display): the author's abbreviation for
  `lim_{n=∞}` (footnote ‡).
- `\sum_p` for Σ_{p=1}^∞ (footnote ‡).
- Latin italic `e` (not ε) is the small positive number throughout; also as subscript `p_e`, `n_e`.

## 6. Bibliography

None; citations are in footnotes, journal and book titles as `pubtitle`.

## 7. Figures and tables

None.

## 8. Render risks

`\overset{=}{\lt}` in the two macros (MathJax and LaTeX both accept it).

## 9. Unreadable

Nothing.

## 10. Looks wrong in the original (kept)

See notes.md.

## 11. Judgments

See notes.md.

## 12. Advice for the authors

None.
