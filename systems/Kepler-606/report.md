# Kepler-606

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63286249 | 2 | 2 min | 36,317 | 2460507 to 2460559 |
| Kepler | kplr008367113 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-606 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.22) | — | — | — | — | — | — | — | not run |
| Kepler | 56 | folded (SNR 36.4) | — | 0.02510 +0.00064 −0.00060 | 88.56 +0.16 −0.16 | 0.748 +0.037 −0.043 | 29.76 +1.77 −1.64 | 4.383 +0.091 −0.106 | 630 +33 −30 | ok, 54 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.22; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 60 transits folded at one period: T0 2455697.24812 ± 0.00341, P 24.3158718 ± 0.000197 d, 553 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-606 b folded, Kepler](figures/Kepler-606_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-606 b subtracted; 36,152 points over 52.6538 d, white noise 32290 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.952727 d | 6974 | 1.04 | 5.062 | 26 | candidate |
| 0.5838262 d | 4239 | 0.776 | 4.851 | 86 | candidate |
| 2.706924 d | 6312 | 1.61 | 4.802 | 18 | candidate |
| 10.86313 d | 14790 | 1.45 | 4.771 | 5 | candidate |
| 10.41282 d | 10480 | 2.53 | 4.769 | 5 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-606 b subtracted; 64,586 points over 1459.45 d, white noise 276.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.41629 d | 130.1 | 1.44 | 5.588 | 56 | candidate |
| 5.170938 d | 80.65 | 0.759 | 5.166 | 0 |  (0 transits with data) |
| 4.785234 d | 61.99 | 1.15 | 4.986 | 91 | candidate |
| 9.570432 d | 80.47 | 1.23 | 4.792 | 70 | candidate |
| 3.127768 d | 55.74 | 0.848 | 4.772 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

