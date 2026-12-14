# Kepler-1184

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159725400 | 1 | 2 min | 18,136 | 2460533 to 2460559 |
| Kepler | kplr010010440 | 17 | 29 min | 64,814 | 2454965 to 2456424 |

## Kepler-1184 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.44) | — | — | — | — | — | — | — | not run |
| Kepler | 25 | folded (SNR 17.1) | — | 0.01893 +0.00081 −0.00072 | 89.60 +0.28 −0.28 | 0.409 +0.195 −0.271 | 57.80 +4.80 −6.99 | 6.588 +0.182 −0.153 | 358 +31 −27 | ok, 25 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.44; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 27 transits folded at one period: T0 2455677.21857 ± 0.00578, P 53.5990312 ± 0.000736 d, 339 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1184 b folded, Kepler](figures/Kepler-1184_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1184 b subtracted; 18,060 points over 25.8107 d, white noise 28950 ppm; periods 0.5 to 12.905 d; the periodogram's noise floor is SNR 2.85. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.342574 d | 10580 | 1.12 | 4.825 | 7 | candidate |
| 2.236789 d | 11230 | 0.578 | 4.748 | 11 | candidate |
| 0.5380109 d | 5580 | 0.507 | 4.519 | 46 | candidate |
| 8.366574 d | 14180 | 0.895 | 4.502 | 4 | candidate |
| 1.053534 d | 5632 | 0.979 | 4.483 | 23 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1184 b subtracted; 64,618 points over 1459.45 d, white noise 322.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.064647 d | 157.9 | 0.344 | 6.547 | 0 |  (0 transits with data) |
| 2.032327 d | 98.47 | 0.397 | 6.216 | 0 |  (0 transits with data) |
| 50.8368 d | 190.4 | 2.56 | 5.923 | 25 | unstable |
| 18.92193 d | 107.3 | 2.58 | 5.738 | 72 | candidate |
| 26.13421 d | 153 | 1.67 | 5.644 | 52 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

