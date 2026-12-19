# TOI-1859

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 229742722 | 39 | 2 min | 623,816 | 2458683 to 2460663 |

## TOI-1859 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | 15 | 1.26 | 0.06949 +0.00031 −0.00038 | 88.61 +0.13 −0.10 | 0.522 +0.026 −0.038 | 49.81 +1.19 −0.92 | 4.789 +0.019 −0.020 | 4829 +43 −53 | ok, not converged, 15 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 15 times over 5.2 yr; T0 2459805.365036 ± 0.001490, P 63.48416750 ± 1.5e-4 d; χ²ᵣ 40.84, scatter 8.163 min (median error 1.26 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 2822.7 d, half-amplitude 12.93 ± 3.37 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 0.00000807 (near the sampling: an alias is possible).

![O − C of TOI-1859 b](figures/TOI-1859_b_oc.svg)

**Transits and velocities in one fit** (32 velocities: Gaia RVS, 32): the sets are too coarse for this planet: K < 708.7 m/s, mass < 13.45 M Jup (95%), e held.

![TOI-1859 b folded, TESS](figures/TOI-1859_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1859 b subtracted; 621,118 points over 1979.43 d, white noise 998.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.94. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 54.15731 d | 197.6 | 2.74 | 6.296 | 18 | unstable |
| 19.77247 d | 128.1 | 1.98 | 5.345 | 43 | candidate |
| 78.06098 d | 171.6 | 4.48 | 5.305 | 10 | candidate (single event: one transit carries 62% of the SNR²) |
| 17.3577 d | 133.3 | 1.6 | 5.226 | 46 | candidate |
| 52.46637 d | 141.1 | 3.66 | 5.213 | 19 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

