# Kepler-1769

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271261159 | 10 | 30 min, 10 min, 2 min | 91,743 | 2458683 to 2460559 |
| Kepler | kplr007761918 | 18 | 29 min | 65,263 | 2454954 to 2456424 |

## Kepler-1769 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 4.3) | — | — | — | — | — | — | — | not run |
| Kepler | 17 | 17 | 2.74 | 0.03176 +0.00052 −0.00045 | 89.33 +0.04 −0.04 | 0.900 +0.009 −0.010 | 77.41 +3.38 −3.12 | 4.434 +0.056 −0.059 | 1009 +33 −29 | ok, 17 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.3; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 17 times over 3.9 yr; T0 2455675.179138 ± 0.000793, P 89.19363076 ± 1.6e-4 d; χ²ᵣ 2.667, scatter 5.087 min (median error 2.74 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 223.2 ± 24700 ms/yr (ΔBIC 2.833).

![O − C of Kepler-1769 b](figures/Kepler-1769_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1769 b folded, Kepler](figures/Kepler-1769_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1769 b subtracted; 91,335 points over 1875.84 d, white noise 1788 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.65. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.23071 d | 1312 | 6.72 | 6.406 | 3 | unstable |
| 92.88589 d | 2021 | 3.43 | 6.061 | 2 | unstable (single event: one transit carries 62% of the SNR²) |
| 45.73955 d | 1708 | 1.61 | 6.018 | 6 | candidate |
| 89.3225 d | 1194 | 5.19 | 5.898 | 4 | residue |
| 40.49069 d | 744.9 | 5.22 | 5.873 | 8 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1769 b subtracted; 65,062 points over 1470.42 d, white noise 79.29 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.79. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.66461 d | 113.3 | 2.86 | 7.652 | 19 | threshold (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 16, 15.0σ; another planet's transit or a gap's edge?)) |
| 80.65589 d | 119 | 2.94 | 7.406 | 15 | unstable (single event: one transit carries 85% of the SNR²; inconsistent depths: χ²/dof 21.3) |
| 98.2539 d | 116.7 | 3.41 | 7.389 | 14 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 12, 14.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.2σ (46 and 179 ppm): an eclipsing binary at 196.5078 d?) |
| 73.2561 d | 91.6 | 3.8 | 7.247 | 20 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 17, 14.5σ; another planet's transit or a gap's edge?)) |
| 91.58966 d | 115 | 3.64 | 7.169 | 13 | residue (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 13, 14.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

