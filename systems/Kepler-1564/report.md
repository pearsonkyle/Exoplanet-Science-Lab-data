# Kepler-1564

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159395366 | 2 | 2 min | 31,113 | 2460480 to 2460559 |
| Kepler | kplr009828127 | 17 | 29 min | 64,791 | 2454965 to 2456424 |

## Kepler-1564 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.3) | — | — | — | — | — | — | — | not run |
| Kepler | 72 | folded (SNR 13.1) | — | 0.01365 +0.00050 −0.00054 | 89.58 +0.26 −0.30 | 0.228 +0.147 −0.142 | 30.75 +0.98 −1.13 | 4.396 +0.126 −0.111 | 186 +14 −14 | ok, 71 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.3; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 80 transits folded at one period: T0 2455702.96026 ± 0.00383, P 18.0541145 ± 0.000164 d, 179 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1564 b folded, Kepler](figures/Kepler-1564_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1564 b subtracted; 30,939 points over 79.3182 d, white noise 24620 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.495424 d | 16560 | 0.639 | 5.686 | 9 | alias |
| 13.19529 d | 12660 | 2.18 | 5.554 | 4 | alias |
| 12.21944 d | 20460 | 0.674 | 5.522 | 4 | candidate |
| 14.63041 d | 10650 | 3.81 | 5.464 | 3 | candidate (single event: one transit carries 53% of the SNR²) |
| 10.72578 d | 9624 | 4.35 | 5.354 | 3 | candidate (single event: one transit carries 52% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1564 b subtracted; 64,554 points over 1459.45 d, white noise 305.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.88396 d | 300.8 | 1.54 | 7.272 | 23 | threshold |
| 32.02649 d | 120.9 | 4.96 | 7.059 | 40 | candidate |
| 15.52674 d | 150.2 | 1.23 | 6.338 | 41 | candidate |
| 16.00938 d | 128.1 | 1.66 | 6.07 | 78 | candidate |
| 3.977965 d | 95.86 | 0.655 | 5.815 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

