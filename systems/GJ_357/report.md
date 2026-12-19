# GJ 357

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 413248763 | 5 | 2 min | 77,114 | 2458518 to 2461074 |

## GJ 357 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 28 | 28 | 1.96 | 0.03188 +0.00044 −0.00046 | 88.47 +0.27 −0.25 | 0.538 +0.059 −0.073 | 20.13 +1.02 −0.92 | 1.313 +0.011 −0.011 | 1017 +28 −29 | ok, 28 windows |

**All missions on one line:** 28 times over 7.0 yr; T0 2459807.237997 ± 0.000213, P 3.93060485 ± 9.2e-7 d; χ²ᵣ 1.041, scatter 2.065 min (median error 1.96 min). No flag.

No period stands out in the O − C.

Period change (not significant): 60.71 ± 83.6 ms/yr (ΔBIC 2.783).

![O − C of GJ 357 b](figures/GJ_357_b_oc.svg)

**Transits and velocities in one fit** (138 velocities: HIRES pre-2004, 10; HARPS pre-2015, 53; HIRES post-2004, 25; HIRES post-2004 · CLS, 25; CARMENES VIS, 25; left out as too coarse for this planet: Gaia RVS): K 1.24 +0.31 −0.30 m/s, mass 0.0047 +0.0011 −0.0012 M Jup (1.5 M⊕), e 0.110 +0.082 −0.074 (consistent with zero: under 0.247 at 95%). The catalogue: K 1.52 m/s, 0.00575782 M Jup. Also fitted as velocity signals: GJ 357 c (K 2.1 m/s), GJ 357 d (K 2.3 m/s).

![GJ 357 b folded, TESS](figures/GJ_357_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** GJ 357 b subtracted; 76,756 points over 2555.91 d, white noise 579.4 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 7.47. Listed: 65.08255 d (1115 ppm, SNR 14.86, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.08255 d | 1115 | 2.64 | 14.86 | 2 | threshold (single event: one transit carries 95% of the SNR²) |
| 39.65968 d | 1114 | 2.64 | 14.84 | 2 | alias (single event: one transit carries 95% of the SNR²) |
| 55.65265 d | 746.4 | 2.62 | 12.75 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 13, -5.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.1σ; odd/even depths differ by 8.1σ (264 and 1210 ppm): an eclipsing binary at 111.3053 d?) |
| 60.29038 d | 746.2 | 2.62 | 12.74 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 12, -5.8σ; another planet's transit or a gap's edge?)) |
| 45.21778 d | 746.2 | 2.62 | 12.74 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 16, -5.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

