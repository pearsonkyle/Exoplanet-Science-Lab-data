# Kepler-1487

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 184015844 | 8 | 30 min, 10 min, 2 min | 85,207 | 2458683 to 2460559 |
| Kepler | kplr003561464 | 15 | 29 min | 52,286 | 2454954 to 2456424 |

## Kepler-1487 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 31 | not recovered (fold SNR 4.47) | — | — | — | — | — | — | — | not run |
| Kepler | 151 | folded (SNR 8) | — | 0.01080 +0.00069 −0.00072 | 88.60 +0.91 −1.10 | 0.282 +0.195 −0.185 | 11.32 +0.61 −0.58 | 4.715 +0.279 −0.284 | 117 +15 −15 | ok, 144 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.47; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 164 transits folded at one period: T0 2455687.53102 ± 0.00605, P 7.3194481 ± 0.000104 d, 124 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1487 b folded, Kepler](figures/Kepler-1487_b_kepler_fold.svg)

## Kepler-1487 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.78) | — | — | — | — | — | — | — | not run |
| Kepler | 33 | 21 | 22.5 | 0.08580 +0.00000 −0.00000 | 87.23 +0.00 −0.00 | 1.023 +0.000 −0.000 | 21.16 +0.00 −0.00 | 4.723 +0.000 −0.000 | 7361 +0 −0 | ok, not converged, 21 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.78; 7.1 and above the same search at other phases are needed).

Kepler fit: The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

Kepler fit: rprs sits at the edge of its prior.

Kepler fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**All missions on one line:** 21 times over 3.6 yr; T0 2455837.213416 ± 0.049500, P 35.79048391 ± 4.6e-3 d; χ²ᵣ 193.8, scatter 361 min (median error 22.5 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 1185000 ± 820000 ms/yr (ΔBIC -401.9).

![O − C of Kepler-1487 c](figures/Kepler-1487_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1487 c folded, Kepler](figures/Kepler-1487_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1487 b, Kepler-1487 c subtracted; 84,790 points over 1875.84 d, white noise 6930 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.38088 d | 151800 | 2.81 | 46.78 | 1 | threshold (1 transit with data; odd/even depths differ by 36.6σ (10825 and 150935 ppm): an eclipsing binary at 190.7618 d?) |
| 67.06794 d | 52090 | 2.36 | 28.51 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 31.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 37.1σ; odd/even depths differ by 36.9σ (8500 and 156397 ppm): an eclipsing binary at 134.1359 d?) |
| 82.08535 d | 51580 | 2.36 | 28.24 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 31.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 37.2σ; odd/even depths differ by 37.2σ (7609 and 156397 ppm): an eclipsing binary at 164.1707 d?) |
| 73.65078 d | 31410 | 4.18 | 22.03 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 23.7σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.991, 40% of the transit's depth (SNR 16.9): a companion that bright is a star (eclipsing binary)) |
| 93.85185 d | 32100 | 2.36 | 21.98 | 3 | threshold (single event: one transit carries 99% of the SNR²; inconsistent depths: χ²/dof 856.4) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1487 b, Kepler-1487 c subtracted; 51,557 points over 1470.42 d, white noise 168.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.54. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.327146 d | 82.52 | 3.83 | 6.536 | 246 | candidate |
| 2.598485 d | 42.61 | 10.1 | 6.376 | 416 | candidate (one transit deviates (epoch 277, -5.9σ; another planet's transit or a gap's edge?)) |
| 1.297561 d | 26.53 | 11.3 | 5.961 | 840 | alias (inconsistent depths: χ²/dof 1.3) |
| 2.635182 d | 37.52 | 11 | 5.876 | 414 | candidate (inconsistent depths: χ²/dof 1.5) |
| 0.8782406 d | 24.51 | 8.52 | 5.805 | 1230 | alias (inconsistent depths: χ²/dof 1.3) |

![Periodogram, Kepler](figures/residual_kepler.svg)

