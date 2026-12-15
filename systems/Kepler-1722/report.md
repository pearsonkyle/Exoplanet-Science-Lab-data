# Kepler-1722

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 360023124 | 2 | 2 min | 36,548 | 2460507 to 2460559 |
| Kepler | kplr005978361 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1722 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.12) | — | — | — | — | — | — | — | not run |
| Kepler | 144 | folded (SNR 50.1) | — | 0.02720 +0.00146 −0.00176 | 88.25 +0.74 −0.60 | 0.702 +0.094 −0.206 | 22.93 +4.74 −3.44 | 2.300 +0.080 −0.064 | 740 +82 −93 | ok, 53 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.12; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 159 transits folded at one period: T0 2455694.48154 ± 0.0019, P 9.1785966 ± 0.0000415 d, 691 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1722 b folded, Kepler](figures/Kepler-1722_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1722 b subtracted; 36,403 points over 52.6539 d, white noise 33000 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.462696 d | 18450 | 0.729 | 5.314 | 6 | residue |
| 0.5774191 d | 7035 | 0.29 | 4.943 | 89 | candidate |
| 2.361282 d | 8058 | 0.852 | 4.936 | 23 | candidate |
| 3.825362 d | 8606 | 1.18 | 4.884 | 14 | candidate |
| 2.418912 d | 7656 | 1 | 4.871 | 21 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1722 b subtracted; 64,550 points over 1459.45 d, white noise 307.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.67826 d | 328.7 | 1.65 | 6.782 | 15 | candidate |
| 4.210781 d | 81.94 | 0.805 | 5.37 | 0 |  (0 transits with data) |
| 7.634164 d | 76.93 | 1.6 | 5.357 | 174 | candidate |
| 0.7067581 d | 45.76 | 0.413 | 5.263 | 0 |  (0 transits with data) |
| 1.66234 d | 68.04 | 0.438 | 5.246 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

