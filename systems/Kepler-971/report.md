# Kepler-971

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120105003 | 9 | 30 min, 2 min | 125,089 | 2458683 to 2460533 |
| Kepler | kplr005856571 | 14 | 29 min | 50,642 | 2454954 to 2456391 |

## Kepler-971 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 3.79) | — | — | — | — | — | — | — | not run |
| Kepler | 115 | folded (SNR 15.5) | — | 0.01840 +0.00071 −0.00067 | 89.27 +0.49 −0.57 | 0.270 +0.186 −0.176 | 21.26 +1.02 −1.32 | 3.356 +0.110 −0.109 | 338 +27 −24 | ok, 111 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.79; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 121 transits folded at one period: T0 2455675.39391 ± 0.00218, P 9.5907923 ± 0.0000505 d, 339 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-971 b folded, Kepler](figures/Kepler-971_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-971 b subtracted; 124,541 points over 1849.77 d, white noise 5125 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.76. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.80289 d | 7757 | 4.7 | 12.21 | 2 | candidate (single event: one transit carries 73% of the SNR²) |
| 62.63717 d | 7762 | 4.7 | 12.21 | 2 | alias (single event: one transit carries 73% of the SNR²) |
| 74.65993 d | 6980 | 2.6 | 11.54 | 3 | candidate (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 14, -5.2σ; another planet's transit or a gap's edge?)) |
| 68.33294 d | 6966 | 4.7 | 11.29 | 2 | candidate (single event: one transit carries 68% of the SNR²) |
| 85.45061 d | 8749 | 2.41 | 11.12 | 2 | candidate (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 3, 3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.0σ (12790 and 6304 ppm): an eclipsing binary at 170.9012 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-971 b subtracted; 50,381 points over 1437.38 d, white noise 140.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.122695 d | 97.45 | 17.8 | 12.99 | 342 | candidate (inconsistent depths: χ²/dof 2.6) |
| 6.246654 d | 114.9 | 22.5 | 12.2 | 173 | alias (inconsistent depths: χ²/dof 3.3) |
| 19.18466 d | 335.2 | 4.13 | 10.88 | 56 | residue (inconsistent depths: χ²/dof 23.7) |
| 97.76302 d | 757.9 | 5.19 | 10.73 | 10 | candidate (inconsistent depths: χ²/dof 19.1) |
| 54.34458 d | 509.4 | 7.07 | 10.54 | 19 | alias (inconsistent depths: χ²/dof 13.2; odd/even depths differ by 5.6σ; odd/even depths differ by 5.5σ (240 and 771 ppm): an eclipsing binary at 108.6892 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

