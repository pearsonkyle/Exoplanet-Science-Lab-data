# Kepler-899

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr005470739 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-899 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 68 | folded (SNR 24.9) | — | 0.02295 +0.00060 −0.00053 | 89.58 +0.30 −0.36 | 0.215 +0.163 −0.150 | 28.73 +0.91 −1.40 | 5.069 +0.114 −0.085 | 527 +28 −24 | ok, 68 windows |

Kepler: too shallow to time transit by transit; all 76 transits folded at one period: T0 2455701.54585 ± 0.0044, P 19.1789618 ± 0.0002 d, 521 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-899 b folded, Kepler](figures/Kepler-899_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-899 b subtracted; 64,592 points over 1459.45 d, white noise 485.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.09431 d | 355.2 | 2.31 | 6.007 | 19 | candidate |
| 13.55304 d | 268.1 | 0.706 | 5.723 | 0 |  (0 transits with data) |
| 2.672337 d | 159.8 | 0.35 | 5.495 | 0 |  (0 transits with data) |
| 10.31661 d | 100.6 | 3.44 | 5.433 | 127 | candidate |
| 0.9912724 d | 99.69 | 0.323 | 5.393 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

