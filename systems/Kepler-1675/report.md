# Kepler-1675

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 350987771 | 8 | 30 min, 2 min | 123,986 | 2458683 to 2460533 |
| Kepler | kplr005770074 | 14 | 29 min | 50,642 | 2454954 to 2456391 |

## Kepler-1675 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.27) | — | — | — | — | — | — | — | not run |
| Kepler | 19 | 18 | 8.39 | 0.02410 +0.00036 −0.00037 | 89.71 +0.16 −0.13 | 0.323 +0.122 −0.170 | 64.63 +2.56 −3.34 | 7.244 +0.087 −0.077 | 581 +17 −18 | ok, 18 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.27; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 18 times over 3.6 yr; T0 2455632.500612 ± 0.001470, P 63.03837992 ± 2.4e-4 d; χ²ᵣ 1.197, scatter 10.01 min (median error 8.39 min). No flag.

No period stands out in the O − C.

Period change (not significant): -16730 ± 40700 ms/yr (ΔBIC 2.688).

![O − C of Kepler-1675 b](figures/Kepler-1675_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1675 b folded, Kepler](figures/Kepler-1675_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1675 b subtracted; 123,422 points over 1849.77 d, white noise 6542 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 27.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.83715 d | 6864 | 0.798 | 86.7 | 8 | alias (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 12.5; odd/even depths differ by 7.7σ; odd/even depths differ by 7.6σ (6937 and 1691 ppm): an eclipsing binary at 29.6743 d?) |
| 27.47846 d | 6825 | 0.807 | 86.53 | 7 | alias (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 18.6; odd/even depths differ by 7.5σ; odd/even depths differ by 7.3σ (847 and 6887 ppm): an eclipsing binary at 54.9569 d?) |
| 14.5629 d | 6864 | 0.793 | 86.34 | 9 | alias (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 12.6; odd/even depths differ by 5.3σ; odd/even depths differ by 5.3σ (6909 and 2310 ppm): an eclipsing binary at 29.1258 d?) |
| 24.10635 d | 6875 | 0.774 | 85.42 | 6 | alias (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 15.6; odd/even depths differ by 4.3σ) |
| 26.72915 d | 5320 | 1.47 | 75.47 | 6 | alias (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 13.0; odd/even depths differ by 6.3σ; odd/even depths differ by 5.9σ (1057 and 5363 ppm): an eclipsing binary at 53.4583 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1675 b subtracted; 50,485 points over 1437.38 d, white noise 164.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.52421 d | 107 | 1.95 | 5.509 | 28 | candidate |
| 11.33436 d | 42.73 | 3.27 | 5.357 | 92 | candidate |
| 9.141074 d | 48.09 | 2.1 | 5.309 | 117 | candidate |
| 58.83672 d | 97.62 | 3.07 | 4.961 | 16 | unstable (one transit deviates (epoch 21, 4.0σ; another planet's transit or a gap's edge?)) |
| 25.74516 d | 50.51 | 4.31 | 4.878 | 41 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)
