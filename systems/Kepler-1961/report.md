# Kepler-1961

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120821730 | 2 | 2 min | 33,333 | 2460480 to 2460533 |
| Kepler | kplr004545570 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1961 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.8) | — | — | — | — | — | — | — | not run |
| Kepler | 242 | folded (SNR 9.02) | — | 0.01289 +0.00068 −0.00070 | 88.90 +0.71 −0.78 | 0.266 +0.180 −0.173 | 13.84 +0.73 −0.71 | 2.980 +0.180 −0.167 | 166 +18 −18 | ok, 237 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.8; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 259 transits folded at one period: T0 2455693.24742 ± 0.00337, P 5.6046879 ± 0.0000449 d, 151 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1961 b folded, Kepler](figures/Kepler-1961_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1961 b subtracted; 33,128 points over 53.2488 d, white noise 42480 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.54827 d | 33220 | 1.84 | 5.971 | 2 | alias (single event: one transit carries 55% of the SNR²) |
| 26.10274 d | 18850 | 4.38 | 5.725 | 2 | candidate (single event: one transit carries 60% of the SNR²) |
| 7.771571 d | 17620 | 2.3 | 5.657 | 5 | alias (single event: one transit carries 56% of the SNR²) |
| 3.248904 d | 17630 | 0.646 | 5.539 | 15 | candidate |
| 1.487645 d | 5702 | 2.65 | 5.404 | 32 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1961 b subtracted; 64,571 points over 1459.45 d, white noise 559.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.540057 d | 127.2 | 3.02 | 6.225 | 158 | candidate |
| 1.509145 d | 192.7 | 0.208 | 5.958 | 0 |  (0 transits with data) |
| 11.50429 d | 200.9 | 1.31 | 5.583 | 73 | alias |
| 1.841834 d | 101.5 | 0.712 | 5.199 | 0 |  (0 transits with data) |
| 4.179557 d | 137.8 | 0.83 | 5.018 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

