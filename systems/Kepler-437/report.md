# Kepler-437

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273138666 | 4 | 2 min | 74,201 | 2460313 to 2460559 |
| Kepler | kplr008183288 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-437 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.79) | — | — | — | — | — | — | — | not run |
| Kepler | 21 | 18 | 25.3 | 0.02068 +0.00061 −0.00054 | 89.89 +0.08 −0.09 | 0.175 +0.131 −0.117 | 89.46 +2.60 −2.58 | 5.684 +0.143 −0.149 | 428 +25 −22 | ok, 18 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.79; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 18 times over 3.8 yr; T0 2455737.339027 ± 0.005370, P 66.65046023 ± 8.3e-4 d; χ²ᵣ 2.257, scatter 48.08 min (median error 25.3 min). No flag.

No period stands out in the O − C.

Period change (not significant): 112100 ± 133000 ms/yr (ΔBIC 1.294).

![O − C of Kepler-437 b](figures/Kepler-437_b_oc.svg)

**Velocities:** no velocities.

![Kepler-437 b folded, Kepler](figures/Kepler-437_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-437 b subtracted; 73,857 points over 246.344 d, white noise 13100 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 49.3519 d | 15300 | 0.818 | 6.918 | 2 | candidate (single event: one transit carries 60% of the SNR²) |
| 62.71675 d | 12350 | 1.23 | 6.875 | 2 | alias (single event: one transit carries 60% of the SNR²) |
| 47.03756 d | 12350 | 1.23 | 6.875 | 2 | alias (single event: one transit carries 60% of the SNR²) |
| 47.90084 d | 10160 | 1.73 | 6.815 | 2 | candidate (single event: one transit carries 60% of the SNR²) |
| 60.48007 d | 12070 | 1.13 | 6.505 | 2 | unstable (single event: one transit carries 64% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-437 b subtracted; 64,573 points over 1459.45 d, white noise 219 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 52.14928 d | 171 | 1.53 | 5.87 | 23 | candidate |
| 26.20505 d | 138.9 | 1.12 | 5.847 | 12 | candidate |
| 9.791249 d | 96.89 | 0.805 | 5.774 | 0 |  (0 transits with data) |
| 0.8790177 d | 39.11 | 0.43 | 5.743 | 0 |  (0 transits with data) |
| 23.49113 d | 72.02 | 3.42 | 5.678 | 55 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

