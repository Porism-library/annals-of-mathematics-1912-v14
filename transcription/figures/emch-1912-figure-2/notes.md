# emch-1912-figure-2: notes

- **Points.** I took each centre from zooms at 5 to 8 px/unit: A1 (310.6,364.4), A2 (519,688.7), A3 (502.2,801.2),
  A4 (81,602.5), B1 (621.3,40), B2 (446.9,674.4), B3 (626.9,863), P (726.2,308.1), P′ (391.3,630).
  - The A's are black dots inside a ring.
  - The B's are small open circles.
  - P and P′ are double open circles.
- **What the geometry fixed.** The diagonal points sit where the extended sides meet, and the scan agrees to within about a unit:
  - A4A1 extended passes through B1.
  - A3A2 extended passes through B1.
  - A4A3 extended passes through B3.
  - A1A2 extended passes through B3.
  - A1A3 and A4A2 cross at B2.
  I drew every side through these named points.
- **Line weights.** I measured them from run lengths in the row samples:
  - A4A3 is heaviest (about 3).
  - A4B1 is next (about 2.5).
  - A3B3 is about 2.
  - A4A2 is about 1.5.
  - The other sides are thin (about 1.2).
- **Broken lines**, measured from 8 px/unit zooms (lengths in units):
  - B3B1 is dash-dot: dash about 28, gap 6, dot 2, gap 6.
  - PB1 and PB3 are dashed and fairly heavy: dash 5, gap 6.
  - PB2 is lighter: dash 3, gap 7.
  - P′B1 is dotted, with a pitch of about 10.
  - B2B1 is dash-dot: 18, 5, 2, 5.
  - B2 to B3 starts dotted near B2 (pitch about 9) and becomes heavier dash-dots near B3 (8, 4, 2, 4). I put the change at about 55% of the way from B2. In the scan it happens gradually, so that point is approximate.
  - B2 to P′ is a short dotted segment.
- **How the dashes are drawn.** The SVG kept the `dash` attribute, but the rasterizer behind redraw.png ignores `stroke-dasharray`, so every broken line came out solid. I now draw each broken line as separate short `line` segments, laid out with `<repeat>` along a unit vector (defined as u31, up1, …). This renders the same in SVG and PNG, and the dashes now show in redraw.png. The breaks start a few units clear of the circles at P, P′ and B2, as in the scan.
- **Not settled: the harmonic ray from B3.** By the text it should pass through P′. In the scan, its dash-dot line runs from B3 to B2, measured at y≈711, where B2 fits about 9 units better than P′. A short dotted piece then continues from B2 to P′. I drew it as printed: B3→B2 dash-dot, then B2→P′ dotted. Near P′ the dots are faint and may belong to two nearly parallel lines. It is not clear whether the engraving shows one line B3P′ drawn slightly off or two segments.
- **Labels.** The B2 subscript is worn and looks like a small "a". The transcription has B2, so I followed it. The small stroke just right of P′'s circle lies on the B3/B2 ray, not on the label.
- **Build numbers.** 84% of scan ink is within 3 units of the redraw, but only 43% of redraw ink is within 3 units of the scan. The second figure is low mostly because the scan's thin lines are faint grey and partly fall below the ink threshold. The overlay shows them blue, with no red beside them. Before the dashes were drawn as segments, the second figure was 37%.
- **Dash phase is not traced.** The dash lengths and spacing follow the scan, but the dashes are not placed one for one where the printed dashes fall.
