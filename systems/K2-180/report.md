# K2-180

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 366411016 | 9 | 30 min, 2 min | 127,262 | 2458492 to 2460717 |
| K2 | ktwo211319617 | 2 | 29 min | 5,177 | 2457140 to 2458302 |

## K2-180 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 25 | folded (SNR 8.7) | — | 0.03374 +0.00331 −0.00313 | 88.21 +0.41 −0.30 | 0.709 +0.106 −0.152 | 22.69 +0.90 −0.81 | 2.256 +0.319 −0.335 | 1138 +234 −201 | ok, 24 windows |
| K2 | 12 | 9 | 6.58 | 0.03383 +0.00071 −0.00078 | 89.59 +0.28 −0.36 | 0.148 +0.130 −0.099 | 22.16 +0.60 −0.61 | 2.927 +0.079 −0.074 | 1144 +49 −52 | ok, 9 windows |

TESS: too shallow to time transit by transit; all 31 transits folded at one period: T0 2459608.05191 ± 0.00224, P 8.8656556 ± 0.0000309 d, 1210 ppm in the fold.

**All missions on one line:** 9 times over 3.1 yr; T0 2457267.516018 ± 0.001180, P 8.86562703 ± 3.9e-5 d; χ²ᵣ 0.9319, scatter 5.376 min (median error 6.58 min). No flag.

Period change (not significant): 44020 ± 39000 ms/yr (ΔBIC 0.9254).

![O − C of K2-180 b](figures/K2-180_b_oc.svg)

![K2-180 b folded, TESS](figures/K2-180_b_tess_fold.svg)

![K2-180 b folded, K2](figures/K2-180_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-180 b subtracted; 126,764 points over 2225.33 d, white noise 3964 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.74148 d | 8244 | 2.22 | 13 | 2 | alias (single event: one transit carries 52% of the SNR²) |
| 42.37045 d | 8169 | 2.04 | 12.98 | 2 | alias (single event: one transit carries 52% of the SNR²) |
| 96.24642 d | 6560 | 2.04 | 12.53 | 2 | candidate (single event: one transit carries 52% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 4.6σ (5529 and 11858 ppm): an eclipsing binary at 192.4928 d?) |
| 59.22071 d | 5929 | 5.57 | 12.39 | 2 | alias (single event: one transit carries 60% of the SNR²) |
| 88.44585 d | 2727 | 4.72 | 11.39 | 3 | alias (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 11, -5.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ; odd/even depths differ by 5.4σ (1780 and 4460 ppm): an eclipsing binary at 176.8917 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-180 b subtracted; 4,976 points over 1162.3 d, white noise 257.8 ppm; periods 0.5 to 64.843 d; the periodogram's noise floor is SNR 13. Listed: 63.9931 d (8498 ppm, SNR 53.83, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.9931 d | 8498 | 3.6 | 53.83 | 2 | threshold (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 17, -15.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.2σ; odd/even depths differ by 20.7σ (5014 and 11717 ppm): an eclipsing binary at 127.9862 d?) |
| 57.25699 d | 8495 | 3.6 | 53.83 | 2 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 19, -15.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.2σ; odd/even depths differ by 20.8σ (5015 and 11738 ppm): an eclipsing binary at 114.5140 d?) |
| 51.80394 d | 8493 | 3.6 | 53.82 | 2 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 21, -15.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.2σ; odd/even depths differ by 20.8σ (5016 and 11733 ppm): an eclipsing binary at 103.6079 d?) |
| 60.43793 d | 8471 | 3.6 | 53.76 | 2 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 18, -15.1σ; another planet's transit or a gap's edge?)) |
| 54.39414 d | 8471 | 3.6 | 53.76 | 2 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 20, -15.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, K2](figures/residual_k2.svg)
