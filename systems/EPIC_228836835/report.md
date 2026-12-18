# EPIC 228836835

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 51641442 | 2 | 2 min | 26,174 | 2459554 to 2460799 |
| K2 | ktwo228836835 | 1 | 29 min | 2,450 | 2457583 to 2457652 |

## EPIC 228836835 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 49 | not recovered (fold SNR 3.16) | — | — | — | — | — | — | — | not run |
| K2 | 23 | folded (SNR 9.27) | — | 0.03673 +0.01587 −0.00638 | 82.58 +3.77 −1.78 | 0.760 +0.178 −0.388 | 5.86 +0.28 −0.26 | 0.681 +0.221 −0.219 | 1349 +1418 −428 | ok, 19 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.16; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 94 transits folded at one period: T0 2457617.47874 ± 0.000735, P 0.7279868 ± 0.0000269 d, 1050 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (13 velocities: Gaia RVS, 13): the sets are too coarse for this planet: K < 146400 m/s, mass < 684.7 M Jup (95%), e held.

![EPIC 228836835 b folded, K2](figures/EPIC_228836835_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** EPIC 228836835 b subtracted; 26,039 points over 1245.1 d, white noise 16750 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.54. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.651706 d | 10380 | 0.317 | 5.869 | 13 | candidate |
| 10.14608 d | 15020 | 0.561 | 5.781 | 4 | candidate |
| 1.223857 d | 5992 | 0.388 | 5.609 | 29 | candidate |
| 2.250486 d | 9022 | 0.308 | 5.604 | 16 | candidate |
| 0.5737085 d | 6546 | 0.14 | 5.504 | 65 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** EPIC 228836835 b subtracted; 2,395 points over 69.0185 d, white noise 589.1 ppm; periods 0.5 to 33.602 d; the periodogram's noise floor is SNR 4.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.35765 d | 2443 | 6.34 | 10.28 | 2 | residue (single event: one transit carries 73% of the SNR²) |
| 11.71722 d | 4034 | 0.581 | 8.913 | 0 |  (0 transits with data) |
| 1.964222 d | 3165 | 0.143 | 7.941 | 0 |  (0 transits with data) |
| 1.717207 d | 1411 | 0.727 | 7.633 | 0 |  (0 transits with data) |
| 2.789605 d | 1581 | 0.645 | 7.392 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

