# Kepler-1482

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 279917678 | 12 | 30 min, 2 min | 168,188 | 2458683 to 2460559 |
| Kepler | kplr011125797 | 14 | 29 min | 51,502 | 2454965 to 2456424 |

## Kepler-1482 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 3.24) | — | — | — | — | — | — | — | not run |
| Kepler | 86 | folded (SNR 11.4) | — | 0.01147 +0.00101 −0.00096 | 88.60 +0.47 −0.35 | 0.640 +0.110 −0.204 | 25.92 +2.32 −2.01 | 2.810 +0.375 −0.298 | 132 +24 −21 | ok, 40 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.24; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 96 transits folded at one period: T0 2455699.67935 ± 0.00229, P 12.2537455 ± 0.0000665 d, 117 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1482 b folded, Kepler](figures/Kepler-1482_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1482 b subtracted; 167,405 points over 1875.84 d, white noise 6784 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.83. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.38493 d | 5357 | 1.61 | 6.873 | 3 | candidate |
| 78.63902 d | 3472 | 1.76 | 6.661 | 5 | candidate |
| 97.49865 d | 4800 | 1.76 | 6.534 | 2 | candidate (single event: one transit carries 50% of the SNR²) |
| 92.9958 d | 5801 | 2.25 | 6.179 | 2 | candidate (single event: one transit carries 57% of the SNR²; odd/even depths differ by 3.3σ; odd/even depths differ by 3.4σ (4637 and 14285 ppm): an eclipsing binary at 185.9916 d?) |
| 64.59446 d | 3303 | 1.76 | 5.984 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1482 b subtracted; 51,330 points over 1459.45 d, white noise 164.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.23. Listed: 58.12649 d (180.7 ppm, SNR 10.97, 19 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 58.12649 d | 180.7 | 4.11 | 10.97 | 19 | threshold |
| 29.06303 d | 115.9 | 3.85 | 9.483 | 38 | alias (inconsistent depths: χ²/dof 2.3; odd/even depths differ by 6.1σ; odd/even depths differ by 6.0σ (189 and 42 ppm): an eclipsing binary at 58.1261 d?) |
| 87.19128 d | 172.8 | 3.48 | 7.684 | 12 | alias |
| 43.59569 d | 112.6 | 3.74 | 7.336 | 24 | threshold (odd/even depths differ by 3.2σ; odd/even depths differ by 3.1σ (69 and 165 ppm): an eclipsing binary at 87.1914 d?) |
| 14.53172 d | 55.89 | 4.22 | 6.779 | 74 | alias (inconsistent depths: χ²/dof 2.5; odd/even depths differ by 6.5σ; odd/even depths differ by 5.2σ (23 and 109 ppm): an eclipsing binary at 29.0634 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

