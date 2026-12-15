# Kepler-1569

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137488218 | 8 | 30 min, 10 min, 2 min, 3 min | 62,412 | 2458683 to 2460533 |
| Kepler | kplr001724719 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1569 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 36 | not recovered (fold SNR 2.81) | — | — | — | — | — | — | — | not run |
| Kepler | 231 | folded (SNR 14.6) | — | 0.01034 +0.00040 −0.00042 | 87.53 +0.96 −0.63 | 0.502 +0.096 −0.173 | 11.66 +0.82 −0.67 | 3.325 +0.171 −0.135 | 107 +8 −8 | ok, 230 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.81; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 250 transits folded at one period: T0 2455696.12486 ± 0.00291, P 5.7918078 ± 0.00004 d, 95.7 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1569 b folded, Kepler](figures/Kepler-1569_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1569 b subtracted; 62,072 points over 1849.77 d, white noise 8777 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 23.4. Listed: 92.51214 d (209100 ppm, SNR 51.91, 2 transits); 54.00102 d (31070 ppm, SNR 27.76, 4 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 55.86564 d | 237800 | 2.9 | 59.55 | 1 | alias (1 transit with data; odd/even depths differ by 50.8σ (19618 and 248281 ppm): an eclipsing binary at 111.7313 d?) |
| 92.51214 d | 209100 | 1.79 | 51.91 | 2 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 12, -19.4σ; another planet's transit or a gap's edge?)) |
| 61.67476 d | 209100 | 1.79 | 51.91 | 2 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 18, -19.4σ; another planet's transit or a gap's edge?)) |
| 87.69839 d | 79820 | 4.14 | 40.04 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 43.0σ; another planet's transit or a gap's edge?)) |
| 57.31698 d | 73760 | 4.14 | 37.2 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 44.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1569 b subtracted; 64,567 points over 1459.45 d, white noise 223.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Listed: 10.09908 d (84.05 ppm, SNR 9.119, 129 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.09908 d | 84.05 | 3.01 | 9.119 | 129 | threshold |
| 20.19803 d | 99.35 | 3 | 7.535 | 64 | alias |
| 5.049432 d | 40.66 | 3.19 | 6.46 | 263 | alias (odd/even depths differ by 6.3σ; odd/even depths differ by 5.8σ (8 and 81 ppm): an eclipsing binary at 10.0989 d?) |
| 3.366339 d | 31.9 | 2.96 | 5.998 | 394 | alias |
| 91.94875 d | 111.1 | 6.56 | 5.89 | 14 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

