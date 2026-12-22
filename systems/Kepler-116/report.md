# Kepler-116

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271260980 | 10 | 30 min, 10 min, 2 min | 91,778 | 2458683 to 2460559 |
| Kepler | kplr007831264 | 24 | 29 min, 59 s | 601,740 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 7.966 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 10 seasons, rms beyond its errors 3.53 mmag (an upper bound).

## Kepler-116 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 42 | not recovered (fold SNR 2.78) | — | — | — | — | — | — | — | not run |
| Kepler | 201 | 188 | 8.7 | 0.02201 +0.00025 −0.00025 | 87.14 +0.42 −0.40 | 0.541 +0.050 −0.062 | 10.84 +0.46 −0.42 | 3.651 +0.031 −0.026 | 485 +11 −11 | ok, 94 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.78; 7.1 and above the same search at other phases are needed).

Kepler fit: 94 of 188 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 188 times over 4.0 yr; T0 2455602.843809 ± 0.000440, P 5.96871541 ± 6.4e-6 d; χ²ᵣ 1.306, scatter 10.83 min (median error 8.7 min). No flag.

No period stands out in the O − C.

Period change (not significant): -2786 ± 1190 ms/yr (ΔBIC -1.958).

![O − C of Kepler-116 b](figures/Kepler-116_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.686 +0.093 −0.077 g/cm³, every a/R★ from it): Rp/R★ 0.02129 +0.00046 −0.00052, i 87.54 +0.58 −0.47°, b 0.469 +0.070 −0.096, a/R★ 10.89 +0.47 −0.42.

**Transits and velocities in one fit** (20 velocities: Gaia RVS, 20): the sets are too coarse for this planet: K < 16810 m/s, mass < 185.4 M Jup (95%), e held.

![Kepler-116 b folded, Kepler](figures/Kepler-116_b_kepler_fold.svg)

## Kepler-116 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 2.77) | — | — | — | — | — | — | — | not run |
| Kepler | 91 | folded (SNR 28.4) | — | 0.01619 +0.00040 −0.00038 | 87.36 +0.16 −0.15 | 0.840 +0.014 −0.018 | 18.21 +0.77 −0.68 | 3.142 +0.056 −0.055 | 262 +13 −12 | ok, 95 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.77; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 105 transits folded at one period: T0 2455696.37147 ± 0.00269, P 13.0715011 ± 0.0000835 d, 207 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.686 +0.093 −0.077 g/cm³, every a/R★ from it): Rp/R★ 0.01489 +0.00070 −0.00070, i 87.49 +0.18 −0.17°, b 0.806 +0.028 −0.034, a/R★ 18.37 +0.79 −0.71.

**Transits and velocities in one fit** (19 velocities: Gaia RVS, 19): the sets are too coarse for this planet: K < 8698 m/s, mass < 121.9 M Jup (95%), e held.

![Kepler-116 c folded, Kepler](figures/Kepler-116_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-116 b, Kepler-116 c subtracted; 91,375 points over 1875.84 d, white noise 6343 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.5489 d | 6247 | 6.69 | 6.698 | 2 | candidate (single event: one transit carries 73% of the SNR²) |
| 93.80448 d | 4719 | 6.64 | 6.666 | 3 | candidate (single event: one transit carries 66% of the SNR²) |
| 96.09412 d | 3918 | 6.11 | 6.309 | 3 | candidate (single event: one transit carries 61% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.2σ (2951 and 7834 ppm): an eclipsing binary at 192.1882 d?) |
| 58.36338 d | 4586 | 4.02 | 6.266 | 4 | candidate (single event: one transit carries 50% of the SNR²) |
| 41.99783 d | 5394 | 2.59 | 5.683 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-116 b, Kepler-116 c subtracted; 600,297 points over 1459.45 d, white noise 160.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.351316 d | 20.67 | 4.25 | 5.865 | 292 | alias |
| 4.702584 d | 50.53 | 0.757 | 5.847 | 82 | alias |
| 8.842862 d | 32.18 | 3.43 | 5.684 | 140 | alias |
| 0.5274648 d | 14.77 | 0.947 | 5.62 | 724 | alias |
| 1.151533 d | 23.47 | 0.809 | 5.565 | 330 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-116 b, Kepler-116 c subtracted; 691,672 points over 5594.69 d, white noise 171.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.14675 d | 84.78 | 5.57 | 5.783 | 15 | candidate |
| 65.22209 d | 62.52 | 5 | 5.211 | 26 | candidate |
| 50.02109 d | 41.78 | 8.44 | 4.964 | 30 | candidate |
| 41.51329 d | 48.21 | 4.68 | 4.658 | 36 | candidate |
| 45.31893 d | 75.83 | 2.05 | 4.634 | 35 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

