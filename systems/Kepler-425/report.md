# Kepler-425

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122441491 | 8 | 2 min | 145,846 | 2459391 to 2460559 |
| Kepler | kplr005357901 | 22 | 29 min, 59 s | 480,735 | 2454965 to 2456424 |

## Kepler-425 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 52 | folded (SNR 33.3) | — | 0.11860 +0.00309 −0.00308 | 87.37 +0.41 −0.43 | 0.541 +0.065 −0.070 | 11.80 +0.48 −0.47 | 2.408 +0.051 −0.050 | 14066 +742 −722 | ok, 52 windows |
| Kepler | 317 | 317 | 0.506 | 0.11454 +0.00041 −0.00046 | 86.96 +0.06 −0.05 | 0.610 +0.007 −0.009 | 11.50 +0.07 −0.07 | 2.360 +0.004 −0.005 | 13120 +95 −105 | ok, not converged, 317 windows |

TESS: too shallow to time transit by transit; all 60 transits folded at one period: T0 2459974.77421 ± 0.00184, P 3.7970181 ± 0.0000207 d, 13500 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 78 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 317 times over 4.0 yr; T0 2455649.972062 ± 0.000020, P 3.79701806 ± 1.9e-7 d; χ²ᵣ 1.063, scatter 0.5865 min (median error 0.506 min). No flag.

No period stands out in the O − C.

Period change (not significant): 17.1 ± 32.2 ms/yr (ΔBIC 5.459).

![O − C of Kepler-425 b](figures/Kepler-425_b_oc.svg)

**Velocities:** no velocities.

**Long baseline:** 329 times over 15.29 yr (Kepler 317, TESS 12): dP/dt 2.449 ± 17.4 ms/yr (ΔBIC 5.776). No flag; Q′★ above 5.7e+1 (95%) if the planet raises the tide.

![All published times of Kepler-425 b](figures/Kepler-425_b_baseline.svg)

![Kepler-425 b folded, TESS](figures/Kepler-425_b_tess_fold.svg)

![Kepler-425 b folded, Kepler](figures/Kepler-425_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-425 b subtracted; 145,262 points over 1168.55 d, white noise 19610 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.28803 d | 11450 | 1.75 | 6.26 | 3 | candidate (single event: one transit carries 52% of the SNR²) |
| 75.41272 d | 9484 | 1.75 | 5.791 | 4 | candidate |
| 21.9095 d | 8632 | 0.723 | 5.531 | 9 | candidate |
| 20.53055 d | 4651 | 2.19 | 5.119 | 9 | alias |
| 14.02884 d | 4634 | 1.52 | 5.098 | 14 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-425 b subtracted; 479,671 points over 1459.45 d, white noise 271 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.44. Listed: 18.98505 d (890.8 ppm, SNR 19.31, 16 transits); 9.492528 d (626.7 ppm, SNR 15.59, 31 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.797019 d | 873 | 0.26 | 37.37 | 78 | residue |
| 1.898512 d | 444.8 | 0.264 | 26.99 | 156 | residue (odd/even depths differ by 25.8σ (870 and 25 ppm): an eclipsing binary at 3.7970 d?) |
| 7.594029 d | 948.4 | 0.225 | 26.68 | 38 | residue |
| 22.78216 d | 1143 | 0.228 | 22.56 | 13 | alias |
| 1.265674 d | 280.4 | 0.28 | 21.63 | 233 | residue (odd/even transits offset by 1.8 min (3.1σ): an eccentric eclipsing binary at 2.5313 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

