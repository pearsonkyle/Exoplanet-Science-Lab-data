# Kepler-237

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 258348597 | 7 | 2 min | 123,890 | 2459391 to 2460533 |
| Kepler | kplr005252423 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-237 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 35 | not recovered (fold SNR 3.21) | — | — | — | — | — | — | — | not run |
| Kepler | 220 | folded (SNR 17.6) | — | 0.01755 +0.00075 −0.00069 | 88.71 +0.79 −0.61 | 0.312 +0.137 −0.191 | 13.77 +0.51 −0.47 | 2.519 +0.113 −0.107 | 308 +27 −24 | ok, 158 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.21; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 240 transits folded at one period: T0 2455679.94437 ± 0.00214, P 4.7151036 ± 0.0000245 d, 316 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-237 b folded, Kepler](figures/Kepler-237_b_kepler_fold.svg)

## Kepler-237 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 2.56) | — | — | — | — | — | — | — | not run |
| Kepler | 132 | folded (SNR 33.8) | — | 0.02578 +0.00055 −0.00057 | 89.47 +0.34 −0.44 | 0.182 +0.140 −0.116 | 19.52 +0.49 −0.60 | 3.181 +0.057 −0.053 | 665 +29 −29 | ok, 130 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.56; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 142 transits folded at one period: T0 2455674.44649 ± 0.00257, P 8.1036346 ± 0.0000506 d, 717 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-237 c folded, Kepler](figures/Kepler-237_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-237 b, Kepler-237 c subtracted; 123,369 points over 1142.48 d, white noise 36380 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.79527 d | 55980 | 1.33 | 9.437 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 63.19685 d | 55980 | 1.33 | 9.437 | 2 | alias (single event: one transit carries 55% of the SNR²) |
| 75.83679 d | 54790 | 1.33 | 9.385 | 2 | alias (single event: one transit carries 54% of the SNR²) |
| 98.74564 d | 32780 | 1.86 | 7.949 | 2 | candidate (single event: one transit carries 61% of the SNR²; odd/even depths differ by 4.2σ (26050 and 74884 ppm): an eclipsing binary at 197.4913 d?) |
| 67.88762 d | 32800 | 1.86 | 7.949 | 2 | alias (single event: one transit carries 61% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-237 b, Kepler-237 c subtracted; 50,008 points over 1426.41 d, white noise 522.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.27703 d | 277.3 | 1.04 | 5.304 | 5 | candidate |
| 4.063965 d | 236 | 0.29 | 4.816 | 0 |  (0 transits with data) |
| 10.0589 d | 244.4 | 0.629 | 4.77 | 0 |  (0 transits with data) |
| 3.626361 d | 156.8 | 0.485 | 4.389 | 0 |  (0 transits with data) |
| 52.70098 d | 433.1 | 0.9 | 4.322 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

