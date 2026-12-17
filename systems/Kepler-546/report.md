# Kepler-546

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 237158650 | 7 | 2 min | 124,090 | 2459391 to 2460533 |
| Kepler | kplr005683743 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-546 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 40 | folded (SNR 9.83) | — | 0.04539 +0.00296 −0.00264 | 87.07 +1.79 −1.89 | 0.507 +0.200 −0.285 | 9.83 +1.33 −1.52 | 2.921 +0.203 −0.172 | 2060 +278 −232 | ok, 40 windows |
| Kepler | 253 | 252 | 2.09 | 0.05821 +0.00118 −0.00189 | 86.21 +1.52 −0.82 | 0.610 +0.076 −0.193 | 9.25 +1.32 −0.70 | 2.970 +0.039 −0.049 | 3389 +139 −216 | ok, not converged, 252 windows |

TESS: too shallow to time transit by transit; all 49 transits folded at one period: T0 2459963.16189 ± 0.00299, P 4.1469994 ± 0.0000376 d, 1890 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 252 times over 3.9 yr; T0 2455662.702231 ± 0.000098, P 4.14702079 ± 9.3e-7 d; χ²ᵣ 1.153, scatter 2.48 min (median error 2.09 min). No flag.

No period stands out in the O − C.

Period change (not significant): -4.544 ± 160 ms/yr (ΔBIC 5.528).

![O − C of Kepler-546 b](figures/Kepler-546_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-546 b folded, TESS](figures/Kepler-546_b_tess_fold.svg)

![Kepler-546 b folded, Kepler](figures/Kepler-546_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-546 b subtracted; 123,574 points over 1142.48 d, white noise 10000 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.33541 d | 4514 | 2.97 | 7.221 | 3 | candidate (single event: one transit carries 64% of the SNR²) |
| 81.30556 d | 4538 | 3.57 | 6.93 | 2 | candidate (single event: one transit carries 67% of the SNR²) |
| 53.55353 d | 3063 | 5.38 | 6.769 | 3 | candidate (single event: one transit carries 67% of the SNR²) |
| 46.2759 d | 2730 | 5.38 | 6.671 | 4 | candidate (single event: one transit carries 65% of the SNR²) |
| 14.98535 d | 1886 | 3.88 | 5.942 | 11 | candidate (single event: one transit carries 60% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-546 b subtracted; 50,048 points over 1426.41 d, white noise 266.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.68241 d | 112.9 | 4.42 | 5.943 | 28 | candidate |
| 8.832352 d | 82.95 | 1.74 | 5.509 | 115 | alias |
| 6.357299 d | 92.91 | 0.934 | 5.395 | 0 |  (0 transits with data) |
| 3.336852 d | 30.86 | 3.7 | 4.917 | 308 | alias |
| 0.5622505 d | 33.25 | 0.427 | 4.367 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

