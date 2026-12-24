# K2-317

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 70412892 | 1 | 2 min | 12,513 | 2460775 to 2460800 |
| K2 | ktwo249557502 | 1 | 29 min | 3,703 | 2457990 to 2458077 |

## K2-317 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.93) | — | — | — | — | — | — | — | not run |
| K2 | 11 | folded (SNR 13.1) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.93; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 14 transits folded at one period: T0 2458031.46093 ± 0.001, P 6.2242933 ± 0.000247 d, 6130 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-317 b subtracted; 12,441 points over 24.23 d, white noise 53030 ppm; periods 0.5 to 11.639 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.700824 d | 47690 | 0.171 | 6.243 | 12 | alias |
| 0.8504575 d | 36080 | 0.157 | 6.12 | 22 | alias |
| 1.903138 d | 52850 | 0.203 | 5.72 | 7 | candidate |
| 0.6343095 d | 29310 | 0.17 | 5.678 | 27 | candidate |
| 6.742666 d | 45990 | 0.587 | 5.517 | 3 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-317 b subtracted; 3,578 points over 87.3051 d, white noise 1774 ppm; periods 0.5 to 43.653 d; the periodogram's noise floor is SNR 4.88. Listed: 27.00319 d (11750 ppm, SNR 13.38, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.40006 d | 14120 | 4.33 | 23.6 | 3 | residue (single event: one transit carries 67% of the SNR²; inconsistent depths: χ²/dof 20.4; odd/even transits offset by -121.3 min (6.2σ): an eccentric eclipsing binary at 70.8001 d?) |
| 31.09992 d | 12760 | 4.03 | 19.89 | 2 | residue (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 1, -5.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.8σ; odd/even depths differ by 8.1σ (7216 and 17660 ppm): an eclipsing binary at 62.1998 d?) |
| 36.29811 d | 20020 | 3.24 | 19.68 | 1 |  (1 transit with data; secondary eclipse at phase 0.974, 57% of the transit's depth (SNR 15.5): a companion that bright is a star (eclipsing binary)) |
| 25.96746 d | 8879 | 4.69 | 18.23 | 3 | residue (single event: one transit carries 78% of the SNR²; inconsistent depths: χ²/dof 106.0; odd/even depths differ by 13.6σ; odd/even depths differ by 12.3σ (1042 and 13857 ppm): an eclipsing binary at 51.9349 d?; secondary eclipse at phase 0.962, 78% of the transit's depth (SNR 13.0): a companion that bright is a star (eclipsing binary)) |
| 24.98296 d | 12570 | 2.93 | 18.13 | 3 | residue (single event: one transit carries 82% of the SNR²; inconsistent depths: χ²/dof 63.5; odd/even transits offset by 21.3 min (3.5σ): an eccentric eclipsing binary at 49.9659 d?) |

![Periodogram, K2](figures/residual_k2.svg)
