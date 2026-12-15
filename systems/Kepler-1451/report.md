# Kepler-1451

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138217479 | 2 | 2 min | 36,457 | 2460507 to 2460559 |
| Kepler | kplr005280587 | 14 | 29 min | 51,813 | 2454965 to 2456424 |

## Kepler-1451 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.7) | — | — | — | — | — | — | — | not run |
| Kepler | 32 | folded (SNR 12.8) | — | 0.02175 +0.00102 −0.00096 | 89.30 +0.13 −0.10 | 0.620 +0.061 −0.088 | 50.52 +2.70 −2.37 | 4.372 +0.239 −0.186 | 473 +45 −41 | ok, 31 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.7; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 35 transits folded at one period: T0 2455686.90431 ± 0.00366, P 35.6219528 ± 0.00031 d, 436 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1451 b folded, Kepler](figures/Kepler-1451_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1451 b subtracted; 36,294 points over 52.6537 d, white noise 37970 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.86. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.533348 d | 4680 | 1.61 | 6.9 | 96 | candidate |
| 0.7996662 d | 5280 | 1.68 | 6.521 | 64 | candidate |
| 0.9334877 d | 5409 | 1.63 | 6.058 | 56 | candidate |
| 1.199855 d | 6936 | 1.28 | 5.988 | 42 | alias |
| 0.6667437 d | 4356 | 1.73 | 5.941 | 75 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1451 b subtracted; 51,605 points over 1459.45 d, white noise 411.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.82191 d | 746.8 | 5.43 | 12.47 | 8 | threshold (single event: one transit carries 72% of the SNR²; inconsistent depths: χ²/dof 55.7; odd/even depths differ by 6.2σ; odd/even depths differ by 6.6σ (507 and 1363 ppm): an eclipsing binary at 185.6438 d?; odd/even transits offset by 57.5 min (5.6σ): an eccentric eclipsing binary at 185.6438 d?) |
| 99.45166 d | 893.5 | 1.77 | 10.42 | 11 | threshold (single event: one transit carries 81% of the SNR²; inconsistent depths: χ²/dof 27.1) |
| 98.32524 d | 697.3 | 3.43 | 10.09 | 10 | threshold (single event: one transit carries 82% of the SNR²; inconsistent depths: χ²/dof 48.6; odd/even depths differ by 9.2σ; odd/even depths differ by 9.1σ (1350 and 89 ppm): an eclipsing binary at 196.6505 d?) |
| 91.46077 d | 616.9 | 3.79 | 9.994 | 11 | threshold (single event: one transit carries 88% of the SNR²; inconsistent depths: χ²/dof 40.7; odd/even depths differ by 10.6σ; odd/even depths differ by 10.6σ (174 and 1579 ppm): an eclipsing binary at 182.9215 d?) |
| 85.11956 d | 395.9 | 7.91 | 9.828 | 14 | threshold (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 32.6; odd/even depths differ by 7.6σ; odd/even depths differ by 7.5σ (769 and 152 ppm): an eclipsing binary at 170.2391 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

