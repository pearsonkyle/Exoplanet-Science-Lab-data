# Kepler-1386

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123201193 | 3 | 2 min | 47,809 | 2460313 to 2460533 |
| Kepler | kplr007090524 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1386 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 2.07) | — | — | — | — | — | — | — | not run |
| Kepler | 205 | folded (SNR 11.8) | — | 0.01060 +0.00044 −0.00042 | 89.44 +0.40 −0.55 | 0.137 +0.132 −0.096 | 13.91 +0.54 −0.52 | 3.674 +0.162 −0.136 | 112 +10 −9 | ok, 202 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.07; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 216 transits folded at one period: T0 2455693.18642 ± 0.00327, P 6.7396734 ± 0.0000576 d, 108 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1386 b folded, Kepler](figures/Kepler-1386_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1386 b subtracted; 47,518 points over 220.278 d, white noise 11760 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 4.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.72927 d | 2877 | 0.27 | 5.62 | 91 | candidate |
| 6.14651 d | 3653 | 1.21 | 5.209 | 11 | candidate |
| 2.551443 d | 2949 | 0.815 | 5.157 | 24 | candidate |
| 4.763088 d | 2283 | 2.08 | 5.103 | 16 | candidate |
| 0.8944863 d | 1508 | 0.959 | 5.004 | 75 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1386 b subtracted; 64,593 points over 1459.45 d, white noise 325.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.572159 d | 95.73 | 1.32 | 5.744 | 113 | candidate |
| 3.786053 d | 71.85 | 1.05 | 5.501 | 44 | candidate |
| 2.945421 d | 78.6 | 0.667 | 5.441 | 0 |  (0 transits with data) |
| 2.77062 d | 69.78 | 0.774 | 5.38 | 0 |  (0 transits with data) |
| 6.380947 d | 67.29 | 1.88 | 5.354 | 208 | unstable |

![Periodogram, Kepler](figures/residual_kepler.svg)

