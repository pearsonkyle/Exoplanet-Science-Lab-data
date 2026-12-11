# KOI-7892

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123449386 | 5 | 2 min | 84,655 | 2459391 to 2460340 |
| Kepler | kplr008540376 | 2 | 29 min | 4,818 | 2456305 to 2456424 |

## KIC 8540376 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.85) | — | — | — | — | — | — | — | not run |
| Kepler | 2 | 2 | 7.69 | 0.02887 +0.00129 −0.00114 | 89.31 +0.44 −0.55 | 0.427 +0.233 −0.256 | 35.51 +3.26 −5.63 | 6.396 +0.227 −0.193 | 834 +76 −65 | ok, 2 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.85; 7.1 and above the same search at other phases are needed).

**Timing:** 2 times: too few for a line.

![KIC 8540376 b folded, Kepler](figures/KIC_8540376_b_kepler_fold.svg)

## KIC 8540376 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 3.55) | — | — | — | — | — | — | — | not run |
| Kepler | 1 | not recovered (fold SNR 4.26) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.55; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.26; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Kepler-457 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 1.41) | — | — | — | — | — | — | — | not run |
| Kepler | 8 | folded (SNR 10.7) | — | 0.01900 +0.00109 −0.00113 | 88.60 +0.96 −1.25 | 0.420 +0.243 −0.273 | 17.09 +1.71 −2.79 | 4.403 +0.177 −0.169 | 361 +42 −42 | ok, 8 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.41; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 11 transits folded at one period: T0 2456364.10005 ± 0.00432, P 10.6907511 ± 0.00134 d, 347 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-457 d folded, Kepler](figures/Kepler-457_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-457 d, KIC 8540376 b, KIC 8540376 c subtracted; 84,340 points over 948.872 d, white noise 13060 ppm; periods 0.5 to 87.521 d; the periodogram's noise floor is SNR 5.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.326213 d | 4016 | 1.34 | 6.416 | 16 | candidate (single event: one transit carries 52% of the SNR²) |
| 17.72177 d | 6315 | 1.29 | 6.236 | 7 | candidate (single event: one transit carries 65% of the SNR²) |
| 56.60682 d | 6071 | 2.93 | 6.147 | 3 | alias |
| 23.27529 d | 6688 | 1.2 | 5.738 | 5 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 16, 3.4σ; another planet's transit or a gap's edge?)) |
| 10.19124 d | 3959 | 1.17 | 5.433 | 13 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-457 d, KIC 8540376 b, KIC 8540376 c subtracted; 4,800 points over 118.844 d, white noise 233.7 ppm; periods 0.5 to 59.422 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.849276 d | 176.3 | 1.43 | 5.154 | 17 | candidate |
| 1.524319 d | 138.6 | 0.698 | 5.135 | 0 |  (0 transits with data) |
| 8.46319 d | 248.6 | 1.12 | 5.036 | 3 | candidate |
| 9.961233 d | 153.7 | 3.36 | 4.946 | 10 | unstable |
| 0.5320103 d | 55.69 | 1.42 | 4.933 | 151 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

