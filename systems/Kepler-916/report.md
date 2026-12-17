# Kepler-916

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159581842 | 3 | 2 min | 47,924 | 2460480 to 2460559 |
| Kepler | kplr009401997 | 16 | 29 min | 64,798 | 2454965 to 2456424 |

## Kepler-916 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 1.91) | — | — | — | — | — | — | — | not run |
| Kepler | 42 | folded (SNR 13.8) | — | 0.01842 +0.00075 −0.00079 | 89.35 +0.13 −0.12 | 0.538 +0.072 −0.091 | 47.32 +1.94 −2.25 | 4.519 +0.144 −0.151 | 339 +28 −29 | ok, 41 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.91; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 44 transits folded at one period: T0 2455714.34314 ± 0.00388, P 32.2962200 ± 0.000305 d, 320 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-916 b folded, Kepler](figures/Kepler-916_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-916 b subtracted; 47,665 points over 79.3182 d, white noise 30850 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.70987 d | 12860 | 4.92 | 6.977 | 3 | alias (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 4, -3.2σ; another planet's transit or a gap's edge?)) |
| 1.011781 d | 7627 | 0.361 | 5.909 | 64 | candidate |
| 23.33654 d | 9653 | 3.71 | 5.834 | 4 | alias (single event: one transit carries 76% of the SNR²) |
| 18.16688 d | 9504 | 3.81 | 5.822 | 4 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 2, 3.2σ; another planet's transit or a gap's edge?)) |
| 21.6314 d | 12550 | 2.55 | 5.668 | 3 | alias (single event: one transit carries 78% of the SNR²; odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (7833 and 23634 ppm): an eclipsing binary at 43.2628 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-916 b subtracted; 64,568 points over 1459.45 d, white noise 390.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.585597 d | 171.8 | 0.512 | 6.764 | 0 |  (0 transits with data) |
| 12.26446 d | 203.7 | 0.896 | 6.361 | 0 |  (0 transits with data) |
| 15.71045 d | 178.6 | 1.3 | 5.865 | 46 | candidate |
| 12.49315 d | 175.3 | 0.9 | 5.549 | 0 |  (0 transits with data) |
| 5.775565 d | 101.3 | 1.18 | 5.334 | 100 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

