# Kepler-983

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164882868 | 5 | 2 min | 81,342 | 2460313 to 2460559 |
| Kepler | kplr008804397 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-983 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | folded (SNR 9.85) | — | 0.11012 +0.01519 −0.02125 | 89.18 +0.08 −0.05 | 0.913 +0.039 −0.087 | 63.58 +1.96 −1.86 | 4.596 +0.633 −0.344 | 12126 +3576 −4229 | ok, 2 windows |
| Kepler | 21 | 21 | 12.5 | 0.01882 +0.00038 −0.00041 | 89.65 +0.11 −0.08 | 0.379 +0.071 −0.110 | 62.69 +2.21 −1.95 | 6.924 +0.115 −0.117 | 354 +14 −15 | ok, 21 windows |

TESS: too shallow to time transit by transit; all 4 transits folded at one period: T0 2460453.61852 ± 0.00706, P 60.2956771 ± 0.00599 d, 32500 ppm in the fold.

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**All missions on one line:** 21 times over 3.8 yr; T0 2455647.196432 ± 0.001930, P 60.08533440 ± 2.9e-4 d; χ²ᵣ 1.227, scatter 11.71 min (median error 12.5 min). No flag.

No period stands out in the O − C.

Period change (not significant): -9374 ± 48900 ms/yr (ΔBIC 2.999).

![O − C of Kepler-983 b](figures/Kepler-983_b_oc.svg)

**Transits and velocities in one fit** (5 velocities: Gaia RVS, 5): the amplitude is not measured: K < 19930 m/s, mass < 530.6 M Jup (95%), e held.

![Kepler-983 b folded, TESS](figures/Kepler-983_b_tess_fold.svg)

![Kepler-983 b folded, Kepler](figures/Kepler-983_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-983 b subtracted; 80,910 points over 246.341 d, white noise 15050 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 6.52. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.12575 d | 29760 | 0.542 | 13.59 | 4 | candidate (single event: one transit carries 70% of the SNR²; inconsistent depths: χ²/dof 58.0; odd/even depths differ by 12.7σ; odd/even depths differ by 12.5σ (9165 and 65522 ppm): an eclipsing binary at 42.2515 d?) |
| 20.58447 d | 23580 | 0.442 | 10.62 | 6 | alias (single event: one transit carries 87% of the SNR²; inconsistent depths: χ²/dof 36.5; odd/even depths differ by 11.9σ; odd/even depths differ by 11.8σ (62138 and 6061 ppm): an eclipsing binary at 41.1689 d?) |
| 10.56287 d | 15990 | 0.523 | 9.822 | 9 | alias (single event: one transit carries 71% of the SNR²; inconsistent depths: χ²/dof 30.0; odd/even depths differ by 8.8σ; odd/even depths differ by 9.0σ (30274 and 868 ppm): an eclipsing binary at 21.1257 d?) |
| 3.392332 d | 6042 | 0.592 | 7.896 | 37 | candidate (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 8.4) |
| 8.641842 d | 10320 | 0.489 | 7.816 | 15 | alias (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 12.1) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-983 b subtracted; 64,548 points over 1459.45 d, white noise 120.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.249103 d | 51.07 | 0.607 | 6.082 | 0 |  (0 transits with data) |
| 30.19185 d | 62.6 | 1.59 | 5.648 | 44 | alias |
| 12.31584 d | 48.8 | 1.09 | 5.613 | 25 | candidate |
| 0.5106005 d | 14.6 | 0.512 | 5.602 | 0 |  (0 transits with data) |
| 0.9644446 d | 24.12 | 0.334 | 5.434 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

