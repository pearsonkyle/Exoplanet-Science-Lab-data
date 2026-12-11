# Kepler-1047

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 299029323 | 12 | 30 min, 10 min, 3 min, 2 min | 109,415 | 2458683 to 2460559 |
| Kepler | kplr012154526 | 18 | 29 min | 65,266 | 2454954 to 2456424 |

## Kepler-1047 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.96) | — | — | — | — | — | — | — | not run |
| Kepler | 25 | 22 | 16.4 | 0.01789 +0.00060 −0.00063 | 89.45 +0.24 −0.18 | 0.556 +0.108 −0.206 | 57.70 +6.86 −5.76 | 6.344 +0.157 −0.168 | 320 +22 −22 | ok, 22 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.96; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 22 times over 3.8 yr; T0 2455653.642182 ± 0.002700, P 56.18836427 ± 3.5e-4 d; χ²ᵣ 1.31, scatter 19.32 min (median error 16.4 min). No flag.

No period stands out in the O − C.

Period change (not significant): -67960 ± 54400 ms/yr (ΔBIC 1.046).

![O − C of Kepler-1047 b](figures/Kepler-1047_b_oc.svg)

![Kepler-1047 b folded, Kepler](figures/Kepler-1047_b_kepler_fold.svg)

## Kepler-1047 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 86 | not recovered (fold SNR 3.35) | — | — | — | — | — | — | — | not run |
| Kepler | 427 | folded (SNR 15.4) | — | 0.00702 +0.00033 −0.00028 | 87.93 +1.38 −1.52 | 0.292 +0.187 −0.192 | 8.03 +0.54 −0.53 | 2.893 +0.169 −0.207 | 49 +5 −4 | ok, 399 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.35; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 457 transits folded at one period: T0 2455687.23927 ± 0.00226, P 3.1889617 ± 0.000017 d, 53.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1047 c folded, Kepler](figures/Kepler-1047_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1047 b, Kepler-1047 c subtracted; 108,800 points over 1875.84 d, white noise 4433 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 10.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 57.88794 d | 108100 | 0.381 | 53.91 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 18, 55.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 70.4σ) |
| 69.83084 d | 105100 | 0.381 | 53.68 | 1 | residue (1 transit with data; odd/even depths differ by 72.8σ (291465 and 5907 ppm): an eclipsing binary at 139.6617 d?) |
| 75.4466 d | 65640 | 0.533 | 42.49 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 14, 48.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 59.7σ; odd/even depths differ by 49.0σ (1344 and 154918 ppm): an eclipsing binary at 150.8932 d?) |
| 86.75015 d | 68710 | 0.533 | 42.39 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 12, 52.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 63.6σ; odd/even depths differ by 58.5σ (775 and 197508 ppm): an eclipsing binary at 173.5003 d?) |
| 94.42151 d | 55340 | 0.381 | 40.96 | 2 | residue (odd/even depths differ by 22.9σ (77017 and 10687 ppm): an eclipsing binary at 188.8430 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1047 b, Kepler-1047 c subtracted; 65,017 points over 1470.42 d, white noise 146.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 73.34193 d | 316.8 | 0.61 | 9.06 | 0 | threshold (0 transits with data) |
| 88.96319 d | 215.9 | 1.23 | 8.668 | 8 | threshold (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, 15.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ; odd/even depths differ by 5.4σ (68 and 336 ppm): an eclipsing binary at 177.9264 d?) |
| 67.76549 d | 154.7 | 1.88 | 8.489 | 22 | threshold (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 0, 17.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (92 and 220 ppm): an eclipsing binary at 135.5310 d?) |
| 98.66716 d | 172.3 | 2.13 | 8.481 | 15 | threshold (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 0, 17.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (99 and 245 ppm): an eclipsing binary at 197.3343 d?) |
| 62.33278 d | 165.3 | 1.55 | 7.82 | 18 | threshold (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 0, 17.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.6σ; odd/even depths differ by 4.2σ (76 and 259 ppm): an eclipsing binary at 124.6656 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

