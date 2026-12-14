# Kepler-1248

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 298897924 | 16 | 30 min, 10 min, 3 min, 2 min | 138,259 | 2458683 to 2460584 |
| Kepler | kplr012454461 | 18 | 29 min | 65,266 | 2454954 to 2456424 |

## Kepler-1248 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 49 | not recovered (fold SNR 2.75) | — | — | — | — | — | — | — | not run |
| Kepler | 178 | folded (SNR 17.4) | — | 0.00783 +0.00027 −0.00028 | 88.66 +0.80 −0.63 | 0.340 +0.134 −0.198 | 14.33 +0.67 −0.72 | 3.757 +0.133 −0.125 | 61 +4 −4 | ok, 178 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.75; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 196 transits folded at one period: T0 2455686.24423 ± 0.00322, P 7.4672541 ± 0.0000567 d, 61.3 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1248 b folded, Kepler](figures/Kepler-1248_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1248 b subtracted; 137,411 points over 1900.97 d, white noise 3738 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.72956 d | 62230 | 0.517 | 23.39 | 0 |  (0 transits with data) |
| 97.73964 d | 15100 | 1.81 | 13.05 | 2 | candidate (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 0, 5.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.8σ; odd/even depths differ by 7.8σ (10878 and 32290 ppm): an eclipsing binary at 195.4793 d?; odd/even transits offset by 27.4 min (12.5σ): an eccentric eclipsing binary at 195.4793 d?) |
| 72.47228 d | 10790 | 2.67 | 11.52 | 2 | threshold (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 9.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.5σ; odd/even depths differ by 10.9σ (5761 and 31691 ppm): an eclipsing binary at 144.9446 d?) |
| 99.74098 d | 4976 | 3.82 | 10.22 | 3 | candidate (single event: one transit carries 81% of the SNR²; inconsistent depths: χ²/dof 131.2; odd/even depths differ by 15.0σ; odd/even depths differ by 15.1σ (2845 and 30307 ppm): an eclipsing binary at 199.4820 d?) |
| 47.69781 d | 3208 | 1.06 | 6.506 | 4 | alias (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 24, -3.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 3.4σ (4254 and 383 ppm): an eclipsing binary at 95.3956 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1248 b subtracted; 65,066 points over 1470.42 d, white noise 111.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.31851 d | 98.9 | 1.71 | 6.136 | 17 | candidate |
| 4.314398 d | 31.51 | 0.823 | 5.693 | 0 |  (0 transits with data) |
| 8.041287 d | 32.53 | 1.5 | 5.669 | 161 | candidate |
| 5.500059 d | 28.04 | 1.27 | 5.505 | 135 | candidate |
| 0.7436029 d | 16.06 | 0.515 | 5.458 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

