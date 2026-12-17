# Kepler-578

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121734474 | 4 | 2 min | 69,593 | 2460313 to 2460533 |
| Kepler | kplr004454752 | 20 | 29 min, 59 s | 274,620 | 2454965 to 2456424 |

## Kepler-578 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 60 | not recovered (fold SNR 4.05) | — | — | — | — | — | — | — | not run |
| Kepler | 777 | folded (SNR 58.7) | — | 0.01936 +0.00059 −0.00058 | 85.82 +0.79 −0.77 | 0.515 +0.072 −0.082 | 7.04 +0.29 −0.30 | 1.550 +0.043 −0.040 | 375 +23 −22 | ok, 95 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.05; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 831 transits folded at one period: T0 2455694.82957 ± 0.00122, P 1.6168833 ± 0.00000467 d, 381 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-578 b folded, Kepler](figures/Kepler-578_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-578 b subtracted; 69,204 points over 220.276 d, white noise 13420 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 4.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7691927 d | 1416 | 2.87 | 8.501 | 127 | threshold |
| 1.153707 d | 1721 | 2.59 | 7.97 | 85 | threshold |
| 0.5768549 d | 1356 | 1.92 | 7.46 | 168 | threshold (odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (2005 and 724 ppm): an eclipsing binary at 1.1537 d?) |
| 26.15947 d | 5912 | 3.4 | 6.632 | 4 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 7, 5.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.1σ (9563 and 2270 ppm): an eclipsing binary at 52.3189 d?) |
| 2.117801 d | 2095 | 2.21 | 6.51 | 46 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-578 b subtracted; 273,785 points over 1459.45 d, white noise 237 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.814003 d | 83.32 | 11.3 | 19.53 | 698 | threshold (inconsistent depths: χ²/dof 2.5) |
| 0.854844 d | 56.66 | 8.17 | 16.48 | 1478 | threshold (inconsistent depths: χ²/dof 2.7) |
| 3.628002 d | 91.27 | 12.1 | 15.61 | 349 | alias (inconsistent depths: χ²/dof 2.6; secondary eclipse at phase 0.485, 70% of the transit's depth (SNR 10.9): a companion that bright is a star (eclipsing binary)) |
| 1.458019 d | 64.72 | 8.92 | 15.03 | 863 | threshold (inconsistent depths: χ²/dof 2.4) |
| 0.7290453 d | 50.54 | 6.32 | 14.69 | 1725 | threshold (inconsistent depths: χ²/dof 2.7; odd/even depths differ by 6.1σ; odd/even depths differ by 6.0σ (33 and 74 ppm): an eclipsing binary at 1.4581 d?; odd/even transits offset by -124.5 min (6.1σ): an eccentric eclipsing binary at 1.4581 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

