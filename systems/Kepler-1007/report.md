# Kepler-1007

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272074477 | 4 | 2 min | 71,701 | 2460313 to 2460559 |
| Kepler | kplr009353314 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1007 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 2.59) | — | — | — | — | — | — | — | not run |
| Kepler | 261 | folded (SNR 35.3) | — | 0.01816 +0.00062 −0.00053 | 88.52 +0.50 −0.39 | 0.426 +0.090 −0.129 | 16.51 +0.75 −0.79 | 2.226 +0.044 −0.045 | 330 +23 −19 | ok, 115 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.59; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 279 transits folded at one period: T0 2455695.96578 ± 0.00178, P 5.1849797 ± 0.0000219 d, 341 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1007 b folded, Kepler](figures/Kepler-1007_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1007 b subtracted; 71,319 points over 246.344 d, white noise 15160 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.265684 d | 2957 | 0.832 | 5.576 | 46 | candidate |
| 2.412596 d | 3398 | 0.687 | 5.48 | 41 | candidate |
| 1.255292 d | 2974 | 0.451 | 5.459 | 80 | candidate |
| 2.365071 d | 6380 | 0.184 | 5.363 | 41 | candidate |
| 0.6078901 d | 1791 | 0.545 | 5.121 | 163 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1007 b subtracted; 64,535 points over 1459.45 d, white noise 275.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.2941 d | 143.4 | 5.75 | 9.411 | 37 | threshold (inconsistent depths: χ²/dof 3.0) |
| 74.15781 d | 230.3 | 2.93 | 7.461 | 18 | threshold (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 13, 9.7σ; another planet's transit or a gap's edge?)) |
| 2.776936 d | 60.56 | 0.916 | 5.706 | 0 |  (0 transits with data) |
| 2.610609 d | 46.65 | 1.41 | 5.671 | 438 | alias (inconsistent depths: χ²/dof 1.3) |
| 0.7721592 d | 52.15 | 0.325 | 5.527 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

