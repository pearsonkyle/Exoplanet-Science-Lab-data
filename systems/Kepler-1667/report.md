# Kepler-1667

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48353636 | 12 | 30 min, 10 min, 2 min | 102,511 | 2458683 to 2460559 |
| Kepler | kplr010713616 | 17 | 29 min, 59 s | 103,864 | 2454954 to 2456424 |

## Kepler-1667 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.04) | — | — | — | — | — | — | — | not run |
| Kepler | 14 | 14 | 9.89 | 0.02358 +0.00045 −0.00051 | 89.66 +0.09 −0.07 | 0.473 +0.073 −0.110 | 79.95 +4.30 −3.71 | 7.251 +0.102 −0.120 | 556 +21 −24 | ok, 14 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.04; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 14 times over 3.7 yr; T0 2455620.506277 ± 0.001680, P 83.57810067 ± 4.0e-4 d; χ²ᵣ 0.827, scatter 8.312 min (median error 9.89 min). No flag.

No period stands out in the O − C.

Period change (not significant): 39420 ± 64800 ms/yr (ΔBIC 2.269).

![O − C of Kepler-1667 b](figures/Kepler-1667_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1667 b folded, Kepler](figures/Kepler-1667_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1667 b subtracted; 101,917 points over 1875.84 d, white noise 5202 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.79. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.5611 d | 12430 | 1.78 | 13.45 | 2 | residue (single event: one transit carries 51% of the SNR²; one transit deviates (epoch 13, 6.5σ; another planet's transit or a gap's edge?)) |
| 95.20457 d | 9398 | 2.12 | 11.59 | 2 | alias (single event: one transit carries 83% of the SNR²) |
| 93.54672 d | 7915 | 1.78 | 10.47 | 3 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 11, -3.4σ; another planet's transit or a gap's edge?)) |
| 89.02297 d | 6692 | 2.71 | 10.46 | 3 | unstable (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 8, -5.0σ; another planet's transit or a gap's edge?)) |
| 64.53815 d | 7701 | 1.64 | 10.26 | 3 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 0, -3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.2σ (9350 and 1775 ppm): an eclipsing binary at 129.0763 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1667 b subtracted; 103,532 points over 1470.42 d, white noise 143.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.4578 d | 124.4 | 1.53 | 6.059 | 20 | candidate |
| 10.71483 d | 62.32 | 0.989 | 5.946 | 4 | candidate |
| 9.422879 d | 53.96 | 1.12 | 5.92 | 44 | alias |
| 21.43031 d | 66.94 | 1.57 | 5.768 | 61 | alias |
| 36.90742 d | 80.77 | 1.88 | 5.762 | 35 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

