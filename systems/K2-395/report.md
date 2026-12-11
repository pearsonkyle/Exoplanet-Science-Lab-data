# K2-395

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 245946724 | 4 | 2 min, 10 min | 49,254 | 2459474 to 2460259 |
| K2 | ktwo246891819 | 1 | 29 min | 3,362 | 2457821 to 2457901 |

## K2-395 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 4.31) | — | — | — | — | — | — | — | not run |
| K2 | 15 | folded (SNR 9.83) | — | 0.03208 +0.00184 −0.00175 | 88.84 +0.85 −1.49 | 0.228 +0.228 −0.165 | 11.16 +1.85 −2.52 | 3.235 +0.934 −0.433 | 1029 +122 −109 | ok, 11 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.31; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 16 transits folded at one period: T0 2457863.43897 ± 0.00608, P 4.8015823 ± 0.00127 d, 886 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-395 b folded, K2](figures/K2-395_b_k2_fold.svg)

## K2-395 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.89) | — | — | — | — | — | — | — | not run |
| K2 | 10 | 6 | 12.6 | 0.04229 +0.00225 −0.00209 | 88.24 +0.48 −0.51 | 0.702 +0.090 −0.129 | 22.83 +2.88 −2.87 | 2.204 +0.100 −0.098 | 1788 +195 −173 | ok, 6 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.89; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 6 times over 0.2 yr; T0 2457874.524251 ± 0.002360, P 8.49060967 ± 1.3e-3 d; χ²ᵣ 2.099, scatter 19.23 min (median error 12.6 min). No flag.

![O − C of K2-395 c](figures/K2-395_c_oc.svg)

![K2-395 c folded, K2](figures/K2-395_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-395 b, K2-395 c subtracted; 49,020 points over 785.211 d, white noise 8890 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 4.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 56.15295 d | 10850 | 2.45 | 8.904 | 2 | candidate (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 0, 19.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 19.4σ; odd/even depths differ by 19.6σ (9807 and 545514 ppm): an eclipsing binary at 112.3059 d?) |
| 18.53807 d | 3382 | 3.01 | 6.378 | 5 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 41, 4.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 4.0σ (5570 and 1354 ppm): an eclipsing binary at 37.0761 d?) |
| 15.80351 d | 5026 | 1.43 | 6.271 | 6 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 49, 4.1σ; another planet's transit or a gap's edge?)) |
| 5.550729 d | 3744 | 0.776 | 6.104 | 15 | alias (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 139, 5.3σ; another planet's transit or a gap's edge?)) |
| 22.9137 d | 5990 | 1.11 | 5.864 | 4 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 33, 4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.8σ (13070 and 2642 ppm): an eclipsing binary at 45.8274 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-395 b, K2-395 c subtracted; 3,241 points over 79.5203 d, white noise 327 ppm; periods 0.5 to 39.76 d; the periodogram's noise floor is SNR 9.6. Listed: 24.32261 d (7034 ppm, SNR 31.79, 3 transits); 21.67132 d (5890 ppm, SNR 28.45, 4 transits); 27.81651 d (9112 ppm, SNR 26.95, 2 transits); 20.05682 d (5115 ppm, SNR 25.96, 4 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.32261 d | 7034 | 2.47 | 31.79 | 3 | threshold (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 2, -18.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.8σ; odd/even depths differ by 12.9σ (10615 and 4768 ppm): an eclipsing binary at 48.6452 d?) |
| 21.67132 d | 5890 | 3.3 | 28.45 | 4 | threshold (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 200.2; odd/even depths differ by 5.7σ; odd/even depths differ by 5.9σ (4403 and 6872 ppm): an eclipsing binary at 43.3426 d?; odd/even transits offset by 39.5 min (3.7σ): an eccentric eclipsing binary at 43.3426 d?) |
| 12.15409 d | 4343 | 2.33 | 28.37 | 6 | alias (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 163.5; odd/even depths differ by 16.8σ; odd/even depths differ by 16.4σ (6717 and 1681 ppm): an eclipsing binary at 24.3082 d?) |
| 17.81607 d | 10570 | 2.43 | 28.13 | 1 | threshold (1 transit with data) |
| 27.81651 d | 9112 | 3.07 | 26.95 | 2 | candidate (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 2, -11.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.3σ) |

![Periodogram, K2](figures/residual_k2.svg)

