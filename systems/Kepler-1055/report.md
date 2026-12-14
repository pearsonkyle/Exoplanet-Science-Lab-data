# Kepler-1055

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159440697 | 9 | 30 min, 10 min, 2 min | 78,510 | 2458683 to 2460533 |
| Kepler | kplr008750043 | 18 | 29 min | 65,267 | 2454954 to 2456424 |

## Kepler-1055 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 99 | not recovered (fold SNR 2.99) | — | — | — | — | — | — | — | not run |
| Kepler | 586 | folded (SNR 23.9) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.99; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 632 transits folded at one period: T0 2455688.62892 ± 0.00135, P 2.2950297 ± 0.0000073 d, 137 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1055 b subtracted; 77,982 points over 1849.77 d, white noise 3856 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.54. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.78599 d | 3616 | 6.47 | 10.23 | 2 | alias (single event: one transit carries 76% of the SNR²) |
| 66.52962 d | 4669 | 4.07 | 9.541 | 2 | alias (single event: one transit carries 78% of the SNR²) |
| 76.03364 d | 3964 | 3.9 | 9.508 | 3 | candidate (single event: one transit carries 71% of the SNR²) |
| 71.66157 d | 5273 | 3.34 | 9.483 | 2 | alias (single event: one transit carries 70% of the SNR²) |
| 61.85574 d | 4130 | 4.53 | 9.358 | 3 | alias (single event: one transit carries 80% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1055 b subtracted; 64,943 points over 1470.42 d, white noise 121.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 61.48856 d | 369.7 | 6.89 | 12.98 | 20 | residue (inconsistent depths: χ²/dof 21.1) |
| 1.423623 d | 41.22 | 11.4 | 12.44 | 954 | residue (inconsistent depths: χ²/dof 3.4) |
| 3.815473 d | 65.65 | 11.2 | 12.04 | 361 | residue (inconsistent depths: χ²/dof 5.5) |
| 0.6774093 d | 33.09 | 6.17 | 11.43 | 1999 | threshold (inconsistent depths: χ²/dof 3.7) |
| 0.8786851 d | 35.3 | 7.94 | 11.31 | 1547 | residue (inconsistent depths: χ²/dof 3.3) |

![Periodogram, Kepler](figures/residual_kepler.svg)

