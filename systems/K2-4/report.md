# K2-4

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 49462779 | 2 | 2 min | 31,049 | 2459553 to 2460285 |
| K2 | ktwo201208431 | 1 | 29 min | 3,348 | 2456811 to 2456890 |

## K2-4 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.61) | — | — | — | — | — | — | — | not run |
| K2 | 7 | folded (SNR 10.1) | — | 0.03383 +0.00195 −0.00186 | 89.51 +0.34 −0.41 | 0.239 +0.199 −0.164 | 28.13 +2.08 −2.05 | 2.682 +0.231 −0.212 | 1145 +136 −122 | ok, 7 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.61; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 8 transits folded at one period: T0 2456845.51958 ± 0.0023, P 10.0022333 ± 0.000999 d, 1350 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-4 b folded, K2](figures/K2-4_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-4 b subtracted; 30,935 points over 732.448 d, white noise 10440 ppm; periods 0.5 to 32.207 d; the periodogram's noise floor is SNR 4.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.603946 d | 4746 | 2.56 | 6.383 | 5 | unstable (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 75, 2.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (9627 and 3510 ppm): an eclipsing binary at 19.2079 d?) |
| 4.821659 d | 2582 | 3.68 | 6.081 | 10 | candidate (one transit deviates (epoch 149, 4.1σ; another planet's transit or a gap's edge?)) |
| 11.42577 d | 4034 | 3.2 | 5.685 | 4 | candidate (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 63, 3.7σ; another planet's transit or a gap's edge?)) |
| 8.874643 d | 3800 | 2.94 | 5.671 | 5 | candidate (single event: one transit carries 76% of the SNR²; odd/even depths differ by 4.1σ; odd/even depths differ by 4.1σ (9413 and 2517 ppm): an eclipsing binary at 17.7493 d?) |
| 8.26275 d | 3686 | 2.99 | 5.555 | 5 | candidate (single event: one transit carries 79% of the SNR²; odd/even depths differ by 4.2σ; odd/even depths differ by 4.2σ (9401 and 2373 ppm): an eclipsing binary at 16.5255 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-4 b subtracted; 3,262 points over 79.7046 d, white noise 515 ppm; periods 0.5 to 39.852 d; the periodogram's noise floor is SNR 4.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.462034 d | 1011 | 4.08 | 10.26 | 8 | candidate (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 0, 9.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.4σ (590 and 1449 ppm): an eclipsing binary at 16.9241 d?) |
| 10.24363 d | 1105 | 3.48 | 9.205 | 7 | residue (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 9.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 4.1σ (637 and 1605 ppm): an eclipsing binary at 20.4873 d?) |
| 7.756053 d | 2063 | 0.647 | 9.104 | 0 |  (0 transits with data) |
| 7.310599 d | 1240 | 1.84 | 8.784 | 8 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 0, 8.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 4.0σ (525 and 1686 ppm): an eclipsing binary at 14.6212 d?) |
| 5.515832 d | 712.1 | 3.88 | 8.624 | 13 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 0, 10.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.6σ (421 and 1013 ppm): an eclipsing binary at 11.0317 d?) |

![Periodogram, K2](figures/residual_k2.svg)

