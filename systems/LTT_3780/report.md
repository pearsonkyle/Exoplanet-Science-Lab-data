# LTT 3780

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 36724087 | 5 | 2 min | 80,901 | 2458544 to 2461100 |

## LTT 3780 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 146 | folded (SNR 21.9) | — | 0.03218 +0.00081 −0.00086 | 84.14 +0.92 −0.78 | 0.630 +0.049 −0.070 | 6.17 +0.33 −0.31 | 0.786 +0.018 −0.017 | 1036 +53 −55 | ok, 145 windows |

TESS: too shallow to time transit by transit; all 166 transits folded at one period: T0 2459821.72770 ± 0.000684, P 0.7683798 ± 7.13e-7 d, 1030 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 7.682 +1.488 −1.136 g/cm³, every a/R★ from it): Rp/R★ 0.03323 +0.00109 −0.00116, i 84.23 +0.96 −0.86°, b 0.627 +0.057 −0.078, a/R★ 6.21 +0.38 −0.32.

**Transits and velocities in one fit** (49 velocities: CARMENES VIS, 49; left out as too coarse for this planet: Gaia RVS, HARPS15 · DRS 3.3.6, ESPRESSO19 SINGLEHR21 · DRS 3.3.10): K 3.02 +0.43 −0.50 m/s, mass 0.0071 +0.0012 −0.0011 M Jup (2.3 M⊕), e 0.070 +0.083 −0.049 (consistent with zero: under 0.229 at 95%). The catalogue: K 3.24 m/s, 0.00774003 M Jup, e 0. Also fitted as velocity signals: LTT 3780 c (K 3.5 m/s).

![LTT 3780 b folded, TESS](figures/LTT_3780_b_tess_fold.svg)

## LTT 3780 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | 9 | 2.63 | 0.05818 +0.00193 −0.00172 | 88.77 +0.09 −0.10 | 0.854 +0.021 −0.025 | 38.85 +2.06 −1.97 | 1.542 +0.046 −0.044 | 3385 +228 −197 | ok, 9 windows |

**All missions on one line:** 9 times over 7.0 yr; T0 2459563.785877 ± 0.000838, P 12.25225819 ± 1.1e-5 d; χ²ᵣ 2.306, scatter 4.847 min (median error 2.63 min). No flag.

Period change (not significant): 1350 ± 966 ms/yr (ΔBIC -2.307).

![O − C of LTT 3780 c](figures/LTT_3780_c_oc.svg)

**All 2 planets of the star in one fit** (TESS; one stellar density, 7.682 +1.488 −1.136 g/cm³, every a/R★ from it): Rp/R★ 0.05756 +0.00170 −0.00170, i 88.78 +0.10 −0.10°, b 0.841 +0.022 −0.027, a/R★ 39.36 +2.39 −2.04.

**Transits and velocities in one fit** (51 velocities: CARMENES VIS, 51; left out as too coarse for this planet: Gaia RVS, HARPS15 · DRS 3.3.6, ESPRESSO19 SINGLEHR21 · DRS 3.3.10): K 3.42 +0.43 −0.51 m/s, mass 0.0203 +0.0028 −0.0033 M Jup (6.5 M⊕), e 0.097 +0.101 −0.068 (consistent with zero: under 0.291 at 95%). The catalogue: K 4.22 m/s, 0.02529667 M Jup, e 0.024. Also fitted as velocity signals: LTT 3780 b (K 3.1 m/s).

![LTT 3780 c folded, TESS](figures/LTT_3780_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** LTT 3780 b, LTT 3780 c subtracted; 80,560 points over 2555.03 d, white noise 1986 ppm; periods 0.5 to 76.599 d; the periodogram's noise floor is SNR 8.1. Listed: 50.54723 d (5532 ppm, SNR 17.52, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.8123 d | 8085 | 1.12 | 18.65 | 2 | untested (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 33, 6.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.5σ; odd/even depths differ by 10.8σ (12146 and 3756 ppm): an eclipsing binary at 131.6246 d?; odd/even transits offset by -18.5 min (3.6σ): an eccentric eclipsing binary at 131.6246 d?) |
| 50.54723 d | 5532 | 1.21 | 17.52 | 3 | threshold (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 86.0; odd/even depths differ by 11.6σ; odd/even depths differ by 11.9σ (12064 and 3347 ppm): an eclipsing binary at 101.0945 d?) |
| 69.67241 d | 7678 | 1.03 | 16.61 | 2 | untested (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 36, -7.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.7σ; odd/even depths differ by 10.7σ (12463 and 2517 ppm): an eclipsing binary at 139.3448 d?) |
| 58.12469 d | 5598 | 1.11 | 16.44 | 2 | threshold (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 37, 10.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.3σ; odd/even depths differ by 12.4σ (12147 and 2880 ppm): an eclipsing binary at 116.2494 d?) |
| 62.96841 d | 5594 | 1.11 | 16.44 | 2 | threshold (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 34, 10.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

