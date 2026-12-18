# EPIC 206032309

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 145752628 | 2 | 2 min | 25,599 | 2459448 to 2460829 |
| K2 | ktwo206032309 | 1 | 29 min | 2,993 | 2456978 to 2457046 |

## EPIC 206032309 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 1.48) | — | — | — | — | — | — | — | not run |
| K2 | 22 | not recovered (fold SNR 4.49) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.48; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.49; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** EPIC 206032309 b subtracted; 25,482 points over 1380.83 d, white noise 29340 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.478976 d | 18770 | 0.315 | 6.475 | 15 | candidate |
| 1.306758 d | 14600 | 0.261 | 6.202 | 27 | candidate |
| 4.724457 d | 9868 | 1.89 | 5.814 | 7 | candidate |
| 1.481228 d | 13090 | 0.32 | 5.785 | 24 | candidate |
| 4.189793 d | 8012 | 2.13 | 5.589 | 9 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** EPIC 206032309 b subtracted; 2,902 points over 68.5282 d, white noise 1677 ppm; periods 0.5 to 34.264 d; the periodogram's noise floor is SNR 4.86. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 32.21057 d | 10500 | 3.29 | 15.85 | 1 |  (1 transit with data; odd/even depths differ by 8.9σ (10500 and 1251 ppm): an eclipsing binary at 64.4211 d?) |
| 29.16717 d | 11180 | 2.3 | 14.95 | 1 |  (1 transit with data; odd/even depths differ by 8.9σ (11190 and 502 ppm): an eclipsing binary at 58.3343 d?) |
| 10.03712 d | 3756 | 3.23 | 12.53 | 7 | alias (single event: one transit carries 74% of the SNR²; inconsistent depths: χ²/dof 30.3; odd/even depths differ by 6.1σ; odd/even depths differ by 6.3σ (1383 and 5165 ppm): an eclipsing binary at 20.0742 d?) |
| 13.38249 d | 3836 | 3.41 | 12.28 | 6 | alias (single event: one transit carries 78% of the SNR²; inconsistent depths: χ²/dof 33.7; odd/even depths differ by 3.4σ; odd/even depths differ by 3.3σ (4918 and 2838 ppm): an eclipsing binary at 26.7650 d?) |
| 12.9026 d | 4204 | 2.86 | 11.67 | 5 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 3, 9.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.3σ; odd/even depths differ by 8.0σ (7474 and 1753 ppm): an eclipsing binary at 25.8052 d?) |

![Periodogram, K2](figures/residual_k2.svg)

