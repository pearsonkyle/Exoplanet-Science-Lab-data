# Kepler-600

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164646661 | 7 | 2 min | 119,827 | 2459391 to 2460533 |
| Kepler | kplr006501635 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-600 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 4.18) | — | — | — | — | — | — | — | not run |
| Kepler | 45 | 41 | 16.9 | 0.02864 +0.00054 −0.00046 | 89.85 +0.10 −0.16 | 0.097 +0.103 −0.068 | 37.66 +0.87 −0.84 | 4.899 +0.099 −0.104 | 820 +31 −26 | ok, 41 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.18; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 41 times over 3.9 yr; T0 2455651.507387 ± 0.005370, P 23.67542784 ± 2.7e-4 d; χ²ᵣ 8.916, scatter 70.65 min (median error 16.9 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 52270 ± 48300 ms/yr (ΔBIC -6.72).

![O − C of Kepler-600 b](figures/Kepler-600_b_oc.svg)

**Velocities:** no velocities.

![Kepler-600 b folded, Kepler](figures/Kepler-600_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-600 b subtracted; 106,202 points over 1142.48 d, white noise 18240 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 6.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.76785 d | 7556 | 1.95 | 8.174 | 9 | residue (single event: one transit carries 50% of the SNR²) |
| 61.66353 d | 13720 | 2.3 | 7.83 | 2 | alias (single event: one transit carries 75% of the SNR²) |
| 50.28229 d | 8693 | 2.74 | 7.63 | 4 | candidate (single event: one transit carries 61% of the SNR²) |
| 78.5441 d | 13830 | 2.12 | 7.592 | 2 | candidate (single event: one transit carries 79% of the SNR²) |
| 46.246 d | 9497 | 2.74 | 7.309 | 3 | candidate (single event: one transit carries 70% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (12591 and 3994 ppm): an eclipsing binary at 92.4920 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-600 b subtracted; 49,976 points over 1426.41 d, white noise 304.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.77. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.67125 d | 138.5 | 6.49 | 10.01 | 46 | residue (inconsistent depths: χ²/dof 9.9) |
| 11.83598 d | 83.33 | 6.98 | 8.73 | 90 | residue (inconsistent depths: χ²/dof 6.0; odd/even depths differ by 5.2σ; odd/even depths differ by 5.1σ (34 and 132 ppm): an eclipsing binary at 23.6720 d?) |
| 94.75933 d | 241.9 | 6.09 | 8.474 | 11 | residue (inconsistent depths: χ²/dof 15.1) |
| 75.25206 d | 282.4 | 3.03 | 7.457 | 14 | candidate (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 12.4) |
| 60.49411 d | 151.7 | 7.84 | 7.382 | 18 | residue (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 13.0) |

![Periodogram, Kepler](figures/residual_kepler.svg)

