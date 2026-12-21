# emch-1912-figure-3: notes on the redraw

The crop is 1208 x 1400 units. After the last build, 91% of the scan's ink lies within 3 units of the redraw, and 75% of the redraw's ink lies within 3 units of the scan. Many of the scan's lines are pale grey (Q1, S1, the construction lines). The overlay seems not to count them as ink, so they show blue even where the zooms put the redraw on top of them.

## Dashes
- The PNG preview ignores `stroke-dasharray`: even `dash="60 60"` came out solid. So every dashed line and circle is now drawn as separate segments or arcs, using `<repeat>`, inside a `<group>` that carries the old `at` name.
- Short dashes: about 6.5 on and 3.5 off, for q2, m's neighbours, the rays, T′ and M.
- Long dash and dot, measured on m and C: a period of about 45 units, with a dash of about 30 and then a dot.

## What I measured
- Points, from zooms at 6 to 8 px per unit:
  - P (616.5,890), P′ (776.5,566.5), A (675,820), A′ (892,584.5), A1 (818.5,775), A2 (486.5,594), B3 (650,683), H (547,680.5), H′ (454.5,402), E (737,805).
  - An unlabelled small open circle at (894.6,697.5).
- Circles: fitted through three or more measured points. K is centred on P, as the text says. C's centre is about 6 units from P′.
- The cubic's splines were drawn with too few points, which made the corners at A, at A1 and on the bottom of the loop. They now have N set high. The loop bottom is re-traced from column samples: (800,555), (825,551), (850,553), (875,565.5).
- Q1 is redrawn as a hyperbola of two branches, with asymptote slopes of about ±1.06. Some of my earlier trace was wrong.
  - Left branch: straight from (175,1118) to about (425,852), as the zoom shows. It then turns at about (505,712), passes through A2, and runs off to the lower left to (205,267). The earlier drawing had this lower part as a separate line.
  - The part I used to draw from about (440,810) to B3 is circle K, not Q1, so it is gone.
  - Right branch: from (1100,1109), slope about 1.1, bending where it crosses L to about 1.3–1.6 down to A1. It then turns at about (794,670) and runs out to the lower right through (840,565) and (874,523) to (1062,310).
- New construction lines from the zooms:
  - A short heavy stroke from P toward H, to (599.6,836). From there a dashed line runs on through H to about (518,593).
  - A dashed line from B3 to a corner at (565,560).
  - q2, extended dashed below P′ to a corner at (769.3,516.7).
  - A dashed line from (532,568) to that corner.
  - A thin line from H to P′.

## What the text fixed
- The asymptote m is parallel to the ray through P and B3, and passes through H.
- The ray through P and B3 is drawn exactly through those two points.
- The ray T is drawn from P to A′. It misses the measured A by a few units.

## Not settled
- **Middle construction lines.** The middle, around P, H, B3 and P′, still has more short dashed and dotted lines than are drawn: part of the fan from P, the lattice under H and B3, and several dashes below B3 and P′. I drew only those whose two ends I could identify.
- **Left branch of Q1 near A2.** Between about y 710 and A2, it runs within a few units of circle S1, and I could not separate the two.
- **Earlier line from B3 to (1062,310).** There used to be a line from B3 through (700,646) and (850,534) to (1062,310). I dropped it because column samples did not confirm it. The right branch of Q1 now covers its lower end.
- **Q2 and q2.** Their lower parts and the curve through P and P′ are as before, traced but uncertain.
- **The A2 label.** It is worn: only "A" can be read. It is set as A_2, after the text.
