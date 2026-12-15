# Kepler-1732

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137547023 | 2 | 2 min | 36,064 | 2460313 to 2460367 |
| Kepler | kplr002164169 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1732 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.52) | — | — | — | — | — | — | — | not run |
| Kepler | 43 | folded (SNR 27.3) | — | 0.02487 +0.00063 −0.00061 | 88.70 +0.15 −0.14 | 0.714 +0.038 −0.045 | 31.39 +1.86 −1.67 | 5.783 +0.123 −0.102 | 618 +32 −30 | ok, 43 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.52; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 46 transits folded at one period: T0 2455710.05080 ± 0.00488, P 32.3124459 ± 0.000374 d, 526 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1732 b folded, Kepler](figures/Kepler-1732_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1732 b subtracted; 35,868 points over 54.5766 d, white noise 23160 ppm; periods 0.5 to 27.288 d; the periodogram's noise floor is SNR 3.21. Listed: 27.31078 d (13660 ppm, SNR 7.778, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.31078 d | 13660 | 3.32 | 7.778 | 2 | candidate (single event: one transit carries 84% of the SNR²) |
| 22.30175 d | 11580 | 3.22 | 7.52 | 3 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 1, -2.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.3σ (4095 and 15136 ppm): an eclipsing binary at 44.6035 d?) |
| 26.09032 d | 14070 | 3.12 | 7.439 | 2 | alias (single event: one transit carries 90% of the SNR²; odd/even depths differ by 3.4σ (-5464 and 14297 ppm): an eclipsing binary at 52.1806 d?) |
| 20.63298 d | 11930 | 2.88 | 7.351 | 3 | alias (single event: one transit carries 84% of the SNR²) |
| 14.07962 d | 14340 | 2.76 | 7.286 | 3 | alias (single event: one transit carries 90% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1732 b subtracted; 64,582 points over 1459.45 d, white noise 388.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.89329 d | 145.8 | 2.28 | 5.471 | 56 | candidate |
| 5.102107 d | 78.26 | 1.62 | 5.399 | 259 | alias |
| 13.33859 d | 134.3 | 1.46 | 5.359 | 91 | candidate |
| 4.738995 d | 102.2 | 0.869 | 5.344 | 0 |  (0 transits with data) |
| 26.10756 d | 160.5 | 1.95 | 5.295 | 49 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

