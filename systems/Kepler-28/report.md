# Kepler-28

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63122956 | 4 | 2 min | 72,694 | 2460313 to 2460559 |
| Kepler | kplr006949607 | 31 | 29 min, 59 s | 1,042,242 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 20.07 ppt. ZTF g: no period in 1 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 2 seasons, rms beyond its errors 7.939 mmag (an upper bound).

## Kepler-28 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 2.82) | — | — | — | — | — | — | — | not run |
| Kepler | 181 | folded (SNR 53.7) | — | 0.02677 +0.00058 −0.00055 | 89.35 +0.41 −0.42 | 0.208 +0.127 −0.129 | 18.09 +0.46 −0.54 | 2.496 +0.049 −0.041 | 717 +32 −29 | ok, 90 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.82; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 203 transits folded at one period: T0 2455696.92119 ± 0.00207, P 5.9122722 ± 0.000029 d, 750 ppm in the fold.

Kepler fit: 90 of 180 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 3.125 +0.303 −0.255 g/cm³, every a/R★ from it): Rp/R★ 0.02658 +0.00090 −0.00094, i 89.43 +0.41 −0.49°, b 0.180 +0.153 −0.128, a/R★ 17.94 +0.56 −0.50.

**Velocities:** no velocities.

![Kepler-28 b folded, Kepler](figures/Kepler-28_b_kepler_fold.svg)

## Kepler-28 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 2.85) | — | — | — | — | — | — | — | not run |
| Kepler | 119 | folded (SNR 41) | — | 0.02498 +0.00073 −0.00082 | 89.28 +0.42 −0.34 | 0.305 +0.126 −0.179 | 24.00 +0.88 −0.79 | 2.771 +0.101 −0.069 | 624 +37 −40 | ok, 60 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.85; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 134 transits folded at one period: T0 2455691.60686 ± 0.00228, P 8.9858011 ± 0.0000486 d, 663 ppm in the fold.

Kepler fit: 60 of 119 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 3.125 +0.303 −0.255 g/cm³, every a/R★ from it): Rp/R★ 0.02439 +0.00124 −0.00105, i 89.21 +0.50 −0.36°, b 0.325 +0.148 −0.204, a/R★ 23.72 +0.74 −0.66.

**Velocities:** no velocities.

![Kepler-28 c folded, Kepler](figures/Kepler-28_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-28 b, Kepler-28 c subtracted; 72,337 points over 246.344 d, white noise 21520 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.133706 d | 6527 | 0.643 | 5.606 | 21 | candidate |
| 3.367506 d | 4529 | 0.957 | 5.485 | 28 | candidate |
| 2.176429 d | 5952 | 0.311 | 5.37 | 48 | candidate |
| 5.22496 d | 6591 | 0.582 | 5.341 | 21 | candidate |
| 13.35974 d | 4903 | 2.77 | 5.319 | 8 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-28 b, Kepler-28 c subtracted; 1,039,390 points over 1459.46 d, white noise 1590 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.58. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.61768 d | 814.2 | 1.24 | 10.32 | 10 | candidate (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 0, 16.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.2σ (444 and 1129 ppm): an eclipsing binary at 197.2354 d?) |
| 17.97132 d | 135.8 | 6.5 | 10.25 | 59 | residue (inconsistent depths: χ²/dof 2.5) |
| 51.22778 d | 515 | 1.27 | 8.687 | 16 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 1, 18.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ; odd/even depths differ by 4.2σ (759 and 264 ppm): an eclipsing binary at 102.4556 d?) |
| 76.0187 d | 638.3 | 1.34 | 8.397 | 10 | candidate (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 17.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.2σ; odd/even depths differ by 6.5σ (156 and 1149 ppm): an eclipsing binary at 152.0374 d?) |
| 35.94376 d | 138.2 | 7.53 | 8.109 | 29 | residue (inconsistent depths: χ²/dof 2.4) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-28 b, Kepler-28 c subtracted; 1,112,188 points over 5594.69 d, white noise 1641 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.61801 d | 826.3 | 1.24 | 10.63 | 12 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 0, 17.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.2σ (454 and 1112 ppm): an eclipsing binary at 197.2360 d?) |
| 17.97053 d | 150.2 | 5.62 | 10.38 | 65 | residue (inconsistent depths: χ²/dof 2.1) |
| 92.05009 d | 673.6 | 1.21 | 9.029 | 12 | candidate (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, 17.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 4.7σ (305 and 1010 ppm): an eclipsing binary at 184.1002 d?) |
| 51.22779 d | 514 | 1.27 | 8.921 | 19 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 1, 18.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.4σ (759 and 261 ppm): an eclipsing binary at 102.4556 d?) |
| 76.01894 d | 638.6 | 1.34 | 8.665 | 13 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 18.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.7σ; odd/even depths differ by 6.8σ (158 and 1154 ppm): an eclipsing binary at 152.0379 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

