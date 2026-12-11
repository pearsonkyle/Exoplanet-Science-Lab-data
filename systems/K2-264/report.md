# K2-264

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 184914317 | 4 | 2 min | 62,522 | 2459500 to 2460286 |
| K2 | ktwo211964830 | 1 | 29 min | 3,418 | 2458095 to 2458175 |

## K2-264 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 2.18) | — | — | — | — | — | — | — | not run |
| K2 | 14 | not recovered (fold SNR 3.11) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.18; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.11; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## K2-264 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.32) | — | — | — | — | — | — | — | not run |
| K2 | 4 | not recovered (fold SNR 3.95) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.32; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.95; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-264 b, K2-264 c subtracted; 62,308 points over 785.185 d, white noise 24310 ppm; periods 0.5 to 56.752 d; the periodogram's noise floor is SNR 4.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.94281 d | 8228 | 1.74 | 5.75 | 7 | candidate |
| 4.369059 d | 5943 | 1.09 | 5.71 | 20 | alias |
| 3.561045 d | 7338 | 0.535 | 5.474 | 25 | candidate |
| 1.639065 d | 3319 | 1.19 | 5.324 | 51 | candidate |
| 0.6360857 d | 3485 | 0.399 | 5.286 | 136 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-264 b, K2-264 c subtracted; 3,304 points over 79.4734 d, white noise 638.9 ppm; periods 0.5 to 39.737 d; the periodogram's noise floor is SNR 14.6. Listed: 38.4749 d (24130 ppm, SNR 86.91, 2 transits); 13.41272 d (13070 ppm, SNR 57.13, 5 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.4749 d | 24130 | 3.3 | 86.91 | 2 | threshold (single event: one transit carries 50% of the SNR²; one transit deviates (epoch 1, 10.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.7σ; odd/even depths differ by 17.8σ (32676 and 21580 ppm): an eclipsing binary at 76.9498 d?; odd/even transits offset by -23.0 min (38.8σ): an eccentric eclipsing binary at 76.9498 d?; secondary eclipse at phase 0.955, 55% of the transit's depth (SNR 47.0): a companion that bright is a star (eclipsing binary)) |
| 19.23827 d | 20880 | 1.79 | 71.82 | 2 | residue (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 3, 7.5σ; another planet's transit or a gap's edge?)) |
| 12.81956 d | 20710 | 0.749 | 59.75 | 0 | alias (0 transits with data) |
| 18.17887 d | 39450 | 0.714 | 58.67 | 0 | unstable (0 transits with data) |
| 29.35747 d | 25940 | 1.97 | 58.51 | 1 | threshold (1 transit with data; odd/even depths differ by 35.0σ (26642 and 1320 ppm): an eclipsing binary at 58.7149 d?) |

![Periodogram, K2](figures/residual_k2.svg)

