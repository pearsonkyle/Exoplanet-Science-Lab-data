# Kepler-1651

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48353358 | 13 | 2 min, 30 min | 201,513 | 2458683 to 2460559 |
| Kepler | kplr010905746 | 13 | 29 min, 59 s | 377,468 | 2454954 to 2456391 |

## Kepler-1651 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 35 | folded (SNR 13.8) | — | 0.03967 +0.00154 −0.00160 | 88.72 +0.18 −0.16 | 0.695 +0.048 −0.063 | 31.22 +2.06 −1.75 | 1.867 +0.069 −0.063 | 1574 +124 −124 | ok, 33 windows |
| Kepler | 46 | 44 | 2.65 | 0.03741 +0.00047 −0.00059 | 88.87 +0.16 −0.15 | 0.629 +0.046 −0.063 | 31.98 +1.81 −1.60 | 1.947 +0.019 −0.016 | 1399 +36 −43 | ok, 44 windows |

TESS: too shallow to time transit by transit; all 39 transits folded at one period: T0 2459624.25287 ± 0.00151, P 9.8786975 ± 0.0000276 d, 1390 ppm in the fold.

**All missions on one line:** 44 times over 3.9 yr; T0 2456156.849395 ± 0.000192, P 9.87865064 ± 8.6e-6 d; χ²ᵣ 0.94, scatter 2.733 min (median error 2.65 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1915 ± 1030 ms/yr (ΔBIC 0.359).

![O − C of Kepler-1651 b](figures/Kepler-1651_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1651 b folded, TESS](figures/Kepler-1651_b_tess_fold.svg)

![Kepler-1651 b folded, Kepler](figures/Kepler-1651_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1651 b subtracted; 200,614 points over 1875.85 d, white noise 3561 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.56. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 64.64654 d | 1664 | 2.07 | 7.012 | 5 | alias |
| 89.99871 d | 5036 | 0.627 | 6.805 | 2 | candidate (single event: one transit carries 52% of the SNR²) |
| 6.715002 d | 353.9 | 4.6 | 6.774 | 46 | candidate |
| 50.54392 d | 1914 | 1.46 | 6.763 | 5 | candidate |
| 85.41694 d | 2200 | 1.74 | 6.583 | 3 | candidate (single event: one transit carries 61% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1651 b subtracted; 376,088 points over 1437.39 d, white noise 410.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.239395 d | 88.51 | 11.3 | 16.42 | 208 | threshold (one transit deviates (epoch 529, -8.8σ; another planet's transit or a gap's edge?)) |
| 4.478521 d | 80.15 | 13 | 11.12 | 104 | alias (one transit deviates (epoch 264, -8.9σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.504, 109% of the transit's depth (SNR 12.4): a companion that bright is a star (eclipsing binary)) |
| 6.717789 d | 87.37 | 11.6 | 9.332 | 69 | alias (one transit deviates (epoch 176, -8.2σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.347, 102% of the transit's depth (SNR 9.9): a companion that bright is a star (eclipsing binary)) |
| 8.957567 d | 111 | 9.08 | 9.25 | 53 | alias (secondary eclipse at phase 0.753, 92% of the transit's depth (SNR 8.7): a companion that bright is a star (eclipsing binary)) |
| 1.119789 d | 46.39 | 6.03 | 8.979 | 416 | alias (inconsistent depths: χ²/dof 1.7; odd/even depths differ by 9.3σ; odd/even depths differ by 9.7σ (7 and 106 ppm): an eclipsing binary at 2.2396 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

