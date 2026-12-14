# Kepler-1139

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121458495 | 4 | 2 min | 69,871 | 2460313 to 2460533 |
| Kepler | kplr004144576 | 17 | 29 min | 64,799 | 2454965 to 2456424 |

## Kepler-1139 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 116 | not recovered (fold SNR 2.59) | — | — | — | — | — | — | — | not run |
| Kepler | 1640 | folded (SNR 37.6) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.59; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1760 transits folded at one period: T0 2455694.23544 ± 0.00127, P 0.8131670 ± 0.00000245 d, 141 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1139 b subtracted; 69,471 points over 220.276 d, white noise 9970 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 4.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.81134 d | 8549 | 1.5 | 7.383 | 2 | untested (single event: one transit carries 50% of the SNR²) |
| 54.6085 d | 8549 | 1.5 | 7.383 | 2 | alias (single event: one transit carries 50% of the SNR²) |
| 21.66003 d | 5312 | 1.08 | 5.713 | 5 | alias (single event: one transit carries 59% of the SNR²; odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (1561 and 7787 ppm): an eclipsing binary at 43.3201 d?) |
| 1.927821 d | 958.6 | 2.94 | 5.607 | 52 | candidate |
| 15.74414 d | 3987 | 1.66 | 5.218 | 5 | candidate (single event: one transit carries 70% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1139 b subtracted; 64,565 points over 1459.45 d, white noise 222 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8385655 d | 29 | 7.68 | 13.03 | 1611 | residue (inconsistent depths: χ²/dof 1.8) |
| 0.7890802 d | 33.12 | 5.38 | 12.05 | 1703 | unstable (inconsistent depths: χ²/dof 1.5) |
| 0.7658116 d | 21.17 | 7.46 | 9.756 | 1767 | unstable (inconsistent depths: χ²/dof 2.4) |
| 1.578167 d | 42.38 | 4.23 | 9.304 | 851 | alias (inconsistent depths: χ²/dof 1.3) |
| 0.8667295 d | 20.11 | 8.03 | 9.15 | 1557 | threshold (inconsistent depths: χ²/dof 1.9) |

![Periodogram, Kepler](figures/residual_kepler.svg)

