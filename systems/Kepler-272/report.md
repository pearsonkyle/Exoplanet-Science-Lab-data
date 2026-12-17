# Kepler-272

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 268704766 | 5 | 2 min | 86,329 | 2460313 to 2460584 |
| Kepler | kplr010426656 | 16 | 29 min, 59 s | 155,152 | 2454965 to 2456424 |

## Kepler-272 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 42 | not recovered (fold SNR 3.34) | — | — | — | — | — | — | — | not run |
| Kepler | 359 | folded (SNR 21.6) | — | 0.01423 +0.00042 −0.00038 | 85.07 +0.68 −0.61 | 0.587 +0.048 −0.062 | 6.81 +0.30 −0.26 | 2.773 +0.055 −0.060 | 203 +12 −11 | ok, 340 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.34; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 389 transits folded at one period: T0 2455695.37316 ± 0.00236, P 2.9713701 ± 0.0000166 d, 184 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-272 b folded, Kepler](figures/Kepler-272_b_kepler_fold.svg)

## Kepler-272 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 3.32) | — | — | — | — | — | — | — | not run |
| Kepler | 181 | folded (SNR 27.9) | — | 0.01770 +0.00040 −0.00045 | 87.43 +0.57 −0.47 | 0.492 +0.068 −0.090 | 11.00 +0.49 −0.45 | 3.752 +0.089 −0.079 | 313 +14 −16 | ok, 178 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.32; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 193 transits folded at one period: T0 2455695.80442 ± 0.00321, P 6.0572999 ± 0.0000461 d, 291 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-272 c folded, Kepler](figures/Kepler-272_c_kepler_fold.svg)

## Kepler-272 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.38) | — | — | — | — | — | — | — | not run |
| Kepler | 95 | folded (SNR 21) | — | 0.02112 +0.00064 −0.00066 | 87.05 +0.18 −0.17 | 0.835 +0.017 −0.018 | 16.25 +0.70 −0.62 | 3.021 +0.062 −0.057 | 446 +27 −27 | ok, 93 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.38; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 108 transits folded at one period: T0 2455691.84537 ± 0.00253, P 10.9372623 ± 0.0000657 d, 340 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-272 d folded, Kepler](figures/Kepler-272_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-272 b, Kepler-272 c, Kepler-272 d subtracted; 85,883 points over 271.472 d, white noise 18180 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 4.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.56154 d | 9008 | 6.3 | 9.296 | 2 | candidate (single event: one transit carries 57% of the SNR²) |
| 73.88849 d | 12100 | 4.87 | 8.93 | 2 | alias (single event: one transit carries 55% of the SNR²) |
| 53.71416 d | 6260 | 6.8 | 7.933 | 3 | alias (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 0, -3.9σ; another planet's transit or a gap's edge?)) |
| 74.32987 d | 11600 | 3.19 | 7.408 | 2 | candidate (single event: one transit carries 74% of the SNR²) |
| 28.93743 d | 6013 | 3.56 | 6.505 | 4 | candidate (single event: one transit carries 61% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-272 b, Kepler-272 c, Kepler-272 d subtracted; 154,662 points over 1459.45 d, white noise 346.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.81417 d | 122.4 | 1.21 | 5.949 | 66 | alias |
| 4.639695 d | 76.56 | 1.58 | 5.507 | 222 | unstable |
| 16.86946 d | 170.2 | 1.09 | 5.201 | 16 | candidate |
| 89.52161 d | 261.6 | 1.95 | 4.689 | 12 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 11, 7.2σ; another planet's transit or a gap's edge?)) |
| 50.02216 d | 183 | 1.87 | 4.437 | 22 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

