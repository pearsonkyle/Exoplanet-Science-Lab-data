# Kepler-1186

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158730884 | 3 | 2 min | 45,776 | 2460480 to 2460559 |
| Kepler | kplr010132832 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1186 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 1.63) | — | — | — | — | — | — | — | not run |
| Kepler | 81 | folded (SNR 17.2) | — | 0.02325 +0.00147 −0.00126 | 88.25 +0.29 −0.28 | 0.876 +0.031 −0.047 | 28.74 +3.86 −3.13 | 2.261 +0.106 −0.097 | 540 +71 −57 | ok, 43 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.63; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 91 transits folded at one period: T0 2455699.84380 ± 0.00184, P 16.0767782 ± 0.0000704 d, 427 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1186 b folded, Kepler](figures/Kepler-1186_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1186 b subtracted; 45,506 points over 79.318 d, white noise 25720 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.65395 d | 19070 | 0.718 | 5.751 | 4 | candidate |
| 5.580229 d | 6203 | 2.03 | 5.643 | 13 | candidate |
| 13.48617 d | 12060 | 2.22 | 5.44 | 4 | candidate (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 0, 3.7σ; another planet's transit or a gap's edge?)) |
| 1.590755 d | 6688 | 0.502 | 5.32 | 41 | candidate |
| 0.65025 d | 4935 | 0.373 | 5.301 | 100 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1186 b subtracted; 64,587 points over 1459.45 d, white noise 407.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.384104 d | 104.8 | 0.494 | 5.405 | 0 |  (0 transits with data) |
| 4.659035 d | 103.9 | 0.956 | 5.32 | 0 |  (0 transits with data) |
| 6.637012 d | 134.1 | 0.812 | 5.282 | 0 |  (0 transits with data) |
| 9.408699 d | 128.5 | 1.21 | 5.236 | 60 | candidate |
| 2.554541 d | 76.5 | 0.925 | 5.22 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

