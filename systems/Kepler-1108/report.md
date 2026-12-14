# Kepler-1108

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272083644 | 2 | 2 min | 34,190 | 2460507 to 2460559 |
| Kepler | kplr009415108 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1108 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 2.48) | — | — | — | — | — | — | — | not run |
| Kepler | 299 | folded (SNR 22.9) | — | 0.01450 +0.00084 −0.00076 | 88.01 +1.17 −0.83 | 0.467 +0.142 −0.261 | 13.36 +1.06 −1.11 | 2.310 +0.143 −0.119 | 210 +25 −21 | ok, 110 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.48; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 321 transits folded at one period: T0 2455693.68794 ± 0.00177, P 4.5100531 ± 0.000019 d, 244 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1108 b folded, Kepler](figures/Kepler-1108_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1108 b subtracted; 34,000 points over 52.6541 d, white noise 21630 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.904383 d | 15060 | 0.257 | 5.608 | 12 | candidate |
| 9.342022 d | 8521 | 1.56 | 5.297 | 5 | candidate |
| 2.069302 d | 6662 | 0.552 | 5.151 | 23 | alias |
| 3.650601 d | 10020 | 0.466 | 5.13 | 12 | candidate |
| 1.311588 d | 6448 | 0.337 | 5.016 | 38 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1108 b subtracted; 64,580 points over 1459.45 d, white noise 321.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.05325 d | 108.1 | 7.17 | 9.634 | 74 | residue (inconsistent depths: χ²/dof 3.0) |
| 36.10471 d | 154.7 | 5.19 | 8.006 | 35 | alias (inconsistent depths: χ²/dof 3.1) |
| 54.15959 d | 155.9 | 6.02 | 7.391 | 25 | residue |
| 85.35905 d | 213.2 | 4.67 | 7.056 | 15 | alias (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 7.4; odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (353 and 126 ppm): an eclipsing binary at 170.7181 d?) |
| 9.019627 d | 58.21 | 6.01 | 6.67 | 147 | residue (inconsistent depths: χ²/dof 3.0; odd/even depths differ by 5.4σ; odd/even depths differ by 5.7σ (110 and 10 ppm): an eclipsing binary at 18.0393 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

