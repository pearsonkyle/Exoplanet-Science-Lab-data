# Kepler-782

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158839841 | 12 | 30 min, 10 min, 2 min | 99,857 | 2458683 to 2460559 |
| Kepler | kplr010528068 | 16 | 29 min, 59 s | 105,190 | 2454965 to 2456424 |

## Kepler-782 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.5) | — | — | — | — | — | — | — | not run |
| Kepler | 8 | 8 | 4.03 | 0.02762 +0.00020 −0.00020 | 89.94 +0.04 −0.06 | 0.119 +0.102 −0.084 | 107.31 +0.93 −1.82 | 11.517 +0.057 −0.053 | 763 +11 −11 | ok, 8 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.5; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 8 times over 3.5 yr; T0 2455641.691537 ± 0.002790, P 158.68538758 ± 1.1e-3 d; χ²ᵣ 9.917, scatter 10.83 min (median error 4.03 min). Flags: excess scatter.

Period change (not significant): -462000 ± 197000 ms/yr (ΔBIC -52.41).

![O − C of Kepler-782 b](figures/Kepler-782_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-782 b folded, Kepler](figures/Kepler-782_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-782 b subtracted; 99,288 points over 1875.84 d, white noise 3049 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 50.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 50.15593 d | 40240 | 5.56 | 137.3 | 5 | threshold (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 12554.1) |
| 71.65744 d | 36760 | 5.12 | 126.5 | 4 | threshold (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 17381.2; odd/even depths differ by 128.6σ; odd/even depths differ by 128.3σ (3096 and 78019 ppm): an eclipsing binary at 143.3149 d?) |
| 83.59769 d | 33960 | 5.12 | 123.3 | 5 | threshold (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 13261.9; odd/even depths differ by 89.2σ; odd/even depths differ by 89.3σ (52047 and 641 ppm): an eclipsing binary at 167.1954 d?) |
| 34.51336 d | 29540 | 5.62 | 115.1 | 7 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 47, 214.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 62.9σ; odd/even depths differ by 68.5σ (38547 and 1431 ppm): an eclipsing binary at 69.0267 d?) |
| 62.69758 d | 26610 | 5.12 | 108.4 | 6 | threshold (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 11305.7; odd/even depths differ by 86.4σ; odd/even depths differ by 86.4σ (192 and 43770 ppm): an eclipsing binary at 125.3952 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-782 b subtracted; 104,905 points over 1459.45 d, white noise 94.98 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.45202 d | 51 | 1.99 | 6.651 | 47 | alias |
| 37.47462 d | 70.93 | 1.31 | 6.347 | 16 | candidate (one transit deviates (epoch 26, 5.4σ; another planet's transit or a gap's edge?)) |
| 91.33469 d | 63.69 | 4.16 | 6.343 | 13 | alias (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 10, 7.1σ; another planet's transit or a gap's edge?)) |
| 46.06137 d | 54.27 | 2.4 | 6.057 | 29 | candidate (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 21, 7.8σ; another planet's transit or a gap's edge?)) |
| 61.14086 d | 50.03 | 3.39 | 5.799 | 22 | alias (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 16, 7.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

