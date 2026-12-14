# Kepler-1174

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123408863 | 3 | 2 min | 48,731 | 2460313 to 2460533 |
| Kepler | kplr006751874 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1174 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.43) | — | — | — | — | — | — | — | not run |
| Kepler | 195 | folded (SNR 18.9) | — | 0.01370 +0.00067 −0.00066 | 87.56 +0.98 −0.80 | 0.665 +0.104 −0.197 | 15.65 +2.81 −2.12 | 2.562 +0.084 −0.066 | 188 +19 −18 | ok, 178 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.43; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 211 transits folded at one period: T0 2455696.04431 ± 0.00213, P 6.8922860 ± 0.0000349 d, 178 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1174 b folded, Kepler](figures/Kepler-1174_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1174 b subtracted; 48,407 points over 220.278 d, white noise 10530 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 4.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.0667 d | 4147 | 7.49 | 7.613 | 2 | alias (single event: one transit carries 69% of the SNR²) |
| 43.83338 d | 4147 | 7.49 | 7.613 | 2 | candidate (single event: one transit carries 69% of the SNR²) |
| 29.22225 d | 4147 | 7.49 | 7.613 | 2 | alias (single event: one transit carries 69% of the SNR²) |
| 17.83909 d | 3099 | 5.3 | 6.597 | 4 | candidate (single event: one transit carries 63% of the SNR²) |
| 6.59133 d | 2187 | 4.31 | 6.255 | 9 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1174 b subtracted; 64,588 points over 1459.45 d, white noise 258.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.858946 d | 69.87 | 0.371 | 5.527 | 0 |  (0 transits with data) |
| 1.901534 d | 52.33 | 0.628 | 5.367 | 0 |  (0 transits with data) |
| 4.205476 d | 58.72 | 1 | 5.144 | 17 | candidate |
| 4.7861 d | 68.9 | 0.785 | 5.025 | 0 |  (0 transits with data) |
| 0.8865207 d | 29.76 | 0.712 | 4.761 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

