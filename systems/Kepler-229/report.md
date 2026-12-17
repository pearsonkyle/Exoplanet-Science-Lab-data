# Kepler-229

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 399912169 | 5 | 2 min | 79,822 | 2460313 to 2460559 |
| Kepler | kplr010910878 | 19 | 29 min, 59 s | 435,111 | 2454965 to 2456424 |

## Kepler-229 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 2.54) | — | — | — | — | — | — | — | not run |
| Kepler | 158 | folded (SNR 36.5) | — | 0.02687 +0.00051 −0.00051 | 89.41 +0.39 −0.50 | 0.184 +0.147 −0.124 | 17.94 +0.45 −0.58 | 2.681 +0.042 −0.056 | 722 +28 −27 | ok, 152 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.54; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 171 transits folded at one period: T0 2455692.12737 ± 0.00223, P 6.2529364 ± 0.0000332 d, 768 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-229 b folded, Kepler](figures/Kepler-229_b_kepler_fold.svg)

## Kepler-229 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 4.11) | — | — | — | — | — | — | — | not run |
| Kepler | 63 | 63 | 3.29 | 0.06305 +0.00103 −0.00112 | 89.38 +0.27 −0.19 | 0.369 +0.092 −0.153 | 34.11 +1.55 −1.45 | 3.589 +0.032 −0.029 | 3975 +130 −140 | ok, 63 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.11; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 17 windows (the model integrates over the longer exposure).

**All missions on one line:** 63 times over 4.0 yr; T0 2455681.505158 ± 0.000293, P 16.06863899 ± 1.2e-5 d; χ²ᵣ 1.092, scatter 3.829 min (median error 3.29 min). No flag.

No period stands out in the O − C.

Period change (not significant): -857.7 ± 1910 ms/yr (ΔBIC 3.924).

![O − C of Kepler-229 c](figures/Kepler-229_c_oc.svg)

**Velocities:** no velocities.

![Kepler-229 c folded, Kepler](figures/Kepler-229_c_kepler_fold.svg)

## Kepler-229 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.9) | — | — | — | — | — | — | — | not run |
| Kepler | 24 | 22 | 8.66 | 0.04309 +0.00089 −0.00090 | 89.61 +0.13 −0.09 | 0.444 +0.081 −0.128 | 64.81 +3.42 −2.96 | 4.581 +0.073 −0.063 | 1857 +77 −77 | ok, 22 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.9; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 22 times over 3.7 yr; T0 2455698.357155 ± 0.004210, P 41.19708268 ± 4.2e-4 d; χ²ᵣ 15.82, scatter 24.28 min (median error 8.66 min). Flags: excess scatter, period change candidate.

No period stands out in the O − C.

Period change (a candidate, not a detection; a companion's pull along the line of sight gives the same curve): 288600 ± 66900 ms/yr (ΔBIC -290.9).

![O − C of Kepler-229 d](figures/Kepler-229_d_oc.svg)

**Velocities:** no velocities.

![Kepler-229 d folded, Kepler](figures/Kepler-229_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-229 b, Kepler-229 c, Kepler-229 d subtracted; 79,345 points over 246.343 d, white noise 44400 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 4.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.847333 d | 7373 | 1.86 | 6.099 | 31 | candidate |
| 2.923422 d | 10280 | 0.782 | 5.909 | 38 | candidate |
| 15.57059 d | 21490 | 0.925 | 5.211 | 6 | residue |
| 3.659296 d | 13600 | 0.42 | 5.09 | 31 | candidate |
| 19.95403 d | 12530 | 2.27 | 5.09 | 6 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-229 b, Kepler-229 c, Kepler-229 d subtracted; 434,162 points over 1459.45 d, white noise 553.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.55027 d | 916.4 | 0.972 | 6.69 | 3 | candidate |
| 10.79094 d | 272.2 | 1.05 | 6.331 | 36 | alias |
| 1.247939 d | 136.5 | 0.451 | 6.07 | 220 | alias |
| 4.15158 d | 199.3 | 0.675 | 5.946 | 67 | alias |
| 5.935283 d | 180.4 | 1.1 | 5.758 | 74 | unstable |

![Periodogram, Kepler](figures/residual_kepler.svg)

