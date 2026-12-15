# Kepler-1749

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159389232 | 5 | 2 min | 81,590 | 2460313 to 2460559 |
| Kepler | kplr009150827 | 17 | 29 min, 59 s | 252,191 | 2454965 to 2456391 |

## Kepler-1749 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.81) | — | — | — | — | — | — | — | not run |
| Kepler | 79 | folded (SNR 23.3) | — | 0.01976 +0.00052 −0.00053 | 88.86 +0.16 −0.16 | 0.581 +0.055 −0.063 | 29.33 +1.32 −1.21 | 3.174 +0.083 −0.096 | 390 +21 −21 | ok, 80 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.81; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 89 transits folded at one period: T0 2455676.06254 ± 0.00259, P 14.5343282 ± 0.0000913 d, 369 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1749 b folded, Kepler](figures/Kepler-1749_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1749 b subtracted; 81,117 points over 246.344 d, white noise 12440 ppm; periods 0.5 to 87.521 d; the periodogram's noise floor is SNR 4.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.442071 d | 4180 | 0.712 | 5.633 | 18 | candidate |
| 10.11565 d | 4753 | 0.662 | 5.369 | 13 | candidate |
| 6.451357 d | 2642 | 1.4 | 5.169 | 18 | candidate |
| 13.14993 d | 4601 | 1.14 | 4.922 | 7 | alias |
| 5.840215 d | 3024 | 0.948 | 4.823 | 18 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1749 b subtracted; 251,445 points over 1426.42 d, white noise 284 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.2846 d | 275.1 | 2.65 | 6.496 | 13 | candidate (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 12, 7.6σ; another planet's transit or a gap's edge?)) |
| 15.68741 d | 139 | 1.81 | 6.372 | 75 | alias (one transit deviates (epoch 67, 6.5σ; another planet's transit or a gap's edge?)) |
| 8.91086 d | 108.8 | 1.5 | 6.064 | 127 | alias |
| 6.10961 d | 79 | 1.85 | 5.86 | 191 | alias |
| 5.923445 d | 71.13 | 2.05 | 5.688 | 200 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

