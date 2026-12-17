# Kepler-609

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63126989 | 2 | 2 min | 35,590 | 2460507 to 2460559 |
| Kepler | kplr008625925 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-609 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.37) | — | — | — | — | — | — | — | not run |
| Kepler | 202 | folded (SNR 66.6) | — | 0.02607 +0.00054 −0.00054 | 87.33 +0.35 −0.32 | 0.637 +0.043 −0.055 | 13.67 +0.72 −0.67 | 2.935 +0.038 −0.037 | 680 +28 −28 | ok, 194 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.37; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 222 transits folded at one period: T0 2455693.43674 ± 0.00244, P 6.5212221 ± 0.0000377 d, 675 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-609 b folded, Kepler](figures/Kepler-609_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-609 b subtracted; 35,412 points over 52.6538 d, white noise 20330 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.85. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.431424 d | 3735 | 1.05 | 5.143 | 35 | candidate |
| 0.6026597 d | 4880 | 0.262 | 5.1 | 81 | candidate |
| 1.513977 d | 5368 | 0.441 | 4.708 | 34 | candidate |
| 5.0176 d | 5906 | 1.21 | 4.686 | 10 | candidate |
| 2.664429 d | 5232 | 0.858 | 4.657 | 18 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-609 b subtracted; 64,583 points over 1459.45 d, white noise 295.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.699846 d | 59.51 | 0.556 | 5.188 | 0 |  (0 transits with data) |
| 3.160781 d | 63.48 | 0.895 | 5.144 | 0 |  (0 transits with data) |
| 6.100074 d | 85.2 | 0.919 | 5.061 | 0 |  (0 transits with data) |
| 1.963342 d | 56.61 | 0.631 | 4.902 | 0 |  (0 transits with data) |
| 3.020219 d | 61.1 | 0.791 | 4.745 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

