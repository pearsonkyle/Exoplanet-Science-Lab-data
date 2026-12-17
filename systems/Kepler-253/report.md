# Kepler-253

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63065911 | 1 | 2 min | 17,230 | 2460507 to 2460533 |
| Kepler | kplr008689373 | 25 | 29 min, 59 s | 638,163 | 2454965 to 2456424 |

## Kepler-253 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 4.85) | — | — | — | — | — | — | — | not run |
| Kepler | 306 | folded (SNR 21.6) | — | 0.01929 +0.00109 −0.00115 | 87.51 +0.58 −0.49 | 0.537 +0.083 −0.109 | 12.34 +0.58 −0.56 | 2.031 +0.101 −0.087 | 372 +43 −43 | ok, 55 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.85; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 334 transits folded at one period: T0 2455692.81358 ± 0.00176, P 3.7840319 ± 0.0000158 d, 329 ppm in the fold.

Kepler fit: 55 of 109 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-253 b folded, Kepler](figures/Kepler-253_b_kepler_fold.svg)

## Kepler-253 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.32) | — | — | — | — | — | — | — | not run |
| Kepler | 111 | folded (SNR 45.4) | — | 0.02873 +0.00043 −0.00042 | 89.69 +0.22 −0.30 | 0.121 +0.112 −0.087 | 22.64 +0.34 −0.42 | 3.538 +0.040 −0.044 | 825 +25 −24 | ok, 110 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.32; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 125 transits folded at one period: T0 2455697.23089 ± 0.00297, P 10.2819501 ± 0.0000726 d, 888 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-253 c folded, Kepler](figures/Kepler-253_c_kepler_fold.svg)

## Kepler-253 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.19) | — | — | — | — | — | — | — | not run |
| Kepler | 60 | 50 | 10.2 | 0.03599 +0.00056 −0.00055 | 89.68 +0.22 −0.22 | 0.192 +0.120 −0.130 | 34.63 +0.73 −1.11 | 4.058 +0.047 −0.041 | 1295 +41 −39 | ok, 50 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.19; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 20 windows (the model integrates over the longer exposure).

**All missions on one line:** 50 times over 3.9 yr; T0 2455686.052133 ± 0.001220, P 18.11986911 ± 5.8e-5 d; χ²ᵣ 1.76, scatter 14.02 min (median error 10.2 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 5622 ± 8900 ms/yr (ΔBIC 3.21).

![O − C of Kepler-253 d](figures/Kepler-253_d_oc.svg)

**Velocities:** no velocities.

![Kepler-253 d folded, Kepler](figures/Kepler-253_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-253 b, Kepler-253 c, Kepler-253 d subtracted; 17,130 points over 26.5848 d, white noise 37520 ppm; periods 0.5 to 13.292 d; the periodogram's noise floor is SNR 3.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.263896 d | 13680 | 0.524 | 5.577 | 18 | alias |
| 4.396648 d | 25600 | 0.485 | 5.288 | 5 | candidate |
| 0.6323492 d | 8544 | 0.607 | 5.234 | 36 | alias |
| 11.84257 d | 23290 | 1.45 | 5.215 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 1.913033 d | 15970 | 0.497 | 5.164 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-253 b, Kepler-253 c, Kepler-253 d subtracted; 636,556 points over 1459.45 d, white noise 529.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.87582 d | 405.2 | 1.38 | 6.461 | 23 | alias (single event: one transit carries 53% of the SNR²) |
| 35.46897 d | 365.3 | 1.34 | 6.25 | 27 | candidate (single event: one transit carries 52% of the SNR²) |
| 8.529982 d | 163.7 | 1.42 | 6.064 | 127 | alias |
| 58.3994 d | 321.4 | 2.49 | 6.054 | 21 | alias |
| 2.605137 d | 129.1 | 0.662 | 5.819 | 157 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

