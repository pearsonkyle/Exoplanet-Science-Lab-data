# Kepler-1899

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137348756 | 1 | 2 min | 16,564 | 2460313 to 2460340 |
| Kepler | kplr002715695 | 15 | 29 min | 59,037 | 2455003 to 2456424 |

## Kepler-1899 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.47) | — | — | — | — | — | — | — | not run |
| Kepler | 298 | folded (SNR 10.9) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.47; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 323 transits folded at one period: T0 2455714.14996 ± 0.00154, P 4.0957731 ± 0.0000154 d, 338 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1899 b subtracted; 16,454 points over 26.6623 d, white noise 50000 ppm; periods 0.5 to 13.331 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.026843 d | 20950 | 1.95 | 5.938 | 5 | candidate |
| 3.018101 d | 15480 | 1.69 | 5.57 | 9 | alias (single event: one transit carries 61% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (5861 and 23269 ppm): an eclipsing binary at 6.0362 d?) |
| 2.415739 d | 10730 | 2.34 | 5.268 | 12 | alias (single event: one transit carries 50% of the SNR²; one transit deviates (epoch 6, 4.5σ; another planet's transit or a gap's edge?)) |
| 1.20887 d | 9004 | 1.71 | 4.986 | 21 | candidate |
| 3.4089 d | 11890 | 2.96 | 4.969 | 7 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 4, 4.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1899 b subtracted; 58,882 points over 1421.19 d, white noise 882.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.558795 d | 319.6 | 1.71 | 7.885 | 160 | threshold |
| 15.11766 d | 451.5 | 1.31 | 6.883 | 53 | alias |
| 30.23484 d | 477.7 | 1.97 | 6.349 | 42 | alias |
| 22.67655 d | 523.3 | 1.18 | 6.317 | 19 | alias |
| 1.307957 d | 289.7 | 0.24 | 6.211 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

