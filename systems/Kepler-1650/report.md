# Kepler-1650

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273502299 | 7 | 2 min, 10 min, 3 min | 99,428 | 2459420 to 2460559 |
| Kepler | kplr007304449 | 16 | 29 min | 63,172 | 2455003 to 2456424 |

## Kepler-1650 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 119 | not recovered (fold SNR 2.89) | — | — | — | — | — | — | — | not run |
| Kepler | 842 | folded (SNR 45.1) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.89; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 912 transits folded at one period: T0 2455713.91788 ± 0.000927, P 1.5381830 ± 0.00000347 d, 691 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1650 b subtracted; 98,993 points over 1139.21 d, white noise 39000 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 6.69. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.25696 d | 105600 | 0.504 | 10.62 | 2 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 12, 6.7σ; another planet's transit or a gap's edge?)) |
| 89.61444 d | 129200 | 0.464 | 10.49 | 1 |  (1 transit with data) |
| 59.74296 d | 129200 | 0.464 | 10.49 | 1 |  (1 transit with data; odd/even depths differ by 7.7σ (243640 and 52978 ppm): an eclipsing binary at 119.4859 d?) |
| 68.42783 d | 118200 | 0.504 | 9.893 | 2 | candidate (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 13, 5.9σ; another planet's transit or a gap's edge?)) |
| 65.8654 d | 64250 | 2.77 | 9.594 | 3 | candidate (single event: one transit carries 87% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1650 b subtracted; 62,966 points over 1421.19 d, white noise 587.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7640197 d | 140.2 | 0.205 | 5.739 | 0 |  (0 transits with data) |
| 1.224363 d | 162 | 0.236 | 5.597 | 0 |  (0 transits with data) |
| 1.919264 d | 109.3 | 0.706 | 5.235 | 0 |  (0 transits with data) |
| 0.6510277 d | 116.6 | 0.208 | 5.206 | 0 |  (0 transits with data) |
| 0.6306153 d | 110.5 | 0.206 | 5.017 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

