# Kepler-703

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 171968443 | 3 | 2 min | 55,098 | 2459420 to 2459824 |
| Kepler | kplr006392727 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-703 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 4.04) | — | — | — | — | — | — | — | not run |
| Kepler | 297 | 295 | 4.01 | 0.05834 +0.00119 −0.00103 | 87.71 +0.92 −0.77 | 0.483 +0.111 −0.173 | 12.05 +1.00 −0.92 | 2.739 +0.033 −0.030 | 3403 +140 −119 | ok, 295 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.04; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 295 times over 4.0 yr; T0 2455704.252653 ± 0.000203, P 4.58352026 ± 2.2e-6 d; χ²ᵣ 1.628, scatter 6.11 min (median error 4.01 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -341.3 ± 379 ms/yr (ΔBIC 4.365).

![O − C of Kepler-703 b](figures/Kepler-703_b_oc.svg)

**Velocities:** no velocities.

![Kepler-703 b folded, Kepler](figures/Kepler-703_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-703 b subtracted; 54,944 points over 404.23 d, white noise 43390 ppm; periods 0.5 to 51.353 d; the periodogram's noise floor is SNR 4.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9746197 d | 7195 | 1.08 | 6.405 | 79 | candidate |
| 1.46096 d | 5187 | 3.02 | 6.294 | 52 | alias |
| 0.7304114 d | 3463 | 2.79 | 5.728 | 106 | alias |
| 2.684106 d | 8471 | 1.8 | 5.622 | 29 | candidate |
| 1.216676 d | 4586 | 2.56 | 5.512 | 63 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-703 b subtracted; 64,578 points over 1459.45 d, white noise 493.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.606884 d | 107 | 25.2 | 9.31 | 183 | threshold |
| 22.91782 d | 277 | 10.2 | 8.91 | 59 | residue (inconsistent depths: χ²/dof 4.8) |
| 84.33834 d | 605.8 | 8.44 | 8.324 | 14 | threshold (inconsistent depths: χ²/dof 16.7) |
| 3.788695 d | 79.21 | 16.9 | 7.974 | 360 | unstable (inconsistent depths: χ²/dof 1.6) |
| 96.02944 d | 522.5 | 9.14 | 7.274 | 13 | candidate (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 9.0) |

![Periodogram, Kepler](figures/residual_kepler.svg)

