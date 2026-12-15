# Kepler-1845

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137892408 | 2 | 2 min | 36,845 | 2460313 to 2460367 |
| Kepler | kplr003122913 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1845 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.77) | — | — | — | — | — | — | — | not run |
| Kepler | 118 | folded (SNR 16.9) | — | 0.02716 +0.00174 −0.00196 | 88.50 +0.21 −0.16 | 0.734 +0.046 −0.097 | 27.93 +1.12 −1.19 | 2.274 +0.265 −0.132 | 738 +98 −103 | ok, 53 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.77; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 125 transits folded at one period: T0 2455698.62798 ± 0.00184, P 11.6065966 ± 0.0000506 d, 628 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1845 b folded, Kepler](figures/Kepler-1845_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1845 b subtracted; 36,646 points over 54.5765 d, white noise 72760 ppm; periods 0.5 to 27.288 d; the periodogram's noise floor is SNR 3.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.016613 d | 40690 | 0.236 | 5.887 | 18 | candidate (single event: one transit carries 55% of the SNR²) |
| 3.930474 d | 29300 | 0.627 | 5.867 | 13 | alias |
| 1.253954 d | 24840 | 0.232 | 5.395 | 41 | candidate |
| 5.660097 d | 11710 | 4.3 | 5.205 | 10 | candidate (single event: one transit carries 56% of the SNR²) |
| 3.762181 d | 22020 | 0.786 | 5.195 | 14 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1845 b subtracted; 64,599 points over 1459.45 d, white noise 751.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.098544 d | 357.7 | 0.589 | 6.262 | 0 |  (0 transits with data) |
| 0.7739563 d | 176.1 | 0.219 | 5.883 | 0 |  (0 transits with data) |
| 1.695716 d | 192.7 | 0.361 | 5.685 | 0 |  (0 transits with data) |
| 2.273361 d | 236.3 | 0.306 | 5.429 | 0 |  (0 transits with data) |
| 2.757056 d | 210.3 | 0.467 | 5.385 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

