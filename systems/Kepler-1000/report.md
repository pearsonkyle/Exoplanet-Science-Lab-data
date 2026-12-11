# Kepler-1000

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158322296 | 12 | 30 min, 10 min, 2 min | 85,594 | 2458683 to 2460559 |
| Kepler | kplr010063802 | 18 | 29 min | 65,260 | 2454954 to 2456424 |

## Kepler-1000 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.81) | — | — | — | — | — | — | — | not run |
| Kepler | 12 | 12 | 11.5 | 0.02787 +0.00050 −0.00045 | 89.74 +0.14 −0.11 | 0.344 +0.121 −0.180 | 77.21 +3.63 −4.35 | 11.517 +0.117 −0.119 | 777 +28 −25 | ok, 12 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.81; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 12 times over 3.9 yr; T0 2455807.315745 ± 0.002750, P 120.01909433 ± 7.6e-4 d; χ²ᵣ 2.356, scatter 17.39 min (median error 11.5 min). No flag.

No period stands out in the O − C.

Period change (not significant): -59260 ± 138000 ms/yr (ΔBIC 2.05).

![O − C of Kepler-1000 b](figures/Kepler-1000_b_oc.svg)

![Kepler-1000 b folded, Kepler](figures/Kepler-1000_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1000 b subtracted; 85,091 points over 1875.84 d, white noise 3920 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.55516 d | 5091 | 4.85 | 13.53 | 3 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 17, 3.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (5944 and 3194 ppm): an eclipsing binary at 191.1103 d?) |
| 67.07938 d | 5862 | 5.32 | 13.52 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, -3.2σ; another planet's transit or a gap's edge?)) |
| 84.73185 d | 5852 | 5.32 | 13.5 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, -3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (6940 and 3436 ppm): an eclipsing binary at 169.4637 d?) |
| 92.70345 d | 5171 | 4.47 | 13.42 | 4 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 3, -4.1σ; another planet's transit or a gap's edge?)) |
| 48.76233 d | 5129 | 3.79 | 13.28 | 4 | candidate (single event: one transit carries 65% of the SNR²; inconsistent depths: χ²/dof 28.4) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1000 b subtracted; 65,035 points over 1470.42 d, white noise 117.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.61627 d | 35.31 | 1.33 | 5.331 | 352 | alias |
| 1.308276 d | 16.73 | 6.16 | 5.283 | 1040 | alias |
| 25.4396 d | 66.18 | 8.51 | 5.273 | 54 | candidate |
| 42.08022 d | 79.81 | 9.27 | 5.234 | 32 | candidate |
| 34.7507 d | 76.18 | 8.69 | 5.192 | 38 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

