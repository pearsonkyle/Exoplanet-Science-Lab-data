# Kepler-1065

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 378012771 | 2 | 2 min | 36,736 | 2460313 to 2460367 |
| Kepler | kplr003657758 | 11 | 29 min | 41,989 | 2455185 to 2456424 |

## Kepler-1065 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 1.89) | — | — | — | — | — | — | — | not run |
| Kepler | 244 | folded (SNR 38.3) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.89; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 262 transits folded at one period: T0 2455804.15228 ± 0.00142, P 3.6093184 ± 0.0000144 d, 1160 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Kepler-1065 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 1.97) | — | — | — | — | — | — | — | not run |
| Kepler | 366 | folded (SNR 9.47) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.97; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 397 transits folded at one period: T0 2455805.76488 ± 0.00161, P 2.3702684 ± 0.0000107 d, 227 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1065 b, Kepler-1065 c subtracted; 36,556 points over 54.5764 d, white noise 70030 ppm; periods 0.5 to 27.288 d; the periodogram's noise floor is SNR 3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.82478 d | 30270 | 4.69 | 7.079 | 3 | candidate |
| 20.73834 d | 27560 | 4.21 | 5.88 | 3 | alias (single event: one transit carries 52% of the SNR²) |
| 23.58133 d | 56550 | 1.22 | 5.591 | 2 | candidate (single event: one transit carries 65% of the SNR²) |
| 8.295146 d | 15260 | 4.65 | 5.32 | 7 | alias (one transit deviates (epoch 5, 3.3σ; another planet's transit or a gap's edge?)) |
| 6.90661 d | 14110 | 5.04 | 5.258 | 7 | alias (one transit deviates (epoch 6, 3.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ; odd/even depths differ by 4.5σ (3973 and 28083 ppm): an eclipsing binary at 13.8132 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1065 b, Kepler-1065 c subtracted; 41,851 points over 1238.54 d, white noise 599 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.52372 d | 1103 | 3.82 | 9.712 | 8 | threshold (single event: one transit carries 77% of the SNR²; inconsistent depths: χ²/dof 23.5; odd/even depths differ by 7.0σ; odd/even depths differ by 7.1σ (1997 and 386 ppm): an eclipsing binary at 185.0474 d?) |
| 84.27674 d | 1095 | 3.39 | 8.871 | 8 | threshold (single event: one transit carries 82% of the SNR²; inconsistent depths: χ²/dof 23.8) |
| 68.05908 d | 577.7 | 8.3 | 8.745 | 13 | threshold (single event: one transit carries 73% of the SNR²; inconsistent depths: χ²/dof 17.7; odd/even depths differ by 7.1σ; odd/even depths differ by 6.9σ (1131 and 206 ppm): an eclipsing binary at 136.1182 d?) |
| 63.89698 d | 627.2 | 6.43 | 8.356 | 12 | threshold (single event: one transit carries 79% of the SNR²; inconsistent depths: χ²/dof 18.0; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (912 and 434 ppm): an eclipsing binary at 127.7940 d?) |
| 3.867354 d | 100.4 | 8.11 | 6.496 | 230 | unstable (inconsistent depths: χ²/dof 2.3) |

![Periodogram, Kepler](figures/residual_kepler.svg)

