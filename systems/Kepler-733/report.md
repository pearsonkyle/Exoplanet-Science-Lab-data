# Kepler-733

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 240179452 | 2 | 2 min | 35,469 | 2460507 to 2460559 |
| Kepler | kplr009406990 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-733 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.94) | — | — | — | — | — | — | — | not run |
| Kepler | 66 | folded (SNR 37.9) | — | 0.02716 +0.00077 −0.00066 | 89.50 +0.31 −0.23 | 0.332 +0.130 −0.199 | 37.77 +1.56 −1.87 | 4.100 +0.076 −0.093 | 738 +42 −36 | ok, 66 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.94; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 70 transits folded at one period: T0 2455697.11699 ± 0.00344, P 20.8343072 ± 0.00017 d, 791 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-733 b folded, Kepler](figures/Kepler-733_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-733 b subtracted; 35,291 points over 52.6539 d, white noise 37200 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.86496 d | 45190 | 0.663 | 7.782 | 3 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 2, 4.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.9σ; odd/even depths differ by 5.9σ (21825 and 94658 ppm): an eclipsing binary at 25.7299 d?) |
| 15.45423 d | 40220 | 0.536 | 7.24 | 4 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 2, 5.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.3σ (21307 and 58213 ppm): an eclipsing binary at 30.9085 d?) |
| 13.41672 d | 35360 | 0.673 | 7.236 | 4 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 2, 5.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.6σ (12514 and 57882 ppm): an eclipsing binary at 26.8334 d?) |
| 17.62312 d | 48750 | 0.679 | 7.226 | 2 | candidate (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 2, 4.5σ; another planet's transit or a gap's edge?)) |
| 14.70424 d | 24770 | 1.22 | 6.848 | 4 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 2, 4.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-733 b subtracted; 64,586 points over 1459.45 d, white noise 429.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.044854 d | 77.91 | 0.485 | 5.786 | 0 |  (0 transits with data) |
| 3.350506 d | 113.4 | 0.708 | 5.651 | 0 |  (0 transits with data) |
| 19.21518 d | 229.8 | 0.998 | 5.632 | 1 |  (1 transit with data) |
| 5.120653 d | 184.5 | 0.403 | 5.63 | 0 |  (0 transits with data) |
| 0.8046898 d | 80.93 | 0.292 | 5.327 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

