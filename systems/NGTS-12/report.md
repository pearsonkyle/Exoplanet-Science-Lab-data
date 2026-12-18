# NGTS-12

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 157230659 | 7 | 30 min, 10 min, 2 min | 74,911 | 2458572 to 2461125 |

## NGTS-12 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | 22 | 3.54 | 0.06710 +0.00063 −0.00060 | 89.09 +0.61 −0.72 | 0.170 +0.125 −0.113 | 10.63 +0.15 −0.30 | 5.715 +0.034 −0.037 | 4503 +85 −81 | ok, 22 windows |

**All missions on one line:** 22 times over 7.0 yr; T0 2460079.403069 ± 0.000511, P 7.53273996 ± 4.1e-6 d; χ²ᵣ 0.6902, scatter 3.073 min (median error 3.54 min). No flag.

No period stands out in the O − C.

Period change (not significant): 439.3 ± 424 ms/yr (ΔBIC 2.019).

![O − C of NGTS-12 b](figures/NGTS-12_b_oc.svg)

**Transits and velocities in one fit** (8 velocities: HARPS post-2015 DRS G2 mask v3.8, 8; left out as too coarse for this planet: Gaia RVS): K 21.54 +2.52 −2.79 m/s, mass 0.2097 +0.0261 −0.0293 M Jup (66.6 M⊕), e held. The catalogue: K 21.3 m/s, 0.208 M Jup, e 0.

![NGTS-12 b folded, TESS](figures/NGTS-12_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** NGTS-12 b subtracted; 74,584 points over 2553.44 d, white noise 2458 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.39. Listed: 96.91288 d (2657 ppm, SNR 9.775, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.91288 d | 2657 | 2.89 | 9.775 | 2 | candidate (single event: one transit carries 71% of the SNR²) |
| 74.10985 d | 2657 | 2.89 | 9.775 | 2 | alias (single event: one transit carries 71% of the SNR²) |
| 48.45644 d | 2657 | 2.89 | 9.775 | 2 | alias (single event: one transit carries 71% of the SNR²) |
| 46.66175 d | 2657 | 2.89 | 9.775 | 2 | alias (single event: one transit carries 71% of the SNR²) |
| 93.32397 d | 2592 | 2.63 | 9.775 | 2 | alias (single event: one transit carries 71% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

