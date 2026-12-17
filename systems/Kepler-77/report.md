# Kepler-77

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159098316 | 9 | 30 min, 2 min | 128,211 | 2458683 to 2460533 |
| Kepler | kplr008359498 | 24 | 29 min, 59 s | 600,399 | 2454965 to 2456424 |

## Kepler-77 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 58 | 42 | 6.44 | 0.09749 +0.00193 −0.00196 | 88.06 +0.97 −0.68 | 0.328 +0.100 −0.158 | 9.69 +0.37 −0.36 | 2.956 +0.052 −0.046 | 9505 +380 −379 | ok, 42 windows |
| Kepler | 335 | 335 | 0.47 | — | — | — | — | — | — | no posterior, 335 windows |

Kepler fit: Short cadence binned to 300 s in 106 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped (time limit reached) with 1.7 effective samples: no uncertainties can be given. Run it for longer.

**All missions on one line:** 377 times over 15.2 yr; T0 2455639.841168 ± 0.000019, P 3.57878056 ± 1.6e-7 d; χ²ᵣ 1.238, scatter 1.875 min (median error 0.491 min). No flag.

No period stands out in the O − C.

Period change (not significant): -4.247 ± 8.67 ms/yr (ΔBIC 5.635).

![O − C of Kepler-77 b](figures/Kepler-77_b_oc.svg)

**Transits and velocities in one fit** (15 velocities: Sandiford · Gandolfi 2013, 4; FIES · Gandolfi 2013, 11; left out as too coarse for this planet: Gaia RVS): K 59.15 +7.55 −7.25 m/s, mass 0.4285 +0.0579 −0.0535 M Jup (136.2 M⊕), e 0.051 +0.060 −0.035 (consistent with zero: under 0.168 at 95%). The catalogue: K 59.2 m/s, 0.43 M Jup, e 0.

**Long baseline:** 377 times over 15.23 yr (Kepler 335, TESS 42): dP/dt -4.247 ± 8.68 ms/yr (ΔBIC 5.693). No flag; Q′★ above 3.7e+2 (95%) if the planet raises the tide.

![All published times of Kepler-77 b](figures/Kepler-77_b_baseline.svg)

![Kepler-77 b folded, TESS](figures/Kepler-77_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-77 b subtracted; 127,700 points over 1849.77 d, white noise 10430 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.71. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.07 d | 7391 | 2.29 | 7.192 | 3 | candidate |
| 77.74469 d | 3950 | 6.29 | 7.006 | 2 | candidate (single event: one transit carries 69% of the SNR²) |
| 87.78824 d | 3924 | 5.8 | 6.918 | 4 | candidate (single event: one transit carries 67% of the SNR²) |
| 43.53612 d | 3357 | 3.49 | 6.617 | 6 | candidate |
| 65.38 d | 7139 | 2.29 | 6.61 | 2 | alias (single event: one transit carries 53% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-77 b subtracted; 598,970 points over 1459.45 d, white noise 192.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.578779 d | 672 | 0.261 | 36.53 | 104 | residue |
| 7.157561 d | 759.7 | 0.233 | 27.33 | 51 | residue |
| 1.789383 d | 315.1 | 0.296 | 26.08 | 209 | residue (odd/even depths differ by 24.0σ (619 and 31 ppm): an eclipsing binary at 3.5788 d?) |
| 25.05134 d | 993.4 | 0.296 | 25.98 | 14 | alias |
| 8.350507 d | 705.6 | 0.186 | 22.1 | 45 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

