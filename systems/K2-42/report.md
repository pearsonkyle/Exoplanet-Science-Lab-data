# K2-42

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 82054726 | 3 | 2 min | 46,699 | 2459282 to 2460285 |
| K2 | ktwo201155177 | 1 | 29 min | 3,325 | 2456810 to 2456890 |

## K2-42 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 4.48) | — | — | — | — | — | — | — | not run |
| K2 | 11 | folded (SNR 9.43) | — | 0.03403 +0.00219 −0.00214 | 89.35 +0.45 −0.49 | 0.225 +0.171 −0.153 | 19.87 +1.18 −1.09 | 2.558 +0.175 −0.164 | 1158 +154 −141 | ok, 8 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.48; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 12 transits folded at one period: T0 2456848.11527 ± 0.00259, P 6.6886756 ± 0.000752 d, 1220 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-42 b folded, K2](figures/K2-42_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-42 b subtracted; 46,536 points over 1003.36 d, white noise 14860 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 5.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.21891 d | 14760 | 0.654 | 7.004 | 3 | candidate |
| 1.691392 d | 3405 | 0.773 | 5.878 | 38 | candidate |
| 0.8525051 d | 3854 | 0.262 | 5.511 | 77 | candidate |
| 3.165621 d | 5072 | 0.569 | 5.474 | 20 | candidate |
| 2.423559 d | 3673 | 0.815 | 5.474 | 27 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-42 b subtracted; 3,234 points over 79.9294 d, white noise 597.5 ppm; periods 0.5 to 39.965 d; the periodogram's noise floor is SNR 3.72. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.18971 d | 2032 | 2.3 | 7.784 | 3 | candidate (single event: one transit carries 66% of the SNR²) |
| 38.29031 d | 942 | 12.2 | 7.615 | 2 | candidate (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 0, 3.3σ; another planet's transit or a gap's edge?)) |
| 26.89398 d | 1772 | 2.65 | 6.89 | 2 | alias (single event: one transit carries 76% of the SNR²) |
| 13.44859 d | 1057 | 3.39 | 6.866 | 6 | alias (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 0, 3.7σ; another planet's transit or a gap's edge?)) |
| 4.802821 d | 725.6 | 2.22 | 6.239 | 13 | candidate (inconsistent depths: χ²/dof 4.5) |

![Periodogram, K2](figures/residual_k2.svg)

