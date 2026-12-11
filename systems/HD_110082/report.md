# HD 110082

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 383390264 | 8 | 2 min | 132,914 | 2458628 to 2460881 |

## HD 110082 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | 19 | 12.7 | 0.02604 +0.00101 −0.00084 | 88.18 +0.66 −0.52 | 0.478 +0.110 −0.158 | 17.84 +1.08 −0.96 | 3.443 +0.104 −0.173 | 678 +54 −43 | ok, 19 windows |

**All missions on one line:** 19 times over 6.2 yr; T0 2459536.159267 ± 0.007860, P 10.18271522 ± 9.5e-5 d; χ²ᵣ 22.54, scatter 77.5 min (median error 12.7 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 5545 ± 11000 ms/yr (ΔBIC -2.8).

![O − C of HD 110082 b](figures/HD_110082_b_oc.svg)

![HD 110082 b folded, TESS](figures/HD_110082_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 110082 b subtracted; 132,304 points over 2253.04 d, white noise 546.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.332476 d | 756.5 | 8.18 | 13.91 | 82 | threshold |
| 1.166327 d | 475.8 | 9.79 | 13.43 | 164 | alias (one transit deviates (epoch 1241, 3.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.6σ; odd/even depths differ by 5.7σ (675 and 274 ppm): an eclipsing binary at 2.3327 d?) |
| 4.679988 d | 631.7 | 12 | 10.31 | 44 | alias (secondary eclipse at phase 0.518, 90% of the transit's depth (SNR 8.6): a companion that bright is a star (eclipsing binary)) |
| 1.207017 d | 334.4 | 9.88 | 9.303 | 160 | candidate (one transit deviates (epoch 1199, 5.3σ; another planet's transit or a gap's edge?)) |
| 3.510129 d | 494.5 | 7 | 7.034 | 55 | alias (odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (278 and 741 ppm): an eclipsing binary at 7.0203 d?; secondary eclipse at phase 0.319, 103% of the transit's depth (SNR 7.2): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

