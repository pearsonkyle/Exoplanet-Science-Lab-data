# Kepler-467

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121214078 | 7 | 30 min, 2 min | 106,574 | 2458683 to 2460533 |
| Kepler | kplr003531558 | 29 | 29 min, 59 s | 772,277 | 2454954 to 2456424 |

## Kepler-467 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.01) | — | — | — | — | — | — | — | not run |
| Kepler | 50 | 47 | 10.2 | 0.01577 +0.00018 −0.00020 | 88.59 +0.13 −0.12 | 0.633 +0.031 −0.039 | 25.75 +0.93 −0.82 | 5.894 +0.054 −0.054 | 249 +6 −6 | ok, 47 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.01; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 19 windows (the model integrates over the longer exposure).

**All missions on one line:** 47 times over 4.0 yr; T0 2455571.520115 ± 0.001010, P 24.99328118 ± 6.3e-5 d; χ²ᵣ 0.7023, scatter 11.5 min (median error 10.2 min). No flag.

No period stands out in the O − C.

Period change (not significant): 2458 ± 10400 ms/yr (ΔBIC 3.795).

![O − C of Kepler-467 b](figures/Kepler-467_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-467 b folded, Kepler](figures/Kepler-467_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-467 b subtracted; 106,138 points over 1849.75 d, white noise 3112 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.76. Listed: 76.60608 d (2130 ppm, SNR 8.621, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.60608 d | 2130 | 5.1 | 8.621 | 2 | candidate (single event: one transit carries 75% of the SNR²) |
| 80.89051 d | 1881 | 5.54 | 8.445 | 2 | alias (single event: one transit carries 76% of the SNR²) |
| 66.61571 d | 1879 | 5.54 | 8.427 | 2 | alias (single event: one transit carries 76% of the SNR²) |
| 70.75228 d | 1622 | 5.1 | 8.128 | 3 | alias (single event: one transit carries 71% of the SNR²; odd/even depths differ by 3.2σ) |
| 58.94318 d | 1939 | 3.96 | 7.738 | 2 | alias (single event: one transit carries 81% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-467 b subtracted; 770,243 points over 1470.42 d, white noise 91.41 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Listed: 72.39484 d (63.98 ppm, SNR 8.339, 16 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.39484 d | 63.98 | 5.17 | 8.339 | 16 | threshold (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 8, 14.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ; odd/even depths differ by 4.5σ (34 and 104 ppm): an eclipsing binary at 144.7897 d?) |
| 51.5208 d | 48.79 | 5.16 | 7.603 | 23 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 12, 15.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ; odd/even depths differ by 4.7σ (25 and 87 ppm): an eclipsing binary at 103.0416 d?) |
| 95.62027 d | 74.96 | 3.6 | 7.482 | 14 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 6, 10.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (41 and 113 ppm): an eclipsing binary at 191.2405 d?) |
| 54.62729 d | 44.71 | 5.04 | 7.196 | 25 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 11, 15.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.7σ (70 and 23 ppm): an eclipsing binary at 109.2546 d?) |
| 31.44562 d | 29.63 | 5.96 | 6.802 | 42 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 20, 15.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.2σ (15 and 43 ppm): an eclipsing binary at 62.8912 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

