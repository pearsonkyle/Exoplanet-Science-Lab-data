# Kepler-106

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 184997417 | 9 | 30 min, 10 min, 2 min | 87,001 | 2458683 to 2460559 |
| Kepler | kplr008395660 | 46 | 29 min, 59 s | 1,787,487 | 2454954 to 2456424 |

## Kepler-106 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 35 | not recovered (fold SNR 4.58) | — | — | — | — | — | — | — | not run |
| Kepler | 206 | folded (SNR 12.9) | — | 0.00695 +0.00073 −0.00062 | 88.12 +1.24 −1.25 | 0.456 +0.224 −0.289 | 13.45 +1.69 −1.57 | 3.122 +0.291 −0.600 | 48 +11 −8 | ok, 52 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.58; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 224 transits folded at one period: T0 2455689.92910 ± 0.00283, P 6.1649388 ± 0.0000411 d, 46.6 ppm in the fold.

Kepler fit: 52 of 206 windows fitted (one in 4), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

![Kepler-106 b folded, Kepler](figures/Kepler-106_b_kepler_fold.svg)

## Kepler-106 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 3.3) | — | — | — | — | — | — | — | not run |
| Kepler | 96 | folded (SNR 76.3) | — | 0.02172 +0.00073 −0.00077 | 88.66 +0.59 −0.52 | 0.618 +0.119 −0.213 | 26.33 +4.25 −3.66 | 3.208 +0.046 −0.035 | 472 +32 −33 | ok, not converged, 48 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.3; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 103 transits folded at one period: T0 2455688.53067 ± 0.00278, P 13.5707835 ± 0.0000888 d, 431 ppm in the fold.

Kepler fit: 48 of 96 windows fitted (one in 2), to keep the fit under 60000 points.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

![Kepler-106 c folded, Kepler](figures/Kepler-106_c_kepler_fold.svg)

## Kepler-106 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.13) | — | — | — | — | — | — | — | not run |
| Kepler | 55 | folded (SNR 11.2) | — | 0.00848 +0.00055 −0.00055 | 89.16 +0.53 −0.47 | 0.503 +0.172 −0.291 | 34.42 +4.10 −4.78 | 4.651 +0.172 −0.166 | 72 +10 −9 | ok, 28 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.13; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 59 transits folded at one period: T0 2455699.94395 ± 0.00431, P 23.9804278 ± 0.000243 d, 65.8 ppm in the fold.

Kepler fit: 28 of 55 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

![Kepler-106 d folded, Kepler](figures/Kepler-106_d_kepler_fold.svg)

## Kepler-106 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.27) | — | — | — | — | — | — | — | not run |
| Kepler | 29 | 29 | 5.87 | 0.02292 +0.00076 −0.00037 | 89.61 +0.26 −0.30 | 0.336 +0.198 −0.217 | 49.58 +2.62 −5.04 | 6.533 +0.051 −0.050 | 525 +35 −17 | ok, 29 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.27; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 28 windows (the model integrates over the longer exposure).

**All missions on one line:** 29 times over 3.8 yr; T0 2455642.601858 ± 0.000727, P 43.84444716 ± 8.1e-5 d; χ²ᵣ 1.116, scatter 6.85 min (median error 5.87 min). No flag.

No period stands out in the O − C.

Period change (not significant): -10750 ± 13900 ms/yr (ΔBIC 2.701).

![O − C of Kepler-106 e](figures/Kepler-106_e_oc.svg)

![Kepler-106 e folded, Kepler](figures/Kepler-106_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-106 b, Kepler-106 c, Kepler-106 d, Kepler-106 e subtracted; 86,571 points over 1875.84 d, white noise 2928 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.88. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.2058 d | 69880 | 0.409 | 23.87 | 0 | threshold (0 transits with data) |
| 51.55464 d | 73650 | 0.488 | 23.86 | 0 | alias (0 transits with data) |
| 69.85204 d | 69890 | 0.441 | 23.77 | 0 |  (0 transits with data) |
| 96.76246 d | 37720 | 0.341 | 18.4 | 1 | alias (1 transit with data) |
| 93.4604 d | 27810 | 0.315 | 15.75 | 0 |  (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-106 b, Kepler-106 c, Kepler-106 d, Kepler-106 e subtracted; 1,782,536 points over 1470.43 d, white noise 608 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.57354 d | 130.8 | 0.973 | 7.728 | 33 | unstable (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 8.1) |
| 62.39803 d | 70.14 | 4.93 | 7.688 | 21 | threshold (inconsistent depths: χ²/dof 18.2; odd/even depths differ by 3.7σ; odd/even depths differ by 3.4σ (105 and 44 ppm): an eclipsing binary at 124.7961 d?) |
| 74.36211 d | 89.03 | 3.66 | 7.599 | 17 | residue (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 18, 12.5σ; another planet's transit or a gap's edge?)) |
| 95.75407 d | 90.68 | 3.72 | 7.477 | 15 | residue (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 14, 13.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (49 and 129 ppm): an eclipsing binary at 191.5081 d?) |
| 78.04762 d | 74.97 | 4.76 | 7.413 | 17 | residue (single event: one transit carries 79% of the SNR²; inconsistent depths: χ²/dof 16.9) |

![Periodogram, Kepler](figures/residual_kepler.svg)

