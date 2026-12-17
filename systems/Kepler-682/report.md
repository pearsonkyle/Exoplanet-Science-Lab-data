# Kepler-682

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 299161524 | 8 | 2 min | 122,580 | 2460286 to 2460584 |
| Kepler | kplr012644822 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-682 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | folded (SNR 7.5) | — | 0.07478 +0.00639 −0.00618 | 85.94 +0.47 −0.45 | 0.819 +0.046 −0.060 | 11.52 +0.79 −0.67 | 5.830 +0.442 −0.406 | 5593 +996 −886 | ok, 16 windows |
| Kepler | 104 | 104 | 2.96 | 0.07756 +0.00045 −0.00047 | 87.15 +0.13 −0.13 | 0.723 +0.016 −0.017 | 14.54 +0.34 −0.34 | 5.304 +0.034 −0.030 | 6015 +70 −73 | ok, 104 windows |

TESS: too shallow to time transit by transit; all 18 transits folded at one period: T0 2460436.98318 ± 0.00447, P 12.6123349 ± 0.000654 d, 5130 ppm in the fold.

**All missions on one line:** 104 times over 3.9 yr; T0 2455694.935238 ± 0.000261, P 12.61189509 ± 7.8e-6 d; χ²ᵣ 1.683, scatter 4.058 min (median error 2.96 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 1658 ± 1370 ms/yr (ΔBIC 2.179).

![O − C of Kepler-682 b](figures/Kepler-682_b_oc.svg)

**Velocities:** no velocities.

![Kepler-682 b folded, TESS](figures/Kepler-682_b_tess_fold.svg)

![Kepler-682 b folded, Kepler](figures/Kepler-682_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-682 b subtracted; 121,828 points over 298.536 d, white noise 25240 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.21387 d | 12270 | 5.4 | 7.442 | 3 | candidate (single event: one transit carries 75% of the SNR²) |
| 53.97345 d | 15490 | 3.17 | 6.972 | 2 | alias (single event: one transit carries 94% of the SNR²) |
| 6.382343 d | 8035 | 0.54 | 6.511 | 28 | candidate (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 40, 7.6σ; another planet's transit or a gap's edge?)) |
| 39.10287 d | 9157 | 2.04 | 6.4 | 5 | candidate (single event: one transit carries 74% of the SNR²) |
| 32.08492 d | 7119 | 2.87 | 6.272 | 6 | alias (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 6, 4.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-682 b subtracted; 64,603 points over 1459.45 d, white noise 485.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.55939 d | 367.6 | 4.83 | 7.179 | 15 | alias (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 4.9) |
| 87.46296 d | 383.7 | 4.51 | 6.823 | 14 | alias (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 5, 6.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.4σ (551 and 170 ppm): an eclipsing binary at 174.9259 d?) |
| 22.43956 d | 146.3 | 5.77 | 6.424 | 58 | candidate (one transit deviates (epoch 42, 6.9σ; another planet's transit or a gap's edge?)) |
| 3.939003 d | 259.4 | 0.36 | 6.06 | 0 |  (0 transits with data) |
| 10.58752 d | 178.1 | 2.15 | 5.969 | 129 | unstable |

![Periodogram, Kepler](figures/residual_kepler.svg)

