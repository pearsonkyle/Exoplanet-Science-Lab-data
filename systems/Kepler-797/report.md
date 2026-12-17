# Kepler-797

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 169176157 | 4 | 2 min | 74,623 | 2460313 to 2460559 |
| Kepler | kplr006383821 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-797 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.32) | — | — | — | — | — | — | — | not run |
| Kepler | 50 | folded (SNR 27.4) | — | 0.01909 +0.00040 −0.00039 | 88.22 +0.21 −0.20 | 0.698 +0.039 −0.047 | 22.52 +1.33 −1.16 | 6.816 +0.086 −0.088 | 365 +15 −15 | ok, 50 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.32; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 54 transits folded at one period: T0 2455703.06646 ± 0.00588, P 27.0722980 ± 0.000378 d, 313 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-797 b folded, Kepler](figures/Kepler-797_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-797 b subtracted; 74,309 points over 246.344 d, white noise 20500 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 4.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.69852 d | 8894 | 0.921 | 6.128 | 9 | candidate |
| 14.09989 d | 6187 | 2.3 | 5.982 | 8 | candidate |
| 0.7233066 d | 1846 | 1.16 | 5.613 | 141 | candidate |
| 23.36984 d | 11360 | 1.48 | 5.594 | 3 | candidate (single event: one transit carries 59% of the SNR²) |
| 15.0462 d | 7444 | 1.22 | 5.568 | 8 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-797 b subtracted; 64,558 points over 1459.45 d, white noise 271.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.49534 d | 134.4 | 0.946 | 5.726 | 0 |  (0 transits with data) |
| 10.37314 d | 103.7 | 1.04 | 5.712 | 16 | candidate |
| 16.17903 d | 92.35 | 1.89 | 5.421 | 81 | candidate |
| 3.461535 d | 73.28 | 0.61 | 5.34 | 0 |  (0 transits with data) |
| 19.16164 d | 119.8 | 1.17 | 5.288 | 28 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

