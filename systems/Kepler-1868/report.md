# Kepler-1868

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 275571117 | 10 | 30 min, 2 min, 10 min | 122,086 | 2458683 to 2460559 |
| Kepler | kplr007826659 | 16 | 29 min, 59 s | 106,437 | 2454965 to 2456391 |

## Kepler-1868 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.65) | — | — | — | — | — | — | — | not run |
| Kepler | 7 | 6 | 3.83 | 0.04275 +0.00054 −0.00056 | 89.81 +0.02 −0.02 | 0.655 +0.031 −0.032 | 196.00 +6.46 −6.66 | 6.675 +0.073 −0.066 | 1828 +46 −48 | ok, 6 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.65; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 6 times over 3.5 yr; T0 2455745.226874 ± 0.005960, P 211.02881463 ± 2.7e-3 d; χ²ᵣ 32.82, scatter 16.8 min (median error 3.83 min). Flags: excess scatter.

![O − C of Kepler-1868 b](figures/Kepler-1868_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1868 b folded, Kepler](figures/Kepler-1868_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1868 b subtracted; 121,603 points over 1875.84 d, white noise 6351 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.61. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.05174 d | 4019 | 1.23 | 6.303 | 7 | candidate (one transit deviates (epoch 21, -4.0σ; another planet's transit or a gap's edge?)) |
| 15.39263 d | 3033 | 0.858 | 6.298 | 15 | candidate |
| 61.98153 d | 5862 | 1.87 | 6.16 | 3 | candidate |
| 94.649 d | 6567 | 1.23 | 5.925 | 3 | candidate |
| 92.96753 d | 10350 | 1.34 | 5.822 | 1 |  (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1868 b subtracted; 106,111 points over 1426.42 d, white noise 171 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.28643 d | 283.5 | 1.51 | 8.612 | 12 | threshold (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 12, 8.5σ; another planet's transit or a gap's edge?)) |
| 97.63839 d | 257.5 | 1.35 | 7.634 | 9 | candidate (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 10, 8.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.6σ; odd/even depths differ by 3.2σ (160 and 377 ppm): an eclipsing binary at 195.2768 d?) |
| 72.34064 d | 210.6 | 1.2 | 7.225 | 9 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 14, 8.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ; odd/even depths differ by 3.2σ (123 and 309 ppm): an eclipsing binary at 144.6813 d?) |
| 91.83822 d | 231.2 | 1.32 | 7.207 | 9 | candidate (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 11, 8.2σ; another planet's transit or a gap's edge?)) |
| 66.38294 d | 155.7 | 2.17 | 7.168 | 20 | threshold (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 15, 9.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

