# Kepler-1894

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27531854 | 4 | 2 min | 67,678 | 2460368 to 2460584 |
| Kepler | kplr011618601 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1894 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 35 | not recovered (fold SNR 4.87) | — | — | — | — | — | — | — | not run |
| Kepler | 484 | folded (SNR 11.6) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.87; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 521 transits folded at one period: T0 2455695.33048 ± 0.00187, P 2.7626200 ± 0.0000123 d, 135 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Kepler-1894 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 2.37) | — | — | — | — | — | — | — | not run |
| Kepler | 266 | folded (SNR 9.4) | — | 0.01240 +0.00075 −0.00069 | 88.83 +0.76 −0.68 | 0.329 +0.167 −0.217 | 15.75 +0.91 −0.91 | 2.300 +0.194 −0.124 | 154 +19 −17 | ok, 250 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.37; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 287 transits folded at one period: T0 2455695.84557 ± 0.00251, P 5.0536690 ± 0.0000302 d, 141 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1894 c folded, Kepler](figures/Kepler-1894_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1894 b, Kepler-1894 c subtracted; 67,337 points over 216.64 d, white noise 35550 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 4.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.12592 d | 38810 | 0.519 | 7.206 | 4 | candidate (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 7, 5.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.6σ; odd/even depths differ by 6.6σ (97985 and 18479 ppm): an eclipsing binary at 44.2518 d?) |
| 14.48984 d | 21090 | 0.848 | 6.599 | 7 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 12, 4.7σ; another planet's transit or a gap's edge?)) |
| 12.41078 d | 22220 | 0.85 | 6.339 | 6 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 14, 5.2σ; another planet's transit or a gap's edge?)) |
| 8.267669 d | 17990 | 0.683 | 6.336 | 11 | alias (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 21, 6.9σ; another planet's transit or a gap's edge?)) |
| 11.46595 d | 24590 | 0.43 | 6.224 | 10 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 15, 7.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 3.9σ (43017 and 11553 ppm): an eclipsing binary at 22.9319 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1894 b, Kepler-1894 c subtracted; 64,569 points over 1459.45 d, white noise 463.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.96019 d | 229 | 1.57 | 5.972 | 56 | candidate |
| 12.19873 d | 169 | 1.36 | 5.537 | 78 | candidate |
| 0.9693807 d | 88.72 | 0.347 | 5.269 | 0 |  (0 transits with data) |
| 2.355109 d | 108 | 0.504 | 4.995 | 0 |  (0 transits with data) |
| 1.390197 d | 72.29 | 0.609 | 4.767 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

