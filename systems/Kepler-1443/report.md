# Kepler-1443

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164525743 | 11 | 30 min, 2 min | 155,638 | 2458683 to 2460559 |
| Kepler | kplr010057494 | 18 | 29 min | 65,262 | 2454954 to 2456424 |

## Kepler-1443 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 108 | not recovered (fold SNR 2.26) | — | — | — | — | — | — | — | not run |
| Kepler | 553 | folded (SNR 8.79) | — | 0.00597 +0.00059 −0.00054 | 85.87 +2.42 −2.09 | 0.468 +0.193 −0.267 | 6.40 +0.55 −0.47 | 2.536 +0.273 −0.292 | 36 +7 −6 | ok, 234 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.26; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 600 transits folded at one period: T0 2455688.39974 ± 0.00279, P 2.4180949 ± 0.0000159 d, 36.1 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1443 b folded, Kepler](figures/Kepler-1443_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1443 b subtracted; 155,023 points over 1875.82 d, white noise 2879 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.94. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 57.82891 d | 989.4 | 3.97 | 6.963 | 5 | candidate (single event: one transit carries 53% of the SNR²) |
| 81.08786 d | 1698 | 2.18 | 6.47 | 3 | candidate (single event: one transit carries 67% of the SNR²) |
| 77.10184 d | 1336 | 3.08 | 6.439 | 3 | alias (single event: one transit carries 59% of the SNR²) |
| 79.2246 d | 1821 | 1.86 | 5.643 | 2 | candidate (single event: one transit carries 64% of the SNR²) |
| 4.7046 d | 426.6 | 0.993 | 5.107 | 46 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1443 b subtracted; 65,029 points over 1470.42 d, white noise 76.61 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.37282 d | 33.1 | 15.8 | 6.036 | 98 | residue (one transit deviates (epoch 60, 4.9σ; another planet's transit or a gap's edge?)) |
| 90.26806 d | 77.36 | 17.7 | 5.744 | 15 | residue (one transit deviates (epoch 4, 3.7σ; another planet's transit or a gap's edge?)) |
| 3.744676 d | 17.69 | 13 | 5.664 | 366 | candidate (inconsistent depths: χ²/dof 1.4) |
| 5.604413 d | 24.2 | 8.95 | 5.217 | 245 | candidate (one transit deviates (epoch 200, -7.3σ; another planet's transit or a gap's edge?)) |
| 11.23523 d | 36.94 | 6.62 | 5.032 | 120 | candidate (one transit deviates (epoch 74, 4.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

