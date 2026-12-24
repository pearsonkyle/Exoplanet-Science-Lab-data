# Kepler-922

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48448415 | 11 | 30 min, 2 min | 153,335 | 2458683 to 2460559 |
| Kepler | kplr011547505 | 14 | 29 min | 51,503 | 2454965 to 2456424 |

## Kepler-922 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 280 | not recovered (fold SNR 3.52) | — | — | — | — | — | — | — | not run |
| Kepler | 1123 | folded (SNR 49) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.52; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1197 transits folded at one period: T0 2455694.03566 ± 0.00121, P 0.9384686 ± 0.0000027 d, 175 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-922 b subtracted; 152,616 points over 1875.84 d, white noise 7600 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.28. Listed: 93.55631 d (19960 ppm, SNR 21.03, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.55631 d | 19960 | 2.87 | 21.03 | 3 | threshold (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 0, 14.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 16.3σ; odd/even depths differ by 16.3σ (10801 and 46040 ppm): an eclipsing binary at 187.1126 d?) |
| 73.55549 d | 11510 | 5.63 | 17.58 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 20.9σ; another planet's transit or a gap's edge?)) |
| 83.55959 d | 10860 | 5.63 | 17.46 | 2 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 21.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.8σ (2795 and 10878 ppm): an eclipsing binary at 167.1192 d?) |
| 66.26694 d | 9027 | 6.11 | 17.36 | 3 | alias (single event: one transit carries 89% of the SNR²; inconsistent depths: χ²/dof 342.7; odd/even depths differ by 21.8σ; odd/even depths differ by 22.4σ (693 and 26169 ppm): an eclipsing binary at 132.5339 d?) |
| 72.43199 d | 11810 | 4.37 | 16.01 | 3 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 19.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ (280 and 11892 ppm): an eclipsing binary at 144.8640 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-922 b subtracted; 51,342 points over 1459.45 d, white noise 176.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.994973 d | 74.11 | 0.72 | 6.019 | 0 |  (0 transits with data) |
| 0.7564275 d | 54.7 | 0.16 | 5.92 | 0 |  (0 transits with data) |
| 25.48163 d | 92.83 | 1.83 | 5.824 | 41 | candidate |
| 2.420383 d | 39.61 | 0.829 | 5.424 | 0 |  (0 transits with data) |
| 0.5299314 d | 28.13 | 0.3 | 4.912 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)
