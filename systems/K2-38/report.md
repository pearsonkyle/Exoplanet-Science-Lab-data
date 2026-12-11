# K2-38

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 12666215 | 1 | 2 min | 12,512 | 2460775 to 2460799 |
| K2 | ktwo204221263 | 2 | 29 min, 59 s | 126,611 | 2456894 to 2458077 |

## K2-38 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 4.77) | — | — | — | — | — | — | — | not run |
| K2 | 30 | folded (SNR 23.8) | — | 0.04572 +0.00132 −0.00074 | 82.74 +0.15 −0.19 | 0.996 +0.002 −0.002 | 7.88 +0.18 −0.21 | 1.255 +0.045 −0.037 | 2091 +123 −67 | ok, not converged, 27 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.77; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 42 transits folded at one period: T0 2457487.40310 ± 0.00238, P 4.0157699 ± 0.000028 d, 193 ppm in the fold.

K2 fit: The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

K2 fit: rprs sits at the edge of its prior.

K2 fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

![K2-38 b folded, K2](figures/K2-38_b_k2_fold.svg)

## K2-38 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.24) | — | — | — | — | — | — | — | not run |
| K2 | 13 | 11 | 6.41 | 0.02298 +0.00055 −0.00057 | 87.47 +0.36 −0.29 | 0.763 +0.034 −0.054 | 19.00 +1.58 −1.24 | 2.665 +0.046 −0.044 | 528 +26 −26 | ok, 11 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.24; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 11 times over 3.2 yr; T0 2457967.165279 ± 0.003970, P 10.56158220 ± 1.6e-4 d; χ²ᵣ 10.79, scatter 24.29 min (median error 6.41 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 10020 ± 99800 ms/yr (ΔBIC 2.289).

![O − C of K2-38 c](figures/K2-38_c_oc.svg)

![K2-38 c folded, K2](figures/K2-38_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-38 b, K2-38 c subtracted; 12,442 points over 24.0721 d, white noise 1468 ppm; periods 0.5 to 11.798 d; the periodogram's noise floor is SNR 2.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8904884 d | 334.6 | 1.09 | 4.75 | 20 | candidate |
| 3.123549 d | 787.5 | 0.696 | 4.662 | 5 | candidate |
| 7.578628 d | 901.9 | 0.851 | 4.547 | 3 | candidate |
| 3.788617 d | 668.3 | 0.877 | 4.438 | 5 | unstable |
| 3.487213 d | 669.3 | 0.854 | 4.385 | 5 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-38 b, K2-38 c subtracted; 125,932 points over 1182.95 d, white noise 194.4 ppm; periods 0.5 to 87.521 d; the periodogram's noise floor is SNR 10.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.24674 d | 2491 | 0.894 | 56.14 | 2 | residue (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 17, -4.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.4σ; odd/even transits offset by 10.1 min (14.5σ): an eccentric eclipsing binary at 136.4935 d?) |
| 76.3604 d | 2421 | 0.894 | 52.14 | 2 | residue (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 15, -6.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.4σ; odd/even depths differ by 3.3σ (2300 and 2626 ppm): an eclipsing binary at 152.7208 d?; odd/even transits offset by 8.4 min (4.4σ): an eccentric eclipsing binary at 152.7208 d?) |
| 84.07835 d | 3037 | 0.836 | 50.89 | 1 | residue (1 transit with data) |
| 50.0567 d | 1758 | 1.32 | 48.74 | 2 | residue (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 21, 8.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.6σ; odd/even depths differ by 11.8σ (2208 and 1354 ppm): an eclipsing binary at 100.1134 d?; secondary eclipse at phase 0.240, 42% of the transit's depth (SNR 21.1): a companion that bright is a star (eclipsing binary)) |
| 62.06107 d | 1723 | 1.32 | 47.81 | 2 | residue (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 17, 8.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.0σ; odd/even depths differ by 12.5σ (2208 and 1301 ppm): an eclipsing binary at 124.1221 d?; odd/even transits offset by 5.5 min (3.4σ): an eccentric eclipsing binary at 124.1221 d?) |

![Periodogram, K2](figures/residual_k2.svg)

