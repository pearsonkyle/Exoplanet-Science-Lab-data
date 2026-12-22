# Kepler-1656

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120255950 | 9 | 30 min, 2 min | 126,335 | 2458683 to 2460533 |
| Kepler | kplr004815520 | 20 | 29 min, 59 s | 559,552 | 2454954 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 1.338 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-1656 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | 8 | 3.23 | 0.04364 +0.00099 −0.00095 | 89.36 +0.45 −0.65 | 0.078 +0.077 −0.055 | 38.96 +0.65 −0.62 | 2.109 +0.031 −0.034 | 1904 +87 −82 | ok, 8 windows |
| Kepler | 18 | 18 | 0.439 | 0.04148 +0.00015 −0.00015 | 89.27 +0.52 −0.71 | 0.088 +0.084 −0.063 | 38.47 +0.18 −0.38 | 2.133 +0.006 −0.005 | 1720 +13 −13 | ok, 18 windows |

**All missions on one line:** 26 times over 15.1 yr; T0 2455704.937043 ± 0.000087, P 31.57865254 ± 5.9e-6 d; χ²ᵣ 1.713, scatter 6.264 min (median error 0.671 min). No flag.

No period stands out in the O − C.

Period change (not significant): 94.96 ± 180 ms/yr (ΔBIC 2.784).

![O − C of Kepler-1656 b](figures/Kepler-1656_b_oc.svg)

**Kepler and TESS in one fit** (Kepler 18 transits, TESS 8 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.04150 +0.00016 −0.00013, i 89.29 +0.50 −0.64°, P 31.578653325 d (+3.8e-6 −4.1e-6), converged. Each mission alone: Kepler 0.0414786 ± 0.000153, TESS 0.0436355 ± 0.00097 (2.2σ apart).

**Transits and velocities in one fit** (45 velocities: Gaia RVS, 45): the sets are too coarse for this planet: K < 628.9 m/s, mass < 5.274 M Jup (95%), e held. The catalogue: K 17.1 m/s, 0.15 M Jup, e 0.838.

**Long baseline:** 26 times over 15.13 yr (Kepler 18, TESS 8): dP/dt 94.96 ± 183 ms/yr (ΔBIC 2.99). No flag.

![All published times of Kepler-1656 b](figures/Kepler-1656_b_baseline.svg)

![Kepler-1656 b folded, TESS](figures/Kepler-1656_b_tess_fold.svg)

![Kepler-1656 b folded, Kepler](figures/Kepler-1656_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1656 b subtracted; 125,785 points over 1849.75 d, white noise 1429 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.47734 d | 634.9 | 4.07 | 7.21 | 3 | alias |
| 72.35836 d | 614.4 | 4.12 | 6.974 | 3 | candidate |
| 64.45164 d | 613.1 | 3.2 | 6.878 | 4 | candidate (single event: one transit carries 52% of the SNR²) |
| 95.7051 d | 960.4 | 2.1 | 6.475 | 2 | candidate (single event: one transit carries 66% of the SNR²) |
| 22.04722 d | 354.6 | 2.56 | 5.809 | 10 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1656 b subtracted; 557,884 points over 1437.38 d, white noise 51.95 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.75. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.06498 d | 55.74 | 7.31 | 8.534 | 11 | threshold (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 15.5) |
| 25.64409 d | 37.29 | 4.5 | 7.614 | 35 | candidate (inconsistent depths: χ²/dof 5.2) |
| 84.18593 d | 47.46 | 7.99 | 7.351 | 10 | candidate (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 16.6) |
| 20.5329 d | 24.64 | 5.42 | 6.324 | 44 | candidate (inconsistent depths: χ²/dof 5.6) |
| 85.67437 d | 54.34 | 4.36 | 6.144 | 12 | candidate (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 11.4) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1656 b subtracted; 683,874 points over 5579.6 d, white noise 219.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.71. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.06368 d | 56.03 | 7.27 | 11.11 | 14 | threshold (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 19.9) |
| 84.18679 d | 48.06 | 8 | 9.626 | 10 | threshold (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 28.1; odd/even transits offset by 99.8 min (3.0σ): an eccentric eclipsing binary at 168.3736 d?) |
| 25.64388 d | 35.39 | 4.57 | 9.511 | 45 | candidate (inconsistent depths: χ²/dof 5.7) |
| 20.53341 d | 26.03 | 4.99 | 8.262 | 56 | candidate (inconsistent depths: χ²/dof 6.9) |
| 26.40087 d | 28.12 | 5.03 | 8.005 | 44 | alias (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 6.2; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (19 and 40 ppm): an eclipsing binary at 52.8017 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

