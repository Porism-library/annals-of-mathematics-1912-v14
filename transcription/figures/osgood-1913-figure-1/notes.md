# osgood-1913-figure-1: notes

Measured (units = crop pixels at 300 dpi, y up), with `./fig sample 10` on columns and rows and zooms of the labels and the corner of S:

- Left panel: the outer circle has centre (228.5, 303.5) and radius 174 (left and right edges 55 and 402.5; top and bottom 477 and 130). The inner circle has the same centre and radius 71.5. The wavy curve Σ is a closed spline traced through about 28 sampled points between the two circles. It has a deep bulge to the right that comes close to the outer circle at about (368, 250).
- The dotted radius sits at y = 304.2. One run of small dots goes from z = 0 to the inner circle, at about a 9.5-unit period. The label ρ/𝔣² then stands in a gap, with a very faint stroke there serving as the fraction bar. After the gap, a run of slightly longer dots continues to the outer circle. On the right of the outer circle is the label ρ.
- Right panel: the boundary of S leaves the crop at the bottom, at x ≈ 732 and x ≈ 1069, so it is drawn as an open curve. Its highest point is (980, 672) and its leftmost x is 586.5. It has a sharp inward corner at D = (1147, 474), so it is drawn as two splines that meet at D. The circle about t = 0 has centre (971.5, 312.3) and radius 138.2. It is very slightly wider vertically (138.9) than horizontally (137.2), and I drew it as a true circle.
- Dashed lines: the radius marked ρ/𝔣 runs from t = 0 to the circle at y = 314. The segment d runs from t = 0 to the corner D. The text says d is the distance from t = 0 to the boundary of S, so the segment ends exactly at the corner point. Both are drawn as individual short segments: the build's rasterizer showed the `dash` attribute as solid lines, both on `line` and on `polygon`.

The text fixes the labels as z = 0, t = 0, ρ, ρ/𝔣², ρ/𝔣, Σ, S and d, and 𝔣 is Fraktur, as in the text.

Not settled:

- The ink at t = 0 is a small blob where the two dashed lines start. I read it as the first dash and not as a printed dot, so no dot is drawn.
- The t = 0 point (973, 313.5) is about 2 units off the fitted centre of the circle.
- The label sizes use `\Large` / `\large`. Their type necessarily differs from the scan's.
