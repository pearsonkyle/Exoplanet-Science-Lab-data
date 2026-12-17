# Kepler-817

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 184299435 | 5 | 2 min | 91,104 | 2459420 to 2460367 |
| Kepler | kplr004076098 | 11 | 29 min | 41,989 | 2455185 to 2456424 |

## Kepler-817 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 32 | not recovered (fold SNR 6.67) | — | — | — | — | — | — | — | not run |
| Kepler | 212 | 212 | 2.88 | 0.07694 +0.00134 −0.00129 | 86.01 +0.44 −0.49 | 0.697 +0.044 −0.044 | 10.02 +0.53 −0.56 | 2.506 +0.032 −0.029 | 5920 +208 −197 | ok, not converged, 212 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.67; 7.1 and above the same search at other phases are needed).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 212 times over 3.4 yr; T0 2455795.336867 ± 0.000137, P 3.99010584 ± 1.5e-6 d; χ²ᵣ 0.9914, scatter 3.157 min (median error 2.88 min). No flag.

No period stands out in the O − C.

Period change (not significant): -398.5 ± 271 ms/yr (ΔBIC 3.199).

![O − C of Kepler-817 b](figures/Kepler-817_b_oc.svg)

**Velocities:** no velocities.

![Kepler-817 b folded, Kepler](figures/Kepler-817_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-817 b subtracted; 90,756 points over 947.444 d, white noise 58580 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 5.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.579135 d | 18540 | 0.814 | 6.058 | 19 | candidate |
| 0.6624183 d | 9829 | 0.243 | 5.502 | 190 | candidate |
| 12.73536 d | 26550 | 0.593 | 5.341 | 10 | candidate |
| 0.9811979 d | 10180 | 0.3 | 5.235 | 130 | candidate |
| 8.355502 d | 16230 | 1.07 | 5.16 | 14 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-817 b subtracted; 41,869 points over 1238.54 d, white noise 623.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.014671 d | 128.9 | 0.468 | 5.223 | 0 |  (0 transits with data) |
| 0.7358005 d | 116.6 | 0.391 | 5.044 | 0 |  (0 transits with data) |
| 2.305405 d | 138.8 | 0.785 | 4.817 | 0 |  (0 transits with data) |
| 2.919664 d | 139.9 | 0.926 | 4.706 | 0 |  (0 transits with data) |
| 1.404631 d | 123.5 | 0.567 | 4.662 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

