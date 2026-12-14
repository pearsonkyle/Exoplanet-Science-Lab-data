# Kepler-1063

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122451550 | 8 | 30 min, 10 min, 2 min | 68,983 | 2458683 to 2460533 |
| Kepler | kplr002985767 | 18 | 29 min | 65,263 | 2454954 to 2456424 |

## Kepler-1063 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 3.93) | — | — | — | — | — | — | — | not run |
| Kepler | 95 | folded (SNR 26.4) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.93; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 105 transits folded at one period: T0 2455691.02477 ± 0.00116, P 14.0796189 ± 0.0000385 d, 150 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1063 b subtracted; 68,602 points over 1849.77 d, white noise 5871 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 15.1. Listed: 86.26714 d (32490 ppm, SNR 34.15, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.53114 d | 91080 | 1.78 | 37.83 | 1 | threshold (1 transit with data) |
| 61.68743 d | 91080 | 1.78 | 37.83 | 1 | threshold (1 transit with data) |
| 70.47169 d | 28500 | 7.52 | 37.79 | 2 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 21.8σ; another planet's transit or a gap's edge?)) |
| 64.06517 d | 28460 | 7.52 | 37.79 | 2 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 21.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 29.8σ; odd/even depths differ by 29.8σ (7837 and 52462 ppm): an eclipsing binary at 128.1303 d?) |
| 88.08961 d | 28430 | 7.52 | 37.77 | 2 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 21.8σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.835, 4829 ppm (SNR 11.8): the planet's dayside, or an eclipsing binary) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1063 b subtracted; 65,038 points over 1470.42 d, white noise 78.49 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.77401 d | 27.18 | 2.28 | 6.115 | 92 | unstable |
| 10.02099 d | 45.55 | 0.564 | 6.089 | 0 |  (0 transits with data) |
| 3.601571 d | 16.21 | 1.41 | 5.753 | 297 | candidate |
| 6.103202 d | 21.18 | 1.33 | 5.647 | 158 | candidate |
| 6.002926 d | 26.32 | 0.844 | 5.634 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

