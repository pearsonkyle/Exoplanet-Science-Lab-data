# Kepler-595

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27231753 | 5 | 2 min | 79,643 | 2460340 to 2460584 |
| Kepler | kplr012116489 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-595 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.08) | — | — | — | — | — | — | — | not run |
| Kepler | 56 | 56 | 5.07 | 0.04183 +0.00066 −0.00059 | 89.57 +0.21 −0.15 | 0.318 +0.101 −0.151 | 42.71 +1.62 −1.61 | 4.486 +0.040 −0.041 | 1749 +55 −49 | ok, 56 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.08; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 56 times over 3.9 yr; T0 2455704.238848 ± 0.000674, P 25.30293061 ± 4.2e-5 d; χ²ᵣ 2.154, scatter 7.652 min (median error 5.07 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -4916 ± 6860 ms/yr (ΔBIC 2.92).

![O − C of Kepler-595 b](figures/Kepler-595_b_oc.svg)

**Velocities:** no velocities.

![Kepler-595 b folded, Kepler](figures/Kepler-595_b_kepler_fold.svg)

## Kepler-595 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 3.13) | — | — | — | — | — | — | — | not run |
| Kepler | 109 | folded (SNR 7.25) | — | 0.01029 +0.00098 −0.00095 | 88.95 +0.63 −0.42 | 0.482 +0.180 −0.289 | 26.24 +1.04 −1.11 | 3.171 +0.390 −0.408 | 106 +21 −19 | ok, 100 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.13; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 117 transits folded at one period: T0 2455696.59769 ± 0.00391, P 12.3860906 ± 0.000115 d, 111 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-595 c folded, Kepler](figures/Kepler-595_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-595 b, Kepler-595 c subtracted; 79,189 points over 244.554 d, white noise 16320 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 4.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.7945 d | 17980 | 2.13 | 7.239 | 2 | candidate (single event: one transit carries 75% of the SNR²) |
| 39.47584 d | 18310 | 1.97 | 7.199 | 2 | alias (single event: one transit carries 76% of the SNR²) |
| 25.49489 d | 6120 | 3.26 | 6.231 | 4 | residue (single event: one transit carries 65% of the SNR²) |
| 14.21852 d | 4517 | 3.37 | 5.44 | 7 | candidate (one transit deviates (epoch 3, 4.4σ; another planet's transit or a gap's edge?)) |
| 9.751469 d | 5202 | 1.29 | 5.4 | 11 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-595 b, Kepler-595 c subtracted; 64,580 points over 1459.45 d, white noise 332.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.346658 d | 81.2 | 2.77 | 6.979 | 182 | candidate |
| 3.673324 d | 87.44 | 1.05 | 6.481 | 50 | candidate |
| 70.18942 d | 257 | 2.28 | 6.209 | 18 | candidate |
| 6.202207 d | 106.6 | 1.02 | 5.988 | 16 | alias |
| 11.01995 d | 149.1 | 0.923 | 5.926 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

