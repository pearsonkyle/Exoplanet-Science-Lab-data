# Kepler-1702

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164830907 | 2 | 2 min | 34,778 | 2460507 to 2460559 |
| Kepler | kplr008480582 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1702 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.8) | — | — | — | — | — | — | — | not run |
| Kepler | 73 | folded (SNR 10.6) | — | 0.01872 +0.00103 −0.00111 | 89.19 +0.23 −0.18 | 0.566 +0.092 −0.151 | 39.88 +2.35 −2.28 | 3.006 +0.222 −0.185 | 351 +39 −40 | ok, 71 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.8; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 78 transits folded at one period: T0 2455685.21710 ± 0.00282, P 18.5014046 ± 0.000124 d, 305 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1702 b folded, Kepler](figures/Kepler-1702_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1702 b subtracted; 34,611 points over 52.6507 d, white noise 67380 ppm; periods 0.5 to 26.325 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.17696 d | 68810 | 0.445 | 6.287 | 3 | candidate (single event: one transit carries 67% of the SNR²) |
| 15.62109 d | 59880 | 0.561 | 6.138 | 3 | candidate (single event: one transit carries 74% of the SNR²) |
| 13.36045 d | 35010 | 0.974 | 5.726 | 4 | candidate |
| 4.705544 d | 22870 | 0.688 | 5.292 | 11 | candidate (single event: one transit carries 56% of the SNR²) |
| 11.51437 d | 29510 | 0.854 | 5.187 | 5 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1702 b subtracted; 64,561 points over 1459.45 d, white noise 516.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.815457 d | 130.1 | 0.424 | 5.563 | 0 |  (0 transits with data) |
| 5.830306 d | 196.6 | 0.577 | 5.506 | 0 |  (0 transits with data) |
| 6.683971 d | 189.2 | 0.712 | 5.421 | 0 |  (0 transits with data) |
| 4.485489 d | 174.8 | 0.529 | 5.375 | 0 |  (0 transits with data) |
| 10.23843 d | 183.2 | 1.09 | 5.174 | 34 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

