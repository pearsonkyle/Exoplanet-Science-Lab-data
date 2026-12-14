# Kepler-111

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008559644 | 36 | 29 min, 59 s | 1,274,105 | 2454954 to 2456424 |

## Kepler-111 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 333 | folded (SNR 33.5) | — | 0.01150 +0.00039 −0.00036 | 88.03 +1.34 −1.71 | 0.290 +0.199 −0.194 | 8.34 +0.37 −0.71 | 2.968 +0.064 −0.067 | 132 +9 −8 | ok, 88 windows |

Kepler: too shallow to time transit by transit; all 378 transits folded at one period: T0 2455689.50119 ± 0.00264, P 3.3418034 ± 0.0000208 d, 124 ppm in the fold.

Kepler fit: 88 of 349 windows fitted (one in 4), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

![Kepler-111 b folded, Kepler](figures/Kepler-111_b_kepler_fold.svg)

## Kepler-111 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 6 | 6 | 2.1 | 0.05744 +0.00082 −0.00099 | 89.74 +0.03 −0.03 | 0.678 +0.039 −0.053 | 138.45 +7.67 −6.51 | 11.153 +0.090 −0.093 | 3299 +95 −113 | ok, not converged, 6 windows |

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 6 times over 3.1 yr; T0 2455424.652653 ± 0.009230, P 224.77090105 ± 5.7e-3 d; χ²ᵣ 229.5, scatter 26.22 min (median error 2.1 min). Flags: excess scatter.

![O − C of Kepler-111 c](figures/Kepler-111_c_oc.svg)

![Kepler-111 c folded, Kepler](figures/Kepler-111_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-111 b, Kepler-111 c subtracted; 1,270,723 points over 1470.42 d, white noise 686.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 69.87794 d | 105.5 | 3.83 | 6.754 | 15 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 19, 8.5σ; another planet's transit or a gap's edge?)) |
| 36.70215 d | 76.52 | 3.09 | 6.363 | 32 | candidate (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 5.0) |
| 11.45547 d | 24.24 | 6.51 | 5.701 | 100 | alias (one transit deviates (epoch 119, 7.1σ; another planet's transit or a gap's edge?)) |
| 3.11663 d | 43.16 | 0.569 | 5.438 | 279 | unstable |
| 1.023593 d | 17.51 | 1.01 | 5.102 | 861 | alias (one transit deviates (epoch 296, -4.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

