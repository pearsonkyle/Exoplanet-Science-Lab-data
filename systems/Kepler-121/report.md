# Kepler-121

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120765800 | 2 | 2 min | 33,830 | 2460480 to 2460533 |
| Kepler | kplr004545187 | 25 | 29 min, 59 s | 653,579 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 2 sectors; 5-95 % range 26.14 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 2.181 mmag (an upper bound).

## Kepler-121 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.19) | — | — | — | — | — | — | — | not run |
| Kepler | 362 | folded (SNR 101) | — | 0.03278 +0.00040 −0.00041 | 86.83 +0.25 −0.23 | 0.696 +0.025 −0.032 | 12.59 +0.45 −0.43 | 1.475 +0.014 −0.014 | 1075 +26 −27 | ok, 181 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.19; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 394 transits folded at one period: T0 2455695.10593 ± 0.00128, P 3.1774150 ± 0.00000966 d, 992 ppm in the fold.

Kepler fit: 181 of 361 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 3.733 +0.443 −0.400 g/cm³, every a/R★ from it): Rp/R★ 0.03225 +0.00055 −0.00062, i 86.92 +0.25 −0.26°, b 0.676 +0.031 −0.033, a/R★ 12.58 +0.48 −0.47.

**Velocities:** no velocities.

![Kepler-121 b folded, Kepler](figures/Kepler-121_b_kepler_fold.svg)

## Kepler-121 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.84) | — | — | — | — | — | — | — | not run |
| Kepler | 25 | 21 | 10.1 | 0.02983 +0.00066 −0.00069 | 89.58 +0.07 −0.07 | 0.512 +0.057 −0.071 | 68.94 +2.78 −2.58 | 4.063 +0.069 −0.065 | 890 +40 −41 | ok, 21 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.84; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 21 times over 3.7 yr; T0 2455677.172798 ± 0.001820, P 41.00817124 ± 1.9e-4 d; χ²ᵣ 1.747, scatter 11.69 min (median error 10.1 min). No flag.

No period stands out in the O − C.

Period change (not significant): 29280 ± 30300 ms/yr (ΔBIC 1.41).

![O − C of Kepler-121 c](figures/Kepler-121_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 3.733 +0.443 −0.400 g/cm³, every a/R★ from it): Rp/R★ 0.03009 +0.00058 −0.00061, i 89.56 +0.07 −0.06°, b 0.525 +0.053 −0.067, a/R★ 69.24 +2.63 −2.57.

**Velocities:** no velocities.

![Kepler-121 c folded, Kepler](figures/Kepler-121_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-121 b, Kepler-121 c subtracted; 33,634 points over 53.2487 d, white noise 18990 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.72. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.98537 d | 10520 | 3.04 | 8.911 | 4 | candidate (one transit deviates (epoch 2, -3.0σ; another planet's transit or a gap's edge?)) |
| 16.24108 d | 16690 | 2.26 | 8.461 | 2 | alias (single event: one transit carries 71% of the SNR²) |
| 11.52845 d | 8100 | 3.03 | 7.131 | 4 | candidate (single event: one transit carries 61% of the SNR²) |
| 7.503265 d | 5134 | 3.8 | 6.956 | 7 | alias (inconsistent depths: χ²/dof 8.6; odd/even depths differ by 5.3σ; odd/even depths differ by 5.2σ (869 and 8584 ppm): an eclipsing binary at 15.0065 d?) |
| 8.982444 d | 6070 | 3.29 | 6.864 | 6 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-121 b, Kepler-121 c subtracted; 651,900 points over 1459.45 d, white noise 292.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.80962 d | 204.4 | 1.62 | 6.482 | 30 | residue |
| 98.62394 d | 301.9 | 2.15 | 6.351 | 10 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 9, 7.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (554 and 196 ppm): an eclipsing binary at 197.2479 d?) |
| 94.18844 d | 229.7 | 2.4 | 5.665 | 13 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 10, 7.0σ; another planet's transit or a gap's edge?)) |
| 73.57365 d | 250.1 | 1.37 | 5.364 | 14 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 13, 9.5σ; another planet's transit or a gap's edge?)) |
| 50.37126 d | 210.2 | 1.34 | 5.335 | 20 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 19, 9.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-121 b, Kepler-121 c subtracted; 685,534 points over 5568.63 d, white noise 294.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.16473 d | 610.9 | 0.513 | 7.458 | 7 | candidate (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 10.4) |
| 40.8097 d | 206 | 1.61 | 6.523 | 32 | residue |
| 94.18821 d | 230.7 | 2.4 | 5.669 | 13 | alias (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 10, 7.3σ; another planet's transit or a gap's edge?)) |
| 74.86224 d | 217.6 | 1.53 | 4.728 | 16 | alias |
| 97.44387 d | 199.8 | 2.56 | 4.718 | 11 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

