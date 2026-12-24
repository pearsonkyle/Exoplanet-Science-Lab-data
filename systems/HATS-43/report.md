# HATS-43

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 78055054 | 7 | 2 min | 101,015 | 2458438 to 2461345 |

## HATS-43 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 35 | 34 | 1.41 | 0.14757 +0.00155 −0.00135 | 88.65 +0.32 −0.27 | 0.330 +0.058 −0.073 | 13.19 +0.28 −0.30 | 3.016 +0.021 −0.019 | 21776 +459 −396 | ok, 34 windows |

**All missions on one line:** 34 times over 8.0 yr; T0 2460010.456521 ± 0.000170, P 4.38884647 ± 5.7e-7 d; χ²ᵣ 0.82, scatter 1.264 min (median error 1.41 min). No flag.

No period stands out in the O − C.

Period change (not significant): -64.41 ± 85.7 ms/yr (ΔBIC 2.962).

![O − C of HATS-43 b](figures/HATS-43_b_oc.svg)

![HATS-43 b folded, TESS](figures/HATS-43_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-43 b subtracted; 100,023 points over 2907.14 d, white noise 5614 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.9. Listed: 73.64386 d (10380 ppm, SNR 13.3, 2 transits); 93.75059 d (13310 ppm, SNR 12.23, 2 transits); 57.693 d (12220 ppm, SNR 12.17, 2 transits); 83.3372 d (8656 ppm, SNR 11.57, 3 transits); 88.47629 d (8881 ppm, SNR 11.09, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 73.64386 d | 10380 | 2.45 | 13.3 | 2 | candidate (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 0, -2.4σ; another planet's transit or a gap's edge?)) |
| 93.75059 d | 13310 | 4.4 | 12.23 | 2 | candidate (single event: one transit carries 94% of the SNR²) |
| 57.693 d | 12220 | 3.71 | 12.17 | 2 | candidate (single event: one transit carries 92% of the SNR²; odd/even depths differ by 5.5σ (14098 and 5154 ppm): an eclipsing binary at 115.3860 d?) |
| 83.3372 d | 8656 | 2.9 | 11.57 | 3 | candidate (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 9, 4.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.9σ; odd/even depths differ by 5.4σ (13338 and 5191 ppm): an eclipsing binary at 166.6744 d?) |
| 96.51961 d | 8831 | 1.13 | 11.13 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 29, -3.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)
