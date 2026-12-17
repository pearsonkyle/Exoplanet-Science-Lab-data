# Kepler-351

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr007102316 | 24 | 29 min, 59 s | 576,247 | 2455003 to 2456424 |

## Kepler-351 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 36 | folded (SNR 19.1) | — | 0.02804 +0.00208 −0.00142 | 89.40 +0.43 −0.54 | 0.525 +0.244 −0.352 | 50.36 +7.77 −11.74 | 4.971 +0.144 −0.143 | 786 +121 −78 | ok, 36 windows |

Kepler: too shallow to time transit by transit; all 36 transits folded at one period: T0 2455700.19479 ± 0.00429, P 37.0549846 ± 0.000387 d, 734 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-351 b folded, Kepler](figures/Kepler-351_b_kepler_fold.svg)

## Kepler-351 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 21 | 17 | 17.7 | 0.03691 +0.00224 −0.00152 | 89.53 +0.35 −0.39 | 0.517 +0.228 −0.362 | 63.10 +9.46 −13.49 | 6.251 +0.238 −0.173 | 1362 +171 −110 | ok, 17 windows |

**All missions on one line:** 17 times over 3.4 yr; T0 2455647.421182 ± 0.002660, P 57.24894101 ± 4.2e-4 d; χ²ᵣ 0.699, scatter 18.44 min (median error 17.7 min). No flag.

No period stands out in the O − C.

Period change (not significant): -37700 ± 76700 ms/yr (ΔBIC 2.591).

![O − C of Kepler-351 c](figures/Kepler-351_c_oc.svg)

**Velocities:** no velocities.

![Kepler-351 c folded, Kepler](figures/Kepler-351_c_kepler_fold.svg)

## Kepler-351 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 9 | folded (SNR 7.89) | — | 0.02292 +0.00221 −0.00193 | 89.75 +0.17 −0.25 | 0.526 +0.256 −0.335 | 119.64 +20.34 −30.58 | 8.013 +0.630 −0.808 | 525 +106 −85 | ok, 9 windows |

Kepler: too shallow to time transit by transit; all 10 transits folded at one period: T0 2455748.61325 ± 0.00874, P 142.5354404 ± 0.00304 d, 534 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-351 d folded, Kepler](figures/Kepler-351_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-351 b, Kepler-351 c, Kepler-351 d subtracted; 574,757 points over 1421.21 d, white noise 736.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.89091 d | 524.8 | 2.51 | 7.121 | 19 | threshold (single event: one transit carries 68% of the SNR²; inconsistent depths: χ²/dof 14.0) |
| 60.85936 d | 542.1 | 2.8 | 6.886 | 16 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 0, 13.0σ; another planet's transit or a gap's edge?)) |
| 67.22183 d | 548.2 | 2.45 | 6.739 | 17 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, 13.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 3.8σ (216 and 842 ppm): an eclipsing binary at 134.4437 d?) |
| 58.2312 d | 430.5 | 2.75 | 6.271 | 21 | residue (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 13.5σ; another planet's transit or a gap's edge?)) |
| 34.33884 d | 434.7 | 1.47 | 6.254 | 38 | alias (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 0, 10.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

