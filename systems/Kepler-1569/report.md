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

**TESS:** Kepler-1569 b subtracted; 62,081 points over 1849.77 d, white noise 8777 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 23.2. Listed: 92.51214 d (209900 ppm, SNR 51.46, 2 transits); 53.99976 d (28670 ppm, SNR 27.41, 4 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 55.86564 d | 237800 | 2.9 | 58.88 | 1 | alias (1 transit with data; odd/even depths differ by 50.2σ (19609 and 248277 ppm): an eclipsing binary at 111.7313 d?) |
| 92.51214 d | 209900 | 1.79 | 51.46 | 2 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 12, -19.1σ; another planet's transit or a gap's edge?)) |
| 61.67476 d | 209900 | 1.79 | 51.46 | 2 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 18, -19.1σ; another planet's transit or a gap's edge?)) |
| 87.69839 d | 79820 | 4.14 | 39.6 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 42.6σ; another planet's transit or a gap's edge?)) |
| 57.31696 d | 74470 | 4.14 | 36.97 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 44.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1569 b subtracted; 64,569 points over 1459.45 d, white noise 223.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Listed: 10.09908 d (83.98 ppm, SNR 9.112, 129 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.09908 d | 83.98 | 3.01 | 9.112 | 129 | threshold |
| 20.19803 d | 99.31 | 3 | 7.532 | 64 | alias |
| 5.049432 d | 40.59 | 3.19 | 6.449 | 263 | alias (odd/even depths differ by 6.3σ; odd/even depths differ by 5.8σ (8 and 81 ppm): an eclipsing binary at 10.0989 d?) |
| 3.366339 d | 31.89 | 2.96 | 5.995 | 394 | alias |
| 40.39506 d | 122 | 2.7 | 5.889 | 29 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)
