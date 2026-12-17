# Kepler-949

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 268060310 | 4 | 2 min | 69,849 | 2460313 to 2460559 |
| Kepler | kplr009729691 | 14 | 29 min | 51,735 | 2454965 to 2456424 |

## Kepler-949 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 2.06) | — | — | — | — | — | — | — | not run |
| Kepler | 126 | 110 | 7.58 | 0.03179 +0.00053 −0.00064 | 88.69 +0.24 −0.19 | 0.520 +0.055 −0.080 | 22.84 +0.97 −0.89 | 2.594 +0.045 −0.038 | 1011 +34 −40 | ok, 110 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.06; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 110 times over 3.9 yr; T0 2455566.223249 ± 0.000484, P 8.68929766 ± 1.1e-5 d; χ²ᵣ 0.9675, scatter 7.948 min (median error 7.58 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1279 ± 1870 ms/yr (ΔBIC 4.231).

![O − C of Kepler-949 b](figures/Kepler-949_b_oc.svg)

**Velocities:** no velocities.

![Kepler-949 b folded, Kepler](figures/Kepler-949_b_kepler_fold.svg)

## Kepler-949 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.69) | — | — | — | — | — | — | — | not run |
| Kepler | 52 | folded (SNR 35.3) | — | 0.05141 +0.00070 −0.00050 | 88.35 +0.06 −0.04 | 0.969 +0.003 −0.003 | 33.61 +1.24 −0.74 | 1.945 +0.059 −0.072 | 2643 +72 −51 | ok, not converged, 44 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.69; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 58 transits folded at one period: T0 2455699.95936 ± 0.00262, P 20.9967171 ± 0.000131 d, 687 ppm in the fold.

Kepler fit: The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

Kepler fit: rprs sits at the edge of its prior.

Kepler fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-949 c folded, Kepler](figures/Kepler-949_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-949 b, Kepler-949 c subtracted; 69,508 points over 246.344 d, white noise 14130 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.607212 d | 3103 | 1.52 | 5.48 | 18 | candidate |
| 3.686285 d | 4567 | 0.492 | 5.457 | 25 | candidate |
| 10.73486 d | 3696 | 1.76 | 5.332 | 10 | candidate |
| 8.048906 d | 4632 | 0.999 | 5.299 | 11 | unstable |
| 2.517627 d | 2609 | 0.877 | 5.215 | 39 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-949 b, Kepler-949 c subtracted; 51,582 points over 1459.45 d, white noise 284.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.99147 d | 141 | 2.22 | 6.358 | 49 | residue (inconsistent depths: χ²/dof 2.9) |
| 59.57404 d | 191.9 | 2.96 | 6.296 | 19 | candidate (one transit deviates (epoch 23, 3.9σ; another planet's transit or a gap's edge?)) |
| 24.78124 d | 190.4 | 1.17 | 5.835 | 16 | candidate (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 58, 7.9σ; another planet's transit or a gap's edge?)) |
| 36.55797 d | 150.8 | 2.74 | 5.684 | 28 | candidate |
| 41.98313 d | 172.3 | 2.22 | 5.629 | 26 | residue (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 34, 6.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

