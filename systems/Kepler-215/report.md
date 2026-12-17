# Kepler-215

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271352188 | 9 | 30 min, 10 min, 2 min | 87,886 | 2458683 to 2460559 |
| Kepler | kplr008962094 | 33 | 29 min, 59 s | 1,034,044 | 2454954 to 2456424 |

## Kepler-215 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 24 | not recovered (fold SNR 2.88) | — | — | — | — | — | — | — | not run |
| Kepler | 122 | folded (SNR 35.3) | — | 0.01430 +0.00037 −0.00038 | 88.38 +0.23 −0.22 | 0.542 +0.053 −0.065 | 19.22 +0.63 −0.68 | 3.194 +0.076 −0.084 | 205 +11 −11 | ok, 61 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.88; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 136 transits folded at one period: T0 2455688.29589 ± 0.00275, P 9.3605807 ± 0.0000607 d, 198 ppm in the fold.

Kepler fit: 61 of 122 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-215 b folded, Kepler](figures/Kepler-215_b_kepler_fold.svg)

## Kepler-215 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 3.13) | — | — | — | — | — | — | — | not run |
| Kepler | 76 | folded (SNR 26.1) | — | 0.01357 +0.00032 −0.00029 | 88.79 +0.16 −0.14 | 0.545 +0.047 −0.057 | 25.87 +0.95 −0.89 | 3.696 +0.079 −0.060 | 184 +9 −8 | ok, 75 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.13; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 90 transits folded at one period: T0 2455682.44714 ± 0.00325, P 14.6672639 ± 0.000112 d, 170 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-215 c folded, Kepler](figures/Kepler-215_c_kepler_fold.svg)

## Kepler-215 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.39) | — | — | — | — | — | — | — | not run |
| Kepler | 37 | 35 | 6.81 | 0.02526 +0.00059 −0.00056 | 88.82 +0.05 −0.06 | 0.874 +0.011 −0.011 | 42.56 +1.43 −1.60 | 2.972 +0.051 −0.052 | 638 +30 −28 | ok, 35 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.39; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 35 times over 3.9 yr; T0 2455654.087421 ± 0.000831, P 30.86440617 ± 7.0e-5 d; χ²ᵣ 1.314, scatter 9.703 min (median error 6.81 min). No flag.

No period stands out in the O − C.

Period change (not significant): 10120 ± 10300 ms/yr (ΔBIC 2.285).

![O − C of Kepler-215 d](figures/Kepler-215_d_oc.svg)

**Velocities:** no useful velocities.

![Kepler-215 d folded, Kepler](figures/Kepler-215_d_kepler_fold.svg)

## Kepler-215 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.51) | — | — | — | — | — | — | — | not run |
| Kepler | 16 | folded (SNR 18.9) | — | 0.01583 +0.00041 −0.00043 | 89.47 +0.04 −0.04 | 0.665 +0.032 −0.035 | 72.15 +2.61 −2.44 | 5.541 +0.092 −0.091 | 251 +13 −13 | ok, 16 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.51; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 19 transits folded at one period: T0 2455701.64336 ± 0.00491, P 68.1607463 ± 0.000788 d, 216 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-215 e folded, Kepler](figures/Kepler-215_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-215 b, Kepler-215 c, Kepler-215 d, Kepler-215 e subtracted; 87,500 points over 1875.84 d, white noise 5530 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 14.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.48343 d | 396500 | 0.305 | 97.99 | 0 | residue (0 transits with data) |
| 99.3248 d | 395900 | 0.305 | 97.87 | 0 | residue (0 transits with data) |
| 96.96867 d | 387500 | 0.305 | 96.77 | 0 | residue (0 transits with data) |
| 87.1872 d | 188600 | 0.305 | 68.28 | 1 | residue (1 transit with data) |
| 88.18241 d | 173800 | 0.305 | 65.17 | 1 | residue (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-215 b, Kepler-215 c, Kepler-215 d, Kepler-215 e subtracted; 1,030,901 points over 1470.43 d, white noise 682.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.07385 d | 188.2 | 1.83 | 7.901 | 12 | threshold (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 14, 12.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (110 and 280 ppm): an eclipsing binary at 198.1477 d?) |
| 63.30049 d | 146.2 | 1.53 | 7.481 | 21 | unstable (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 23, 16.0σ; another planet's transit or a gap's edge?)) |
| 80.10847 d | 136.2 | 2.18 | 7.063 | 16 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 18, 12.4σ; another planet's transit or a gap's edge?)) |
| 17.35086 d | 69.33 | 1.48 | 6.22 | 67 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 84, 13.7σ; another planet's transit or a gap's edge?)) |
| 5.783563 d | 39.87 | 1.31 | 5.829 | 174 | alias (one transit deviates (epoch 254, 12.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

