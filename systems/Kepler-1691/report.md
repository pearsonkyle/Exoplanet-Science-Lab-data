# Kepler-1691

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120819731 | 2 | 2 min | 32,414 | 2460480 to 2460533 |
| Kepler | kplr005775129 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-1691 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 4.14) | — | — | — | — | — | — | — | not run |
| Kepler | 271 | folded (SNR 15.3) | — | 0.01306 +0.00118 −0.00119 | 88.42 +1.07 −1.71 | 0.266 +0.280 −0.181 | 9.53 +0.56 −0.51 | 2.977 +0.213 −0.378 | 171 +32 −30 | ok, 31 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.14; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 295 transits folded at one period: T0 2455676.83693 ± 0.00183, P 3.8482077 ± 0.0000171 d, 163 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1691 b folded, Kepler](figures/Kepler-1691_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1691 b subtracted; 32,206 points over 53.2488 d, white noise 23290 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.911673 d | 2841 | 4.85 | 6.057 | 25 | alias |
| 16.55807 d | 5272 | 7.77 | 5.342 | 3 | alias (single event: one transit carries 75% of the SNR²) |
| 1.773708 d | 3604 | 1.9 | 5.287 | 28 | candidate |
| 2.86272 d | 2915 | 5.08 | 5.27 | 17 | alias |
| 3.654418 d | 7860 | 0.903 | 5.106 | 12 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1691 b subtracted; 49,999 points over 1426.41 d, white noise 319.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.169807 d | 87.62 | 1.91 | 5.698 | 142 | candidate |
| 9.900197 d | 122.8 | 1.21 | 5.392 | 44 | candidate |
| 34.84755 d | 161.7 | 2.35 | 5.361 | 30 | alias |
| 12.98287 d | 142.1 | 1.01 | 4.945 | 3 | candidate |
| 1.930358 d | 63.08 | 0.62 | 4.543 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

