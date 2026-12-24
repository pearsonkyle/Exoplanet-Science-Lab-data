# Kepler-629

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122063843 | 9 | 30 min, 10 min, 2 min | 85,877 | 2458683 to 2460533 |
| Kepler | kplr004827723 | 17 | 29 min, 59 s | 86,927 | 2454954 to 2456424 |

## Kepler-629 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 28 | not recovered (fold SNR 1.94) | — | — | — | — | — | — | — | not run |
| Kepler | 169 | folded (SNR 46.3) | — | 0.01377 +0.00021 −0.00023 | 89.66 +0.23 −0.35 | 0.107 +0.105 −0.074 | 17.95 +0.29 −0.32 | 3.091 +0.045 −0.036 | 189 +6 −6 | ok, 170 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.94; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 189 transits folded at one period: T0 2455691.88123 ± 0.00263, P 7.2386391 ± 0.0000448 d, 200 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-629 b folded, Kepler](figures/Kepler-629_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-629 b subtracted; 85,394 points over 1849.77 d, white noise 3976 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.39069 d | 56160 | 0.981 | 13.86 | 0 |  (0 transits with data) |
| 80.48251 d | 28790 | 0.262 | 11.41 | 0 |  (0 transits with data) |
| 81.96884 d | 25500 | 0.289 | 10.2 | 0 |  (0 transits with data) |
| 93.71024 d | 23130 | 0.289 | 10.04 | 0 |  (0 transits with data) |
| 65.26343 d | 19000 | 0.455 | 9.845 | 0 |  (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-629 b subtracted; 86,587 points over 1470.42 d, white noise 124.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.01. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.62619 d | 151.3 | 5.19 | 13.98 | 16 | residue (inconsistent depths: χ²/dof 12.6; odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (183 and 109 ppm): an eclipsing binary at 159.2524 d?; secondary eclipse at phase 0.273, 57% of the transit's depth (SNR 8.4): a companion that bright is a star (eclipsing binary)) |
| 21.7095 d | 59.33 | 8.64 | 13.59 | 59 | residue (inconsistent depths: χ²/dof 9.6; odd/even depths differ by 3.1σ; odd/even depths differ by 3.0σ (47 and 74 ppm): an eclipsing binary at 43.4190 d?; secondary eclipse at phase 0.689, 57% of the transit's depth (SNR 7.7): a companion that bright is a star (eclipsing binary)) |
| 43.41951 d | 77.45 | 7.95 | 11.56 | 28 | residue (inconsistent depths: χ²/dof 12.7; secondary eclipse at phase 0.342, 62% of the transit's depth (SNR 7.8): a companion that bright is a star (eclipsing binary)) |
| 10.85542 d | 32.54 | 8.04 | 10.18 | 119 | residue (inconsistent depths: χ²/dof 6.1; odd/even depths differ by 8.7σ; odd/even depths differ by 8.7σ (5 and 61 ppm): an eclipsing binary at 21.7108 d?) |
| 57.93975 d | 81.08 | 6.58 | 9.81 | 22 | residue (inconsistent depths: χ²/dof 11.1; secondary eclipse at phase 0.879, 90% of the transit's depth (SNR 9.1): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)
