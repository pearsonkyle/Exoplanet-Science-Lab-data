# Kepler-134

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48448369 | 13 | 30 min, 2 min | 165,900 | 2458683 to 2460559 |
| Kepler | kplr011547513 | 18 | 29 min, 59 s | 332,616 | 2454954 to 2456424 |

## Kepler-134 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 54 | not recovered (fold SNR 5.26) | — | — | — | — | — | — | — | not run |
| Kepler | 175 | 151 | 7.4 | 0.01638 +0.00016 −0.00018 | 88.17 +0.44 −0.35 | 0.418 +0.063 −0.089 | 13.10 +0.49 −0.44 | 2.875 +0.025 −0.019 | 268 +5 −6 | ok, 151 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.26; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 151 times over 4.0 yr; T0 2455685.508231 ± 0.000475, P 5.31742444 ± 6.0e-6 d; χ²ᵣ 1.445, scatter 10.01 min (median error 7.4 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -627.4 ± 1020 ms/yr (ΔBIC 4.465).

![O − C of Kepler-134 b](figures/Kepler-134_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-134 b folded, Kepler](figures/Kepler-134_b_kepler_fold.svg)

## Kepler-134 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 31 | not recovered (fold SNR 2.36) | — | — | — | — | — | — | — | not run |
| Kepler | 98 | folded (SNR 19.2) | — | 0.01072 +0.00059 −0.00060 | 87.50 +0.12 −0.12 | 0.873 +0.015 −0.018 | 20.00 +0.71 −0.66 | 1.972 +0.091 −0.091 | 115 +13 −12 | ok, 36 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.36; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 102 transits folded at one period: T0 2455686.01748 ± 0.00165, P 10.1057832 ± 0.0000392 d, 103 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-134 c folded, Kepler](figures/Kepler-134_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-134 b, Kepler-134 c subtracted; 165,056 points over 1875.82 d, white noise 2698 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.94. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 52.67237 d | 839.8 | 8.48 | 7.246 | 3 | candidate (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 13, 3.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.4σ (1559 and 485 ppm): an eclipsing binary at 105.3447 d?) |
| 99.31072 d | 742.3 | 7.75 | 7.096 | 4 | alias (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 7, 4.2σ; another planet's transit or a gap's edge?)) |
| 84.03644 d | 773.5 | 9.98 | 7.066 | 4 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 8, 3.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (464 and 1307 ppm): an eclipsing binary at 168.0729 d?) |
| 48.27712 d | 673.2 | 9.98 | 7.051 | 5 | candidate (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 15, 4.1σ; another planet's transit or a gap's edge?)) |
| 71.98033 d | 693.7 | 9.16 | 7.001 | 4 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 10, 3.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-134 b, Kepler-134 c subtracted; 331,155 points over 1470.42 d, white noise 81.15 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.0612 d | 121.7 | 3.56 | 10.18 | 11 | residue (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 1, 16.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.8σ; odd/even depths differ by 7.9σ (244 and 50 ppm): an eclipsing binary at 186.1224 d?) |
| 68.13806 d | 107.6 | 5.68 | 10.17 | 9 | residue (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 1, 16.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.7σ; odd/even depths differ by 8.7σ (236 and 41 ppm): an eclipsing binary at 136.2761 d?) |
| 69.79635 d | 120 | 3.51 | 10.09 | 11 | residue (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 1, 16.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.6σ; odd/even depths differ by 7.6σ (219 and 37 ppm): an eclipsing binary at 139.5927 d?) |
| 82.19814 d | 87.95 | 6.28 | 9.918 | 12 | residue (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 1, 17.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 5.1σ (127 and 35 ppm): an eclipsing binary at 164.3963 d?) |
| 85.17475 d | 76.57 | 7.5 | 9.865 | 12 | residue (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 1, 16.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ; odd/even depths differ by 4.9σ (113 and 37 ppm): an eclipsing binary at 170.3495 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

