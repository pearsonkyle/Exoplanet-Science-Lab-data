# Kepler-570

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 407001624 | 5 | 2 min | 80,147 | 2460313 to 2460559 |
| Kepler | kplr011134879 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-570 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 29 | not recovered (fold SNR 3.13) | — | — | — | — | — | — | — | not run |
| Kepler | 316 | folded (SNR 96.3) | — | 0.02486 +0.00049 −0.00053 | 87.63 +0.36 −0.32 | 0.552 +0.049 −0.063 | 13.34 +0.59 −0.52 | 2.132 +0.023 −0.021 | 618 +25 −26 | ok, 64 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.13; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 335 transits folded at one period: T0 2455693.57765 ± 0.00184, P 4.3016647 ± 0.0000188 d, 629 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-570 b folded, Kepler](figures/Kepler-570_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-570 b subtracted; 79,678 points over 246.343 d, white noise 12480 ppm; periods 0.5 to 79.195 d; the periodogram's noise floor is SNR 4.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.888319 d | 4948 | 0.747 | 6.34 | 14 | candidate |
| 3.461523 d | 2396 | 1.08 | 5.613 | 33 | candidate |
| 3.709464 d | 1698 | 1.88 | 5.017 | 30 | candidate |
| 28.23082 d | 5705 | 1.18 | 4.887 | 4 | candidate (single event: one transit carries 58% of the SNR²) |
| 4.695311 d | 2283 | 1.1 | 4.74 | 25 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-570 b subtracted; 64,527 points over 1459.45 d, white noise 204.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.0551 d | 199.5 | 4.11 | 8.915 | 14 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 10, 14.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ; odd/even depths differ by 4.6σ (109 and 316 ppm): an eclipsing binary at 184.1102 d?) |
| 21.5485 d | 99.4 | 3.38 | 8.775 | 63 | threshold (inconsistent depths: χ²/dof 2.8) |
| 60.22894 d | 116.1 | 6.56 | 8.661 | 23 | threshold (inconsistent depths: χ²/dof 6.8) |
| 10.77418 d | 64.06 | 3.18 | 7.678 | 125 | alias (inconsistent depths: χ²/dof 2.4; odd/even depths differ by 4.7σ; odd/even depths differ by 4.7σ (25 and 103 ppm): an eclipsing binary at 21.5484 d?) |
| 1.133897 d | 15.14 | 3.45 | 5.849 | 1181 | alias (inconsistent depths: χ²/dof 1.6) |

![Periodogram, Kepler](figures/residual_kepler.svg)

