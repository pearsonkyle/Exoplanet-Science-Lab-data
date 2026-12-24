# TOI-1883

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 348755728 | 5 | 30 min, 2 min | 57,213 | 2458517 to 2461072 |

## TOI-1883 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | 24 | 4.51 | 0.10446 +0.00193 −0.00225 | 88.95 +0.47 −0.39 | 0.327 +0.106 −0.142 | 18.00 +0.67 −0.72 | 2.018 +0.035 −0.034 | 10911 +407 −464 | ok, 24 windows |

**All missions on one line:** 24 times over 7.0 yr; T0 2460275.289333 ± 0.000531, P 4.50638175 ± 3.3e-6 d; χ²ᵣ 0.9541, scatter 4.055 min (median error 4.51 min). No flag.

No period stands out in the O − C.

Period change (not significant): 361.6 ± 258 ms/yr (ΔBIC 1.22).

![O − C of TOI-1883 b](figures/TOI-1883_b_oc.svg)

**Transits and velocities in one fit** (33 velocities: Gaia RVS, 33): the sets are too coarse for this planet: K < 8576 m/s, mass < 46.16 M Jup (95%), e held. The catalogue: K 8.5 m/s, 0.04310502 M Jup, e 0.

![TOI-1883 b folded, TESS](figures/TOI-1883_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1883 b subtracted; 56,920 points over 2554.58 d, white noise 8587 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 6.97. Listed: 66.44498 d (13030 ppm, SNR 9.196, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.54483 d | 13120 | 2.18 | 9.226 | 2 | alias (single event: one transit carries 73% of the SNR²) |
| 38.46815 d | 13060 | 2.16 | 9.204 | 2 | alias (single event: one transit carries 73% of the SNR²) |
| 60.90775 d | 13760 | 2 | 9.199 | 2 | alias (single event: one transit carries 72% of the SNR²) |
| 45.68081 d | 13760 | 2 | 9.199 | 2 | alias (single event: one transit carries 72% of the SNR²) |
| 66.44498 d | 13030 | 2.16 | 9.196 | 2 | candidate (single event: one transit carries 73% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)
