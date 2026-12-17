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

**TESS:** Kepler-552 b subtracted; 79,392 points over 246.343 d, white noise 11000 ppm; periods 0.5 to 79.195 d; the periodogram's noise floor is SNR 5.6. Listed: 58.14196 d (20320 ppm, SNR 15.41, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.45955 d | 17990 | 2.86 | 15.8 | 2 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 3, -5.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.2σ; odd/even depths differ by 8.3σ (9431 and 29595 ppm): an eclipsing binary at 124.9191 d?) |
| 43.59405 d | 17940 | 2.63 | 15.62 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 4, -5.3σ; another planet's transit or a gap's edge?)) |
| 58.14196 d | 20320 | 1.89 | 15.41 | 2 | candidate (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 3, -5.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.5σ; odd/even depths differ by 7.6σ (9229 and 29491 ppm): an eclipsing binary at 116.2839 d?) |
| 64.35317 d | 19140 | 1.87 | 15.1 | 2 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 3, -5.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.3σ; odd/even depths differ by 8.2σ (8626 and 29493 ppm): an eclipsing binary at 128.7063 d?) |
| 33.38128 d | 10740 | 1.78 | 10.58 | 3 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 10.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.7σ; odd/even depths differ by 6.5σ (2435 and 16046 ppm): an eclipsing binary at 66.7626 d?) |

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

