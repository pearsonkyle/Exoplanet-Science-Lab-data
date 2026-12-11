# Kepler-1021

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271537790 | 2 | 2 min | 36,548 | 2460507 to 2460559 |
| Kepler | kplr007045496 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1021 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.58) | — | — | — | — | — | — | — | not run |
| Kepler | 98 | folded (SNR 30.8) | — | 0.02569 +0.00111 −0.00110 | 88.40 +0.30 −0.27 | 0.732 +0.055 −0.080 | 26.21 +2.56 −2.20 | 2.829 +0.085 −0.095 | 660 +58 −55 | ok, 92 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.58; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 108 transits folded at one period: T0 2455694.12342 ± 0.00216, P 13.4747521 ± 0.000069 d, 570 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1021 b folded, Kepler](figures/Kepler-1021_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1021 b subtracted; 36,402 points over 52.6539 d, white noise 36560 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.616499 d | 15730 | 0.983 | 6.724 | 10 | candidate |
| 4.077351 d | 20020 | 0.319 | 5.55 | 13 | candidate |
| 0.865642 d | 6588 | 0.613 | 5.466 | 61 | candidate |
| 0.7862478 d | 6674 | 0.503 | 5.228 | 66 | candidate |
| 6.778921 d | 14670 | 0.835 | 5.135 | 8 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1021 b subtracted; 64,539 points over 1459.45 d, white noise 351 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.58. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.30676 d | 315.2 | 4.67 | 10.18 | 18 | threshold (inconsistent depths: χ²/dof 13.4) |
| 60.19349 d | 243.9 | 5.94 | 9.912 | 22 | threshold (inconsistent depths: χ²/dof 15.0; odd/even depths differ by 4.6σ; odd/even depths differ by 4.5σ (136 and 358 ppm): an eclipsing binary at 120.3870 d?) |
| 81.9203 d | 245.2 | 6.59 | 9.479 | 18 | threshold (inconsistent depths: χ²/dof 18.9) |
| 42.20189 d | 202 | 6.14 | 9.449 | 29 | threshold (inconsistent depths: χ²/dof 10.9; odd/even depths differ by 3.3σ; odd/even depths differ by 3.4σ (132 and 278 ppm): an eclipsing binary at 84.4038 d?) |
| 84.40618 d | 382 | 3.56 | 9.436 | 14 | alias (single event: one transit carries 64% of the SNR²; inconsistent depths: χ²/dof 13.3; odd/even depths differ by 6.7σ; odd/even depths differ by 6.7σ (693 and 146 ppm): an eclipsing binary at 168.8124 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

