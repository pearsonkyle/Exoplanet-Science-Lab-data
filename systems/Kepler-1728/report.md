# Kepler-1728

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121085785 | 2 | 2 min | 34,551 | 2460480 to 2460533 |
| Kepler | kplr003940418 | 17 | 29 min | 64,799 | 2454965 to 2456424 |

## Kepler-1728 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.06) | — | — | — | — | — | — | — | not run |
| Kepler | 281 | folded (SNR 66.1) | — | 0.02739 +0.00043 −0.00038 | 89.37 +0.41 −0.55 | 0.166 +0.136 −0.107 | 15.10 +0.28 −0.45 | 2.447 +0.029 −0.029 | 750 +24 −21 | ok, 213 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.06; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 303 transits folded at one period: T0 2455692.26112 ± 0.00212, P 4.7830039 ± 0.000024 d, 842 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1728 b folded, Kepler](figures/Kepler-1728_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1728 b subtracted; 34,342 points over 53.2488 d, white noise 17540 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.663898 d | 9033 | 0.738 | 5.999 | 8 | candidate |
| 14.49608 d | 7044 | 2.69 | 5.855 | 3 | candidate (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 2, -2.7σ; another planet's transit or a gap's edge?)) |
| 4.698258 d | 8004 | 0.783 | 5.763 | 9 | residue |
| 0.7031551 d | 5571 | 0.204 | 5.647 | 68 | alias |
| 2.044447 d | 6853 | 0.4 | 5.554 | 22 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1728 b subtracted; 64,586 points over 1459.45 d, white noise 387.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.27378 d | 274.7 | 1.91 | 6.706 | 34 | candidate |
| 96.73905 d | 290.3 | 3.82 | 6.701 | 13 | candidate (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 5, 5.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ; odd/even depths differ by 3.0σ (408 and 144 ppm): an eclipsing binary at 193.4781 d?) |
| 14.55889 d | 100.2 | 3.72 | 6.018 | 94 | candidate (one transit deviates (epoch 34, 5.1σ; another planet's transit or a gap's edge?)) |
| 11.77841 d | 89.1 | 3.76 | 5.932 | 114 | alias |
| 2.461685 d | 95.2 | 0.676 | 5.645 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

