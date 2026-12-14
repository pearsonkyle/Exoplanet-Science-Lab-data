# Kepler-1105

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123231917 | 3 | 2 min | 48,270 | 2460313 to 2460533 |
| Kepler | kplr006921944 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1105 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 5.34) | — | — | — | — | — | — | — | not run |
| Kepler | 307 | folded (SNR 31.9) | — | 0.02483 +0.00152 −0.00162 | 87.47 +0.55 −0.33 | 0.659 +0.077 −0.143 | 14.90 +0.38 −0.37 | 1.774 +0.235 −0.148 | 616 +78 −78 | ok, 69 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.34; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 328 transits folded at one period: T0 2455694.74132 ± 0.00162, P 4.4215626 ± 0.000017 d, 560 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1105 b folded, Kepler](figures/Kepler-1105_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1105 b subtracted; 47,962 points over 220.278 d, white noise 15710 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 4.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.75284 d | 12350 | 1.33 | 6.397 | 2 | candidate (single event: one transit carries 70% of the SNR²) |
| 2.02254 d | 6243 | 0.306 | 6.143 | 34 | candidate |
| 4.75344 d | 5415 | 0.746 | 5.714 | 16 | alias |
| 0.5055138 d | 2638 | 0.37 | 5.571 | 130 | candidate |
| 8.685239 d | 7268 | 1.03 | 5.557 | 6 | candidate (single event: one transit carries 54% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1105 b subtracted; 64,601 points over 1459.45 d, white noise 536 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.2392 d | 139 | 3.23 | 6.138 | 101 | candidate |
| 8.669536 d | 164.5 | 1.54 | 6.111 | 153 | candidate |
| 1.719834 d | 145.5 | 0.388 | 6.01 | 0 |  (0 transits with data) |
| 5.289573 d | 164 | 0.874 | 5.809 | 0 |  (0 transits with data) |
| 4.184131 d | 151.7 | 0.744 | 5.633 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

