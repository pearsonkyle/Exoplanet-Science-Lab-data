# KELT-17

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 6893917 | 6 | 2 min, 3 min | 78,660 | 2459500 to 2461063 |

## KELT-17 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 37 | 37 | 0.42 | 0.09179 +0.00023 −0.00020 | 84.64 +0.13 −0.12 | 0.587 +0.009 −0.010 | 6.28 +0.05 −0.04 | 3.477 +0.005 −0.006 | 8426 +43 −37 | ok, 37 windows |

**All missions on one line:** 37 times over 4.3 yr; T0 2459825.813774 ± 0.000053, P 3.08017989 ± 4.4e-7 d; χ²ᵣ 1.152, scatter 0.4902 min (median error 0.42 min). No flag.

No period stands out in the O − C.

Period change (not significant): -50.94 ± 88.1 ms/yr (ΔBIC 3.226).

![O − C of KELT-17 b](figures/KELT-17_b_oc.svg)

![KELT-17 b folded, TESS](figures/KELT-17_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KELT-17 b subtracted; 78,339 points over 1562.51 d, white noise 628.1 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 6.88. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 39.25191 d | 1376 | 3 | 19.42 | 2 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 1, -4.7σ; another planet's transit or a gap's edge?)) |
| 70.65639 d | 1393 | 3.84 | 19.3 | 2 | candidate (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 0, -4.5σ; another planet's transit or a gap's edge?)) |
| 64.23308 d | 1393 | 3.84 | 19.3 | 2 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 0, -4.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.3σ; odd/even depths differ by 11.7σ (2704 and 757 ppm): an eclipsing binary at 128.4662 d?) |
| 58.88032 d | 1393 | 3.84 | 19.3 | 2 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 0, -4.5σ; another planet's transit or a gap's edge?)) |
| 54.35107 d | 1393 | 3.84 | 19.3 | 2 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 0, -4.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.3σ; odd/even depths differ by 11.7σ (2704 and 757 ppm): an eclipsing binary at 108.7021 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

