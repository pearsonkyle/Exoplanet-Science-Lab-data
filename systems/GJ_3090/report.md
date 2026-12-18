# GJ 3090

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 262530407 | 8 | 2 min | 117,480 | 2458354 to 2461260 |

## GJ 3090 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 56 | 55 | 1.8 | 0.03791 +0.00042 −0.00045 | 87.73 +0.70 −0.60 | 0.390 +0.083 −0.110 | 13.17 +0.55 −0.55 | 1.235 +0.010 −0.009 | 1437 +32 −34 | ok, 55 windows |

**All missions on one line:** 55 times over 7.9 yr; T0 2460025.217296 ± 0.000182, P 2.85310088 ± 4.4e-7 d; χ²ᵣ 1.203, scatter 2.417 min (median error 1.8 min). No flag.

No period stands out in the O − C.

Period change (not significant): -76.64 ± 45.5 ms/yr (ΔBIC 0.5969).

![O − C of GJ 3090 b](figures/GJ_3090_b_oc.svg)

**Transits and velocities in one fit** (81 velocities: HARPS post-2015, 63; HARPS15 · DRS 3.3.6 · DACE, 18; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 5.45 m/s, mass < 0.02378 M Jup (95%), e 0.220 +0.116 −0.135 (consistent with zero: under 0.395 at 95%). The catalogue: K 3.15 m/s, 0.01422151 M Jup, e 0.25. Also fitted as velocity signals: GJ 3090 c (K 4.1 m/s).

![GJ 3090 b folded, TESS](figures/GJ_3090_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** GJ 3090 b subtracted; 116,800 points over 2906.2 d, white noise 817.7 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 7.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.08092 d | 2550 | 1.42 | 13.1 | 2 | alias (single event: one transit carries 80% of the SNR²) |
| 73.68386 d | 2550 | 1.42 | 13.1 | 2 | alias (single event: one transit carries 80% of the SNR²) |
| 61.14193 d | 2550 | 1.42 | 13.1 | 2 | alias (single event: one transit carries 80% of the SNR²) |
| 74.50009 d | 1798 | 1.19 | 10.84 | 2 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 38, 4.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.4σ; odd/even depths differ by 6.7σ (757 and 3054 ppm): an eclipsing binary at 149.0002 d?) |
| 60.12385 d | 1697 | 1.41 | 10.53 | 2 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 48, 4.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

