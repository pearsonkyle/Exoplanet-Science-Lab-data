# TOI-1742

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 219857012 | 39 | 2 min | 609,515 | 2458711 to 2460663 |

## TOI-1742 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 42 | 41 | 10.2 | — | — | — | — | — | — | no posterior, 41 windows |

TESS fit: The sampler stopped (time limit reached) with 1.1 effective samples: no uncertainties can be given. Run it for longer.

**All missions on one line:** 41 times over 5.3 yr; T0 2459767.533102 ± 0.001480, P 21.26893177 ± 5.0e-5 d; χ²ᵣ 1.924, scatter 14.74 min (median error 10.2 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 743.67 d, half-amplitude 20.94 ± 3.34 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 0.00000842.

![O − C of TOI-1742 b](figures/TOI-1742_b_oc.svg)

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1742 b subtracted; 606,537 points over 1951.42 d, white noise 457.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.95. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.54963 d | 99.39 | 1.51 | 5.851 | 24 | candidate |
| 99.28865 d | 173.2 | 1.05 | 5.468 | 10 | candidate |
| 34.58089 d | 89.41 | 1.38 | 5.031 | 23 | candidate |
| 40.16798 d | 60.29 | 2.21 | 4.453 | 25 | candidate |
| 9.019982 d | 28.45 | 2.77 | 4.446 | 90 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

