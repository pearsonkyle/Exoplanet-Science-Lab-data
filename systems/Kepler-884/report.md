# Kepler-884

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26657091 | 12 | 30 min, 10 min, 3 min, 2 min | 113,712 | 2458683 to 2460584 |
| Kepler | kplr011764462 | 17 | 29 min, 59 s | 115,438 | 2454954 to 2456424 |

## Kepler-884 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 53 | not recovered (fold SNR 2.19) | — | — | — | — | — | — | — | not run |
| Kepler | 216 | folded (SNR 31.4) | — | 0.01189 +0.00028 −0.00027 | 87.59 +0.26 −0.25 | 0.600 +0.046 −0.049 | 14.28 +0.50 −0.45 | 2.485 +0.064 −0.078 | 141 +7 −6 | ok, 224 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.19; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 243 transits folded at one period: T0 2455687.68655 ± 0.00212, P 5.6992029 ± 0.0000285 d, 133 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (20 velocities: Gaia RVS, 20): the amplitude is not measured: K < 6585 m/s, mass < 59.17 M Jup (95%), e held.

![Kepler-884 b folded, Kepler](figures/Kepler-884_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-884 b subtracted; 113,127 points over 1900.97 d, white noise 8184 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.01. Listed: 84.24957 d (56540 ppm, SNR 11.68, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.66764 d | 53290 | 0.551 | 11.96 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 11, -3.5σ; another planet's transit or a gap's edge?)) |
| 84.24957 d | 56540 | 0.438 | 11.68 | 2 | candidate (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 13, -3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.8σ (25023 and 73045 ppm): an eclipsing binary at 168.4991 d?) |
| 85.30766 d | 44570 | 0.515 | 10.97 | 3 | candidate (single event: one transit carries 91% of the SNR²; inconsistent depths: χ²/dof 21.5; odd/even depths differ by 6.2σ; odd/even depths differ by 6.3σ (69221 and 18406 ppm): an eclipsing binary at 170.6153 d?) |
| 71.80084 d | 14050 | 3.42 | 7.774 | 3 | candidate |
| 67.50777 d | 14050 | 4.41 | 7.737 | 3 | candidate (single event: one transit carries 54% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-884 b subtracted; 115,112 points over 1470.42 d, white noise 111.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.781619 d | 63.05 | 0.19 | 6.066 | 13 | alias |
| 14.92429 d | 37.54 | 2.69 | 5.894 | 89 | candidate |
| 1.09832 d | 29.34 | 0.286 | 5.6 | 33 | alias |
| 3.09106 d | 27.94 | 0.829 | 5.424 | 12 | candidate |
| 4.712069 d | 32.23 | 0.954 | 5.392 | 8 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

