# Kepler-1315

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271881331 | 2 | 2 min | 34,324 | 2460507 to 2460559 |
| Kepler | kplr009475552 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1315 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 55 | not recovered (fold SNR 1.68) | — | — | — | — | — | — | — | not run |
| Kepler | 1576 | folded (SNR 50.5) | — | 0.01648 +0.00032 −0.00032 | 88.51 +1.04 −1.48 | 0.119 +0.118 −0.083 | 4.62 +0.11 −0.10 | 1.412 +0.030 −0.033 | 271 +11 −11 | ok, 1570 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.68; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1698 transits folded at one period: T0 2455694.49001 ± 0.00121, P 0.8433790 ± 0.00000243 d, 277 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.578 +0.214 −0.191 g/cm³, every a/R★ from it): Rp/R★ 0.01675 +0.00042 −0.00036, i 88.59 +1.00 −1.38°, b 0.114 +0.112 −0.080, a/R★ 4.59 +0.12 −0.12.

**Velocities:** no velocities.

![Kepler-1315 b folded, Kepler](figures/Kepler-1315_b_kepler_fold.svg)

## Kepler-1315 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.62) | — | — | — | — | — | — | — | not run |
| Kepler | 205 | folded (SNR 24.1) | — | 0.01988 +0.00064 −0.00069 | 87.74 +0.19 −0.16 | 0.749 +0.033 −0.041 | 18.98 +0.79 −0.68 | 1.831 +0.087 −0.075 | 395 +26 −27 | ok, 204 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.62; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 220 transits folded at one period: T0 2455696.32949 ± 0.00135, P 6.5660431 ± 0.000021 d, 350 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.578 +0.214 −0.191 g/cm³, every a/R★ from it): Rp/R★ 0.02022 +0.00058 −0.00060, i 87.50 +0.12 −0.11°, b 0.785 +0.022 −0.026, a/R★ 18.04 +0.49 −0.46.

**Velocities:** no velocities.

![Kepler-1315 c folded, Kepler](figures/Kepler-1315_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1315 b, Kepler-1315 c subtracted; 34,119 points over 52.6541 d, white noise 32440 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.97. Listed: 21.70049 d (125000 ppm, SNR 13.91, 2 transits); 7.397233 d (13670 ppm, SNR 9.088, 8 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.70049 d | 125000 | 0.356 | 13.91 | 2 | candidate (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 1, 6.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.7σ; odd/even depths differ by 9.0σ (213950 and 50328 ppm): an eclipsing binary at 43.4010 d?) |
| 13.15192 d | 73600 | 0.871 | 12.57 | 2 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 2, 7.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.7σ; odd/even depths differ by 9.7σ (22102 and 135603 ppm): an eclipsing binary at 26.3038 d?) |
| 18.74018 d | 68280 | 0.955 | 12.22 | 2 | candidate (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 1, 7.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.9σ; odd/even depths differ by 9.9σ (128626 and 17744 ppm): an eclipsing binary at 37.4804 d?) |
| 6.575773 d | 32380 | 0.943 | 10.24 | 6 | residue (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 5, 11.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.0σ; odd/even depths differ by 8.0σ (69693 and 15039 ppm): an eclipsing binary at 13.1515 d?) |
| 7.397233 d | 13670 | 3.38 | 9.088 | 8 | candidate (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 5, 7.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1315 b, Kepler-1315 c subtracted; 64,589 points over 1459.45 d, white noise 317.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 45.18557 d | 267.5 | 1.31 | 6.509 | 21 | candidate |
| 46.39347 d | 154.1 | 3.82 | 6.217 | 27 | candidate |
| 0.5393811 d | 53.25 | 0.256 | 5.252 | 0 |  (0 transits with data) |
| 0.7156302 d | 54.22 | 0.308 | 5.058 | 0 |  (0 transits with data) |
| 0.9836696 d | 36.88 | 0.902 | 5.05 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

