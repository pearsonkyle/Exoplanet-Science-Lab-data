# Kepler-698

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121729607 | 2 | 2 min | 32,109 | 2460480 to 2460533 |
| Kepler | kplr006032497 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-698 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3) | — | — | — | — | — | — | — | not run |
| Kepler | 85 | 80 | 14.1 | 0.03365 +0.00060 −0.00064 | 87.53 +0.40 −0.36 | 0.683 +0.049 −0.068 | 15.82 +1.24 −1.06 | 6.134 +0.091 −0.086 | 1133 +41 −43 | ok, 80 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 80 times over 3.9 yr; T0 2455679.813715 ± 0.001060, P 16.32975327 ± 4.1e-5 d; χ²ᵣ 1.052, scatter 16.57 min (median error 14.1 min). No flag.

No period stands out in the O − C.

Period change (not significant): -2125 ± 7220 ms/yr (ΔBIC 4.291).

![O − C of Kepler-698 b](figures/Kepler-698_b_oc.svg)

**Velocities:** no velocities.

![Kepler-698 b folded, Kepler](figures/Kepler-698_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-698 b subtracted; 31,885 points over 53.2489 d, white noise 43700 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.715888 d | 10620 | 0.734 | 5.672 | 27 | candidate |
| 2.31248 d | 12580 | 0.716 | 5.643 | 20 | candidate |
| 10.40397 d | 23070 | 0.838 | 5.635 | 5 | alias (single event: one transit carries 50% of the SNR²) |
| 8.279747 d | 21450 | 1.19 | 5.625 | 5 | candidate (single event: one transit carries 64% of the SNR²) |
| 1.331011 d | 10540 | 0.596 | 5.582 | 33 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-698 b subtracted; 64,556 points over 1459.45 d, white noise 415.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.64025 d | 149.8 | 1.53 | 6.245 | 120 | candidate |
| 13.42169 d | 209.9 | 0.762 | 5.649 | 0 |  (0 transits with data) |
| 6.710823 d | 166.5 | 0.606 | 5.636 | 0 |  (0 transits with data) |
| 4.189715 d | 107 | 0.906 | 5.54 | 0 |  (0 transits with data) |
| 1.421585 d | 134 | 0.201 | 5.532 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

