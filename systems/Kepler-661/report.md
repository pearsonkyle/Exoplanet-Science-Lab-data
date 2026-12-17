# Kepler-661

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164557360 | 3 | 2 min | 47,006 | 2460480 to 2460559 |
| Kepler | kplr010583066 | 20 | 29 min, 59 s | 274,620 | 2454965 to 2456424 |

## Kepler-661 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 1.45) | — | — | — | — | — | — | — | not run |
| Kepler | 202 | folded (SNR 58.9) | — | 0.04397 +0.00126 −0.00137 | 87.51 +0.18 −0.18 | 0.809 +0.023 −0.027 | 18.57 +0.84 −0.77 | 1.639 +0.049 −0.048 | 1934 +113 −119 | ok, 24 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.45; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 226 transits folded at one period: T0 2455691.94348 ± 0.0013, P 6.0293127 ± 0.0000186 d, 1610 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-661 b folded, Kepler](figures/Kepler-661_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-661 b subtracted; 46,723 points over 79.3177 d, white noise 34110 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.15395 d | 33770 | 2.94 | 7.199 | 1 |  (1 transit with data) |
| 37.11605 d | 20710 | 2.59 | 6.464 | 2 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 2.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (11068 and 35093 ppm): an eclipsing binary at 74.2321 d?) |
| 25.02303 d | 15110 | 2.91 | 6.141 | 3 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 0, 3.9σ; another planet's transit or a gap's edge?)) |
| 19.24968 d | 16150 | 2.45 | 6.127 | 3 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 0, 3.8σ; another planet's transit or a gap's edge?)) |
| 30.68721 d | 14270 | 3 | 5.893 | 3 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 4.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-661 b subtracted; 273,842 points over 1459.45 d, white noise 612.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.697223 d | 228.1 | 0.218 | 6.056 | 90 | alias |
| 4.287976 d | 187.5 | 0.777 | 6.053 | 36 | alias |
| 4.432944 d | 200.3 | 0.666 | 5.89 | 35 | candidate |
| 0.5972588 d | 105.2 | 0.291 | 5.52 | 253 | alias |
| 3.535328 d | 174.4 | 0.582 | 5.231 | 43 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

