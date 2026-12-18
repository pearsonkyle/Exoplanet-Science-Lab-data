# Kepler-1311

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008022489 | 19 | 29 min, 59 s | 188,229 | 2454954 to 2456424 |

## Kepler-1311 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 112 | folded (SNR 13.8) | — | 0.00773 +0.00032 −0.00034 | 88.10 +0.80 −0.57 | 0.421 +0.105 −0.167 | 12.69 +0.52 −0.54 | 6.131 +0.309 −0.234 | 60 +5 −5 | ok, 112 windows |

Kepler: too shallow to time transit by transit; all 123 transits folded at one period: T0 2455688.06109 ± 0.00534, P 11.1727770 ± 0.000141 d, 58.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.317 +0.025 −0.022 g/cm³, every a/R★ from it): Rp/R★ 0.00794 +0.00049 −0.00054, i 88.58 +0.94 −0.96°, b 0.315 +0.216 −0.209, a/R★ 12.79 +0.32 −0.30.

**Transits and velocities in one fit** (37 velocities: Gaia RVS, 37): the sets are too coarse for this planet: K < 3473 m/s, mass < 40.8 M Jup (95%), e held.

![Kepler-1311 b folded, Kepler](figures/Kepler-1311_b_kepler_fold.svg)

## Kepler-1311 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 493 | folded (SNR 21.2) | — | 0.00744 +0.00026 −0.00027 | 87.44 +1.69 −2.03 | 0.210 +0.158 −0.139 | 4.66 +0.14 −0.17 | 4.091 +0.136 −0.144 | 55 +4 −4 | ok, 245 windows |

Kepler: too shallow to time transit by transit; all 533 transits folded at one period: T0 2455688.69836 ± 0.00359, P 2.5357387 ± 0.0000215 d, 53.8 ppm in the fold.

Kepler fit: 245 of 490 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.317 +0.025 −0.022 g/cm³, every a/R★ from it): Rp/R★ 0.00866 +0.00052 −0.00055, i 85.17 +3.08 −2.25°, b 0.405 +0.178 −0.258, a/R★ 4.76 +0.12 −0.11.

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 3249 m/s, mass < 23.25 M Jup (95%), e held.

![Kepler-1311 c folded, Kepler](figures/Kepler-1311_c_kepler_fold.svg)

## Kepler-1311 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 7 | 7 | 2.79 | 0.05270 +0.00045 −0.00043 | 89.45 +0.02 −0.02 | 0.832 +0.010 −0.010 | 87.25 +2.08 −2.12 | 11.167 +0.081 −0.078 | 2777 +48 −46 | ok, 7 windows |

**All missions on one line:** 7 times over 3.2 yr; T0 2455697.919928 ± 0.000701, P 197.51117408 ± 3.4e-4 d; χ²ᵣ 0.6215, scatter 1.817 min (median error 2.79 min). No flag.

![O − C of Kepler-1311 d](figures/Kepler-1311_d_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.317 +0.025 −0.022 g/cm³, every a/R★ from it): Rp/R★ 0.05271 +0.00038 −0.00039, i 89.45 +0.02 −0.02°, b 0.834 +0.010 −0.011, a/R★ 86.77 +2.19 −2.07.

**Transits and velocities in one fit** (37 velocities: Gaia RVS, 37): the sets are too coarse for this planet: K < 4010 m/s, mass < 126.1 M Jup (95%), e held.

![Kepler-1311 d folded, Kepler](figures/Kepler-1311_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1311 b, Kepler-1311 c, Kepler-1311 d subtracted; 187,776 points over 1470.42 d, white noise 138.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.35093 d | 159.3 | 4.95 | 10.82 | 12 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 4, 21.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.7σ; odd/even depths differ by 6.7σ (62 and 258 ppm): an eclipsing binary at 198.7019 d?) |
| 78.45065 d | 105.3 | 7.75 | 10.52 | 16 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 6, 22.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ; odd/even depths differ by 5.1σ (54 and 157 ppm): an eclipsing binary at 156.9013 d?) |
| 63.98537 d | 101.6 | 5.67 | 9.481 | 19 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 7, 22.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.0σ; odd/even depths differ by 5.9σ (178 and 49 ppm): an eclipsing binary at 127.9707 d?) |
| 60.26074 d | 97.95 | 5.33 | 9.168 | 21 | alias (single event: one transit carries 89% of the SNR²; inconsistent depths: χ²/dof 24.3; odd/even depths differ by 4.3σ; odd/even depths differ by 4.2σ (50 and 141 ppm): an eclipsing binary at 120.5215 d?) |
| 35.48142 d | 82.91 | 4.16 | 9.088 | 37 | threshold (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 13, 22.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.9σ (117 and 47 ppm): an eclipsing binary at 70.9628 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

