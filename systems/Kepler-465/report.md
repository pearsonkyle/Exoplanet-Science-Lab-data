# Kepler-465

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164725204 | 12 | 30 min, 10 min, 2 min | 101,596 | 2458683 to 2460559 |
| Kepler | kplr009450647 | 25 | 29 min, 59 s | 600,873 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 3.829 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 53.65 mmag (an upper bound).

## Kepler-465 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 32 | not recovered (fold SNR 4.23) | — | — | — | — | — | — | — | not run |
| Kepler | 125 | 123 | 4.3 | 0.02146 +0.00018 −0.00018 | 88.44 +0.27 −0.22 | 0.478 +0.051 −0.067 | 17.52 +0.64 −0.58 | 3.920 +0.016 −0.015 | 461 +8 −7 | ok, not converged, 123 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.23; 7.1 and above the same search at other phases are needed).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 123 times over 4.0 yr; T0 2455614.358961 ± 0.000259, P 9.94066727 ± 6.7e-6 d; χ²ᵣ 1.112, scatter 5.021 min (median error 4.3 min). No flag.

No period stands out in the O − C.

Period change (not significant): 558.4 ± 1210 ms/yr (ΔBIC 4.573).

![O − C of Kepler-465 b](figures/Kepler-465_b_oc.svg)

**Transits and velocities in one fit** (37 velocities: Gaia RVS, 37): the sets are too coarse for this planet: K < 2700 m/s, mass < 33.39 M Jup (95%), e held.

![Kepler-465 b folded, Kepler](figures/Kepler-465_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-465 b subtracted; 101,046 points over 1875.82 d, white noise 2226 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.13038 d | 8183 | 0.601 | 11.32 | 1 |  (1 transit with data) |
| 90.9127 d | 3264 | 4.73 | 8.488 | 2 | candidate (single event: one transit carries 81% of the SNR²) |
| 61.25439 d | 3735 | 1.78 | 8.438 | 3 | candidate (single event: one transit carries 80% of the SNR²; inconsistent depths: χ²/dof 53.7) |
| 41.74534 d | 1666 | 2.2 | 8.179 | 9 | candidate (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 16.4) |
| 71.15058 d | 2515 | 5.58 | 7.866 | 2 | candidate (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 4, 2.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (1514 and 3839 ppm): an eclipsing binary at 142.3012 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-465 b subtracted; 599,494 points over 1470.42 d, white noise 86.31 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.186817 d | 27.06 | 1.45 | 6.894 | 194 | alias |
| 1.582146 d | 12.7 | 1.51 | 6.519 | 778 | alias |
| 1.113807 d | 18.13 | 0.487 | 6.368 | 341 | alias |
| 94.18732 d | 43.79 | 6.4 | 6.105 | 13 | candidate (one transit deviates (epoch 11, 4.5σ; another planet's transit or a gap's edge?)) |
| 7.632844 d | 17.6 | 3.12 | 5.969 | 164 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-465 b subtracted; 700,785 points over 5605.67 d, white noise 90.53 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.33063 d | 60.4 | 1.15 | 5.919 | 28 | alias |
| 60.03198 d | 52.47 | 2.53 | 5.567 | 24 | alias |
| 65.85016 d | 58.51 | 2.21 | 5.395 | 24 | alias |
| 89.4952 d | 62.31 | 2.44 | 5.273 | 16 | candidate |
| 68.62555 d | 43.91 | 2.43 | 4.556 | 22 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

