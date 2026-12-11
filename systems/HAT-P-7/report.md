# HAT-P-7

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 424865156 | 10 | 2 min | 173,337 | 2458683 to 2460559 |
| Kepler | kplr010666592 | 49 | 59 s | 1,972,102 | 2454954 to 2456424 |

## HAT-P-7 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 110 | 110 | 0.957 | 0.07711 +0.00026 −0.00028 | 83.61 +0.46 −0.43 | 0.469 +0.024 −0.028 | 4.21 +0.06 −0.06 | 3.939 +0.012 −0.011 | 5946 +40 −43 | ok, 55 windows |
| Kepler | 618 | 618 | 0.16 | 0.07770 +0.00000 −0.00000 | 82.64 +0.00 −0.00 | 0.522 +0.000 −0.000 | 4.08 +0.00 −0.00 | 3.963 +0.000 −0.000 | 6037 +0 −0 | ok, not converged, 206 windows |

TESS fit: 55 of 110 windows fitted (one in 2), to keep the fit under 60000 points.

Kepler fit: Short cadence binned to 300 s in 618 windows (the model integrates over the longer exposure).

Kepler fit: 206 of 618 windows fitted (one in 3), to keep the fit under 60000 points.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 728 times over 15.3 yr; T0 2455686.330719 ± 0.000008, P 2.20473594 ± 3.6e-8 d; χ²ᵣ 3.469, scatter 1.209 min (median error 0.165 min). Flags: excess scatter, period change candidate.

No period stands out in the O − C.

Period change (a candidate, not a detection; a companion's pull along the line of sight gives the same curve): 23.26 ± 1.12 ms/yr (ΔBIC -1499).

![O − C of HAT-P-7 b](figures/HAT-P-7_b_oc.svg)

![HAT-P-7 b folded, TESS](figures/HAT-P-7_b_tess_fold.svg)

![HAT-P-7 b folded, Kepler](figures/HAT-P-7_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-7 b subtracted; 172,606 points over 1875.85 d, white noise 1082 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.10237 d | 83.29 | 4.24 | 8.641 | 225 | residue (one transit deviates (epoch 1677, -10.7σ; another planet's transit or a gap's edge?)) |
| 98.8292 d | 982 | 2.8 | 8.633 | 2 | candidate (single event: one transit carries 57% of the SNR²) |
| 3.307116 d | 122.8 | 4.38 | 7.44 | 74 | residue |
| 2.204712 d | 81.48 | 5.93 | 6.957 | 112 | residue (one transit deviates (epoch 838, -9.9σ; another planet's transit or a gap's edge?)) |
| 73.18289 d | 715.2 | 3.93 | 6.836 | 2 | candidate (single event: one transit carries 79% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** HAT-P-7 b subtracted; 1,964,640 points over 1470.44 d, white noise 146 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.58. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.204744 d | 59.51 | 3.82 | 34.58 | 613 | residue (secondary eclipse at phase 0.590, 47% of the transit's depth (SNR 16.4): a companion that bright is a star (eclipsing binary)) |
| 1.102366 d | 40.71 | 3.9 | 33.75 | 1232 | residue (inconsistent depths: χ²/dof 1.6; odd/even depths differ by 15.7σ; odd/even depths differ by 14.8σ (60 and 24 ppm): an eclipsing binary at 2.2047 d?) |
| 4.409484 d | 62.5 | 3.73 | 25.54 | 308 | residue (secondary eclipse at phase 0.499, 95% of the transit's depth (SNR 24.3): a companion that bright is a star (eclipsing binary)) |
| 0.7349183 d | 23.89 | 3.79 | 24.05 | 1848 | residue |
| 6.614225 d | 62.7 | 3.8 | 21.09 | 207 | residue (secondary eclipse at phase 0.331, 93% of the transit's depth (SNR 19.6): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

