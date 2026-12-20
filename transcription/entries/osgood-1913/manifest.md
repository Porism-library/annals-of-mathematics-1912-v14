# Manifest: osgood-1913, "On the Uniformization of Algebraic Functions"

Printed pages 143–162, PDF pages 145–164.  The article begins at the head of PDF 145
(after Rice's article ends on PDF 144) and ends at the foot of PDF 164 with the place and
date; Veblen–Alexander begins on PDF 165.

## 1. Front matter

- Title (PDF 145): "On the Uniformization of Algebraic Functions." (capitals in the scan).
- Author (PDF 145): "By William F. Osgood." → `<author>William F. Osgood</author>`.
- No abstract, date line at the head, keywords or subject codes.
- Closing (PDF 164): "Harvard University, / October 3, 1912." → last paragraph of § 11.

## 2. Divisions

| Printed | Page (PDF) | PreTeXt | xml:id |
|---|---|---|---|
| (opening paragraph) | 143 (145) | `introduction` | — |
| I. The Domain T, Bounded by a Circle | 143 (145) | heading paragraph in the introduction | `osgood-1913-part-circle` |
| II. The Domain T, Bounded by the Points of a Discrete Set | 143 (145) | heading paragraph in the introduction | `osgood-1913-part-discrete` |
| § 1. The Surfaces Φₙ and Φ = lim Φₙ | 144 (146) | section | `osgood-1913-section-surfaces` |
| § 2. The Map of Φₙ on a Plane Region | 145 (147) | section | `osgood-1913-section-map-plane` |
| § 3. The Map of Φ on a Single-Leaved Region | 148 (150) | section | `osgood-1913-section-map-single-leaved` |
| § 4. A Lemma | 149 (151) | section | `osgood-1913-section-lemma` |
| § 5. A Theorem in Uniform Convergence | 152 (154) | section | `osgood-1913-section-uniform-convergence` |
| Application to the Functions fₙ(z) (italic subheading) | 154 (156) | `paragraphs` in § 5 | `osgood-1913-paragraphs-application` |
| § 6. The Map Defined by t = f(z) | 156 (158) | section | `osgood-1913-section-map-defined` |
| § 7. The Function φ(t) Automorphic | 156 (158) | section | `osgood-1913-section-automorphic` |
| § 8. The Amount of Deformation in Certain Conformal Maps | 157 (159) | section | `osgood-1913-section-deformation` |
| § 9. Proof of the Lemma of § 7 | 159 (161) | section | `osgood-1913-section-proof-lemma` |
| § 10. Completion of the Proof that φ(t) is Automorphic | 160 (162) | section | `osgood-1913-section-completion` |
| § 11. The Boundary of T Discrete | 162 (164) | section | `osgood-1913-section-boundary-discrete` |

## 3. Numbered and unnumbered items

| Original | Page (PDF) | Class | xml:id |
|---|---|---|---|
| Theorem I | 143 (145) | theorem (title "I") | `osgood-1913-theorem-one` |
| Theorem II | 144 (146) | theorem (title "II") | `osgood-1913-theorem-two` |
| unnumbered theorem, roman type ("the following theorem") | 145 (147) | theorem | `osgood-1913-theorem-map-plane` |
| (1), (2), (3), (4), (5) of § 2 | 145–147 (147–149) | md | `osgood-1913-eq-2-1` … `-2-5` |
| unnumbered theorem, italic | 148–149 (150–151) | theorem | `osgood-1913-theorem-selection` |
| § 4 lemma (section title "A Lemma"), roman hypotheses, italic conclusion | 149 (151) | lemma | `osgood-1913-lemma-koebe-constant` |
| (1)–(4) of § 4 | 149–150 (151–152) | md | `osgood-1913-eq-4-1` … `-4-4` |
| unnumbered theorem, italic | 150–151 (152–153) | theorem | `osgood-1913-theorem-finite` |
| unnumbered theorem, italic (real functions) | 152 (154) | theorem | `osgood-1913-theorem-real-selection` |
| (1)–(6) of § 5 | 152–155 (154–157) | md | `osgood-1913-eq-5-1` … `-5-6` |
| unnumbered theorem, italic (harmonic functions) | 153 (155) | theorem | `osgood-1913-theorem-harmonic-selection` |
| (1)–(3) of § 7 | 157 (159) | md | `osgood-1913-eq-7-1` … `-7-3` |
| Lemma (§ 7) | 157 (159) | lemma | `osgood-1913-lemma-series` |
| unnumbered theorem, italic (Verzerrungssatz) | 157–158 (159–160) | theorem | `osgood-1913-theorem-deformation` |
| (1)–(4) of § 8 | 158–159 (160–161) | md | `osgood-1913-eq-8-1` … `-8-4` |
| (1) of § 9 | 159 (161) | md | `osgood-1913-eq-9-1` |
| (1)–(4) of § 10 | 160–162 (162–164) | md | `osgood-1913-eq-10-1` … `-10-4` |
| unlabelled figure (two panels) | 149 (151) | figure | `osgood-1913-figure-circles` |
| 15 footnotes (*, †, ‡ per page) | passim | fn | `osgood-1913-fn-…` |

## 4. Numbering

Equations restart at (1) in each § (§ 2, 4, 5, 7, 8, 9, 10).  The book numbers equations at
level 1 (chapter-wide), so PreTeXt's numbers differ from the printed ones; every reference
is an `xref` with `text="custom"` carrying the printed label, and each numbered display has
its `<!-- Original: (n) of § m -->` comment.  Sections are numbered as § 1–§ 11 in order,
PreTeXt prefixing the chapter number.

## 5. Macros and notation

No macros added.  Notation: 𝔄 `\mathfrak{A}` (algebraic configuration); Koebe's constant 𝔣
`\mathfrak{f}`; bold **T** `\mathbf{T}` (image region); Σ̄ `\bar{\Sigma}`; f̄ `\bar{f}`;
z̄ `\bar{z}`; Φₙ `\Phi_n`; χ `\chi`; ε lunate `\epsilon`; φ curly `\varphi`; ≦ ≧ `\leqq` `\geqq`;
≠ (as "‡") `\neq`; `\lim_{i=\infty}` as printed; superscripts C_k^{(n)}, l_k^{\prime(n)}.

## 6. Bibliography

No reference list; citations are in footnotes, transcribed as printed with `pubtitle` for
journals and books.

## 7. Figures

One unlabelled figure, PDF 151 (printed 149), cropped as `assets/osgood-1913-figure-1`
(box 93, 445, 326 × 166 pt).  Two panels: z-plane circles (radii ρ/𝔣², ρ) with region Σ;
t-plane region S with circle of radius ρ/𝔣 about t = 0 and distance d.

## 8. Render risks

`\mathfrak{A}`, `\mathfrak{f}` (amssymb/eufrak: standard in MathJax and LaTeX);
`\mathbf{T}` (Latin, safe); `\iint\limits_{\Sigma}`; `vmatrix` with dot rows.

## 9. Unreadable

Nothing unreadable.

## 10. What looks wrong in the original (kept)

See notes.md (regon, let to, sct, circumferene, goe./Ts, a_l b_l, missing square in (1) § 9,
"image of l", missing comma between points, broken subscript 3).

## 11. Judgments

See notes.md.

## 12. Advice for the authors

None (a 1913 article).
