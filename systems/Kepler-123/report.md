# Kepler-123

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272944990 | 4 | 2 min | 74,625 | 2460313 to 2460559 |
| Kepler | kplr007219825 | 19 | 29 min, 59 s | 332,757 | 2454965 to 2456424 |

## Kepler-123 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.46) | — | — | — | — | — | — | — | not run |
| Kepler | 61 | 54 | 12.4 | 0.02146 +0.00088 −0.00063 | 88.95 +0.70 −0.71 | 0.475 +0.194 −0.299 | 25.84 +2.87 −4.12 | 4.627 +0.075 −0.071 | 461 +39 −27 | ok, 54 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.46; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 54 times over 3.9 yr; T0 2455674.616921 ± 0.001330, P 17.23237397 ± 5.6e-5 d; χ²ᵣ 1.607, scatter 18.42 min (median error 12.4 min). No flag.

No period stands out in the O − C.

Period change (not significant): -13830 ± 9220 ms/yr (ΔBIC 0.3676).

![O − C of Kepler-123 b](figures/Kepler-123_b_oc.svg)

![Kepler-123 b folded, Kepler](figures/Kepler-123_b_kepler_fold.svg)

## Kepler-123 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.83) | — | — | — | — | — | — | — | not run |
| Kepler | 41 | folded (SNR 10.7) | — | 0.01096 +0.00073 −0.00065 | 88.87 +0.61 −0.55 | 0.651 +0.141 −0.289 | 33.03 +7.03 −6.14 | 4.773 +0.201 −0.211 | 120 +16 −14 | ok, 42 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.83; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 49 transits folded at one period: T0 2455697.76637 ± 0.00471, P 26.6954377 ± 0.000298 d, 107 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-123 c folded, Kepler](figures/Kepler-123_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-123 b, Kepler-123 c subtracted; 74,310 points over 246.344 d, white noise 13310 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 4.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9221565 d | 2713 | 0.33 | 5.816 | 108 | candidate |
| 5.461464 d | 4203 | 0.701 | 5.648 | 20 | candidate |
| 1.407642 d | 2571 | 0.494 | 5.508 | 72 | candidate |
| 1.92661 d | 2128 | 0.903 | 5.268 | 53 | candidate |
| 13.67451 d | 4196 | 1.94 | 5.211 | 7 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-123 b, Kepler-123 c subtracted; 331,732 points over 1459.46 d, white noise 185.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.54715 d | 105.2 | 1.72 | 6.658 | 48 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 64, 16.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.8σ (41 and 162 ppm): an eclipsing binary at 45.0943 d?) |
| 15.14723 d | 107.9 | 1.05 | 6.577 | 20 | unstable |
| 57.0405 d | 178.6 | 1.39 | 6.463 | 18 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 25, 16.0σ; another planet's transit or a gap's edge?)) |
| 2.210003 d | 41.46 | 0.794 | 5.842 | 88 | alias |
| 7.768618 d | 56.17 | 1.42 | 5.685 | 133 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

