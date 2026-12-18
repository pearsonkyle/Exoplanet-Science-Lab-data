# EPIC 229004835

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 94924543 | 2 | 2 min | 26,373 | 2459553 to 2460799 |
| K2 | ktwo229004835 | 1 | 29 min | 2,492 | 2457583 to 2457652 |

## EPIC 229004835 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 4.6) | — | — | — | — | — | — | — | not run |
| K2 | 3 | 3 | 2.6 | 0.02164 +0.00071 −0.00065 | 88.11 +0.08 −0.08 | 0.889 +0.010 −0.012 | 26.89 +0.95 −0.89 | 2.303 +0.070 −0.061 | 468 +31 −28 | ok, 3 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.6; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 3 times over 0.1 yr; T0 2457629.903754 ± 0.000941, P 16.13741119 ± 1.1e-3 d; χ²ᵣ 0.8353, scatter 1.352 min (median error 2.6 min). No flag.

![O − C of EPIC 229004835 b](figures/EPIC_229004835_b_oc.svg)

**Transits and velocities in one fit** (150 velocities: HIRES · Howard 2025, 22; HARPN HARPN · DRS 3.3.12, 128; left out as too coarse for this planet: Gaia RVS): K 3.53 +0.61 −0.61 m/s, mass 0.0412 +0.0079 −0.0069 M Jup (13.1 M⊕), e 0.252 +0.148 −0.110 (consistent with zero: under 0.508 at 95%). The catalogue: K 2.76 m/s, 0.03272206 M Jup, e 0.23.

![EPIC 229004835 b folded, K2](figures/EPIC_229004835_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** EPIC 229004835 b subtracted; 26,228 points over 1245.32 d, white noise 882.5 ppm; periods 0.5 to 30.131 d; the periodogram's noise floor is SNR 4.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.328491 d | 222.8 | 1.62 | 5.63 | 16 | candidate |
| 4.348561 d | 316 | 1.18 | 5.437 | 10 | candidate |
| 0.7167982 d | 262.9 | 0.304 | 5.308 | 50 | candidate |
| 3.518651 d | 352.4 | 0.825 | 5.258 | 10 | candidate |
| 1.035548 d | 105.7 | 2.71 | 5.24 | 36 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** EPIC 229004835 b subtracted; 2,460 points over 69.0389 d, white noise 35.3 ppm; periods 0.5 to 34.519 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.26269 d | 135.4 | 1.33 | 5.831 | 2 | alias (single event: one transit carries 56% of the SNR²) |
| 12.00568 d | 80.77 | 1.37 | 5.337 | 3 | alias |
| 5.568584 d | 52.77 | 1.51 | 5.208 | 7 | candidate (single event: one transit carries 55% of the SNR²) |
| 11.13131 d | 76.19 | 1.31 | 5.12 | 2 | alias (single event: one transit carries 68% of the SNR²) |
| 9.296158 d | 88.54 | 1.23 | 4.959 | 3 | candidate |

![Periodogram, K2](figures/residual_k2.svg)

