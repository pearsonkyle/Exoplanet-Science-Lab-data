# Kepler-50

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 298896336 | 11 | 2 min | 179,164 | 2459010 to 2460559 |
| Kepler | kplr011807274 | 40 | 29 min, 59 s | 1,414,699 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 11 sectors; 5-95 % range 1.057 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-50 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 33 | not recovered (fold SNR 2.62) | — | — | — | — | — | — | — | not run |
| Kepler | 158 | folded (SNR 26) | — | 0.00890 +0.00037 −0.00039 | 86.94 +0.42 −0.38 | 0.605 +0.057 −0.075 | 11.27 +0.41 −0.36 | 4.297 +0.201 −0.205 | 79 +7 −7 | ok, 53 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.62; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 177 transits folded at one period: T0 2455685.32864 ± 0.00242, P 7.8129629 ± 0.0000445 d, 88.2 ppm in the fold.

Kepler fit: 53 of 158 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.443 +0.045 −0.042 g/cm³, every a/R★ from it): Rp/R★ 0.00898 +0.00082 −0.00080, i 86.90 +0.79 −0.64°, b 0.615 +0.111 −0.157, a/R★ 11.27 +0.37 −0.37.

**Transits and velocities in one fit** (36 velocities: Gaia RVS, 36): the sets are too coarse for this planet: K < 623.2 m/s, mass < 6.909 M Jup (95%), e held. The catalogue: K 0.02916 m/s, 0.02800253 M Jup, e 0.

![Kepler-50 b folded, Kepler](figures/Kepler-50_b_kepler_fold.svg)

## Kepler-50 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | not recovered (fold SNR 1.87) | — | — | — | — | — | — | — | not run |
| Kepler | 135 | 110 | 7.37 | 0.01345 +0.00032 −0.00032 | 85.71 +0.17 −0.13 | 0.931 +0.005 −0.006 | 12.45 +0.44 −0.33 | 2.303 +0.026 −0.027 | 181 +9 −9 | ok, not converged, 110 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.87; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 89 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 110 times over 4.0 yr; T0 2455795.096375 ± 0.001090, P 9.37670139 ± 2.7e-5 d; χ²ᵣ 4.748, scatter 19.19 min (median error 7.37 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 655.76 d, half-amplitude 14.24 ± 1.01 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.34e-9.

![O − C of Kepler-50 c](figures/Kepler-50_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.443 +0.045 −0.042 g/cm³, every a/R★ from it): Rp/R★ 0.01457 +0.00061 −0.00051, i 85.82 +0.15 −0.17°, b 0.928 +0.007 −0.007, a/R★ 12.72 +0.42 −0.42.

**Transits and velocities in one fit** (36 velocities: Gaia RVS, 36): the sets are too coarse for this planet: K < 429.9 m/s, mass < 5.14 M Jup (95%), e held. The catalogue: K 2.80968 m/s, 0.02580009 M Jup, e 0.

![Kepler-50 c folded, Kepler](figures/Kepler-50_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-50 b, Kepler-50 c subtracted; 178,312 points over 1548.94 d, white noise 1050 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.77473 d | 460.8 | 8.78 | 7.518 | 2 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 4, 2.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (273 and 739 ppm): an eclipsing binary at 175.5495 d?) |
| 69.78408 d | 496.9 | 6.19 | 7.174 | 2 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 5, 2.7σ; another planet's transit or a gap's edge?)) |
| 78.05169 d | 332.2 | 8.04 | 7.092 | 4 | alias (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 4, 4.2σ; another planet's transit or a gap's edge?)) |
| 66.32449 d | 498.1 | 6.29 | 6.981 | 3 | alias (single event: one transit carries 88% of the SNR²) |
| 58.64754 d | 356.9 | 8.06 | 6.516 | 3 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 6, 3.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.5σ (95 and 593 ppm): an eclipsing binary at 117.2951 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-50 b, Kepler-50 c subtracted; 1,409,219 points over 1470.43 d, white noise 153.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.67. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.508245 d | 7.698 | 16.7 | 7.395 | 515 | threshold (one transit deviates (epoch 380, -4.3σ; another planet's transit or a gap's edge?)) |
| 7.815052 d | 24.39 | 1.7 | 6.529 | 159 | residue (one transit deviates (epoch 111, 3.1σ; another planet's transit or a gap's edge?)) |
| 1.874772 d | 11.79 | 1.16 | 5.94 | 575 | alias |
| 27.99457 d | 37.59 | 3.08 | 5.932 | 44 | alias |
| 1.898686 d | 7.052 | 7.22 | 5.262 | 665 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-50 b, Kepler-50 c subtracted; 1,588,256 points over 5605.67 d, white noise 155.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.81512 d | 25.37 | 1.56 | 7.457 | 191 | residue (inconsistent depths: χ²/dof 1.5) |
| 2.508764 d | 10.54 | 6.21 | 7.43 | 611 | variability |
| 1.874771 d | 11.64 | 1.16 | 6.494 | 715 | alias |
| 7.117441 d | 18.66 | 2.3 | 6.377 | 210 | unstable |
| 1.898585 d | 7.759 | 5.67 | 6.139 | 803 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

