# Manifest: rice-1913

L. H. Rice, "Continuant Expressions for √(a²+b) and (√(a²+b)+a)ⁿ", printed pp. 139–142
(PDF 141–144).  The article begins at the top of p. 139 (the previous article, swift-1913,
ends on PDF 140) and ends on p. 142, which holds nothing else; osgood-1913 begins on PDF 145.

## 1. Front matter

- Title (PDF 141), in capitals, ending with a period (dropped: PreTeXt supplies none in a
  chapter title, and a title is stored without its final period).
- Author: "By L. H. Rice." (small capitals) → `<author>L. H. Rice</author>`.
- No abstract, date line at the end: "Syracuse University, October 29, 1912" (PDF 144).

## 2. Divisions

None.  The article is one run of paragraphs in the `chapter` `rice-1913`.

## 3. Numbered items

| Original | Page (PDF) | Class | Identifier |
| --- | --- | --- | --- |
| (1), two lines, one number | 139 (141) | `md number="yes"` with `aligned` | `rice-1913-equation-expansion` |
| (A), two lines, one number | 141 (143) | `md number="yes"` with `aligned` | `rice-1913-equation-continuant-power` |
| (B) | 141 (143) | `md number="yes"` | `rice-1913-equation-continued-fraction` |
| footnote * (Muir) | 139 (141) | `fn` | `rice-1913-fn-muir` |
| footnote * (Ramus) | 140 (142) | `fn` | `rice-1913-fn-ramus` |

Unnumbered displays: p. 139: 2 (the expansion, two lines; the nth convergent);
p. 140: 5 (the two forms; Ramus's continuant; the same with 2a; the continuant recurrence;
the long fraction with its second line "= …"); p. 141: 3 (the two quotients for a > 0 and
a < 0, the quotient with |a|).  With (1), (A), (B): 3 + 5 + 5 displays on PDF 141, 142, 143;
none on 144.

## 4. Numbering

The book's publication file numbers equations at level 1, so (1), (A), (B) print as
chapter.1, .2, .3.  The lettered (A), (B) cannot keep their letters.  References "(1)"
(twice, p. 141), "(B)" (p. 142) are `xref`s.

## 5. Macros and notation

No macros.  Continuants are `\left|\begin{matrix}…\end{matrix}\right|_{n-1}` with the
order as a subscript on the closing bar, as printed.  Radicals carry an overline over
a²+b throughout: `\sqrt{a^2+b}` (conventions: radical with an overline over its extent).
Continued fraction in the old notation `\frac{b}{2|a|+}\frac{b}{2|a|+}\cdots`.

## 6. Bibliography

No reference list.  Two footnotes cite Muir (Proc. Roy. Soc. Edin., vol. XIX) and Ramus
(Oversigt … danske Vidensk. Selsk. Forhandl.), and Muir's Theory of Determinants; the text
cites Chrystal's Algebra.  Kept in the footnotes and the prose as printed; no DOIs.

## 7. Figures and tables

None.

## 8. Render risks

Large `matrix` arrays inside `\left| \right|` with subscripts; the ō in "Brōker".

## 9. Unreadable

Nothing.

## 10. Looks wrong in the original

- "hoven" (PDF 142, Ramus footnote), for Danish "Loven": printed h, kept.
- "Brōker" (PDF 142): o with a bar over it, for "Brøker"; kept as ō.

## 11. Judgments

See notes.md.

## 12. Advice for the authors

None.
