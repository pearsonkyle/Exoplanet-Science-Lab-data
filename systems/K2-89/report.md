# K2-89

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 440687723 | 2 | 2 min | 30,387 | 2460209 to 2460259 |
| K2 | ktwo210838726 | 1 | 29 min | 3,078 | 2457062 to 2457133 |

## K2-89 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 37 | not recovered (fold SNR 4.05) | — | — | — | — | — | — | — | not run |
| K2 | 39 | folded (SNR 9.29) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.05; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 64 transits folded at one period: T0 2457097.79147 ± 0.000926, P 1.0958898 ± 0.0000497 d, 378 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-89 b subtracted; 30,246 points over 50.4056 d, white noise 3965 ppm; periods 0.5 to 25.203 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.47925 d | 3734 | 0.742 | 5.567 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 0.6845337 d | 1302 | 0.181 | 5.373 | 63 | candidate |
| 5.987146 d | 1793 | 0.81 | 5.215 | 7 | candidate |
| 0.8470459 d | 1679 | 0.126 | 5.156 | 50 | candidate |
| 0.6951268 d | 1232 | 0.187 | 5.094 | 61 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-89 b subtracted; 2,991 points over 70.7143 d, white noise 192.4 ppm; periods 0.5 to 35.357 d; the periodogram's noise floor is SNR 6.67. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.11133 d | 5848 | 5.08 | 34.7 | 1 | residue (1 transit with data; odd/even depths differ by 18.1σ (1201 and 5951 ppm): an eclipsing binary at 62.2227 d?; odd/even transits offset by -115.0 min (5.2σ): an eccentric eclipsing binary at 62.2227 d?) |
| 34.79534 d | 6160 | 3.58 | 33.1 | 1 | residue (1 transit with data) |
| 34.33849 d | 4463 | 3.42 | 29.89 | 2 | residue (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 1, -12.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 14.9σ; odd/even depths differ by 15.4σ (1417 and 6136 ppm): an eclipsing binary at 68.6770 d?) |
| 25.25826 d | 3771 | 3.5 | 26.52 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, -14.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 18.6σ; odd/even depths differ by 22.1σ (364 and 6102 ppm): an eclipsing binary at 50.5165 d?) |
| 28.06766 d | 4962 | 1.36 | 24.77 | 1 | residue (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

