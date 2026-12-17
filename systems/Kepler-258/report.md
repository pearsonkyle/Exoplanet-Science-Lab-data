# Kepler-258

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270854411 | 2 | 2 min | 35,173 | 2460507 to 2460559 |
| Kepler | kplr009775938 | 17 | 29 min, 59 s | 110,482 | 2454965 to 2456424 |

## Kepler-258 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.79) | — | — | — | — | — | — | — | not run |
| Kepler | 98 | 96 | 5.42 | 0.04123 +0.00059 −0.00059 | 89.53 +0.29 −0.24 | 0.243 +0.112 −0.150 | 29.80 +0.73 −0.99 | 3.427 +0.036 −0.037 | 1700 +49 −48 | ok, 96 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.79; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 96 times over 3.9 yr; T0 2455651.208501 ± 0.000395, P 13.19721350 ± 1.2e-5 d; χ²ᵣ 1.102, scatter 5.647 min (median error 5.42 min). No flag.

No period stands out in the O − C.

Period change (not significant): 6768 ± 2050 ms/yr (ΔBIC -7.403).

![O − C of Kepler-258 b](figures/Kepler-258_b_oc.svg)

**Velocities:** no velocities.

![Kepler-258 b folded, Kepler](figures/Kepler-258_b_kepler_fold.svg)

## Kepler-258 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.38) | — | — | — | — | — | — | — | not run |
| Kepler | 39 | folded (SNR 36.9) | — | 0.03052 +0.00071 −0.00079 | 89.40 +0.08 −0.07 | 0.577 +0.047 −0.058 | 55.17 +2.29 −2.16 | 3.982 +0.080 −0.083 | 932 +44 −48 | ok, 39 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.38; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 42 transits folded at one period: T0 2455687.51037 ± 0.00307, P 33.6531156 ± 0.000245 d, 927 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-258 c folded, Kepler](figures/Kepler-258_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-258 b, Kepler-258 c subtracted; 34,998 points over 52.654 d, white noise 22150 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.38539 d | 7906 | 0.779 | 4.823 | 10 | candidate |
| 10.77691 d | 9469 | 1.21 | 4.787 | 5 | candidate |
| 3.442124 d | 6065 | 0.884 | 4.652 | 13 | candidate |
| 1.658672 d | 4780 | 0.621 | 4.589 | 29 | candidate |
| 0.5539498 d | 3510 | 0.371 | 4.535 | 88 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-258 b, Kepler-258 c subtracted; 110,185 points over 1459.45 d, white noise 371.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.39101 d | 147.3 | 4.88 | 7.882 | 50 | residue (inconsistent depths: χ²/dof 2.7) |
| 44.84997 d | 314.9 | 1.43 | 6.93 | 26 | residue (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 27, 7.4σ; another planet's transit or a gap's edge?)) |
| 3.897793 d | 147.9 | 0.452 | 6.146 | 9 | candidate |
| 1.559653 d | 93.3 | 0.404 | 5.829 | 22 | alias (inconsistent depths: χ²/dof 5.3; odd/even depths differ by 4.0σ) |
| 8.797251 d | 73.01 | 3.73 | 5.811 | 146 | residue (inconsistent depths: χ²/dof 1.6) |

![Periodogram, Kepler](figures/residual_kepler.svg)

