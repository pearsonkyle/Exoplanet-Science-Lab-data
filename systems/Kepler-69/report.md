# Kepler-69

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 275573429 | 10 | 30 min, 10 min, 2 min | 90,955 | 2458683 to 2460559 |
| Kepler | kplr008692861 | 23 | 29 min, 59 s | 628,179 | 2454965 to 2456415 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 7.739 ppt. ZTF g: 6.274 d in 1 of 8 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 3.971 mmag (an upper bound).

## Kepler-69 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 2.87) | — | — | — | — | — | — | — | not run |
| Kepler | 81 | 79 | 8.83 | 0.02215 +0.00033 −0.00034 | 88.74 +0.43 −0.36 | 0.418 +0.090 −0.130 | 18.99 +1.01 −0.97 | 5.152 +0.046 −0.037 | 491 +15 −15 | ok, 79 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.87; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 30 windows (the model integrates over the longer exposure).

**All missions on one line:** 79 times over 3.9 yr; T0 2455615.793326 ± 0.000627, P 13.72235463 ± 2.2e-5 d; χ²ᵣ 0.8961, scatter 8.437 min (median error 8.83 min). No flag.

No period stands out in the O − C.

Period change (not significant): 4200 ± 4280 ms/yr (ΔBIC 3.406).

![O − C of Kepler-69 b](figures/Kepler-69_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.738 +0.129 −0.110 g/cm³, every a/R★ from it): Rp/R★ 0.02191 +0.00043 −0.00047, i 88.89 +0.57 −0.39°, b 0.378 +0.106 −0.181, a/R★ 19.44 +1.07 −1.01.

**Transits and velocities in one fit** (20 velocities: Gaia RVS, 20): the sets are too coarse for this planet: K < 5989 m/s, mass < 58.74 M Jup (95%), e held.

![Kepler-69 b folded, Kepler](figures/Kepler-69_b_kepler_fold.svg)

## Kepler-69 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2) | — | — | — | — | — | — | — | not run |
| Kepler | 5 | 5 | 22.3 | 0.01607 +0.00056 −0.00058 | 89.80 +0.07 −0.06 | 0.442 +0.100 −0.136 | 129.04 +7.31 −6.72 | 13.103 +0.321 −0.356 | 258 +18 −18 | ok, 5 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 5 times over 3.3 yr; T0 2455468.792653 ± 0.009980, P 242.46444063 ± 5.3e-3 d; χ²ᵣ 2.37, scatter 26.94 min (median error 22.3 min). No flag.

![O − C of Kepler-69 c](figures/Kepler-69_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.738 +0.129 −0.110 g/cm³, every a/R★ from it): Rp/R★ 0.01593 +0.00055 −0.00054, i 89.83 +0.08 −0.06°, b 0.398 +0.108 −0.177, a/R★ 131.86 +7.27 −6.88.

**Transits and velocities in one fit** (20 velocities: Gaia RVS, 20): the sets are too coarse for this planet: K < 5901 m/s, mass < 169.8 M Jup (95%), e held.

![Kepler-69 c folded, Kepler](figures/Kepler-69_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-69 b, Kepler-69 c subtracted; 90,542 points over 1875.84 d, white noise 6986 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 61.77908 d | 14320 | 2.93 | 10.36 | 3 | candidate (single event: one transit carries 79% of the SNR²) |
| 92.66805 d | 15370 | 2.93 | 10.11 | 2 | alias (single event: one transit carries 85% of the SNR²) |
| 99.95398 d | 10350 | 3.77 | 9.459 | 3 | alias (single event: one transit carries 67% of the SNR²) |
| 68.46028 d | 9992 | 2.93 | 9.241 | 3 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 16, 3.6σ; another planet's transit or a gap's edge?)) |
| 56.95503 d | 11830 | 2.69 | 8.877 | 2 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 12, -2.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.9σ (16705 and 6404 ppm): an eclipsing binary at 113.9101 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-69 b, Kepler-69 c subtracted; 626,528 points over 1450.04 d, white noise 164.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 32.13495 d | 98.2 | 1.63 | 6.17 | 34 | candidate (one transit deviates (epoch 35, 5.0σ; another planet's transit or a gap's edge?)) |
| 8.912434 d | 64.11 | 0.94 | 6.082 | 46 | alias |
| 12.12789 d | 52.03 | 1.64 | 5.501 | 93 | candidate |
| 5.681814 d | 58.81 | 0.566 | 5.426 | 69 | candidate |
| 3.570213 d | 46.19 | 0.567 | 5.416 | 112 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-69 b, Kepler-69 c subtracted; 717,351 points over 5594.69 d, white noise 176.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.23. Listed: 78.46185 d (1413 ppm, SNR 27.42, 5 transits); 90.22618 d (1482 ppm, SNR 26.87, 8 transits); 52.60798 d (1062 ppm, SNR 23.35, 9 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.90364 d | 1949 | 0.418 | 31.89 | 3 | alias (odd/even depths differ by 32.4σ (4031 and 137 ppm): an eclipsing binary at 193.8073 d?) |
| 78.46185 d | 1413 | 0.389 | 27.42 | 5 | candidate (odd/even depths differ by 22.1σ (218 and 2550 ppm): an eclipsing binary at 156.9237 d?) |
| 90.22618 d | 1482 | 0.408 | 26.87 | 8 | candidate (odd/even depths differ by 24.1σ (3118 and 160 ppm): an eclipsing binary at 180.4524 d?) |
| 80.3032 d | 1458 | 0.393 | 25.62 | 5 | alias (odd/even depths differ by 27.0σ (151 and 3220 ppm): an eclipsing binary at 160.6064 d?) |
| 67.90571 d | 1104 | 0.371 | 24.77 | 7 | alias (odd/even depths differ by 21.7σ (2021 and 132 ppm): an eclipsing binary at 135.8114 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

