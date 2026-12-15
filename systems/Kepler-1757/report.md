# Kepler-1757

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273378480 | 2 | 2 min | 31,957 | 2460507 to 2460559 |
| Kepler | kplr010028140 | 14 | 29 min | 51,732 | 2454965 to 2456424 |

## Kepler-1757 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.44) | — | — | — | — | — | — | — | not run |
| Kepler | 55 | folded (SNR 21.5) | — | 0.02789 +0.00099 −0.00094 | 88.78 +0.11 −0.11 | 0.784 +0.030 −0.036 | 37.01 +1.90 −1.91 | 2.703 +0.098 −0.087 | 778 +56 −51 | ok, 50 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.44; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 62 transits folded at one period: T0 2455700.58444 ± 0.00218, P 19.6564702 ± 0.000101 d, 649 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1757 b folded, Kepler](figures/Kepler-1757_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1757 b subtracted; 31,778 points over 52.6542 d, white noise 35980 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.01. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7085467 d | 11940 | 0.186 | 5.495 | 59 | candidate |
| 18.57645 d | 22120 | 0.953 | 5.225 | 3 | unstable (single event: one transit carries 59% of the SNR²) |
| 11.11592 d | 21570 | 0.731 | 5.117 | 4 | candidate (single event: one transit carries 61% of the SNR²) |
| 11.82447 d | 29050 | 0.785 | 5.065 | 2 | candidate (single event: one transit carries 72% of the SNR²) |
| 0.5490338 d | 6504 | 0.378 | 5.019 | 81 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1757 b subtracted; 51,554 points over 1459.45 d, white noise 436.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.96478 d | 271.2 | 1 | 5.229 | 3 | candidate |
| 20.13411 d | 180.8 | 1.91 | 5.13 | 51 | residue |
| 13.23618 d | 176.1 | 1.23 | 5.075 | 42 | candidate |
| 25.31549 d | 254.1 | 1.14 | 5.075 | 16 | candidate |
| 13.63899 d | 195.6 | 1.01 | 5.047 | 6 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

