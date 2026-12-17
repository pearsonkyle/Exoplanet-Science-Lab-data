# Kepler-671

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27084006 | 3 | 2 min | 50,263 | 2460507 to 2460584 |
| Kepler | kplr011460018 | 16 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-671 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 2.62) | — | — | — | — | — | — | — | not run |
| Kepler | 306 | folded (SNR 53.5) | — | 0.02392 +0.00059 −0.00043 | 88.64 +0.88 −1.21 | 0.257 +0.192 −0.161 | 10.77 +0.35 −0.77 | 3.010 +0.038 −0.040 | 572 +28 −20 | ok, 297 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.62; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 328 transits folded at one period: T0 2455677.00955 ± 0.00237, P 4.2809613 ± 0.0000247 d, 634 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-671 b folded, Kepler](figures/Kepler-671_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-671 b subtracted; 50,012 points over 77.7827 d, white noise 30760 ppm; periods 0.5 to 38.891 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.95767 d | 15360 | 2.18 | 6.039 | 3 | candidate (single event: one transit carries 52% of the SNR²) |
| 16.24703 d | 10840 | 2.21 | 5.424 | 5 | candidate |
| 1.57839 d | 8102 | 0.391 | 5.362 | 45 | candidate |
| 0.546782 d | 2253 | 1.71 | 5.176 | 130 | candidate |
| 1.093924 d | 4586 | 0.769 | 5.037 | 63 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-671 b subtracted; 64,585 points over 1459.45 d, white noise 436.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.231839 d | 138.1 | 0.893 | 6.105 | 0 |  (0 transits with data) |
| 32.46653 d | 238.5 | 1.86 | 5.902 | 39 | candidate |
| 7.824656 d | 148 | 0.94 | 5.521 | 0 |  (0 transits with data) |
| 0.9162492 d | 90.27 | 0.275 | 5.275 | 0 |  (0 transits with data) |
| 4.401736 d | 92.03 | 1.23 | 5.192 | 150 | residue |

![Periodogram, Kepler](figures/residual_kepler.svg)

