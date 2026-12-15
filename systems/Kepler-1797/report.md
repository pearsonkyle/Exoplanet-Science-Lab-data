# Kepler-1797

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009405595 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1797 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 60 | folded (SNR 21.4) | — | 0.02046 +0.00066 −0.00067 | 89.30 +0.34 −0.28 | 0.434 +0.128 −0.194 | 35.48 +2.49 −2.57 | 4.641 +0.108 −0.123 | 419 +28 −27 | ok, 60 windows |

Kepler: too shallow to time transit by transit; all 62 transits folded at one period: T0 2455701.15887 ± 0.00393, P 23.3595055 ± 0.000218 d, 417 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1797 b folded, Kepler](figures/Kepler-1797_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1797 b subtracted; 64,604 points over 1459.45 d, white noise 405.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.1033 d | 302.6 | 2.6 | 6.137 | 17 | alias |
| 5.629926 d | 135.9 | 0.866 | 6.066 | 0 |  (0 transits with data) |
| 18.37378 d | 199.5 | 1.28 | 5.94 | 45 | candidate |
| 11.59684 d | 176.1 | 1.01 | 5.888 | 8 | alias |
| 16.89752 d | 172.9 | 1.36 | 5.686 | 62 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

