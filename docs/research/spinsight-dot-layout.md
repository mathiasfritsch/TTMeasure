# Is the Spinsight dot layout documented?

Research for issue #4. Date: 2026-12-22.

## Answer

**Yes.** ESN's patent family "Table tennis ball having marking to make a ball rotation detectable" gives the full layout of its preferred embodiment. That embodiment has **18 equal dots, each 3.5 mm in diameter, on a 40 mm ball**. Table 3 of the patent lists every dot's position as a polar and azimuth angle. Turning those angles into unit vectors gives a spindoe-style `ref_pattern.csv` directly (see below). The vectors reproduce every distance the patent tabulates.

**Not verified:** that the commercial Spinsight ball uses exactly this embodiment. No Spinsight page gives the dot count or colour. Before relying on the pattern, check it once against a real ball (count the dots, check a few neighbour distances; see "Next step").

## Patent family

| Document | Status | Source |
|---|---|---|
| DE 10 2021 202 843 (DE102021202843A1), priority 2021-03-23 | Priority application. Applicant: ESN Deutsche Tischtennis Technologie GmbH | cited as priority in [US20230218952A1][us] |
| WO2022200447A1 (PCT/EP2022/057660), filed 2022-03-23, published 2022-09-29 | PCT phase ended | [Google Patents][wo] |
| **EP4121779B1**, granted 2024-03-20 | Google lists it as active, expected expiry 2042-03-23. Owner: Spinsight ESN Digital GmbH | [Google Patents][ep] |
| US20230218952A1 (US 18/180,338), published 2023-07-13 | Pending, not granted. Assignee: Spinsight ESN Digital GmbH | [Google Patents][us] |
| CN116261664B, JP7583940B2, KR102914730B1 | Family members listed on the WO page. The B suffixes suggest grants; status not checked | [Google Patents][wo] |

Inventors: Thomas Kraus, Matthias Ottenberg, Konrad Tiefenbacher.

The patent text above was read on Google Patents (machine-readable full text). The official registers (Espacenet, DPMA, USPTO) were not checked. Google's legal status is its own assumption, not a legal finding.

## What the patent says about the marking

From the description and claims of [US20230218952A1][us] and [WO2022200447A1][wo]. The same values appear in [EP4121779B1][ep].

- **Count:** 13 to 25 dots, preferably 16 to 21, in particular 18 or 19 (claim 6). The illustrated embodiment has **18 dots, P1 to P18**.
- **Size:** dot diameter is 10 to 24 % of the ball radius R, preferably 15 to 20 %, in particular **17.5 %**. That is 2.0 to 4.8 mm, preferably 3.0 to 4.0 mm, in particular **3.5 mm** for R = 20 mm (claims 7 and 8). All dots have the same shape and size (claim 9). The patent treats them as "punctiform", meaning dimensionless points.
- **Colour:** the dots contrast with the ball surface either in infrared, using IR-absorbing or IR-re-emitting lacquer, or in visible colour (claims 10 and 11). The description prefers dots that are invisible to the eye and visible only in IR. The commercial ball's dots are clearly visible: Spinsight says they let you "see spin with your own eyes" ([shop][shop], [FAQ][faq]). So **the product uses the visible-contrast option**. Its actual dot colour is **not documented anywhere I found** (unverified).
- **Marking:** dots only ("a pure point pattern"), with no lines or logos as part of the code.
- **Geometry:** homogeneous on a global scale, but each dot is offset in a pseudo-random way so that every local neighbourhood can be recognised. No polyhedron or great-circle construction is used. The layout is defined by statistics of each dot's "four-point network", meaning the dot and its three nearest neighbours, with distances measured along great circles (orthodromes):
  - Claim 1: the standard deviation of all central distances (each dot to its 3 nearest neighbours) is at least 12 % of their mean m. The smallest such distance is at least 40 % of m and/or at least 120 % of R/sqrt(N). Claims 2 to 4 tighten these values.
  - Claim 5: within each four-point network, the range of the peripheral distances (neighbour to neighbour) is greater than 30 % of m.
  - Claims 12 and 13: the specific 18-dot layout, defined by the neighbour-distance ratios in Tables 1 and 2, within ±20 % (preferably ±10 %, in particular ±5 %).
- **Stated values for the embodiment:** m = 0.80 R = 16.1 mm; s/m = 15.7 %; d_min = 10.1 mm, between P9 and P14; all peripheral ranges ≥ 42.8 % of m.

This design matters for spindoe. The patent chose the pattern so that each dot's neighbourhood is unique. That is the same property a geometric hasher such as spindoe's needs to identify dots.

## Table 3: dot positions (from US20230218952A1)

The patent does not define the axes. Below, the polar angle Θ is measured from +z and the azimuth φ from +x toward +y, the usual physics convention. A different convention only rotates or mirrors the whole pattern. Spindoe's spin estimate depends only on relative rotation, so a fixed rotation does no harm. A **mirror** image (left-handed coordinates) would harm it; see "Next step".

| Dot | Θ [°] | φ [°] |
|---|---|---|
| P1 | 57.6 | 306.8 |
| P2 | 88.2 | 301.2 |
| P3 | 62.1 | 147.4 |
| P4 | 128.2 | 313.0 |
| P5 | 91.7 | 348.5 |
| P6 | 112.3 | 56.8 |
| P7 | 44.2 | 84.9 |
| P8 | 111.8 | 151.3 |
| P9 | 151.3 | 206.0 |
| P10 | 40.7 | 199.6 |
| P11 | 91.1 | 199.2 |
| P12 | 129.7 | 16.2 |
| P13 | 68.2 | 241.3 |
| P14 | 132.0 | 242.1 |
| P15 | 91.7 | 107.8 |
| P16 | 44.4 | 35.5 |
| P17 | 2.2 | 19.1 |
| P18 | 145.5 | 91.6 |

Google Patents also confirmed P1, P9 and P17 in the EP B1 text.

## Cross-check

I converted Table 3 to unit vectors (x = sinΘ cosφ, y = sinΘ sinφ, z = cosΘ) and computed great-circle distances. Z/R equals the central angle in radians.

- **Table 2 (54 peripheral distances): all 54 agree to within 0.015.**
- **Table 1 (54 central distances):** 51 agree to within 0.01. The three that do not are typos in the source table, not errors in the coordinates:
  - P11, third neighbour: the table says P6 at 0.89. The computed neighbour is **P8 at 0.89**; P11 to P6 is 2.38. Table 2's network for P11 (Q11: P13, P10, P8) confirms P8.
  - P16, third neighbour P5: the table says 1.0, computed is 1.10. Table 2's network for P16 (P7, P17, P5) confirms P5 is the right neighbour.
  - P12, first neighbour: the table prints "P5" twice. The computed nearest neighbour is P6 at 0.67, which matches Z6,1.
- Statistics computed from the vectors: m = 0.804 R, s/m = 15.6 %, d_min = 0.505 R = 10.1 mm (P9 to P14). These match the patent's stated 0.80 R, 15.7 % and 10.1 mm.

So the transcribed coordinates are internally consistent with the rest of the patent.

## Derived `ref_pattern.csv`

Same format as `spindoe/cad/ref_pattern.csv`: one `x,y,z` unit vector per line, no header, no index column. Spindoe's own pattern has 20 dots; this one has 18. The row order is P1 to P18.

```
0.505772,-0.676080,0.535827
0.517771,-0.854942,0.031411
-0.744530,0.476147,0.467930
0.535953,-0.574739,-0.618408
0.979493,-0.199280,-0.029666
0.506611,0.774182,-0.379456
0.061974,0.694405,0.716911
-0.814418,0.445881,-0.371368
-0.431622,-0.210516,-0.877146
-0.614314,-0.218747,0.758134
-0.944202,-0.328806,-0.019197
0.738850,0.214656,-0.638768
-0.445881,-0.814418,0.371368
-0.347740,-0.656766,-0.669131
-0.305561,0.951710,-0.029666
0.569607,0.406297,0.714473
0.036275,0.012561,0.999263
-0.015815,0.566185,-0.824126
```

## Open points (unverified)

1. **Does the product match the embodiment?** No Spinsight page states the count or layout ([home][home], [shop][shop], [FAQ][faq]). One forum user notes that the real ball has "variation in dot sizes and positioning" ([TTD forum][ttd]). Varying sizes would differ from claim 9 (equal dots) and is unconfirmed.
2. **Dot colour** on the product: not documented.
3. **Handedness:** a pattern and its mirror image have the same distances, so the distance tables cannot tell them apart. If the patent's angles assume a left-handed system, or the product is printed mirrored, the CSV above is the mirror of the real ball.
4. **Spindoe fit:** with 18 dots of 3.5 mm at about 75 px per 40 mm, a dot is about 6.5 px wide. Fewer dots are visible per frame than with spindoe's 20-dot stencil. Whether spindoe's geohasher works reliably with 18 dots needs a test.

## Next step

Take one Spinsight ball and photograph it from about 6 orthogonal directions, as in the patent's Figs. 1 to 6. Then:

- count the dots (expect 18);
- find the closest pair (expect d_min ≈ 10 mm, the P9/P14 pair) and the near-pole dot P17;
- check handedness: around P17, the neighbours P16, P7 and P10 should run counter-clockwise when viewed from outside the ball (azimuths 35.5°, 84.9°, 199.6°), if the CSV's convention is right.

If those checks pass, use the CSV as is and do not measure the pattern from photos.

## Sources

- [us]: https://patents.google.com/patent/US20230218952A1/en - US20230218952A1, full text including Tables 1 to 3
- [wo]: https://patents.google.com/patent/WO2022200447A1/en - WO2022200447A1, bibliography, family, description
- [ep]: https://patents.google.com/patent/EP4121779B1/en - EP4121779B1, granted European patent
- [shop]: https://spinsight.com/shop/spinsight-balls-3-pack/ - "patented dot pattern"
- [faq]: https://intercom.help/spinsight/en/articles/12638710-what-is-special-about-spinsight-balls
- [home]: https://www.spinsight.com
- [ttd]: https://www.tabletennisdaily.com/forum/goto/post?id=558209 - anecdotal user comment

[us]: https://patents.google.com/patent/US20230218952A1/en
[wo]: https://patents.google.com/patent/WO2022200447A1/en
[ep]: https://patents.google.com/patent/EP4121779B1/en
[shop]: https://spinsight.com/shop/spinsight-balls-3-pack/
[faq]: https://intercom.help/spinsight/en/articles/12638710-what-is-special-about-spinsight-balls
[home]: https://www.spinsight.com
[ttd]: https://www.tabletennisdaily.com/forum/goto/post?id=558209
