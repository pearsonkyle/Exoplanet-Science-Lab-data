# Kepler-107

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27988327 | 10 | 30 min, 2 min, 3 min | 139,659 | 2458683 to 2460584 |
| Kepler | kplr010875245 | 34 | 29 min, 59 s | 1,265,119 | 2454954 to 2456424 |

## Kepler-107 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 82 | not recovered (fold SNR 1.07) | — | — | — | — | — | — | — | not run |
| Kepler | 288 | folded (SNR 37.4) | — | 0.01033 +0.00033 −0.00029 | 89.11 +0.58 −0.74 | 0.104 +0.086 −0.068 | 6.72 +0.06 −0.07 | 3.639 +0.036 −0.040 | 107 +7 −6 | ok, 48 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.07; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 309 transits folded at one period: T0 2455688.36405 ± 0.00323, P 3.1800218 ± 0.0000242 d, 96.9 ppm in the fold.

Kepler fit: 48 of 286 windows fitted (one in 6), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

![Kepler-107 b folded, Kepler](figures/Kepler-107_b_kepler_fold.svg)

## Kepler-107 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 54 | not recovered (fold SNR 4.94) | — | — | — | — | — | — | — | not run |
| Kepler | 185 | folded (SNR 36.1) | — | 0.01051 +0.00028 −0.00030 | 89.37 +0.42 −0.61 | 0.097 +0.096 −0.064 | 8.96 +0.10 −0.10 | 4.197 +0.053 −0.054 | 110 +6 −6 | ok, 47 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.94; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 202 transits folded at one period: T0 2455687.21649 ± 0.00379, P 4.9014380 ± 0.0000438 d, 107 ppm in the fold.

Kepler fit: 47 of 185 windows fitted (one in 4), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

![Kepler-107 c folded, Kepler](figures/Kepler-107_c_kepler_fold.svg)

## Kepler-107 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 31 | not recovered (fold SNR 2.05) | — | — | — | — | — | — | — | not run |
| Kepler | 117 | folded (SNR 10.9) | — | 0.00691 +0.00045 −0.00042 | 88.83 +0.77 −1.01 | 0.256 +0.217 −0.168 | 12.44 +0.18 −0.15 | 4.760 +0.138 −0.390 | 48 +6 −6 | ok, 39 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.05; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 126 transits folded at one period: T0 2455687.04782 ± 0.00437, P 7.9584103 ± 0.0000824 d, 37.3 ppm in the fold.

Kepler fit: 39 of 117 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

![Kepler-107 d folded, Kepler](figures/Kepler-107_d_kepler_fold.svg)

## Kepler-107 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 2.93) | — | — | — | — | — | — | — | not run |
| Kepler | 62 | 62 | 6.12 | 0.01916 +0.00014 −0.00013 | 89.58 +0.26 −0.21 | 0.137 +0.067 −0.084 | 18.80 +0.14 −0.21 | 6.053 +0.025 −0.021 | 367 +5 −5 | ok, 62 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.93; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 59 windows (the model integrates over the longer exposure).

**All missions on one line:** 62 times over 4.0 yr; T0 2455650.238311 ± 0.000699, P 14.74915900 ± 2.6e-5 d; χ²ᵣ 1.902, scatter 10.78 min (median error 6.12 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 6943 ± 4410 ms/yr (ΔBIC -0.5936).

![O − C of Kepler-107 e](figures/Kepler-107_e_oc.svg)

![Kepler-107 e folded, Kepler](figures/Kepler-107_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-107 b, Kepler-107 c, Kepler-107 d, Kepler-107 e subtracted; 139,038 points over 1900.97 d, white noise 3715 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.95629 d | 709.9 | 5.6 | 9.218 | 135 | threshold (secondary eclipse at phase 0.497, 92% of the transit's depth (SNR 8.5): a companion that bright is a star (eclipsing binary)) |
| 0.9769445 d | 510.5 | 5.15 | 8.755 | 263 | threshold (secondary eclipse at phase 0.476, 90% of the transit's depth (SNR 7.9): a companion that bright is a star (eclipsing binary)) |
| 2.934414 d | 774.9 | 5.24 | 7.819 | 89 | alias |
| 1.465412 d | 543.2 | 4.89 | 7.149 | 173 | threshold |
| 3.426441 d | 770.9 | 4.2 | 5.946 | 78 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-107 b, Kepler-107 c, Kepler-107 d, Kepler-107 e subtracted; 1,261,492 points over 1470.43 d, white noise 443.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.95371 d | 246.1 | 0.693 | 8.771 | 13 | threshold (single event: one transit carries 78% of the SNR²; inconsistent depths: χ²/dof 31.9) |
| 92.32756 d | 169.2 | 1.49 | 8.009 | 10 | candidate (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 15, 15.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.0σ (276 and 102 ppm): an eclipsing binary at 184.6551 d?) |
| 80.98896 d | 165.5 | 0.837 | 6.583 | 12 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 18, 16.5σ; another planet's transit or a gap's edge?)) |
| 90.0981 d | 129.5 | 1.4 | 6.542 | 12 | candidate (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 16, 15.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.1σ (80 and 205 ppm): an eclipsing binary at 180.1962 d?) |
| 53.86144 d | 62.06 | 2.84 | 5.286 | 16 | alias (single event: one transit carries 63% of the SNR²) |

![Periodogram, Kepler](figures/residual_kepler.svg)

