# Kepler-992

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164723619 | 11 | 30 min, 2 min | 152,127 | 2458683 to 2460559 |
| Kepler | kplr010454632 | 18 | 29 min | 65,262 | 2454954 to 2456424 |

## Kepler-992 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 3.23) | — | — | — | — | — | — | — | not run |
| Kepler | 68 | folded (SNR 34.1) | — | 0.01582 +0.00035 −0.00039 | 89.27 +0.13 −0.10 | 0.501 +0.058 −0.075 | 39.60 +1.45 −1.29 | 3.432 +0.083 −0.074 | 250 +11 −12 | ok, 68 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.23; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 73 transits folded at one period: T0 2455682.95518 ± 0.00287, P 20.1604136 ± 0.000136 d, 240 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (33 velocities: Gaia RVS, 33): the sets are too coarse for this planet: K < 3487 m/s, mass < 41.94 M Jup (95%), e held.

![Kepler-992 b folded, Kepler](figures/Kepler-992_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-992 b subtracted; 151,448 points over 1875.84 d, white noise 5031 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.81. Listed: 84.50755 d (8761 ppm, SNR 10.09, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.50755 d | 8761 | 1.9 | 10.09 | 2 | candidate (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 0, -4.9σ; another planet's transit or a gap's edge?)) |
| 90.68952 d | 7075 | 1.71 | 9.462 | 2 | candidate (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 3, 6.3σ; another planet's transit or a gap's edge?)) |
| 86.88114 d | 5965 | 1.73 | 8.912 | 2 | candidate (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 3, 7.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.5σ; odd/even depths differ by 8.5σ (14991 and 2413 ppm): an eclipsing binary at 173.7623 d?) |
| 91.78016 d | 4086 | 2.24 | 8.714 | 3 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 3, 8.5σ; another planet's transit or a gap's edge?)) |
| 85.80079 d | 5474 | 1.89 | 8.523 | 2 | candidate (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 3, 7.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.8σ; odd/even depths differ by 8.7σ (14586 and 2053 ppm): an eclipsing binary at 171.6016 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-992 b subtracted; 64,986 points over 1470.42 d, white noise 130.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.65093 d | 85.57 | 6.27 | 8.144 | 16 | residue (inconsistent depths: χ²/dof 6.8) |
| 60.86486 d | 92.21 | 3.8 | 7.948 | 22 | threshold (inconsistent depths: χ²/dof 5.7) |
| 90.70423 d | 106.9 | 3 | 7.166 | 16 | residue (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 6.5; odd/even depths differ by 5.4σ; odd/even depths differ by 5.4σ (183 and 25 ppm): an eclipsing binary at 181.4085 d?) |
| 42.59964 d | 67.64 | 3.67 | 7.057 | 33 | candidate (inconsistent depths: χ²/dof 5.6) |
| 45.57136 d | 51.96 | 6.19 | 6.691 | 30 | candidate (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 6.5; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (76 and 28 ppm): an eclipsing binary at 91.1427 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

