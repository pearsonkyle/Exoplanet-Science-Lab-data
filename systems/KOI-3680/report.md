# KOI-3680

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009025971 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## KOI-3680 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 7 | 7 | 0.704 | 0.10422 +0.00102 −0.00076 | 89.83 +0.09 −0.07 | 0.230 +0.087 −0.115 | 123.29 +2.23 −2.89 | 6.774 +0.032 −0.028 | 10861 +213 −158 | ok, 7 windows |

**All missions on one line:** 7 times over 2.3 yr; T0 2455936.654280 ± 0.000448, P 141.24166707 ± 2.1e-4 d; χ²ᵣ 5.416, scatter 1.493 min (median error 0.704 min). Flags: excess scatter.

![O − C of KOI-3680 b](figures/KOI-3680_b_oc.svg)

![KOI-3680 b folded, Kepler](figures/KOI-3680_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** KOI-3680 b subtracted; 64,559 points over 1459.45 d, white noise 236.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.65278 d | 132.1 | 0.731 | 5.906 | 0 |  (0 transits with data) |
| 5.416882 d | 69.68 | 1.02 | 5.859 | 13 | candidate |
| 16.23749 d | 119.7 | 1.03 | 5.83 | 9 | candidate |
| 4.665879 d | 71.51 | 0.726 | 5.508 | 0 |  (0 transits with data) |
| 84.18939 d | 212.6 | 1.59 | 5.502 | 15 | unstable |

![Periodogram, Kepler](figures/residual_kepler.svg)

