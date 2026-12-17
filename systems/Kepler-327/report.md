# Kepler-327

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63366281 | 8 | 10 min, 2 min | 88,355 | 2459391 to 2460559 |
| Kepler | kplr008167996 | 27 | 29 min, 59 s | 680,354 | 2454965 to 2456424 |

## Kepler-327 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 78 | not recovered (fold SNR 2.28) | — | — | — | — | — | — | — | not run |
| Kepler | 491 | folded (SNR 38.8) | — | 0.02111 +0.00068 −0.00065 | 88.73 +0.85 −0.83 | 0.243 +0.155 −0.161 | 11.04 +0.36 −0.36 | 1.743 +0.050 −0.071 | 446 +29 −27 | ok, 88 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.28; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 523 transits folded at one period: T0 2455694.78241 ± 0.00137, P 2.5495663 ± 0.00000832 d, 442 ppm in the fold.

Kepler fit: 88 of 175 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-327 b folded, Kepler](figures/Kepler-327_b_kepler_fold.svg)

## Kepler-327 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 42 | not recovered (fold SNR 3.83) | — | — | — | — | — | — | — | not run |
| Kepler | 234 | folded (SNR 25.6) | — | 0.01867 +0.00060 −0.00056 | 88.94 +0.58 −0.40 | 0.331 +0.111 −0.174 | 17.98 +0.68 −0.73 | 2.128 +0.060 −0.051 | 349 +23 −21 | ok, 127 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.83; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 258 transits folded at one period: T0 2455695.43284 ± 0.00185, P 5.2122991 ± 0.0000229 d, 363 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-327 c folded, Kepler](figures/Kepler-327_c_kepler_fold.svg)

## Kepler-327 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 2.15) | — | — | — | — | — | — | — | not run |
| Kepler | 88 | folded (SNR 34) | — | 0.03655 +0.00182 −0.00152 | 88.47 +0.08 −0.07 | 0.916 +0.012 −0.011 | 34.39 +1.44 −1.33 | 1.502 +0.053 −0.049 | 1336 +136 −109 | ok, 30 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.15; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 99 transits folded at one period: T0 2455691.58421 ± 0.00116, P 13.9694840 ± 0.0000385 d, 981 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-327 d folded, Kepler](figures/Kepler-327_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-327 b, Kepler-327 c, Kepler-327 d subtracted; 87,943 points over 1168.56 d, white noise 10950 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.0072 d | 13180 | 2.61 | 7.036 | 2 | alias (single event: one transit carries 66% of the SNR²) |
| 82.1632 d | 14020 | 2.22 | 6.845 | 2 | alias (single event: one transit carries 72% of the SNR²) |
| 68.13017 d | 14150 | 2.03 | 6.532 | 2 | alias (single event: one transit carries 74% of the SNR²) |
| 83.14531 d | 15350 | 0.953 | 6.238 | 3 | candidate (single event: one transit carries 54% of the SNR²) |
| 7.307695 d | 6051 | 0.428 | 5.417 | 24 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-327 b, Kepler-327 c, Kepler-327 d subtracted; 678,332 points over 1459.46 d, white noise 406.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.73719 d | 646.5 | 0.645 | 7.681 | 7 | threshold (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 21, 10.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ) |
| 96.90073 d | 289.3 | 3.54 | 7 | 15 | candidate (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 15, 10.3σ; another planet's transit or a gap's edge?)) |
| 48.44624 d | 218.6 | 3.06 | 6.853 | 29 | candidate (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 30, 10.1σ; another planet's transit or a gap's edge?)) |
| 2.340911 d | 101.9 | 0.545 | 5.772 | 190 | candidate |
| 0.8638728 d | 81.86 | 0.294 | 5.534 | 508 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

