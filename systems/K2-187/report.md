# K2-187

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 332024125 | 5 | 2 min, 3 min | 64,447 | 2459500 to 2461063 |
| K2 | ktwo212157262 | 2 | 29 min, 59 s | 73,937 | 2457140 to 2458302 |

## K2-187 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 117 | not recovered (fold SNR 3.07) | — | — | — | — | — | — | — | not run |
| K2 | 153 | not recovered (fold SNR 6.42) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.07; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.42; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## K2-187 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 30 | not recovered (fold SNR 3.75) | — | — | — | — | — | — | — | not run |
| K2 | 42 | not recovered (fold SNR 6.54) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.75; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.54; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## K2-187 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 6.64) | — | — | — | — | — | — | — | not run |
| K2 | 16 | 13 | 10.4 | 0.03127 +0.00119 −0.00103 | 89.03 +0.64 −0.78 | 0.313 +0.208 −0.198 | 18.35 +1.08 −1.67 | 2.903 +0.102 −0.098 | 978 +76 −63 | ok, 13 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.64; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 13 times over 3.2 yr; T0 2457839.891692 ± 0.003780, P 7.15018478 ± 5.0e-5 d; χ²ᵣ 4.76, scatter 36 min (median error 10.4 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 61580 ± 109000 ms/yr (ΔBIC 1.043).

![O − C of K2-187 d](figures/K2-187_d_oc.svg)

![K2-187 d folded, K2](figures/K2-187_d_k2_fold.svg)

## K2-187 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.79) | — | — | — | — | — | — | — | not run |
| K2 | 10 | folded (SNR 10.5) | — | 0.46465 +0.25602 −0.24021 | 86.15 +0.55 −0.62 | 1.419 +0.257 −0.251 | 20.91 +0.91 −0.77 | 1.851 +0.112 −0.092 | 215902 +303473 −165530 | ok, 10 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.79; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 10 transits folded at one period: T0 2457726.56074 ± 0.00311, P 13.6057693 ± 0.000126 d, 632 ppm in the fold.

K2 fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

![K2-187 e folded, K2](figures/K2-187_e_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-187 b, K2-187 c, K2-187 d, K2-187 e subtracted; 64,202 points over 1562.34 d, white noise 4080 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 5.95. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 59.61691 d | 3753 | 1.67 | 7.697 | 2 | alias (single event: one transit carries 53% of the SNR²) |
| 42.08253 d | 3753 | 1.67 | 7.697 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 7.153892 d | 1202 | 2.31 | 7.599 | 13 | residue |
| 25.93448 d | 3271 | 1.04 | 7.517 | 4 | candidate |
| 51.10021 d | 2897 | 1.67 | 7.237 | 3 | candidate (single event: one transit carries 51% of the SNR²; odd/even depths differ by 3.1σ) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-187 b, K2-187 c, K2-187 d, K2-187 e subtracted; 73,153 points over 1162.63 d, white noise 206.8 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 11.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.19445 d | 4842 | 6.32 | 52.37 | 2 | residue (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 0, 6.3σ; another planet's transit or a gap's edge?)) |
| 71.92014 d | 4842 | 6.32 | 52.37 | 2 | residue (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 0, 6.3σ; another planet's transit or a gap's edge?)) |
| 76.71482 d | 4826 | 6.32 | 52.28 | 2 | residue (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 0, 6.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.0σ; odd/even depths differ by 11.1σ (4488 and 7230 ppm): an eclipsing binary at 153.4296 d?; odd/even transits offset by 46.7 min (3.4σ): an eccentric eclipsing binary at 153.4296 d?; secondary eclipse at phase 0.607, 37% of the transit's depth (SNR 18.9): a companion that bright is a star (eclipsing binary)) |
| 78.86328 d | 4754 | 6.31 | 51.37 | 2 | residue (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 0, 4.8σ; another planet's transit or a gap's edge?)) |
| 69.00537 d | 4754 | 6.31 | 51.37 | 2 | residue (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 0, 4.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, K2](figures/residual_k2.svg)

