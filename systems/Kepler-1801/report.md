# Kepler-1801

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 139034625 | 4 | 2 min | 73,131 | 2460313 to 2460559 |
| Kepler | kplr004173026 | 14 | 29 min | 51,817 | 2454965 to 2456424 |

## Kepler-1801 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.28) | — | — | — | — | — | — | — | not run |
| Kepler | 104 | folded (SNR 27.9) | — | 0.02366 +0.00065 −0.00059 | 89.46 +0.37 −0.42 | 0.224 +0.158 −0.152 | 23.66 +0.79 −1.02 | 3.342 +0.075 −0.060 | 560 +31 −27 | ok, 102 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.28; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 116 transits folded at one period: T0 2455691.39237 ± 0.00284, P 10.4409008 ± 0.0000704 d, 557 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1801 b folded, Kepler](figures/Kepler-1801_b_kepler_fold.svg)

## Kepler-1801 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 1.9) | — | — | — | — | — | — | — | not run |
| Kepler | 9 | 8 | 23.1 | 0.03297 +0.00116 −0.00132 | 89.74 +0.06 −0.06 | 0.535 +0.088 −0.116 | 119.47 +6.61 −6.88 | 6.577 +0.278 −0.218 | 1087 +78 −85 | ok, 8 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.9; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 8 times over 3.5 yr; T0 2455545.972233 ± 0.010500, P 116.58408648 ± 3.2e-3 d; χ²ᵣ 5.4, scatter 55.37 min (median error 23.1 min). Flags: excess scatter.

Period change (not significant): -1293000 ± 700000 ms/yr (ΔBIC -16.36).

![O − C of Kepler-1801 c](figures/Kepler-1801_c_oc.svg)

**Velocities:** no velocities.

![Kepler-1801 c folded, Kepler](figures/Kepler-1801_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1801 b, Kepler-1801 c subtracted; 72,806 points over 246.345 d, white noise 43510 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.396552 d | 8392 | 1.73 | 5.339 | 21 | candidate |
| 2.463631 d | 10270 | 0.512 | 5.258 | 44 | candidate |
| 0.5184211 d | 2850 | 1.46 | 5.191 | 197 | candidate |
| 3.801645 d | 8270 | 1.33 | 5.11 | 26 | candidate |
| 2.020647 d | 7549 | 0.71 | 4.944 | 52 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1801 b, Kepler-1801 c subtracted; 51,589 points over 1459.45 d, white noise 412.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.57. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.99489 d | 542 | 8.41 | 12.85 | 11 | residue (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 27.6; odd/even depths differ by 7.7σ; odd/even depths differ by 6.6σ (791 and 209 ppm): an eclipsing binary at 187.9898 d?) |
| 65.28709 d | 409 | 7.33 | 11.46 | 17 | residue (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 18.7; odd/even depths differ by 8.0σ; odd/even depths differ by 7.9σ (685 and 119 ppm): an eclipsing binary at 130.5742 d?) |
| 96.7196 d | 520.9 | 7.14 | 11.15 | 10 | threshold (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 49.4; odd/even depths differ by 8.9σ; odd/even depths differ by 8.9σ (936 and 100 ppm): an eclipsing binary at 193.4392 d?) |
| 78.82647 d | 420.9 | 7.92 | 10.99 | 14 | threshold (single event: one transit carries 69% of the SNR²; inconsistent depths: χ²/dof 28.2; odd/even transits offset by -112.6 min (3.4σ): an eccentric eclipsing binary at 157.6529 d?) |
| 91.35378 d | 424.6 | 9.73 | 10.9 | 11 | residue (inconsistent depths: χ²/dof 18.2; odd/even depths differ by 6.3σ; odd/even depths differ by 6.2σ (143 and 630 ppm): an eclipsing binary at 182.7076 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

