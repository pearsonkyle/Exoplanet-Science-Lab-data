# Kepler-145

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159721091 | 8 | 30 min, 2 min | 128,699 | 2458711 to 2460559 |
| Kepler | kplr008494142 | 38 | 29 min, 59 s | 1,290,282 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 8 sectors; 5-95 % range 2.46 ppt. ZTF g: no period in 1 seasons, rms beyond its errors 41.92 mmag (an upper bound).

## Kepler-145 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 1.32) | — | — | — | — | — | — | — | not run |
| Kepler | 55 | folded (SNR 24.3) | — | 0.01206 +0.00036 −0.00035 | 87.60 +0.14 −0.15 | 0.865 +0.014 −0.016 | 20.61 +0.90 −0.84 | 4.469 +0.115 −0.091 | 146 +9 −8 | ok, 55 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.32; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 61 transits folded at one period: T0 2455695.99939 ± 0.00399, P 22.9506865 ± 0.000216 d, 109 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.330 +0.045 −0.039 g/cm³, every a/R★ from it): Rp/R★ 0.01158 +0.00062 −0.00072, i 87.66 +0.15 −0.15°, b 0.858 +0.019 −0.028, a/R★ 20.94 +0.91 −0.86.

**Transits and velocities in one fit** (41 velocities: Gaia RVS, 41): the sets are too coarse for this planet: K < 1615 m/s, mass < 25.47 M Jup (95%), e held.

![Kepler-145 b folded, Kepler](figures/Kepler-145_b_kepler_fold.svg)

## Kepler-145 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 6.14) | — | — | — | — | — | — | — | not run |
| Kepler | 31 | 30 | 6.01 | 0.01868 +0.00023 −0.00021 | 89.32 +0.28 −0.18 | 0.379 +0.078 −0.145 | 31.93 +1.56 −1.25 | 9.701 +0.042 −0.035 | 349 +9 −8 | ok, 30 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.14; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 21 windows (the model integrates over the longer exposure).

**All missions on one line:** 30 times over 3.8 yr; T0 2455765.650419 ± 0.000848, P 42.88249634 ± 1.1e-4 d; χ²ᵣ 1.452, scatter 9.308 min (median error 6.01 min). No flag.

No period stands out in the O − C.

Period change (not significant): 2941 ± 18700 ms/yr (ΔBIC 3.365).

![O − C of Kepler-145 c](figures/Kepler-145_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.330 +0.045 −0.039 g/cm³, every a/R★ from it): Rp/R★ 0.01892 +0.00024 −0.00027, i 89.28 +0.22 −0.18°, b 0.401 +0.080 −0.109, a/R★ 31.77 +1.38 −1.31.

**Transits and velocities in one fit** (41 velocities: Gaia RVS, 41): the sets are too coarse for this planet: K < 1519 m/s, mass < 30.21 M Jup (95%), e held.

![Kepler-145 c folded, Kepler](figures/Kepler-145_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-145 b, Kepler-145 c subtracted; 128,193 points over 1847.8 d, white noise 2532 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.95. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.27459 d | 900.5 | 11.5 | 8.084 | 2 | candidate (single event: one transit carries 83% of the SNR²) |
| 81.51259 d | 1762 | 2.32 | 8.066 | 2 | candidate (single event: one transit carries 57% of the SNR²) |
| 74.71939 d | 1407 | 2.52 | 7.776 | 3 | candidate (single event: one transit carries 52% of the SNR²) |
| 70.28925 d | 641.9 | 11.5 | 7.727 | 4 | candidate (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 23, 3.7σ; another planet's transit or a gap's edge?)) |
| 44.12763 d | 717 | 6.96 | 7.6 | 5 | residue (single event: one transit carries 53% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-145 b, Kepler-145 c subtracted; 1,285,821 points over 1470.43 d, white noise 312 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.80096 d | 180.3 | 0.9 | 9.688 | 10 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 16, 27.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.2σ; odd/even depths differ by 6.2σ (65 and 295 ppm): an eclipsing binary at 175.6019 d?) |
| 71.74277 d | 138.9 | 1.01 | 8.809 | 14 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 20, 27.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.1σ; odd/even depths differ by 6.8σ (50 and 267 ppm): an eclipsing binary at 143.4855 d?) |
| 93.26622 d | 119 | 1.93 | 8.795 | 14 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 15, 22.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ; odd/even depths differ by 5.3σ (195 and 52 ppm): an eclipsing binary at 186.5324 d?) |
| 63.87076 d | 66.86 | 2.4 | 7.155 | 23 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 23, 23.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.5σ (105 and 39 ppm): an eclipsing binary at 127.7415 d?) |
| 35.37587 d | 52.86 | 2.14 | 6.913 | 38 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 41, 26.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-145 b, Kepler-145 c subtracted; 1,414,640 points over 5605.67 d, white noise 316 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.27298 d | 51.88 | 5.98 | 7.056 | 18 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 15, 13.7σ; another planet's transit or a gap's edge?)) |
| 71.74202 d | 45.57 | 5.41 | 6.752 | 22 | candidate (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 20, 12.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.5σ (29 and 77 ppm): an eclipsing binary at 143.4840 d?) |
| 73.64272 d | 36.51 | 6.18 | 6.115 | 22 | alias |
| 47.15657 d | 22.44 | 8.7 | 5.791 | 33 | alias |
| 72.91223 d | 23.69 | 11.9 | 5.587 | 21 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

