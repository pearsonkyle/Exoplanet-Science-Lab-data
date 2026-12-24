# Kepler-233

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27843776 | 5 | 2 min | 84,543 | 2460313 to 2460584 |
| Kepler | kplr012470844 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-233 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 3.15) | — | — | — | — | — | — | — | not run |
| Kepler | 159 | folded (SNR 43.3) | — | 0.03510 +0.00097 −0.00219 | 86.03 +1.22 −0.53 | 0.868 +0.027 −0.116 | 12.55 +3.25 −1.13 | 2.929 +0.076 −0.073 | 1232 +69 −149 | ok, 153 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.15; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 172 transits folded at one period: T0 2455693.42389 ± 0.00222, P 8.4723963 ± 0.0000447 d, 925 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-233 b folded, Kepler](figures/Kepler-233_b_kepler_fold.svg)

## Kepler-233 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.02) | — | — | — | — | — | — | — | not run |
| Kepler | 22 | folded (SNR 13.3) | — | 0.02462 +0.00156 −0.00120 | 89.66 +0.22 −0.26 | 0.498 +0.219 −0.299 | 83.77 +10.88 −16.48 | 4.953 +0.177 −0.200 | 606 +79 −58 | ok, 22 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.02; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 24 transits folded at one period: T0 2455678.78782 ± 0.00342, P 60.4191138 ± 0.00049 d, 630 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-233 c folded, Kepler](figures/Kepler-233_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-233 b, Kepler-233 c subtracted; 84,133 points over 271.475 d, white noise 30390 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 4.75. Listed: 40.96646 d (32670 ppm, SNR 10.23, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.96646 d | 32670 | 6.32 | 10.23 | 2 | candidate (single event: one transit carries 95% of the SNR²) |
| 72.45773 d | 23510 | 2.89 | 9.215 | 2 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 1, -3.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.8σ (10510 and 35201 ppm): an eclipsing binary at 144.9155 d?) |
| 43.34633 d | 17860 | 4.4 | 9.012 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, 3.6σ; another planet's transit or a gap's edge?)) |
| 51.08316 d | 19720 | 3.73 | 9.005 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 0, 4.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.5σ; odd/even depths differ by 5.6σ (9069 and 34087 ppm): an eclipsing binary at 102.1663 d?) |
| 33.96145 d | 17630 | 3.1 | 7.546 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 4.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.8σ; odd/even depths differ by 6.8σ (2768 and 34647 ppm): an eclipsing binary at 67.9229 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-233 b, Kepler-233 c subtracted; 64,574 points over 1459.45 d, white noise 554.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.16802 d | 286.8 | 1.65 | 5.712 | 44 | candidate |
| 11.61517 d | 181.5 | 1.51 | 5.582 | 111 | candidate |
| 5.534452 d | 143 | 1.1 | 5.451 | 46 | candidate |
| 1.99307 d | 122.1 | 0.539 | 5.431 | 0 |  (0 transits with data) |
| 4.413533 d | 170.9 | 0.644 | 5.411 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)
