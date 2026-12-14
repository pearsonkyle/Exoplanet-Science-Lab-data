# Kepler-125

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273873718 | 8 | 2 min, 3 min | 136,045 | 2459420 to 2460559 |
| Kepler | kplr010489206 | 28 | 29 min, 59 s | 981,338 | 2454965 to 2456391 |

## Kepler-125 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 47 | not recovered (fold SNR 4.98) | — | — | — | — | — | — | — | not run |
| Kepler | 229 | 226 | 2.82 | 0.04420 +0.00050 −0.00052 | 88.85 +0.43 −0.37 | 0.349 +0.092 −0.124 | 17.43 +0.68 −0.77 | 1.800 +0.013 −0.013 | 1954 +45 −46 | ok, not converged, 113 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.98; 7.1 and above the same search at other phases are needed).

Kepler fit: 113 of 226 windows fitted (one in 2), to keep the fit under 60000 points.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 226 times over 3.9 yr; T0 2455803.650028 ± 0.000119, P 4.16438417 ± 1.4e-6 d; χ²ᵣ 1.028, scatter 3.681 min (median error 2.82 min). No flag.

No period stands out in the O − C.

Period change (not significant): -635 ± 220 ms/yr (ΔBIC -3.125).

![O − C of Kepler-125 b](figures/Kepler-125_b_oc.svg)

![Kepler-125 b folded, Kepler](figures/Kepler-125_b_kepler_fold.svg)

## Kepler-125 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 38 | not recovered (fold SNR 3.62) | — | — | — | — | — | — | — | not run |
| Kepler | 162 | folded (SNR 12) | — | 0.01504 +0.00108 −0.00109 | 88.52 +0.47 −0.32 | 0.565 +0.100 −0.170 | 21.67 +0.97 −0.92 | 1.718 +0.150 −0.143 | 226 +34 −32 | ok, 57 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.62; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 181 transits folded at one period: T0 2455676.22287 ± 0.00147, P 5.7743834 ± 0.0000206 d, 209 ppm in the fold.

Kepler fit: 57 of 114 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

![Kepler-125 c folded, Kepler](figures/Kepler-125_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-125 b, Kepler-125 c subtracted; 135,430 points over 1139.22 d, white noise 18370 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.45797 d | 12520 | 1.07 | 5.916 | 3 | candidate |
| 8.784749 d | 5522 | 0.696 | 5.827 | 23 | candidate |
| 3.289383 d | 3597 | 0.593 | 5.73 | 62 | alias |
| 1.263333 d | 4848 | 0.125 | 5.706 | 143 | candidate |
| 3.576048 d | 4293 | 0.473 | 5.63 | 53 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-125 b, Kepler-125 c subtracted; 978,818 points over 1426.42 d, white noise 1698 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.75. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.14862 d | 191.6 | 5.32 | 9.322 | 34 | threshold (inconsistent depths: χ²/dof 3.0; secondary eclipse at phase 0.275, 79% of the transit's depth (SNR 7.5): a companion that bright is a star (eclipsing binary)) |
| 58.29632 d | 230.1 | 5.91 | 8.759 | 18 | alias (one transit deviates (epoch 13, 4.5σ; another planet's transit or a gap's edge?)) |
| 88.767 d | 482 | 2.54 | 7.881 | 9 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 11, 11.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (698 and 303 ppm): an eclipsing binary at 177.5340 d?) |
| 74.85058 d | 366.3 | 3.1 | 7.431 | 11 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 13, 11.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.0σ (586 and 190 ppm): an eclipsing binary at 149.7012 d?) |
| 14.57182 d | 108.1 | 4.64 | 6.771 | 67 | alias (inconsistent depths: χ²/dof 2.4) |

![Periodogram, Kepler](figures/residual_kepler.svg)

