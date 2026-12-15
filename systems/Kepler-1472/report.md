# Kepler-1472

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27239856 | 4 | 2 min | 65,964 | 2460340 to 2460584 |
| Kepler | kplr011303322 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1472 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2) | — | — | — | — | — | — | — | not run |
| Kepler | 34 | folded (SNR 10) | — | 0.01564 +0.00122 −0.00214 | 88.46 +0.16 −0.12 | 0.918 +0.016 −0.094 | 33.54 +1.98 −1.92 | 3.746 +1.490 −0.237 | 245 +40 −62 | ok, 34 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 38 transits folded at one period: T0 2455678.75797 ± 0.0036, P 38.1315569 ± 0.000326 d, 195 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1472 b folded, Kepler](figures/Kepler-1472_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1472 b subtracted; 65,610 points over 244.554 d, white noise 16460 ppm; periods 0.5 to 62.718 d; the periodogram's noise floor is SNR 4.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6415581 d | 2533 | 2.07 | 11.37 | 144 | threshold (secondary eclipse at phase 0.515, 80% of the transit's depth (SNR 9.1): a companion that bright is a star (eclipsing binary)) |
| 0.9623628 d | 2906 | 1.84 | 9.91 | 94 | threshold (secondary eclipse at phase 0.331, 89% of the transit's depth (SNR 8.9): a companion that bright is a star (eclipsing binary)) |
| 0.8019479 d | 3246 | 1.09 | 9.64 | 114 | threshold (secondary eclipse at phase 0.782, 82% of the transit's depth (SNR 7.9): a companion that bright is a star (eclipsing binary)) |
| 1.283117 d | 2944 | 1.86 | 8.701 | 69 | alias (secondary eclipse at phase 0.252, 96% of the transit's depth (SNR 8.6): a companion that bright is a star (eclipsing binary)) |
| 1.603943 d | 3434 | 1.4 | 8.162 | 58 | alias (secondary eclipse at phase 0.200, 92% of the transit's depth (SNR 7.5): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1472 b subtracted; 64,574 points over 1459.45 d, white noise 264.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.23688 d | 147.1 | 1.64 | 6.139 | 45 | candidate |
| 84.56401 d | 192 | 2.37 | 5.809 | 17 | candidate |
| 6.005239 d | 122.2 | 0.458 | 5.8 | 0 |  (0 transits with data) |
| 1.669534 d | 62.65 | 0.45 | 5.647 | 0 |  (0 transits with data) |
| 9.24175 d | 69.34 | 1.64 | 5.131 | 145 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

