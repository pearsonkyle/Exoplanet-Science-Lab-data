# Kepler-780

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123362050 | 7 | 30 min, 10 min, 2 min | 32,693 | 2458683 to 2460340 |
| Kepler | kplr008278371 | 18 | 29 min, 59 s | 106,265 | 2454954 to 2456424 |

## Kepler-780 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 257 | not recovered (fold SNR 2.12) | — | — | — | — | — | — | — | not run |
| Kepler | 1901 | folded (SNR 34.4) | — | 0.00858 +0.00073 −0.00077 | 84.56 +3.69 −4.62 | 0.304 +0.237 −0.207 | 3.15 +0.22 −0.22 | 1.580 +0.134 −0.151 | 74 +13 −13 | ok, 46 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.12; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 2026 transits folded at one period: T0 2455689.02833 ± 0.00166, P 0.6773774 ± 0.00000265 d, 64.5 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-780 b folded, Kepler](figures/Kepler-780_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-780 b subtracted; 32,502 points over 1656.16 d, white noise 3483 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 12.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 51.02806 d | 375800 | 0.281 | 97.03 | 0 | residue (0 transits with data) |
| 67.4848 d | 373600 | 0.31 | 97.03 | 0 | residue (0 transits with data) |
| 85.04665 d | 373600 | 0.31 | 97.03 | 0 | residue (0 transits with data) |
| 84.13643 d | 373500 | 0.31 | 97.03 | 0 | residue (0 transits with data) |
| 83.05802 d | 373100 | 0.31 | 97.02 | 0 | residue (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-780 b subtracted; 105,981 points over 1470.42 d, white noise 139.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.49941 d | 41.86 | 2.64 | 6.177 | 104 | alias |
| 97.01612 d | 72.65 | 6.14 | 6.006 | 14 | candidate |
| 28.10301 d | 33.99 | 6.62 | 5.424 | 47 | candidate |
| 0.8186612 d | 18.28 | 0.633 | 5.027 | 38 | alias |
| 2.032239 d | 18.9 | 1.44 | 5.014 | 582 | residue (one transit deviates (epoch 522, -3.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

