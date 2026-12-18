# TOI-1064

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 79748331 | 6 | 2 min | 87,292 | 2458658 to 2461233 |

## TOI-1064 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | 14 | 4.23 | 0.03467 +0.00081 −0.00083 | 87.86 +0.19 −0.20 | 0.660 +0.039 −0.042 | 18.41 +0.71 −0.58 | 2.047 +0.049 −0.058 | 1202 +57 −57 | ok, 14 windows |

**All missions on one line:** 14 times over 7.0 yr; T0 2460286.973500 ± 0.000822, P 6.44390528 ± 5.4e-6 d; χ²ᵣ 1.068, scatter 4.913 min (median error 4.23 min). No flag.

No period stands out in the O − C.

Period change (not significant): 43.03 ± 720 ms/yr (ΔBIC 2.635).

![O − C of TOI-1064 b](figures/TOI-1064_b_oc.svg)

**All 2 planets of the star in one fit** (TESS; one stellar density, 2.875 +0.312 −0.243 g/cm³, every a/R★ from it): Rp/R★ 0.03505 +0.00085 −0.00082, i 87.86 +0.18 −0.15°, b 0.690 +0.032 −0.036, a/R★ 18.48 +0.65 −0.54.

**Transits and velocities in one fit** (28 velocities: HARPS15 · DRS 3.3.6, 6; ESPRESSO19 SINGLEHR11 · DRS 3.3.10, 22; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 11.24 m/s, mass < 0.0831 M Jup (95%), e 0.213 +0.123 −0.158 (consistent with zero: under 0.476 at 95%). The catalogue: K 5.62 m/s, 0.04247575 M Jup, e 0.047. Also fitted as velocity signals: TOI-1064 c (K 3.5 m/s).

![TOI-1064 b folded, TESS](figures/TOI-1064_b_tess_fold.svg)

## TOI-1064 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | 10 | 5.9 | 0.03590 +0.00082 −0.00086 | 88.44 +0.10 −0.11 | 0.740 +0.024 −0.028 | 28.42 +1.04 −0.99 | 2.285 +0.055 −0.043 | 1289 +59 −61 | ok, 10 windows |

**All missions on one line:** 10 times over 6.9 yr; T0 2459984.958666 ± 0.000950, P 12.22655142 ± 1.2e-5 d; χ²ᵣ 0.5815, scatter 4.926 min (median error 5.9 min). No flag.

No period stands out in the O − C.

Period change (not significant): -313.6 ± 1400 ms/yr (ΔBIC 2.252).

![O − C of TOI-1064 c](figures/TOI-1064_c_oc.svg)

**All 2 planets of the star in one fit** (TESS; one stellar density, 2.875 +0.312 −0.243 g/cm³, every a/R★ from it): Rp/R★ 0.03633 +0.00086 −0.00093, i 88.46 +0.09 −0.09°, b 0.761 +0.022 −0.022, a/R★ 28.32 +0.99 −0.82.

**Transits and velocities in one fit** (21 velocities: ESPRESSO19 SINGLEHR11 · DRS 3.3.10, 21; left out as too coarse for this planet: Gaia RVS, HARPS15 · DRS 3.3.6): the amplitude is not measured: K < 28.92 m/s, mass < 0.1344 M Jup (95%), e 0.455 +0.396 −0.211 (consistent with zero: under 0.904 at 95%). The catalogue: K 0.85 m/s, 0.00786588 M Jup, e 0.088. Also fitted as velocity signals: TOI-1064 b (K 3.1 m/s).

![TOI-1064 c folded, TESS](figures/TOI-1064_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1064 b, TOI-1064 c subtracted; 86,881 points over 2574.8 d, white noise 1036 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 8.04. Listed: 68.63903 d (2270 ppm, SNR 16.39, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.07511 d | 2263 | 2.32 | 16.49 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 36, -7.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.3σ; odd/even depths differ by 10.8σ (3785 and 749 ppm): an eclipsing binary at 140.1502 d?) |
| 68.63903 d | 2270 | 2.31 | 16.39 | 2 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 37, -7.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.3σ; odd/even depths differ by 10.6σ (758 and 3786 ppm): an eclipsing binary at 137.2781 d?) |
| 71.51649 d | 1928 | 2.98 | 16.21 | 2 | threshold (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 31, 7.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.8σ; odd/even depths differ by 11.5σ (3562 and 747 ppm): an eclipsing binary at 143.0330 d?) |
| 48.26767 d | 2161 | 2.31 | 15.73 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, -8.0σ; another planet's transit or a gap's edge?)) |
| 44.40626 d | 2161 | 2.31 | 15.73 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, -8.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

