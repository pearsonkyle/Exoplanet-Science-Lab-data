# Kepler-1767

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr010015937 | 16 | 29 min | 63,169 | 2455003 to 2456424 |

## Kepler-1767 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 21 | folded (SNR 17.1) | — | 0.02780 +0.00112 −0.00111 | 89.60 +0.06 −0.05 | 0.624 +0.054 −0.071 | 88.92 +4.02 −3.74 | 4.196 +0.142 −0.161 | 773 +63 −60 | ok, 21 windows |

Kepler: too shallow to time transit by transit; all 23 transits folded at one period: T0 2455716.99146 ± 0.00364, P 59.6594081 ± 0.000529 d, 727 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1767 b folded, Kepler](figures/Kepler-1767_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1767 b subtracted; 62,968 points over 1421.2 d, white noise 507.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.18432 d | 229.2 | 1.15 | 5.574 | 26 | candidate |
| 12.26459 d | 214.3 | 0.987 | 5.517 | 1 |  (1 transit with data) |
| 1.780806 d | 147.3 | 0.308 | 5.51 | 0 |  (0 transits with data) |
| 0.7354137 d | 90.38 | 0.304 | 5.281 | 0 |  (0 transits with data) |
| 6.831787 d | 173.9 | 0.745 | 5.209 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

