# Kepler-819

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 139106013 | 4 | 2 min | 72,976 | 2460313 to 2460559 |
| Kepler | kplr004072526 | 14 | 29 min | 51,817 | 2454965 to 2456424 |

## Kepler-819 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 4.69) | — | — | — | — | — | — | — | not run |
| Kepler | 33 | 28 | 14.7 | 0.03073 +0.00067 −0.00074 | 89.75 +0.17 −0.19 | 0.223 +0.150 −0.149 | 50.38 +1.69 −2.30 | 5.040 +0.112 −0.096 | 944 +42 −45 | ok, 28 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.69; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 28 times over 3.9 yr; T0 2455750.254429 ± 0.002230, P 33.19956387 ± 1.6e-4 d; χ²ᵣ 1.622, scatter 18.04 min (median error 14.7 min). No flag.

No period stands out in the O − C.

Period change (not significant): 9471 ± 28700 ms/yr (ΔBIC 3.156).

![O − C of Kepler-819 b](figures/Kepler-819_b_oc.svg)

**Velocities:** no velocities.

![Kepler-819 b folded, Kepler](figures/Kepler-819_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-819 b subtracted; 72,658 points over 246.346 d, white noise 40800 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.75. Listed: 54.72003 d (65930 ppm, SNR 11.84, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 54.72003 d | 65930 | 1.36 | 11.84 | 2 | threshold (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 0, 6.8σ; another planet's transit or a gap's edge?)) |
| 42.98988 d | 69340 | 1.07 | 11.04 | 2 | candidate (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, 7.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.1σ; odd/even depths differ by 9.2σ (22962 and 141789 ppm): an eclipsing binary at 85.9798 d?) |
| 43.77626 d | 41070 | 1.37 | 9.975 | 3 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 0, 9.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.9σ; odd/even depths differ by 11.0σ (17663 and 129439 ppm): an eclipsing binary at 87.5525 d?) |
| 27.43679 d | 44790 | 1.49 | 9.906 | 3 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, 9.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.7σ; odd/even depths differ by 5.5σ (7047 and 61794 ppm): an eclipsing binary at 54.8736 d?) |
| 36.42333 d | 37810 | 1.5 | 9.649 | 3 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 0, 10.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.9σ; odd/even depths differ by 6.6σ (10986 and 63212 ppm): an eclipsing binary at 72.8467 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-819 b subtracted; 51,638 points over 1459.45 d, white noise 434.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.58047 d | 438.1 | 1.72 | 6.454 | 15 | candidate |
| 5.907072 d | 126.7 | 1.4 | 5.832 | 153 | candidate |
| 0.895912 d | 70.07 | 0.693 | 5.767 | 0 |  (0 transits with data) |
| 20.80159 d | 303.6 | 0.777 | 5.696 | 0 |  (0 transits with data) |
| 9.411666 d | 162.8 | 1.28 | 5.669 | 69 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)
