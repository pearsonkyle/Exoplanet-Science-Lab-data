# Kepler-121

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120765800 | 2 | 2 min | 33,830 | 2460480 to 2460533 |
| Kepler | kplr004545187 | 25 | 29 min, 59 s | 653,579 | 2454965 to 2456424 |

## Kepler-121 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.19) | — | — | — | — | — | — | — | not run |
| Kepler | 362 | folded (SNR 101) | — | 0.03170 +0.00023 −0.00140 | 87.75 +1.47 −0.30 | 0.568 +0.048 −0.341 | 14.45 +2.25 −0.64 | 1.458 +0.004 −0.009 | 1005 +14 −87 | ok, not converged, 132 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.19; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 394 transits folded at one period: T0 2455695.10593 ± 0.00128, P 3.1774150 ± 0.00000966 d, 992 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

![Kepler-121 b folded, Kepler](figures/Kepler-121_b_kepler_fold.svg)

## Kepler-121 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.84) | — | — | — | — | — | — | — | not run |
| Kepler | 25 | 21 | 10.1 | 0.03027 +0.00271 −0.00147 | 89.51 +0.34 −0.45 | 0.569 +0.233 −0.366 | 66.06 +12.17 −17.32 | 4.094 +0.133 −0.097 | 916 +171 −87 | ok, 21 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.84; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 21 times over 3.7 yr; T0 2455677.172798 ± 0.001820, P 41.00817124 ± 1.9e-4 d; χ²ᵣ 1.747, scatter 11.69 min (median error 10.1 min). No flag.

No period stands out in the O − C.

Period change (not significant): 29280 ± 30300 ms/yr (ΔBIC 1.41).

![O − C of Kepler-121 c](figures/Kepler-121_c_oc.svg)

![Kepler-121 c folded, Kepler](figures/Kepler-121_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-121 b, Kepler-121 c subtracted; 33,634 points over 53.2487 d, white noise 18990 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.72. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.98537 d | 10520 | 3.04 | 8.911 | 4 | candidate (one transit deviates (epoch 2, -3.0σ; another planet's transit or a gap's edge?)) |
| 16.24108 d | 16690 | 2.26 | 8.461 | 2 | alias (single event: one transit carries 71% of the SNR²) |
| 2.997449 d | 3260 | 4.51 | 7.536 | 18 | unstable (inconsistent depths: χ²/dof 4.2) |
| 11.52845 d | 8100 | 3.03 | 7.131 | 4 | candidate (single event: one transit carries 61% of the SNR²) |
| 7.503265 d | 5134 | 3.8 | 6.956 | 7 | alias (inconsistent depths: χ²/dof 8.6; odd/even depths differ by 5.3σ; odd/even depths differ by 5.2σ (869 and 8584 ppm): an eclipsing binary at 15.0065 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-121 b, Kepler-121 c subtracted; 651,900 points over 1459.45 d, white noise 292.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.80962 d | 204.4 | 1.62 | 6.482 | 30 | residue |
| 98.62394 d | 301.9 | 2.15 | 6.351 | 10 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 9, 7.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (554 and 196 ppm): an eclipsing binary at 197.2479 d?) |
| 94.18844 d | 229.7 | 2.4 | 5.665 | 13 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 10, 7.0σ; another planet's transit or a gap's edge?)) |
| 73.57365 d | 250.1 | 1.37 | 5.364 | 14 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 13, 9.5σ; another planet's transit or a gap's edge?)) |
| 50.37126 d | 210.2 | 1.34 | 5.335 | 20 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 19, 9.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

