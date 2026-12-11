# Kepler-1004

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 28159194 | 11 | 30 min, 10 min, 3 min, 2 min | 109,998 | 2458683 to 2460584 |
| Kepler | kplr011673802 | 19 | 29 min, 59 s | 252,731 | 2454954 to 2456424 |

## Kepler-1004 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 54 | not recovered (fold SNR 4.19) | — | — | — | — | — | — | — | not run |
| Kepler | 214 | folded (SNR 48.5) | — | 0.01729 +0.00057 −0.00058 | 81.63 +2.78 −2.05 | 0.581 +0.089 −0.152 | 4.01 +0.40 −0.32 | 8.569 +0.119 −0.110 | 299 +20 −20 | ok, 107 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.19; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 233 transits folded at one period: T0 2455687.51501 ± 0.0074, P 5.2879099 ± 0.0000922 d, 263 ppm in the fold.

Kepler fit: 107 of 214 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

![Kepler-1004 b folded, Kepler](figures/Kepler-1004_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1004 b subtracted; 109,442 points over 1900.97 d, white noise 3909 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 12.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.52502 d | 82020 | 1.04 | 52.81 | 1 | residue (1 transit with data) |
| 78.25526 d | 40340 | 1.04 | 51.47 | 4 | residue (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 1196.6; odd/even depths differ by 15.9σ; odd/even depths differ by 14.7σ (32347 and 56104 ppm): an eclipsing binary at 156.5105 d?) |
| 97.80601 d | 38080 | 2.04 | 44.91 | 2 | residue (single event: one transit carries 55% of the SNR²) |
| 59.35274 d | 54880 | 1.04 | 43.74 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, -26.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 35.9σ) |
| 87.19185 d | 54470 | 1.04 | 43.06 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, -27.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 37.5σ) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1004 b subtracted; 251,888 points over 1470.43 d, white noise 186.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.33808 d | 76.64 | 8.73 | 6.836 | 37 | alias (one transit deviates (epoch 46, 4.3σ; another planet's transit or a gap's edge?)) |
| 11.10893 d | 64.81 | 3.28 | 5.816 | 103 | alias |
| 2.293742 d | 35.19 | 2.19 | 5.717 | 484 | alias |
| 3.937468 d | 37.48 | 3.18 | 5.514 | 288 | alias |
| 2.914241 d | 38.49 | 2.16 | 5.479 | 379 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

