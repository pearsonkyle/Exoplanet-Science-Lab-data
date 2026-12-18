# Kepler-1869

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63368895 | 9 | 2 min | 162,864 | 2458711 to 2460559 |
| Kepler | kplr007202957 | 21 | 29 min, 59 s | 454,826 | 2454954 to 2456391 |

## Kepler-1869 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 29 | not recovered (fold SNR 2.24) | — | — | — | — | — | — | — | not run |
| Kepler | 138 | folded (SNR 17.5) | — | 0.00957 +0.00031 −0.00030 | 89.30 +0.46 −0.46 | 0.220 +0.139 −0.145 | 17.81 +0.56 −0.58 | 3.423 +0.112 −0.104 | 92 +6 −6 | ok, 141 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.24; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 152 transits folded at one period: T0 2455671.58596 ± 0.00238, P 8.1673842 ± 0.0000469 d, 93.8 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.592 +0.158 −0.145 g/cm³, every a/R★ from it): Rp/R★ 0.00853 +0.00059 −0.00058, i 89.09 +0.61 −0.57°, b 0.285 +0.175 −0.188, a/R★ 17.77 +0.57 −0.56.

**Transits and velocities in one fit** (32 velocities: Gaia RVS, 32): the sets are too coarse for this planet: K < 227.4 m/s, mass < 2.152 M Jup (95%), e held.

![Kepler-1869 b folded, Kepler](figures/Kepler-1869_b_kepler_fold.svg)

## Kepler-1869 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 135 | not recovered (fold SNR 1.81) | — | — | — | — | — | — | — | not run |
| Kepler | 640 | folded (SNR 32) | — | 0.00686 +0.00018 −0.00019 | 88.17 +1.26 −1.28 | 0.202 +0.135 −0.138 | 6.32 +0.17 −0.19 | 2.044 +0.048 −0.054 | 47 +2 −3 | ok, 327 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.81; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 697 transits folded at one period: T0 2455672.36434 ± 0.00155, P 1.7168417 ± 0.00000642 d, 50.1 ppm in the fold.

Kepler fit: 327 of 654 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.592 +0.158 −0.145 g/cm³, every a/R★ from it): Rp/R★ 0.00647 +0.00040 −0.00044, i 87.66 +1.52 −1.66°, b 0.258 +0.177 −0.169, a/R★ 6.28 +0.20 −0.20.

**Transits and velocities in one fit** (33 velocities: Gaia RVS, 33): the sets are too coarse for this planet: K < 242.6 m/s, mass < 1.415 M Jup (95%), e held.

![Kepler-1869 c folded, Kepler](figures/Kepler-1869_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1869 b, Kepler-1869 c subtracted; 162,248 points over 1847.84 d, white noise 882.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.45982 d | 1324 | 3.16 | 12.74 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 23, -4.8σ; another planet's transit or a gap's edge?)) |
| 70.62058 d | 1113 | 3.14 | 12.59 | 3 | alias (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 10, -7.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.7σ; odd/even depths differ by 7.7σ (2028 and 603 ppm): an eclipsing binary at 141.2412 d?) |
| 66.15213 d | 1265 | 2.89 | 12.14 | 2 | candidate (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 24, 5.5σ; another planet's transit or a gap's edge?)) |
| 77.99043 d | 855.5 | 3.14 | 11.97 | 4 | alias (single event: one transit carries 78% of the SNR²; inconsistent depths: χ²/dof 33.2; odd/even depths differ by 6.0σ; odd/even depths differ by 5.5σ (1120 and 235 ppm): an eclipsing binary at 155.9809 d?) |
| 66.84925 d | 1239 | 2.89 | 11.78 | 2 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 24, 5.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1869 b, Kepler-1869 c subtracted; 453,140 points over 1437.39 d, white noise 32.68 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.04. Listed: 98.98737 d (280.1 ppm, SNR 17.18, 12 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.98737 d | 280.1 | 2.46 | 17.18 | 12 | threshold (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 62.0; odd/even depths differ by 11.2σ; odd/even depths differ by 11.3σ (414 and 35 ppm): an eclipsing binary at 197.9747 d?) |
| 89.84835 d | 169.2 | 8.11 | 16.6 | 14 | residue (inconsistent depths: χ²/dof 30.0; odd/even depths differ by 6.8σ; odd/even depths differ by 7.1σ (101 and 245 ppm): an eclipsing binary at 179.6967 d?) |
| 65.9918 d | 195.2 | 2.53 | 16 | 19 | alias (single event: one transit carries 50% of the SNR²; inconsistent depths: χ²/dof 41.8) |
| 1.95404 d | 19.97 | 12.1 | 15.54 | 595 | residue (inconsistent depths: χ²/dof 4.1) |
| 76.22835 d | 159.1 | 6.38 | 14.82 | 14 | threshold (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 24.3; odd/even depths differ by 6.6σ; odd/even depths differ by 6.6σ (238 and 96 ppm): an eclipsing binary at 152.4567 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

