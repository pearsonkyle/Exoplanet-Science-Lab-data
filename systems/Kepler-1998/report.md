# Kepler-1998

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164525250 | 11 | 30 min, 2 min | 155,690 | 2458683 to 2460559 |
| Kepler | kplr010387742 | 18 | 29 min | 65,262 | 2454954 to 2456424 |

## Kepler-1998 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 86 | not recovered (fold SNR 2.26) | — | — | — | — | — | — | — | not run |
| Kepler | 449 | folded (SNR 13.9) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.26; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 479 transits folded at one period: T0 2455688.84491 ± 0.00158, P 3.0326806 ± 0.0000113 d, 35 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1998 b subtracted; 155,091 points over 1875.84 d, white noise 3960 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.10215 d | 11470 | 1.56 | 17.86 | 2 | threshold (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, -7.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.9σ; odd/even depths differ by 10.3σ (17064 and 4055 ppm): an eclipsing binary at 198.2043 d?) |
| 58.49717 d | 10480 | 0.604 | 15.45 | 3 | threshold (single event: one transit carries 78% of the SNR²; inconsistent depths: χ²/dof 54.5) |
| 78.71651 d | 8093 | 1.58 | 15.24 | 2 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 13, 10.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.6σ; odd/even depths differ by 13.5σ (16933 and 2265 ppm): an eclipsing binary at 157.4330 d?) |
| 69.13252 d | 6421 | 1.46 | 14.59 | 3 | threshold (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 15, 12.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 14.7σ; odd/even depths differ by 14.7σ (17475 and 2702 ppm): an eclipsing binary at 138.2650 d?) |
| 79.62566 d | 7430 | 1.43 | 14.39 | 3 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 13, 11.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 14.4σ; odd/even depths differ by 15.5σ (17613 and 1799 ppm): an eclipsing binary at 159.2513 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1998 b subtracted; 65,017 points over 1470.42 d, white noise 89.77 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.05044 d | 42.85 | 1.31 | 6.228 | 51 | candidate |
| 17.39662 d | 35.1 | 2.05 | 6.134 | 76 | alias |
| 1.504852 d | 25.45 | 0.315 | 5.977 | 0 |  (0 transits with data) |
| 7.244419 d | 18.88 | 2.37 | 5.56 | 188 | candidate |
| 2.383925 d | 18.16 | 0.82 | 5.474 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)
