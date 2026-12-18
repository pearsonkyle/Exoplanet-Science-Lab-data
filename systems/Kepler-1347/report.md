# Kepler-1347

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 172422725 | 9 | 30 min, 10 min, 2 min | 87,538 | 2458683 to 2460559 |
| Kepler | kplr005652893 | 17 | 29 min | 64,798 | 2454965 to 2456424 |

## Kepler-1347 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 4.18) | — | — | — | — | — | — | — | not run |
| Kepler | 93 | folded (SNR 17.9) | — | 0.01165 +0.00042 −0.00043 | 89.28 +0.34 −0.26 | 0.371 +0.116 −0.172 | 29.33 +1.06 −1.26 | 3.428 +0.130 −0.132 | 136 +10 −10 | ok, 92 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.18; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 105 transits folded at one period: T0 2455694.46524 ± 0.00288, P 14.0095584 ± 0.0000957 d, 128 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (28 velocities: Gaia RVS, 28): the sets are too coarse for this planet: K < 5233 m/s, mass < 56.25 M Jup (95%), e held.

![Kepler-1347 b folded, Kepler](figures/Kepler-1347_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1347 b subtracted; 87,126 points over 1875.84 d, white noise 5590 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 10.5. Listed: 97.90691 d (27110 ppm, SNR 25.17, 2 transits); 92.77027 d (25270 ppm, SNR 25.06, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.90691 d | 27110 | 4.43 | 25.17 | 2 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 22.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 27.5σ; odd/even depths differ by 27.6σ (7598 and 71844 ppm): an eclipsing binary at 195.8138 d?) |
| 92.77027 d | 25270 | 4.43 | 25.06 | 2 | threshold (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, 23.8σ; another planet's transit or a gap's edge?)) |
| 88.99169 d | 20200 | 4.87 | 22.08 | 3 | threshold (single event: one transit carries 97% of the SNR²; inconsistent depths: χ²/dof 435.8) |
| 74.2153 d | 13280 | 4.09 | 18.65 | 3 | threshold (single event: one transit carries 96% of the SNR²; inconsistent depths: χ²/dof 500.5; odd/even depths differ by 4.7σ; odd/even depths differ by 4.5σ (8873 and 15666 ppm): an eclipsing binary at 148.4306 d?) |
| 85.6341 d | 14030 | 3.44 | 17.83 | 3 | threshold (single event: one transit carries 96% of the SNR²; inconsistent depths: χ²/dof 484.8; odd/even depths differ by 30.8σ; odd/even depths differ by 30.9σ (4795 and 77955 ppm): an eclipsing binary at 171.2682 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1347 b subtracted; 64,574 points over 1459.45 d, white noise 159.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 61.97937 d | 149 | 1.52 | 6.256 | 18 | candidate |
| 3.751323 d | 56.64 | 0.506 | 6.066 | 0 |  (0 transits with data) |
| 9.31777 d | 58.77 | 1.03 | 5.666 | 13 | alias |
| 4.68558 d | 39.01 | 1.1 | 5.579 | 68 | alias |
| 7.526778 d | 51.8 | 0.962 | 5.444 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

