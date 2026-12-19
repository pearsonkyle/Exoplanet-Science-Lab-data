# Kepler-111

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63001143 | 8 | 30 min, 10 min, 2 min | 83,871 | 2458711 to 2460559 |
| Kepler | kplr008559644 | 36 | 29 min, 59 s | 1,274,105 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 7.65 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 10 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-111 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 60 | not recovered (fold SNR 3.5) | — | — | — | — | — | — | — | not run |
| Kepler | 333 | folded (SNR 33.5) | — | 0.01172 +0.00036 −0.00035 | 88.96 +0.70 −0.82 | 0.158 +0.118 −0.106 | 8.66 +0.21 −0.19 | 2.931 +0.058 −0.056 | 137 +9 −8 | ok, 89 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.5; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 378 transits folded at one period: T0 2455689.50119 ± 0.00264, P 3.3418034 ± 0.0000208 d, 124 ppm in the fold.

Kepler fit: 89 of 353 windows fitted (one in 4), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.068 +0.101 −0.082 g/cm³, every a/R★ from it): Rp/R★ 0.01107 +0.00069 −0.00075, i 88.90 +0.71 −1.06°, b 0.165 +0.159 −0.106, a/R★ 8.58 +0.26 −0.23.

**Transits and velocities in one fit** (40 velocities: Gaia RVS, 40): the sets are too coarse for this planet: K < 4054 m/s, mass < 33.87 M Jup (95%), e held.

![Kepler-111 b folded, Kepler](figures/Kepler-111_b_kepler_fold.svg)

## Kepler-111 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 6 | 6 | 2.1 | 0.05682 +0.00051 −0.00055 | 89.76 +0.02 −0.02 | 0.646 +0.024 −0.032 | 143.31 +4.60 −3.64 | 11.095 +0.061 −0.061 | 3228 +58 −62 | ok, 6 windows |

**All missions on one line:** 6 times over 3.1 yr; T0 2455424.652653 ± 0.009230, P 224.77090105 ± 5.7e-3 d; χ²ᵣ 229.5, scatter 26.22 min (median error 2.1 min). Flags: excess scatter.

![O − C of Kepler-111 c](figures/Kepler-111_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.068 +0.101 −0.082 g/cm³, every a/R★ from it): Rp/R★ 0.05526 +0.00053 −0.00064, i 89.78 +0.02 −0.02°, b 0.539 +0.035 −0.047, a/R★ 141.82 +4.33 −3.73.

**Transits and velocities in one fit** (43 velocities: Gaia RVS, 43): the sets are too coarse for this planet: K < 2979 m/s, mass < 102.3 M Jup (95%), e held. The catalogue: K 22.2 m/s, 0.7 M Jup, e 0.176.

![Kepler-111 c folded, Kepler](figures/Kepler-111_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-111 b, Kepler-111 c subtracted; 83,447 points over 1847.82 d, white noise 4516 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.00842 d | 151900 | 0.335 | 29.61 | 0 |  (0 transits with data) |
| 99.56058 d | 79840 | 0.304 | 21.97 | 0 |  (0 transits with data) |
| 87.18571 d | 39390 | 0.304 | 16.4 | 1 |  (1 transit with data) |
| 57.0477 d | 36910 | 0.304 | 16.12 | 1 |  (1 transit with data) |
| 74.16188 d | 36660 | 0.304 | 15.98 | 1 |  (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-111 b, Kepler-111 c subtracted; 1,270,723 points over 1470.42 d, white noise 686.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 69.87794 d | 105.5 | 3.83 | 6.754 | 15 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 19, 8.5σ; another planet's transit or a gap's edge?)) |
| 36.70215 d | 76.52 | 3.09 | 6.363 | 32 | candidate (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 5.0) |
| 11.45547 d | 24.24 | 6.51 | 5.701 | 100 | alias (one transit deviates (epoch 119, 7.1σ; another planet's transit or a gap's edge?)) |
| 3.11663 d | 43.16 | 0.569 | 5.438 | 279 | unstable |
| 1.023593 d | 17.51 | 1.01 | 5.102 | 861 | alias (one transit deviates (epoch 296, -4.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-111 b, Kepler-111 c subtracted; 1,354,170 points over 5605.67 d, white noise 701.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 57.2681 d | 59.2 | 6.02 | 5.721 | 22 | alias (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 23, 6.5σ; another planet's transit or a gap's edge?)) |
| 6.892405 d | 42.4 | 1.03 | 4.723 | 155 | alias |
| 34.02298 d | 91.3 | 0.961 | 4.519 | 32 | alias |
| 34.96476 d | 66.19 | 1.92 | 4.497 | 41 | candidate |
| 28.05126 d | 86.89 | 0.901 | 4.477 | 39 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

