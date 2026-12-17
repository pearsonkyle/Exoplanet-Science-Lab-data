# Kepler-495

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120692092 | 6 | 2 min | 107,353 | 2459391 to 2460533 |
| Kepler | kplr003937519 | 16 | 29 min, 59 s | 92,575 | 2454965 to 2456415 |

## Kepler-495 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 44 | folded (SNR 9.03) | — | 0.05508 +0.00341 −0.00347 | 88.45 +1.03 −1.02 | 0.275 +0.175 −0.184 | 10.14 +0.36 −0.36 | 2.604 +0.101 −0.126 | 3034 +387 −370 | ok, 44 windows |
| Kepler | 376 | 373 | 2.11 | 0.05654 +0.00053 −0.00033 | 88.86 +0.74 −0.70 | 0.205 +0.116 −0.131 | 10.38 +0.18 −0.33 | 2.609 +0.013 −0.012 | 3197 +60 −37 | ok, not converged, 373 windows |

TESS: too shallow to time transit by transit; all 49 transits folded at one period: T0 2459962.13446 ± 0.00293, P 3.4130561 ± 0.0000303 d, 3140 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 373 times over 4.0 yr; T0 2455678.767596 ± 0.000085, P 3.41303627 ± 7.1e-7 d; χ²ᵣ 1.246, scatter 2.535 min (median error 2.11 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -30.58 ± 118 ms/yr (ΔBIC 5.838).

![O − C of Kepler-495 b](figures/Kepler-495_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-495 b folded, TESS](figures/Kepler-495_b_tess_fold.svg)

![Kepler-495 b folded, Kepler](figures/Kepler-495_b_kepler_fold.svg)

## Kepler-495 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 25 | not recovered (fold SNR 3.43) | — | — | — | — | — | — | — | not run |
| Kepler | 213 | folded (SNR 11.5) | — | 0.01052 +0.00042 −0.00042 | 89.29 +0.49 −0.58 | 0.176 +0.145 −0.121 | 14.37 +0.47 −0.45 | 3.096 +0.094 −0.101 | 111 +9 −9 | ok, 212 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.43; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 230 transits folded at one period: T0 2455692.31673 ± 0.00285, P 5.8966280 ± 0.0000402 d, 104 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-495 c folded, Kepler](figures/Kepler-495_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-495 b, Kepler-495 c subtracted; 106,930 points over 1142.48 d, white noise 17170 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.94991 d | 4564 | 5.53 | 6.205 | 4 | candidate |
| 0.5140504 d | 871.9 | 1.87 | 5.587 | 292 | candidate |
| 0.795272 d | 2156 | 0.401 | 5.441 | 189 | candidate |
| 2.056355 d | 2940 | 0.505 | 5.259 | 75 | candidate |
| 2.799527 d | 3209 | 0.558 | 5.198 | 56 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-495 b, Kepler-495 c subtracted; 92,311 points over 1450.04 d, white noise 294.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 47.17706 d | 122.8 | 6.23 | 6.95 | 27 | residue (single event: one transit carries 51% of the SNR²; one transit deviates (epoch 2, 7.4σ; another planet's transit or a gap's edge?)) |
| 94.352 d | 163 | 5.6 | 6.135 | 13 | residue (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 1, 7.1σ; another planet's transit or a gap's edge?)) |
| 6.152056 d | 120.1 | 0.669 | 6.053 | 4 | unstable |
| 14.79117 d | 94.68 | 2.39 | 5.708 | 83 | alias |
| 11.79351 d | 47.2 | 7.11 | 5.559 | 106 | residue (inconsistent depths: χ²/dof 2.3) |

![Periodogram, Kepler](figures/residual_kepler.svg)

