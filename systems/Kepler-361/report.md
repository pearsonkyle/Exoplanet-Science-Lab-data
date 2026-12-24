# Kepler-361

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272601590 | 8 | 30 min, 10 min, 2 min | 79,275 | 2458683 to 2460559 |
| Kepler | kplr009904006 | 15 | 29 min | 52,201 | 2454954 to 2456424 |

## Kepler-361 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 4.29) | — | — | — | — | — | — | — | not run |
| Kepler | 128 | folded (SNR 19.2) | — | 0.00952 +0.00027 −0.00024 | 89.31 +0.48 −0.61 | 0.148 +0.122 −0.102 | 12.18 +0.28 −0.30 | 5.289 +0.100 −0.096 | 91 +5 −5 | ok, 127 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.29; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 142 transits folded at one period: T0 2455692.37228 ± 0.00472, P 8.4865181 ± 0.0000943 d, 84 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-361 b folded, Kepler](figures/Kepler-361_b_kepler_fold.svg)

## Kepler-361 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.16) | — | — | — | — | — | — | — | not run |
| Kepler | 19 | 17 | 16.1 | 0.01769 +0.00035 −0.00038 | 89.49 +0.20 −0.14 | 0.387 +0.088 −0.143 | 43.66 +1.89 −1.77 | 9.083 +0.165 −0.137 | 313 +13 −13 | ok, 17 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.16; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 17 times over 3.9 yr; T0 2455675.999189 ± 0.002730, P 55.18647587 ± 3.5e-4 d; χ²ᵣ 0.934, scatter 19.52 min (median error 16.1 min). No flag.

No period stands out in the O − C.

Period change (not significant): -86110 ± 55800 ms/yr (ΔBIC 0.4487).

![O − C of Kepler-361 c](figures/Kepler-361_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-361 c folded, Kepler](figures/Kepler-361_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-361 b, Kepler-361 c subtracted; 78,874 points over 1875.84 d, white noise 8522 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 44.15409 d | 31090 | 4.71 | 13.34 | 2 | alias (single event: one transit carries 95% of the SNR²; odd/even depths differ by 6.4σ (10578 and 35235 ppm): an eclipsing binary at 88.3082 d?) |
| 75.43158 d | 35160 | 4.71 | 13.33 | 1 |  (1 transit with data) |
| 69.62915 d | 35160 | 4.71 | 13.33 | 1 |  (1 transit with data) |
| 95.27929 d | 30220 | 4.73 | 13.32 | 2 | candidate (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 19, -3.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 4.4σ (14410 and 35225 ppm): an eclipsing binary at 190.5586 d?) |
| 85.2611 d | 11830 | 5.16 | 10.11 | 2 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 0, 8.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.6σ; odd/even depths differ by 9.8σ (5923 and 33610 ppm): an eclipsing binary at 170.5222 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-361 b, Kepler-361 c subtracted; 52,017 points over 1470.42 d, white noise 145.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.29. Listed: 20.18924 d (78.14 ppm, SNR 12.08, 54 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.18924 d | 78.14 | 5.79 | 12.08 | 54 | threshold |
| 10.09444 d | 44.56 | 6.11 | 9.988 | 107 | alias (inconsistent depths: χ²/dof 1.7; odd/even depths differ by 7.1σ; odd/even depths differ by 7.0σ (14 and 77 ppm): an eclipsing binary at 20.1889 d?) |
| 40.3793 d | 86.96 | 5.72 | 9.099 | 25 | alias (secondary eclipse at phase 0.500, 85% of the transit's depth (SNR 8.3): a companion that bright is a star (eclipsing binary)) |
| 60.56575 d | 91.58 | 6.02 | 8.399 | 18 | alias |
| 80.75624 d | 104.9 | 5.4 | 7.883 | 14 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)
