# Kepler-1514

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137685450 | 9 | 30 min, 2 min | 147,690 | 2458683 to 2460559 |
| Kepler | kplr002581316 | 18 | 29 min | 65,264 | 2454954 to 2456424 |

## Kepler-1514 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | 2 | 5.73 | 0.08244 +0.00096 −0.00092 | 89.93 +0.05 −0.04 | 0.201 +0.117 −0.139 | 127.11 +2.48 −3.88 | 20.829 +0.175 −0.173 | 6796 +160 −151 | ok, 2 windows |
| Kepler | 7 | 7 | 0.571 | 0.08835 +0.00016 −0.00018 | 89.93 +0.01 −0.01 | 0.212 +0.027 −0.033 | 124.86 +0.76 −0.75 | 21.291 +0.023 −0.020 | 7806 +28 −31 | ok, 7 windows |

**All missions on one line:** 9 times over 14.9 yr; T0 2455725.315718 ± 0.000354, P 217.83180533 ± 1.6e-4 d; χ²ᵣ 5.905, scatter 5.405 min (median error 0.613 min). Flags: excess scatter.

Period change (not significant): -7740 ± 5290 ms/yr (ΔBIC -10.46).

![O − C of Kepler-1514 b](figures/Kepler-1514_b_oc.svg)

**Kepler and TESS in one fit** (Kepler 7 transits, TESS 2 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.08820 +0.00015 −0.00020, i 89.94 +0.01 −0.01°, P 217.83180567 d (+5.3e-5 −6.0e-5), not converged. Each mission alone: Kepler 0.0883524 ± 0.000168, TESS 0.0824402 ± 0.000942 (6.18σ apart). The missions' own fits give Rp/R★ 6.18σ apart (Kepler 0.08835, TESS 0.08244): one Rp/R★ for both is then doubtful (another star's light in one aperture, or spots).

**Velocities:** no useful velocities.

**Long baseline:** 9 times over 14.91 yr (Kepler 7, TESS 2): dP/dt -7740 ± 4760 ms/yr (ΔBIC -0.4497). No flag.

![All published times of Kepler-1514 b](figures/Kepler-1514_b_baseline.svg)

![Kepler-1514 b folded, TESS](figures/Kepler-1514_b_tess_fold.svg)

![Kepler-1514 b folded, Kepler](figures/Kepler-1514_b_kepler_fold.svg)

## Kepler-1514 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 3.32) | — | — | — | — | — | — | — | not run |
| Kepler | 128 | folded (SNR 21.5) | — | 0.00863 +0.00021 −0.00024 | 87.83 +0.23 −0.21 | 0.641 +0.038 −0.047 | 16.89 +0.64 −0.63 | 3.706 +0.089 −0.074 | 74 +4 −4 | ok, 127 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.32; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 140 transits folded at one period: T0 2455693.04820 ± 0.00326, P 10.5141796 ± 0.0000809 d, 67.3 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1514 c folded, Kepler](figures/Kepler-1514_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1514 b, Kepler-1514 c subtracted; 146,960 points over 1875.82 d, white noise 2466 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.4647 d | 880.2 | 6.98 | 8.004 | 3 | alias (single event: one transit carries 62% of the SNR²) |
| 66.64609 d | 1066 | 6.43 | 7.598 | 3 | candidate (single event: one transit carries 82% of the SNR²) |
| 94.67246 d | 1454 | 4.2 | 7.5 | 2 | candidate (single event: one transit carries 84% of the SNR²) |
| 87.98735 d | 916.4 | 6.43 | 7.048 | 3 | alias (single event: one transit carries 84% of the SNR²) |
| 59.3384 d | 854.7 | 4.2 | 6.951 | 4 | candidate (single event: one transit carries 75% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1514 b, Kepler-1514 c subtracted; 64,976 points over 1470.42 d, white noise 68.58 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 48.95249 d | 50.21 | 2.92 | 6.614 | 27 | candidate |
| 61.63147 d | 47.96 | 3.05 | 6.119 | 24 | candidate |
| 18.60243 d | 18.23 | 6.89 | 6.047 | 76 | candidate |
| 8.81885 d | 20.61 | 1.96 | 5.524 | 152 | candidate |
| 3.176709 d | 13.42 | 1.62 | 5.501 | 412 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

