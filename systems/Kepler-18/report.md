# Kepler-18

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273690178 | 9 | 2 min, 10 min | 118,036 | 2458683 to 2460559 |
| Kepler | kplr008644288 | 46 | 29 min, 59 s | 1,787,497 | 2454954 to 2456424 |

## Kepler-18 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 65 | not recovered (fold SNR 3.07) | — | — | — | — | — | — | — | not run |
| Kepler | 367 | folded (SNR 56.3) | — | 0.01558 +0.00041 −0.00041 | 86.70 +0.37 −0.38 | 0.602 +0.045 −0.050 | 10.44 +0.40 −0.36 | 2.099 +0.051 −0.044 | 243 +13 −13 | ok, 89 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.07; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 384 transits folded at one period: T0 2455688.48109 ± 0.0018, P 3.5047227 ± 0.0000149 d, 248 ppm in the fold.

Kepler fit: 89 of 355 windows fitted (one in 4), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-18 b folded, Kepler](figures/Kepler-18_b_kepler_fold.svg)

## Kepler-18 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 30 | folded (SNR 11.7) | — | 0.04441 +0.00202 −0.00187 | 89.45 +0.35 −0.52 | 0.167 +0.150 −0.106 | 17.15 +0.53 −0.49 | 3.482 +0.102 −0.128 | 1973 +183 −163 | ok, 30 windows |
| Kepler | 170 | 169 | 1.48 | 0.04300 +0.00038 −0.00036 | 89.02 +0.44 −0.31 | 0.295 +0.082 −0.126 | 17.16 +0.53 −0.49 | 3.404 +0.009 −0.009 | 1849 +32 −31 | ok, not converged, 169 windows |

TESS: too shallow to time transit by transit; all 35 transits folded at one period: T0 2459622.12304 ± 0.00311, P 7.6415899 ± 0.0000438 d, 2000 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 164 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 169 times over 4.0 yr; T0 2455724.923734 ± 0.000225, P 7.64155775 ± 4.4e-6 d; χ²ᵣ 8.024, scatter 4.178 min (median error 1.48 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 266.74 d, half-amplitude 5.595 ± 0.163 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 2.06e-67.

![O − C of Kepler-18 c](figures/Kepler-18_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-18 c folded, TESS](figures/Kepler-18_c_tess_fold.svg)

![Kepler-18 c folded, Kepler](figures/Kepler-18_c_kepler_fold.svg)

## Kepler-18 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | folded (SNR 13.4) | — | 0.06016 +0.00230 −0.00230 | 89.47 +0.35 −0.39 | 0.250 +0.174 −0.165 | 27.13 +0.86 −0.85 | 4.287 +0.133 −0.200 | 3619 +282 −271 | ok, 14 windows |
| Kepler | 88 | 88 | 1.05 | 0.05474 +0.00028 −0.00031 | 88.60 +0.05 −0.06 | 0.643 +0.015 −0.015 | 26.40 +0.40 −0.45 | 3.599 +0.010 −0.009 | 2997 +31 −34 | ok, 88 windows |

TESS: too shallow to time transit by transit; all 20 transits folded at one period: T0 2459626.86043 ± 0.00309, P 14.8588808 ± 0.0000849 d, 3500 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 85 windows (the model integrates over the longer exposure).

**All missions on one line:** 88 times over 3.9 yr; T0 2455733.817343 ± 0.000237, P 14.85893366 ± 9.1e-6 d; χ²ᵣ 8.754, scatter 3.171 min (median error 1.05 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 265.55 d, half-amplitude 4.288 ± 0.166 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.47e-36.

![O − C of Kepler-18 d](figures/Kepler-18_d_oc.svg)

**Velocities:** no useful velocities.

![Kepler-18 d folded, TESS](figures/Kepler-18_d_tess_fold.svg)

![Kepler-18 d folded, Kepler](figures/Kepler-18_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-18 b, Kepler-18 c, Kepler-18 d subtracted; 117,541 points over 1875.85 d, white noise 7263 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.03312 d | 19970 | 1.07 | 9.076 | 1 |  (1 transit with data) |
| 73.64903 d | 4650 | 4.56 | 8.394 | 2 | candidate (single event: one transit carries 78% of the SNR²) |
| 98.70239 d | 5912 | 3.84 | 8.145 | 2 | candidate (single event: one transit carries 88% of the SNR²) |
| 84.62187 d | 3929 | 4.56 | 7.791 | 3 | candidate (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 0, 3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.4σ (2419 and 7251 ppm): an eclipsing binary at 169.2437 d?) |
| 15.44503 d | 2337 | 1.56 | 6.296 | 15 | unstable (inconsistent depths: χ²/dof 5.5) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-18 b, Kepler-18 c, Kepler-18 d subtracted; 1,782,485 points over 1470.43 d, white noise 774.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.86376 d | 46.42 | 4.99 | 8.508 | 87 | residue (inconsistent depths: χ²/dof 3.0) |
| 84.87108 d | 154.4 | 2.42 | 8.14 | 16 | threshold (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 12, 13.2σ; another planet's transit or a gap's edge?)) |
| 81.78845 d | 131.1 | 2.6 | 7.205 | 16 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 12, 13.7σ; another planet's transit or a gap's edge?)) |
| 80.67015 d | 128.2 | 2.59 | 7.138 | 17 | threshold (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 13, 13.1σ; another planet's transit or a gap's edge?)) |
| 57.30973 d | 86.51 | 3.61 | 6.72 | 22 | alias (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 10.1; odd/even depths differ by 3.9σ; odd/even depths differ by 3.5σ (47 and 137 ppm): an eclipsing binary at 114.6195 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

