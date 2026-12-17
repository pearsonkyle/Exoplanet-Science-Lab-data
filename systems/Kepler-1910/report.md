# Kepler-1910

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 360023069 | 2 | 2 min | 36,548 | 2460507 to 2460559 |
| Kepler | kplr005978170 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1910 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 4.58) | — | — | — | — | — | — | — | not run |
| Kepler | 236 | folded (SNR 10.9) | — | 0.01377 +0.00059 −0.00063 | 89.42 +0.42 −0.56 | 0.168 +0.159 −0.119 | 16.57 +1.11 −0.71 | 2.593 +0.123 −0.179 | 190 +17 −17 | ok, 218 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.58; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 255 transits folded at one period: T0 2455692.82911 ± 0.0023, P 5.6887714 ± 0.000031 d, 178 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1910 b folded, Kepler](figures/Kepler-1910_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1910 b subtracted; 36,400 points over 52.6539 d, white noise 44830 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.28689 d | 13030 | 3.19 | 5.124 | 4 | candidate |
| 5.967713 d | 16910 | 0.886 | 5.124 | 9 | unstable |
| 1.639556 d | 16020 | 0.292 | 5.074 | 30 | candidate |
| 7.167135 d | 19300 | 0.867 | 4.945 | 7 | candidate |
| 5.274765 d | 15890 | 0.924 | 4.915 | 9 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1910 b subtracted; 64,586 points over 1459.45 d, white noise 481.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.293102 d | 198.1 | 0.218 | 5.654 | 0 |  (0 transits with data) |
| 13.53718 d | 187.7 | 1.37 | 5.641 | 74 | candidate |
| 2.862505 d | 130 | 0.566 | 5.441 | 0 |  (0 transits with data) |
| 2.688471 d | 117.6 | 0.625 | 5.358 | 0 |  (0 transits with data) |
| 2.829128 d | 140.9 | 0.434 | 5.175 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

