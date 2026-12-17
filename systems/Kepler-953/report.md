# Kepler-953

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158933249 | 10 | 30 min, 2 min | 144,228 | 2458683 to 2460559 |
| Kepler | kplr008552719 | 18 | 29 min | 65,262 | 2454954 to 2456424 |

## Kepler-953 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | 2 | 79.3 | 0.04644 +0.00177 −0.00167 | 89.92 +0.05 −0.09 | 0.084 +0.095 −0.059 | 63.22 +2.52 −1.92 | 11.108 +0.325 −0.429 | 2157 +167 −152 | ok, 2 windows |
| Kepler | 16 | 16 | 2.17 | 0.03711 +0.00012 −0.00012 | 89.96 +0.03 −0.04 | 0.045 +0.044 −0.031 | 57.59 +0.18 −0.20 | 12.144 +0.031 −0.031 | 1377 +9 −9 | ok, 16 windows |

**All missions on one line:** 18 times over 12.1 yr; T0 2455716.528676 ± 0.000800, P 88.40677910 ± 1.5e-4 d; χ²ᵣ 4.708, scatter 24.45 min (median error 2.24 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 768.9 ± 6560 ms/yr (ΔBIC 2.826).

![O − C of Kepler-953 b](figures/Kepler-953_b_oc.svg)

**Kepler and TESS in one fit** (Kepler 16 transits, TESS 2 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.03715 +0.00010 −0.00012, i 89.96 +0.03 −0.04°, P 88.4067742 d (+6.4e-5 −6.8e-5), converged. Each mission alone: Kepler 0.0371119 ± 0.000118, TESS 0.0464447 ± 0.00172 (5.42σ apart). The missions' own fits give Rp/R★ 5.42σ apart (Kepler 0.03711, TESS 0.04644): one Rp/R★ for both is then doubtful (another star's light in one aperture, or spots).

**Velocities:** no useful velocities.

**Long baseline:** 18 times over 12.1 yr (Kepler 16, TESS 2): dP/dt 768.9 ± 6770 ms/yr (ΔBIC 2.877). No flag.

![All published times of Kepler-953 b](figures/Kepler-953_b_baseline.svg)

![Kepler-953 b folded, TESS](figures/Kepler-953_b_tess_fold.svg)

![Kepler-953 b folded, Kepler](figures/Kepler-953_b_kepler_fold.svg)

## Kepler-953 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 28 | not recovered (fold SNR 3.75) | — | — | — | — | — | — | — | not run |
| Kepler | 144 | folded (SNR 35.3) | — | 0.00970 +0.00015 −0.00017 | 89.64 +0.26 −0.38 | 0.085 +0.090 −0.061 | 13.70 +0.18 −0.22 | 5.102 +0.059 −0.058 | 94 +3 −3 | ok, 144 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.75; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 161 transits folded at one period: T0 2455685.73109 ± 0.00472, P 9.1096977 ± 0.000101 d, 94.3 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-953 c folded, Kepler](figures/Kepler-953_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-953 b, Kepler-953 c subtracted; 143,585 points over 1875.84 d, white noise 2834 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.41067 d | 2635 | 2.83 | 8.615 | 2 | unstable (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 0, 5.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.2σ; odd/even depths differ by 6.3σ (1411 and 5649 ppm): an eclipsing binary at 168.8213 d?) |
| 72.47696 d | 2194 | 3.62 | 8.534 | 2 | candidate (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 0, 5.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.3σ; odd/even depths differ by 6.3σ (1198 and 4829 ppm): an eclipsing binary at 144.9539 d?) |
| 98.65189 d | 2904 | 2.4 | 8.525 | 2 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 5.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.3σ; odd/even depths differ by 6.4σ (1479 and 6249 ppm): an eclipsing binary at 197.3038 d?) |
| 77.41094 d | 3088 | 1.99 | 8.373 | 2 | unstable (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 0, 4.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.9σ; odd/even depths differ by 6.0σ (1657 and 6538 ppm): an eclipsing binary at 154.8219 d?) |
| 96.9522 d | 3101 | 1.7 | 8.016 | 2 | unstable (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 0, 5.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.2σ; odd/even depths differ by 6.2σ (1546 and 6842 ppm): an eclipsing binary at 193.9044 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-953 b, Kepler-953 c subtracted; 65,049 points over 1470.22 d, white noise 69.03 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.94. Listed: 1.546227 d (30.43 ppm, SNR 30.81, 873 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.546227 d | 30.43 | 6.34 | 30.81 | 873 | threshold (inconsistent depths: χ²/dof 1.3) |
| 0.7731183 d | 18.95 | 5.55 | 24.92 | 1751 | alias (inconsistent depths: χ²/dof 1.4; odd/even depths differ by 17.6σ; odd/even depths differ by 17.4σ (32 and 6 ppm): an eclipsing binary at 1.5462 d?) |
| 3.092434 d | 34.05 | 5.7 | 22.77 | 438 | alias (secondary eclipse at phase 0.499, 88% of the transit's depth (SNR 19.9): a companion that bright is a star (eclipsing binary)) |
| 4.638742 d | 35.68 | 5.53 | 19 | 291 | alias (secondary eclipse at phase 0.671, 85% of the transit's depth (SNR 16.3): a companion that bright is a star (eclipsing binary)) |
| 6.184979 d | 34.73 | 6.07 | 17.11 | 219 | alias (secondary eclipse at phase 0.498, 89% of the transit's depth (SNR 15.2): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

