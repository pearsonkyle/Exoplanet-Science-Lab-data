# Kepler-191

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009020160 | 17 | 29 min | 64,798 | 2454965 to 2456424 |

## Kepler-191 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 133 | folded (SNR 19.4) | — | 0.01550 +0.00120 −0.00075 | 88.65 +0.95 −1.20 | 0.511 +0.236 −0.339 | 21.77 +2.83 −5.00 | 3.092 +0.097 −0.091 | 240 +39 −23 | ok, 129 windows |

Kepler: too shallow to time transit by transit; all 146 transits folded at one period: T0 2455690.17728 ± 0.00266, P 9.9397137 ± 0.0000627 d, 214 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-191 b folded, Kepler](figures/Kepler-191_b_kepler_fold.svg)

## Kepler-191 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 71 | folded (SNR 32.6) | — | 0.02847 +0.00116 −0.00112 | 87.09 +0.40 −0.23 | 0.931 +0.010 −0.024 | 18.36 +2.32 −1.21 | 3.227 +0.088 −0.102 | 810 +67 −63 | ok, 70 windows |

Kepler: too shallow to time transit by transit; all 82 transits folded at one period: T0 2455691.52949 ± 0.00251, P 17.7386233 ± 0.000106 d, 512 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-191 c folded, Kepler](figures/Kepler-191_c_kepler_fold.svg)

## Kepler-191 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 226 | folded (SNR 68.9) | — | 0.02976 +0.00070 −0.00091 | 84.39 +0.79 −0.52 | 0.870 +0.020 −0.039 | 8.91 +1.00 −0.58 | 2.818 +0.048 −0.053 | 886 +42 −53 | ok, 212 windows |

Kepler: too shallow to time transit by transit; all 243 transits folded at one period: T0 2455693.09565 ± 0.00229, P 5.9450625 ± 0.0000323 d, 635 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-191 d folded, Kepler](figures/Kepler-191_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-191 b, Kepler-191 c, Kepler-191 d subtracted; 64,548 points over 1459.45 d, white noise 266.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.54. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.6321 d | 112.4 | 6.43 | 7.557 | 34 | threshold (inconsistent depths: χ²/dof 4.4) |
| 4.099867 d | 77.22 | 0.952 | 6.043 | 0 |  (0 transits with data) |
| 0.8025834 d | 32.69 | 1.02 | 5.981 | 128 | candidate |
| 0.7064285 d | 35.65 | 0.738 | 5.911 | 0 |  (0 transits with data) |
| 1.412855 d | 38.09 | 1.13 | 5.515 | 271 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

