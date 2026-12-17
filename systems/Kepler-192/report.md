# Kepler-192

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158626833 | 4 | 2 min | 63,712 | 2460313 to 2460559 |
| Kepler | kplr009146018 | 23 | 29 min, 59 s | 536,736 | 2454965 to 2456424 |

## Kepler-192 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.1) | — | — | — | — | — | — | — | not run |
| Kepler | 116 | 109 | 7.95 | 0.02468 +0.00031 −0.00028 | 89.32 +0.44 −0.39 | 0.238 +0.121 −0.151 | 19.89 +0.47 −0.73 | 3.800 +0.029 −0.024 | 609 +15 −14 | ok, 109 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.1; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 109 times over 3.9 yr; T0 2455703.557579 ± 0.000580, P 9.92671109 ± 1.5e-5 d; χ²ᵣ 1.503, scatter 10.51 min (median error 7.95 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -2334 ± 2320 ms/yr (ΔBIC 3.167).

![O − C of Kepler-192 b](figures/Kepler-192_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-192 b folded, Kepler](figures/Kepler-192_b_kepler_fold.svg)

## Kepler-192 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.48) | — | — | — | — | — | — | — | not run |
| Kepler | 54 | 49 | 10.7 | 0.02188 +0.00041 −0.00032 | 89.61 +0.25 −0.25 | 0.224 +0.132 −0.143 | 33.06 +0.77 −1.20 | 4.877 +0.051 −0.046 | 479 +18 −14 | ok, 49 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.48; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 14 windows (the model integrates over the longer exposure).

**All missions on one line:** 49 times over 3.9 yr; T0 2455746.197120 ± 0.001210, P 21.22349319 ± 6.5e-5 d; χ²ᵣ 1.509, scatter 15.96 min (median error 10.7 min). No flag.

No period stands out in the O − C.

Period change (not significant): 4755 ± 10800 ms/yr (ΔBIC 3.599).

![O − C of Kepler-192 c](figures/Kepler-192_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-192 c folded, Kepler](figures/Kepler-192_c_kepler_fold.svg)

## Kepler-192 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 2.92) | — | — | — | — | — | — | — | not run |
| Kepler | 180 | folded (SNR 14.9) | — | 0.00956 +0.00038 −0.00035 | 89.12 +0.60 −0.58 | 0.228 +0.142 −0.155 | 14.84 +0.42 −0.44 | 3.262 +0.085 −0.111 | 91 +7 −7 | ok, 180 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.92; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 196 transits folded at one period: T0 2455694.17571 ± 0.00261, P 6.4702777 ± 0.00004 d, 96.5 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-192 d folded, Kepler](figures/Kepler-192_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-192 b, Kepler-192 c, Kepler-192 d subtracted; 63,336 points over 246.344 d, white noise 10250 ppm; periods 0.5 to 51.353 d; the periodogram's noise floor is SNR 4.44. Listed: 35.85324 d (6025 ppm, SNR 8.654, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.85324 d | 6025 | 4.33 | 8.654 | 2 | candidate (single event: one transit carries 76% of the SNR²) |
| 17.92495 d | 3680 | 3.44 | 7.491 | 5 | alias (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 9, 4.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.8σ (6589 and 1805 ppm): an eclipsing binary at 35.8499 d?) |
| 23.90298 d | 5788 | 1.24 | 6.898 | 5 | candidate (single event: one transit carries 50% of the SNR²) |
| 1.413577 d | 1091 | 2.22 | 6.36 | 65 | candidate |
| 8.963248 d | 2313 | 3.2 | 6.094 | 9 | alias (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 19, 5.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 3.6σ (3694 and 948 ppm): an eclipsing binary at 17.9265 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-192 b, Kepler-192 c, Kepler-192 d subtracted; 535,386 points over 1459.45 d, white noise 203.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.110739 d | 47.6 | 1.45 | 6.38 | 268 | alias |
| 0.8609031 d | 20.67 | 1.45 | 6.082 | 1278 | alias (inconsistent depths: χ²/dof 1.2) |
| 0.7387664 d | 33.27 | 0.445 | 5.832 | 459 | alias |
| 2.051197 d | 41.83 | 0.769 | 5.803 | 163 | candidate (inconsistent depths: χ²/dof 1.7) |
| 3.498743 d | 49.14 | 0.894 | 5.665 | 99 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

