# Kepler-1057

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr006226290 | 16 | 29 min | 63,173 | 2455003 to 2456424 |

## Kepler-1057 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 98 | folded (SNR 28.4) | — | 0.02620 +0.00148 −0.00092 | 88.91 +0.69 −0.91 | 0.436 +0.233 −0.262 | 23.00 +2.16 −3.71 | 4.342 +0.080 −0.087 | 686 +80 −47 | ok, 97 windows |

Kepler: too shallow to time transit by transit; all 101 transits folded at one period: T0 2455717.01991 ± 0.00379, P 14.0883013 ± 0.00013 d, 652 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1057 b folded, Kepler](figures/Kepler-1057_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1057 b subtracted; 62,951 points over 1421.19 d, white noise 543.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 46.31226 d | 244.7 | 4.53 | 5.941 | 29 | candidate (inconsistent depths: χ²/dof 3.2) |
| 27.26388 d | 129 | 7.84 | 5.83 | 49 | candidate |
| 6.366845 d | 210.2 | 0.844 | 5.799 | 0 |  (0 transits with data) |
| 4.027874 d | 155.1 | 0.845 | 5.49 | 0 |  (0 transits with data) |
| 15.44043 d | 105.1 | 6.48 | 5.365 | 80 | alias (inconsistent depths: χ²/dof 2.4) |

![Periodogram, Kepler](figures/residual_kepler.svg)

