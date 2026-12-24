# Kepler-1911

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 171971636 | 8 | 30 min, 2 min, 10 min | 97,175 | 2458683 to 2460559 |
| Kepler | kplr006153407 | 18 | 29 min | 65,267 | 2454954 to 2456424 |

## Kepler-1911 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 33 | not recovered (fold SNR 1.77) | — | — | — | — | — | — | — | not run |
| Kepler | 225 | folded (SNR 15.3) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.77; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 244 transits folded at one period: T0 2455686.43641 ± 0.00117, P 5.9907265 ± 0.0000166 d, 66.3 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1911 b subtracted; 96,782 points over 1875.84 d, white noise 3141 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 12.3. Listed: 78.64745 d (11930 ppm, SNR 26.1, 2 transits); 99.91325 d (13470 ppm, SNR 25.73, 2 transits); 54.95229 d (13470 ppm, SNR 25.73, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 78.64745 d | 11930 | 2.44 | 26.1 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 30.0σ; another planet's transit or a gap's edge?)) |
| 64.76849 d | 11900 | 2.44 | 26.01 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 30.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 35.4σ; odd/even depths differ by 35.5σ (1989 and 38651 ppm): an eclipsing binary at 129.5370 d?) |
| 99.91325 d | 13470 | 1.85 | 25.73 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 28.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 33.6σ; odd/even depths differ by 34.0σ (2261 and 42344 ppm): an eclipsing binary at 199.8265 d?) |
| 54.95229 d | 13470 | 1.85 | 25.73 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 28.3σ; another planet's transit or a gap's edge?)) |
| 85.97309 d | 11350 | 1.7 | 23.24 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 30.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 35.3σ; odd/even depths differ by 35.6σ (1902 and 43951 ppm): an eclipsing binary at 171.9462 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1911 b subtracted; 64,976 points over 1470.42 d, white noise 78.01 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.59. Listed: 79.95614 d (199.7 ppm, SNR 14.79, 13 transits); 91.87314 d (121.2 ppm, SNR 13.46, 15 transits); 61.88406 d (108.5 ppm, SNR 12.96, 21 transits); 55.93646 d (124.3 ppm, SNR 11.82, 20 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.95614 d | 199.7 | 3.02 | 14.79 | 13 | threshold (single event: one transit carries 95% of the SNR²; inconsistent depths: χ²/dof 82.1; odd/even depths differ by 7.9σ; odd/even depths differ by 8.0σ (85 and 300 ppm): an eclipsing binary at 159.9123 d?) |
| 91.87314 d | 121.2 | 5.74 | 13.46 | 15 | threshold (single event: one transit carries 88% of the SNR²; inconsistent depths: χ²/dof 72.6; odd/even depths differ by 9.9σ; odd/even depths differ by 9.7σ (32 and 208 ppm): an eclipsing binary at 183.7463 d?) |
| 61.88406 d | 108.5 | 5.14 | 12.96 | 21 | threshold (single event: one transit carries 79% of the SNR²; inconsistent depths: χ²/dof 55.8; odd/even depths differ by 8.6σ; odd/even depths differ by 8.5σ (34 and 177 ppm): an eclipsing binary at 123.7681 d?) |
| 55.93646 d | 124.3 | 3.2 | 11.82 | 20 | threshold (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 17, 31.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.8σ; odd/even depths differ by 5.7σ (178 and 57 ppm): an eclipsing binary at 111.8729 d?) |
| 45.60299 d | 85.84 | 4.11 | 10.54 | 26 | threshold (single event: one transit carries 83% of the SNR²; inconsistent depths: χ²/dof 46.4; odd/even depths differ by 3.3σ) |

![Periodogram, Kepler](figures/residual_kepler.svg)
