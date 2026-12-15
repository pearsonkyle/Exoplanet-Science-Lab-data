# Kepler-1779

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 239309962 | 2 | 2 min | 33,388 | 2460507 to 2460559 |
| Kepler | kplr009244756 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1779 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.12) | — | — | — | — | — | — | — | not run |
| Kepler | 84 | folded (SNR 31.3) | — | 0.02369 +0.00048 −0.00045 | 89.80 +0.14 −0.19 | 0.088 +0.080 −0.062 | 24.58 +0.66 −0.48 | 5.168 +0.101 −0.146 | 561 +23 −21 | ok, 83 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.12; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 89 transits folded at one period: T0 2455697.15944 ± 0.00461, P 16.3435213 ± 0.000179 d, 568 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1779 b folded, Kepler](figures/Kepler-1779_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1779 b subtracted; 33,197 points over 52.6543 d, white noise 29940 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.95. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.069588 d | 12350 | 0.812 | 5.241 | 8 | candidate |
| 12.13361 d | 20150 | 0.77 | 5.118 | 3 | candidate |
| 3.558826 d | 4879 | 2.92 | 5.071 | 14 | candidate |
| 3.982869 d | 8861 | 0.973 | 5.018 | 12 | candidate |
| 0.9283103 d | 3477 | 1.54 | 5.005 | 49 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1779 b subtracted; 64,576 points over 1459.45 d, white noise 462.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.22914 d | 311.5 | 6.41 | 8.989 | 18 | threshold (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 0, 12.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.2σ (194 and 415 ppm): an eclipsing binary at 154.4583 d?) |
| 88.90122 d | 376.9 | 5.98 | 8.986 | 14 | threshold (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 0, 12.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ; odd/even depths differ by 5.2σ (164 and 596 ppm): an eclipsing binary at 177.8024 d?) |
| 47.67127 d | 258.6 | 5.02 | 8.243 | 29 | threshold (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 9.4) |
| 93.95721 d | 315.1 | 6.3 | 8.07 | 15 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 0, 12.8σ; another planet's transit or a gap's edge?)) |
| 75.78431 d | 254.7 | 7.47 | 7.997 | 18 | candidate (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 0, 13.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.1σ (113 and 370 ppm): an eclipsing binary at 151.5686 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

