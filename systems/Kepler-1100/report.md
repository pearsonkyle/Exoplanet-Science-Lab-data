# Kepler-1100

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63009789 | 9 | 30 min, 10 min, 2 min | 88,688 | 2458711 to 2460559 |
| Kepler | kplr008165946 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1100 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 36 | not recovered (fold SNR 4.18) | — | — | — | — | — | — | — | not run |
| Kepler | 210 | folded (SNR 23.8) | — | 0.01218 +0.00104 −0.00080 | 86.97 +1.82 −2.12 | 0.693 +0.161 −0.337 | 13.15 +3.66 −3.63 | 2.785 +0.080 −0.074 | 148 +26 −19 | ok, 200 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.18; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 225 transits folded at one period: T0 2455693.26526 ± 0.00245, P 6.4220006 ± 0.0000373 d, 134 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1100 b folded, Kepler](figures/Kepler-1100_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1100 b subtracted; 88,236 points over 1847.82 d, white noise 6407 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.68. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.8103 d | 7565 | 3.69 | 6.948 | 2 | candidate (single event: one transit carries 51% of the SNR²) |
| 83.51389 d | 6280 | 3.11 | 6.761 | 3 | candidate |
| 31.72714 d | 3631 | 3.4 | 6.494 | 6 | candidate |
| 95.24743 d | 6342 | 4.36 | 6.374 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 1.007793 d | 530.4 | 3.37 | 6.174 | 232 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1100 b subtracted; 64,542 points over 1459.45 d, white noise 172.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.40981 d | 105.3 | 2.81 | 5.823 | 20 | candidate |
| 4.999442 d | 34.49 | 1.48 | 4.993 | 260 | candidate |
| 3.675978 d | 37.53 | 0.882 | 4.933 | 0 |  (0 transits with data) |
| 1.031331 d | 21.6 | 0.749 | 4.884 | 0 |  (0 transits with data) |
| 5.388246 d | 40.31 | 1.09 | 4.86 | 51 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

