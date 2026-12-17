# Kepler-603

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270948636 | 4 | 2 min | 73,796 | 2460313 to 2460559 |
| Kepler | kplr006786037 | 19 | 29 min, 59 s | 286,701 | 2454965 to 2456424 |

## Kepler-603 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.77) | — | — | — | — | — | — | — | not run |
| Kepler | 52 | folded (SNR 26.9) | — | 0.01496 +0.00003 −0.00006 | 89.84 +0.11 −0.17 | 0.063 +0.066 −0.045 | 22.81 +0.74 −0.68 | 7.128 +0.218 −0.215 | 224 +1 −2 | ok, 50 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.77; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 61 transits folded at one period: T0 2455699.75341 ± 0.00592, P 21.0565180 ± 0.000296 d, 351 ppm in the fold.

Kepler fit: rprs sits at the edge of its prior.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-603 b folded, Kepler](figures/Kepler-603_b_kepler_fold.svg)

## Kepler-603 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.99) | — | — | — | — | — | — | — | not run |
| Kepler | 9 | 9 | 3.18 | 0.05729 +0.00051 −0.00041 | 89.88 +0.09 −0.12 | 0.155 +0.137 −0.109 | 72.04 +0.89 −2.17 | 14.181 +0.075 −0.069 | 3282 +58 −47 | ok, 9 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.99; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 9 times over 3.2 yr; T0 2455718.997112 ± 0.007230, P 127.91095932 ± 2.5e-3 d; χ²ᵣ 80.02, scatter 25.14 min (median error 3.18 min). Flags: excess scatter.

Period change (not significant): 1428000 ± 574000 ms/yr (ΔBIC -493.7).

![O − C of Kepler-603 c](figures/Kepler-603_c_oc.svg)

**Velocities:** no velocities.

![Kepler-603 c folded, Kepler](figures/Kepler-603_c_kepler_fold.svg)

## Kepler-603 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 3.58) | — | — | — | — | — | — | — | not run |
| Kepler | 186 | folded (SNR 15.6) | — | 0.01171 +0.00042 −0.00044 | 88.99 +0.70 −1.06 | 0.223 +0.203 −0.156 | 12.46 +0.57 −0.81 | 3.741 +0.120 −0.159 | 137 +10 −10 | ok, 186 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.58; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 204 transits folded at one period: T0 2455692.12634 ± 0.00321, P 6.2171912 ± 0.0000474 d, 134 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-603 d folded, Kepler](figures/Kepler-603_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-603 b, Kepler-603 c, Kepler-603 d subtracted; 73,461 points over 246.344 d, white noise 22890 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.50985 d | 8970 | 1 | 5.463 | 8 | candidate |
| 1.694731 d | 3714 | 0.794 | 5.435 | 59 | candidate |
| 1.17589 d | 4105 | 0.406 | 5.299 | 89 | candidate |
| 2.15726 d | 4521 | 0.56 | 5.041 | 48 | candidate |
| 2.459488 d | 3085 | 1.34 | 5.037 | 43 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-603 b, Kepler-603 c, Kepler-603 d subtracted; 285,917 points over 1459.45 d, white noise 288.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.66. Listed: 80.12185 d (562.6 ppm, SNR 19.43, 10 transits); 97.31615 d (579.7 ppm, SNR 19.25, 10 transits); 93.69364 d (509.8 ppm, SNR 18.93, 13 transits); 76.61355 d (515.2 ppm, SNR 18.9, 11 transits); 86.43381 d (459.4 ppm, SNR 18.64, 14 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.12185 d | 562.6 | 6.2 | 19.43 | 10 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 52.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 22.8σ; odd/even depths differ by 22.8σ (1394 and 46 ppm): an eclipsing binary at 160.2437 d?) |
| 97.31615 d | 579.7 | 6.1 | 19.25 | 10 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 52.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 16.9σ; odd/even depths differ by 17.0σ (1066 and 42 ppm): an eclipsing binary at 194.6323 d?) |
| 93.69364 d | 509.8 | 6.53 | 18.93 | 13 | threshold (single event: one transit carries 99% of the SNR²; inconsistent depths: χ²/dof 256.4; odd/even depths differ by 20.8σ; odd/even depths differ by 20.3σ (1129 and 38 ppm): an eclipsing binary at 187.3873 d?) |
| 76.61355 d | 515.2 | 6.63 | 18.9 | 11 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 52.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 17.0σ; odd/even depths differ by 17.4σ (997 and 47 ppm): an eclipsing binary at 153.2271 d?) |
| 86.43381 d | 459.4 | 6.36 | 18.64 | 14 | threshold (single event: one transit carries 98% of the SNR²; inconsistent depths: χ²/dof 237.2; odd/even depths differ by 14.1σ; odd/even depths differ by 14.1σ (819 and 126 ppm): an eclipsing binary at 172.8676 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

