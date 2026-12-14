# Kepler-1128

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr004370527 | 14 | 29 min | 51,813 | 2454965 to 2456424 |

## Kepler-1128 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 15 | folded (SNR 17.7) | — | 0.03734 +0.00159 −0.00154 | 89.33 +0.10 −0.10 | 0.838 +0.033 −0.047 | 71.39 +8.42 −6.98 | 4.034 +0.159 −0.150 | 1394 +121 −113 | ok, 15 windows |

Kepler: too shallow to time transit by transit; all 23 transits folded at one period: T0 2455689.87400 ± 0.00318, P 61.6174609 ± 0.000464 d, 1100 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1128 b folded, Kepler](figures/Kepler-1128_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1128 b subtracted; 51,639 points over 1459.45 d, white noise 567.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.319856 d | 192.2 | 1.86 | 6.534 | 126 | candidate |
| 61.13776 d | 301 | 4.81 | 6.335 | 18 | residue |
| 52.41068 d | 315.9 | 4.58 | 6.278 | 18 | candidate |
| 9.259812 d | 305.5 | 0.749 | 6.117 | 0 |  (0 transits with data) |
| 3.954885 d | 176.9 | 0.889 | 5.977 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

