# Kepler-1598

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158730471 | 12 | 30 min, 2 min | 167,573 | 2458683 to 2460559 |
| Kepler | kplr009883606 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1598 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 64 | not recovered (fold SNR 3.85) | — | — | — | — | — | — | — | not run |
| Kepler | 305 | folded (SNR 10.4) | — | 0.00766 +0.00034 −0.00036 | 89.04 +0.65 −0.82 | 0.208 +0.171 −0.142 | 12.38 +0.45 −0.46 | 2.617 +0.103 −0.126 | 59 +5 −5 | ok, 294 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.85; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 334 transits folded at one period: T0 2455692.29256 ± 0.00257, P 4.3419251 ± 0.0000265 d, 55.3 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1598 b folded, Kepler](figures/Kepler-1598_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1598 b subtracted; 166,792 points over 1875.84 d, white noise 8398 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.91. Listed: 94.41617 d (11220 ppm, SNR 9.93, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.41617 d | 11220 | 1.97 | 9.93 | 2 | candidate (single event: one transit carries 85% of the SNR²) |
| 83.02634 d | 5405 | 4.16 | 9.241 | 3 | candidate (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 19, 4.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.5σ (8010 and 2707 ppm): an eclipsing binary at 166.0527 d?) |
| 69.57257 d | 5761 | 2.32 | 9.233 | 4 | candidate (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 23, 5.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.9σ; odd/even depths differ by 6.0σ (13140 and 3866 ppm): an eclipsing binary at 139.1451 d?) |
| 86.8444 d | 4781 | 4.16 | 9.104 | 3 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 18, 5.3σ; another planet's transit or a gap's edge?)) |
| 64.6035 d | 5079 | 2.32 | 8.863 | 5 | alias (single event: one transit carries 65% of the SNR²; inconsistent depths: χ²/dof 13.2; odd/even depths differ by 4.7σ; odd/even depths differ by 4.2σ (7227 and 2271 ppm): an eclipsing binary at 129.2070 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1598 b subtracted; 64,554 points over 1459.45 d, white noise 167.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 56.41592 d | 120.7 | 8.06 | 10.19 | 22 | threshold (inconsistent depths: χ²/dof 7.0) |
| 98.42408 d | 124.5 | 11.5 | 9.894 | 14 | threshold (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 12.8; odd/even depths differ by 3.4σ) |
| 49.22143 d | 104.3 | 6.46 | 8.59 | 27 | alias (inconsistent depths: χ²/dof 5.3; odd/even depths differ by 3.8σ; odd/even depths differ by 4.0σ (57 and 155 ppm): an eclipsing binary at 98.4429 d?) |
| 82.52239 d | 102.4 | 10.9 | 8.51 | 16 | threshold (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 24.1; odd/even depths differ by 6.1σ; odd/even depths differ by 6.1σ (177 and 31 ppm): an eclipsing binary at 165.0448 d?) |
| 2.583954 d | 38.95 | 2.27 | 8.301 | 523 | threshold (inconsistent depths: χ²/dof 1.3) |

![Periodogram, Kepler](figures/residual_kepler.svg)

