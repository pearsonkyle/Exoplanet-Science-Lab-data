# GJ 3470

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 19028197 | 6 | 2 min, 3 min | 77,304 | 2459500 to 2461063 |

## GJ 3470 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 34 | 34 | 0.738 | 0.07640 +0.00057 −0.00053 | 89.06 +0.52 −0.44 | 0.235 +0.098 −0.129 | 14.35 +0.31 −0.41 | 1.866 +0.009 −0.009 | 5837 +87 −81 | ok, 34 windows |

**All missions on one line:** 34 times over 4.3 yr; T0 2459840.874131 ± 0.000097, P 3.33665180 ± 8.1e-7 d; χ²ᵣ 1.219, scatter 0.8419 min (median error 0.738 min). No flag.

No period stands out in the O − C.

Period change (not significant): -63.03 ± 119 ms/yr (ΔBIC 3.187).

![O − C of GJ 3470 b](figures/GJ_3470_b_oc.svg)

![GJ 3470 b folded, TESS](figures/GJ_3470_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** GJ 3470 b subtracted; 76,986 points over 1562.46 d, white noise 1239 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 5.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.56113 d | 902.9 | 0.782 | 7.33 | 6 | candidate (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 45, 5.8σ; another planet's transit or a gap's edge?)) |
| 17.7529 d | 640.8 | 1.88 | 7.237 | 5 | alias (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 42, 5.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.2σ (354 and 1118 ppm): an eclipsing binary at 35.5058 d?) |
| 19.1193 d | 589.9 | 1.66 | 6.904 | 6 | candidate (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 39, 5.4σ; another planet's transit or a gap's edge?)) |
| 20.87861 d | 745.1 | 0.775 | 6.586 | 7 | candidate (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 36, 6.0σ; another planet's transit or a gap's edge?)) |
| 14.42874 d | 643.1 | 1.37 | 6.382 | 5 | candidate (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 52, 5.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

