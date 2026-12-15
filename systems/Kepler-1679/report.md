# Kepler-1679

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27006340 | 4 | 2 min | 64,374 | 2460368 to 2460584 |
| Kepler | kplr012017109 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1679 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 1.78) | — | — | — | — | — | — | — | not run |
| Kepler | 139 | folded (SNR 18.2) | — | 0.02088 +0.00073 −0.00073 | 88.19 +0.21 −0.18 | 0.733 +0.036 −0.050 | 23.17 +1.30 −1.14 | 2.283 +0.083 −0.067 | 436 +31 −30 | ok, 97 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.78; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 149 transits folded at one period: T0 2455698.58995 ± 0.00197, P 9.7537385 ± 0.0000457 d, 358 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1679 b folded, Kepler](figures/Kepler-1679_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1679 b subtracted; 64,013 points over 216.64 d, white noise 61590 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 4.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.382964 d | 8778 | 0.827 | 6.802 | 64 | candidate |
| 31.8626 d | 24360 | 2.55 | 6.612 | 3 | candidate (single event: one transit carries 53% of the SNR²) |
| 26.20801 d | 19070 | 2.6 | 6.409 | 4 | candidate (single event: one transit carries 55% of the SNR²) |
| 19.3667 d | 24710 | 2.16 | 6.384 | 4 | alias (single event: one transit carries 60% of the SNR²) |
| 9.674604 d | 18180 | 1.3 | 6.342 | 10 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1679 b subtracted; 64,541 points over 1459.45 d, white noise 414.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 61.64332 d | 259.1 | 4.6 | 7.283 | 19 | threshold (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 9.1; odd/even depths differ by 5.5σ; odd/even depths differ by 5.4σ (445 and 57 ppm): an eclipsing binary at 123.2866 d?) |
| 80.24917 d | 297.5 | 3.77 | 6.956 | 16 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 11, 9.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.0σ (491 and 147 ppm): an eclipsing binary at 160.4983 d?) |
| 96.65566 d | 294 | 5.34 | 6.897 | 12 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 9, 10.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (449 and 166 ppm): an eclipsing binary at 193.3113 d?) |
| 69.7879 d | 323.5 | 3.31 | 6.89 | 16 | alias (inconsistent depths: χ²/dof 6.9) |
| 50.01747 d | 268.3 | 2.96 | 6.848 | 26 | candidate (one transit deviates (epoch 23, 5.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

