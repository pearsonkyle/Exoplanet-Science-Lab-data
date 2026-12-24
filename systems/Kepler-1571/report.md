# Kepler-1571

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 185062313 | 9 | 30 min, 10 min, 3 min, 2 min | 77,028 | 2458683 to 2460559 |
| Kepler | kplr009183378 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1571 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 65 | not recovered (fold SNR 1.66) | — | — | — | — | — | — | — | not run |
| Kepler | 397 | folded (SNR 11.7) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.66; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 425 transits folded at one period: T0 2455694.87351 ± 0.00166, P 3.3855669 ± 0.0000133 d, 95.3 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1571 b subtracted; 76,661 points over 1875.84 d, white noise 24060 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.95. Listed: 97.18337 d (251600 ppm, SNR 18.77, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.18337 d | 251600 | 1.32 | 18.77 | 2 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 0, -7.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.2σ; odd/even depths differ by 9.3σ (339109 and 77823 ppm): an eclipsing binary at 194.3667 d?) |
| 75.57979 d | 239800 | 1.32 | 18.31 | 2 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 0, -7.7σ; another planet's transit or a gap's edge?)) |
| 81.39362 d | 240100 | 1.32 | 18.29 | 2 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 0, -7.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.6σ; odd/even depths differ by 10.4σ (339074 and 71957 ppm): an eclipsing binary at 162.7872 d?) |
| 62.2141 d | 189900 | 1.32 | 16.88 | 2 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 17, 8.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.3σ; odd/even depths differ by 12.4σ (338963 and 58394 ppm): an eclipsing binary at 124.4282 d?) |
| 71.49991 d | 141900 | 1.44 | 14.83 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 15, 11.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 14.4σ; odd/even depths differ by 14.4σ (324139 and 38657 ppm): an eclipsing binary at 142.9998 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1571 b subtracted; 64,587 points over 1459.45 d, white noise 218.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.69706 d | 147.7 | 8.3 | 8.167 | 20 | alias (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 9.4; odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (92 and 207 ppm): an eclipsing binary at 137.3941 d?) |
| 77.29161 d | 189.9 | 5.92 | 8.16 | 18 | candidate (inconsistent depths: χ²/dof 5.3) |
| 40.98715 d | 158.6 | 5.24 | 8.082 | 28 | candidate (inconsistent depths: χ²/dof 5.2) |
| 37.40675 d | 141.6 | 4.65 | 7.862 | 37 | candidate (inconsistent depths: χ²/dof 4.2) |
| 17.45812 d | 72.81 | 6.64 | 7.036 | 78 | candidate (inconsistent depths: χ²/dof 2.3) |

![Periodogram, Kepler](figures/residual_kepler.svg)
