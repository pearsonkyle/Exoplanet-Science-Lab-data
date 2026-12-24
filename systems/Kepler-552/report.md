# Kepler-552

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 417659456 | 5 | 2 min | 79,868 | 2460313 to 2460559 |
| Kepler | kplr010858832 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-552 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 2.92) | — | — | — | — | — | — | — | not run |
| Kepler | 253 | 240 | 5.5 | 0.03346 +0.00049 −0.00045 | 86.03 +0.28 −0.24 | 0.818 +0.016 −0.023 | 11.83 +0.53 −0.47 | 2.156 +0.034 −0.031 | 1119 +33 −30 | ok, 240 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.92; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 240 times over 4.0 yr; T0 2455665.278107 ± 0.000247, P 5.26341416 ± 3.1e-6 d; χ²ᵣ 1.008, scatter 5.8 min (median error 5.5 min). No flag.

No period stands out in the O − C.

Period change (not significant): 101.3 ± 514 ms/yr (ΔBIC 5.442).

![O − C of Kepler-552 b](figures/Kepler-552_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-552 b folded, Kepler](figures/Kepler-552_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-552 b subtracted; 79,404 points over 246.346 d, white noise 11000 ppm; periods 0.5 to 79.195 d; the periodogram's noise floor is SNR 5.59. Listed: 58.1462 d (21760 ppm, SNR 15.28, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.45923 d | 18080 | 2.86 | 16.07 | 2 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 3, -5.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.3σ; odd/even depths differ by 8.3σ (9445 and 29249 ppm): an eclipsing binary at 124.9185 d?) |
| 43.59881 d | 17740 | 2.84 | 15.89 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 4, -5.5σ; another planet's transit or a gap's edge?)) |
| 58.1462 d | 21760 | 1.6 | 15.28 | 2 | candidate (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 3, -5.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.3σ; odd/even depths differ by 7.3σ (9885 and 30873 ppm): an eclipsing binary at 116.2924 d?) |
| 64.3492 d | 17460 | 2.23 | 15.2 | 2 | candidate (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 3, -5.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.1σ; odd/even depths differ by 8.8σ (8210 and 29133 ppm): an eclipsing binary at 128.6984 d?) |
| 70.7599 d | 17080 | 1.88 | 13.94 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, 7.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.7σ; odd/even depths differ by 9.6σ (5762 and 29413 ppm): an eclipsing binary at 141.5198 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-552 b subtracted; 64,566 points over 1459.45 d, white noise 196.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.49588 d | 59.78 | 3.23 | 6.091 | 100 | alias |
| 27.96314 d | 49.03 | 8.23 | 5.892 | 45 | candidate (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 45, 7.9σ; another planet's transit or a gap's edge?)) |
| 2.96204 d | 36.72 | 1.46 | 5.347 | 438 | candidate |
| 3.402106 d | 40.46 | 1.3 | 5.205 | 249 | candidate |
| 0.6466895 d | 28.48 | 0.444 | 4.929 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)
