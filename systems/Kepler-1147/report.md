# Kepler-1147

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137757057 | 2 | 2 min | 36,350 | 2460507 to 2460559 |
| Kepler | kplr006287313 | 17 | 29 min | 64,798 | 2454965 to 2456424 |

## Kepler-1147 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.77) | — | — | — | — | — | — | — | not run |
| Kepler | 127 | folded (SNR 16.7) | — | 0.01582 +0.00063 −0.00059 | 88.92 +0.73 −0.98 | 0.324 +0.227 −0.211 | 17.12 +1.12 −1.92 | 4.542 +0.133 −0.137 | 250 +20 −18 | ok, 126 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.77; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 137 transits folded at one period: T0 2455693.51742 ± 0.00354, P 10.6277154 ± 0.0000894 d, 249 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1147 b folded, Kepler](figures/Kepler-1147_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1147 b subtracted; 36,185 points over 52.6537 d, white noise 38480 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.74778 d | 12980 | 0.456 | 5.627 | 27 | candidate |
| 1.310949 d | 9449 | 0.509 | 5.06 | 37 | candidate |
| 8.772302 d | 10170 | 2.77 | 5.001 | 6 | candidate |
| 6.551649 d | 9216 | 2.22 | 4.799 | 8 | candidate |
| 5.385167 d | 15690 | 0.67 | 4.747 | 9 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1147 b subtracted; 64,601 points over 1459.45 d, white noise 431.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.685784 d | 140.5 | 0.453 | 6.215 | 0 |  (0 transits with data) |
| 5.052036 d | 79.95 | 1.85 | 5.194 | 259 | alias |
| 0.7599699 d | 50.61 | 0.641 | 5.032 | 0 |  (0 transits with data) |
| 2.498603 d | 76.49 | 0.912 | 4.987 | 0 |  (0 transits with data) |
| 6.576927 d | 116.1 | 1.02 | 4.966 | 16 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

