# Kepler-1381

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 399953616 | 3 | 2 min | 45,622 | 2460480 to 2460559 |
| Kepler | kplr011129258 | 14 | 29 min | 51,501 | 2454965 to 2456424 |

## Kepler-1381 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 1.95) | — | — | — | — | — | — | — | not run |
| Kepler | 41 | folded (SNR 14.1) | — | 0.02188 +0.00087 −0.00085 | 89.09 +0.13 −0.12 | 0.653 +0.052 −0.066 | 41.43 +2.25 −2.13 | 3.681 +0.107 −0.100 | 479 +39 −36 | ok, 40 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.95; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 50 transits folded at one period: T0 2455706.91698 ± 0.00324, P 25.3841308 ± 0.000195 d, 418 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1381 b folded, Kepler](figures/Kepler-1381_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1381 b subtracted; 45,339 points over 79.318 d, white noise 29230 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.90839 d | 23790 | 1.46 | 7.1 | 3 | candidate (single event: one transit carries 56% of the SNR²) |
| 20.59334 d | 18500 | 1.72 | 6.636 | 3 | candidate (single event: one transit carries 65% of the SNR²) |
| 10.30083 d | 9896 | 2.22 | 6.291 | 7 | candidate (single event: one transit carries 51% of the SNR²; odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (5733 and 15960 ppm): an eclipsing binary at 20.6017 d?) |
| 16.93218 d | 17060 | 1.43 | 6.148 | 3 | residue (single event: one transit carries 65% of the SNR²) |
| 7.01076 d | 16000 | 0.764 | 5.98 | 7 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1381 b subtracted; 51,342 points over 1459.45 d, white noise 460.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.85524 d | 354.2 | 4.24 | 7.746 | 15 | threshold (inconsistent depths: χ²/dof 11.8; odd/even depths differ by 7.6σ; odd/even depths differ by 7.2σ (724 and 60 ppm): an eclipsing binary at 143.7105 d?) |
| 61.5844 d | 245.7 | 6.83 | 7.337 | 18 | threshold (inconsistent depths: χ²/dof 8.8) |
| 95.80649 d | 352.2 | 4.14 | 7.055 | 13 | alias (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 13.0) |
| 54.8004 d | 464.5 | 1.52 | 6.571 | 18 | candidate |
| 71.13047 d | 300.7 | 4.23 | 6.526 | 15 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 13, 8.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.1σ (440 and 154 ppm): an eclipsing binary at 142.2609 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

