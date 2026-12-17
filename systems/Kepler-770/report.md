# Kepler-770

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120891972 | 4 | 2 min | 72,010 | 2459391 to 2460533 |
| Kepler | kplr003218908 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-770 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.23) | — | — | — | — | — | — | — | not run |
| Kepler | 72 | folded (SNR 33.4) | — | 0.02410 +0.00047 −0.00042 | 88.34 +0.15 −0.13 | 0.750 +0.027 −0.035 | 25.89 +1.25 −1.13 | 3.900 +0.061 −0.053 | 581 +23 −20 | ok, 71 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.23; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 77 transits folded at one period: T0 2455701.65950 ± 0.00325, P 18.9253672 ± 0.000146 d, 498 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-770 b folded, Kepler](figures/Kepler-770_b_kepler_fold.svg)

## Kepler-770 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 69 | not recovered (fold SNR 4.1) | — | — | — | — | — | — | — | not run |
| Kepler | 907 | folded (SNR 22.2) | — | 0.01095 +0.00034 −0.00031 | 87.40 +1.66 −1.84 | 0.217 +0.139 −0.138 | 4.73 +0.15 −0.17 | 2.355 +0.075 −0.065 | 120 +7 −7 | ok, 642 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.1; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 971 transits folded at one period: T0 2455693.64394 ± 0.00197, P 1.4753223 ± 0.00000688 d, 120 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-770 c folded, Kepler](figures/Kepler-770_c_kepler_fold.svg)

## Kepler-770 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 3.9) | — | — | — | — | — | — | — | not run |
| Kepler | 320 | folded (SNR 20.2) | — | 0.01369 +0.00040 −0.00038 | 86.40 +0.52 −0.43 | 0.597 +0.045 −0.065 | 9.51 +0.46 −0.42 | 2.748 +0.058 −0.055 | 188 +11 −10 | ok, 303 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.9; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 348 transits folded at one period: T0 2455694.26062 ± 0.0023, P 4.1524708 ± 0.0000227 d, 169 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-770 d folded, Kepler](figures/Kepler-770_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-770 b, Kepler-770 c, Kepler-770 d subtracted; 71,701 points over 1142.48 d, white noise 18500 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 5.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 42.56139 d | 7049 | 6.27 | 8.026 | 3 | candidate (single event: one transit carries 58% of the SNR²) |
| 69.1626 d | 8853 | 6.31 | 7.835 | 2 | alias (single event: one transit carries 66% of the SNR²) |
| 55.33008 d | 8853 | 6.31 | 7.835 | 2 | alias (single event: one transit carries 66% of the SNR²) |
| 58.24219 d | 8842 | 6.31 | 7.826 | 2 | alias (single event: one transit carries 66% of the SNR²) |
| 65.09422 d | 8841 | 6.31 | 7.825 | 2 | alias (single event: one transit carries 66% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-770 b, Kepler-770 c, Kepler-770 d subtracted; 64,609 points over 1459.45 d, white noise 306.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.717475 d | 73.37 | 0.422 | 5.443 | 0 |  (0 transits with data) |
| 14.78978 d | 112.5 | 1.52 | 5.417 | 86 | candidate |
| 1.148243 d | 39.35 | 0.752 | 4.791 | 0 |  (0 transits with data) |
| 0.5136604 d | 34.64 | 0.375 | 4.459 | 0 |  (0 transits with data) |
| 0.7217087 d | 32.2 | 0.607 | 4.437 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

