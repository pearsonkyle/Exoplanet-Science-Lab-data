# Kepler-479

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122682249 | 6 | 30 min, 2 min | 92,586 | 2458683 to 2460340 |
| Kepler | kplr002441495 | 25 | 29 min, 59 s | 600,876 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 6.646 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-479 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 3.75) | — | — | — | — | — | — | — | not run |
| Kepler | 98 | 85 | 6.06 | 0.02678 +0.00037 −0.00039 | 88.48 +0.10 −0.10 | 0.753 +0.024 −0.026 | 28.44 +1.03 −1.01 | 2.344 +0.041 −0.036 | 717 +20 −21 | ok, 85 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.75; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 25 windows (the model integrates over the longer exposure).

**All missions on one line:** 85 times over 4.0 yr; T0 2455671.093014 ± 0.000442, P 12.49339506 ± 1.3e-5 d; χ²ᵣ 0.97, scatter 6.293 min (median error 6.06 min). No flag.

No period stands out in the O − C.

Period change (not significant): -398.8 ± 2350 ms/yr (ΔBIC 4.414).

![O − C of Kepler-479 b](figures/Kepler-479_b_oc.svg)

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 2505 m/s, mass < 26.36 M Jup (95%), e held.

![Kepler-479 b folded, Kepler](figures/Kepler-479_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-479 b subtracted; 92,256 points over 1656.16 d, white noise 7627 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 30.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.75294 d | 22720 | 4.9 | 31.83 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 53.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 59.3σ; odd/even depths differ by 59.5σ (2478 and 111910 ppm): an eclipsing binary at 167.5059 d?) |
| 68.32153 d | 21020 | 4.51 | 30.03 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 54.9σ; another planet's transit or a gap's edge?)) |
| 42.04402 d | 21020 | 4.51 | 30.03 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 54.9σ; another planet's transit or a gap's edge?)) |
| 88.14739 d | 18200 | 5.32 | 29.43 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 54.9σ; another planet's transit or a gap's edge?)) |
| 86.89307 d | 19940 | 4.52 | 29.25 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 55.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-479 b subtracted; 599,402 points over 1470.42 d, white noise 169.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.493588 d | 73.02 | 0.727 | 5.833 | 43 | alias |
| 3.03568 d | 48.95 | 0.564 | 5.738 | 126 | candidate |
| 1.722917 d | 40.05 | 0.434 | 5.493 | 220 | candidate |
| 2.83964 d | 41.11 | 0.647 | 5.376 | 134 | candidate |
| 5.296375 d | 46.62 | 0.898 | 5.327 | 73 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-479 b subtracted; 691,912 points over 5385.99 d, white noise 180.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 32.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.74409 d | 70.97 | 1.12 | 5.045 | 49 | candidate |
| 12.00103 d | 72.63 | 0.694 | 4.772 | 43 | alias |
| 13.64965 d | 47.16 | 1.45 | 4.153 | 98 | alias |
| 11.18418 d | 45.82 | 1.15 | 4.009 | 72 | candidate |
| 13.09507 d | 32.29 | 2.64 | 3.996 | 108 |  |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

