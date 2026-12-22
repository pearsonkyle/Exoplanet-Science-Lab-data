# Kepler-337

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159226052 | 10 | 30 min, 10 min, 2 min | 95,474 | 2458711 to 2460559 |
| Kepler | kplr010136549 | 26 | 29 min, 59 s | 578,340 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 3.963 ppt. ZTF r: no period in 3 seasons, rms beyond its errors 10.54 mmag (an upper bound).

## Kepler-337 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 73 | not recovered (fold SNR 2.96) | — | — | — | — | — | — | — | not run |
| Kepler | 388 | folded (SNR 31.4) | — | 0.00818 +0.00029 −0.00027 | 87.35 +1.76 −1.83 | 0.240 +0.159 −0.160 | 5.15 +0.16 −0.17 | 4.779 +0.147 −0.184 | 67 +5 −4 | ok, 129 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.96; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 416 transits folded at one period: T0 2455690.41370 ± 0.00414, P 3.2927662 ± 0.0000321 d, 67.7 ppm in the fold.

Kepler fit: 129 of 387 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.235 +0.028 −0.024 g/cm³, every a/R★ from it): Rp/R★ 0.00730 +0.00066 −0.00065, i 87.20 +1.88 −2.26°, b 0.249 +0.209 −0.166, a/R★ 5.12 +0.19 −0.18.

**Transits and velocities in one fit** (36 velocities: Gaia RVS, 36): the sets are too coarse for this planet: K < 2207 m/s, mass < 17.2 M Jup (95%), e held.

![Kepler-337 b folded, Kepler](figures/Kepler-337_b_kepler_fold.svg)

## Kepler-337 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 28 | not recovered (fold SNR 2.37) | — | — | — | — | — | — | — | not run |
| Kepler | 133 | folded (SNR 35.6) | — | 0.01148 +0.00026 −0.00026 | 86.68 +0.36 −0.35 | 0.614 +0.039 −0.050 | 10.58 +0.41 −0.38 | 5.642 +0.120 −0.103 | 132 +6 −6 | ok, 67 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.37; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 145 transits folded at one period: T0 2455692.79946 ± 0.005, P 9.6931421 ± 0.000114 d, 118 ppm in the fold.

Kepler fit: 67 of 133 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.235 +0.028 −0.024 g/cm³, every a/R★ from it): Rp/R★ 0.01172 +0.00042 −0.00044, i 86.68 +0.41 −0.38°, b 0.608 +0.049 −0.057, a/R★ 10.52 +0.40 −0.37.

**Transits and velocities in one fit** (36 velocities: Gaia RVS, 36): the sets are too coarse for this planet: K < 1903 m/s, mass < 21.3 M Jup (95%), e held.

![Kepler-337 c folded, Kepler](figures/Kepler-337_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-337 b, Kepler-337 c subtracted; 94,917 points over 1847.82 d, white noise 3171 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.08534 d | 139500 | 0.534 | 100.4 | 1 | residue (1 transit with data) |
| 97.74114 d | 93610 | 0.534 | 82.13 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 7, -58.7σ; another planet's transit or a gap's edge?)) |
| 82.70419 d | 57440 | 0.534 | 64.14 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 13, 83.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 99.8σ; odd/even depths differ by 113.6σ (233954 and 1918 ppm): an eclipsing binary at 165.4084 d?) |
| 99.47145 d | 56650 | 0.534 | 63.92 | 3 | residue (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 6131.4; odd/even depths differ by 61.1σ; odd/even depths differ by 61.5σ (5523 and 114131 ppm): an eclipsing binary at 198.9429 d?; odd/even transits offset by -6.8 min (3.6σ): an eccentric eclipsing binary at 198.9429 d?) |
| 87.03676 d | 52420 | 0.534 | 61.66 | 3 | residue (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 5200.3) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-337 b, Kepler-337 c subtracted; 576,100 points over 1470.43 d, white noise 104 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.56339 d | 8.216 | 13 | 9.776 | 837 | threshold |
| 33.92288 d | 37.96 | 7.3 | 7.273 | 39 | candidate |
| 7.815015 d | 16.55 | 8.24 | 6.996 | 165 | candidate |
| 3.126917 d | 14.04 | 4.8 | 6.915 | 403 | alias |
| 12.1488 d | 21.1 | 7.79 | 6.86 | 105 | alias (one transit deviates (epoch 105, 4.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-337 b, Kepler-337 c subtracted; 671,271 points over 5605.67 d, white noise 277.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 17.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.82366 d | 36.55 | 7.17 | 6.406 | 40 | alias |
| 38.15994 d | 92.86 | 0.914 | 5.673 | 12 | alias |
| 35.95383 d | 49.15 | 2.91 | 5.384 | 40 | candidate |
| 20.85777 d | 46.56 | 1.39 | 5.043 | 65 | candidate |
| 34.81133 d | 45.55 | 2.76 | 4.913 | 41 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

