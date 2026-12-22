# Kepler-236

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120044687 | 7 | 2 min | 123,882 | 2459391 to 2460533 |
| Kepler | kplr004725681 | 22 | 29 min, 59 s | 634,899 | 2454965 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 18.03 ppt. ZTF r: 7.576 d in 1 of 9 seasons (not reliable), rms beyond its errors 1.692 mmag (an upper bound).

## Kepler-236 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 3.61) | — | — | — | — | — | — | — | not run |
| Kepler | 111 | folded (SNR 17.3) | — | 0.03089 +0.00140 −0.00129 | 87.78 +0.12 −0.10 | 0.908 +0.012 −0.013 | 23.45 +1.01 −0.85 | 1.319 +0.049 −0.046 | 954 +89 −78 | ok, 111 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.61; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 127 transits folded at one period: T0 2455673.92040 ± 0.000988, P 8.2956195 ± 0.0000199 d, 693 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 3.679 +0.447 −0.437 g/cm³, every a/R★ from it): Rp/R★ 0.03001 +0.00208 −0.00203, i 87.90 +0.13 −0.13°, b 0.873 +0.029 −0.036, a/R★ 23.74 +0.93 −0.98.

**Velocities:** no velocities.

![Kepler-236 b folded, Kepler](figures/Kepler-236_b_kepler_fold.svg)

## Kepler-236 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.85) | — | — | — | — | — | — | — | not run |
| Kepler | 40 | folded (SNR 22.1) | — | 0.02879 +0.00079 −0.00085 | 89.55 +0.21 −0.14 | 0.378 +0.101 −0.164 | 48.07 +2.18 −2.01 | 3.640 +0.081 −0.096 | 829 +46 −48 | ok, 40 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.85; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 48 transits folded at one period: T0 2455666.35511 ± 0.0031, P 23.9679115 ± 0.000181 d, 796 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 17 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 3.679 +0.447 −0.437 g/cm³, every a/R★ from it): Rp/R★ 0.02866 +0.00079 −0.00077, i 89.56 +0.19 −0.14°, b 0.370 +0.100 −0.150, a/R★ 48.16 +1.88 −1.99.

**Velocities:** no velocities.

![Kepler-236 c folded, Kepler](figures/Kepler-236_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-236 b, Kepler-236 c subtracted; 123,366 points over 1142.48 d, white noise 18530 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.67224 d | 8788 | 2.29 | 6.098 | 3 | candidate (single event: one transit carries 52% of the SNR²) |
| 12.96522 d | 5498 | 1.01 | 5.091 | 13 | candidate |
| 25.89039 d | 5804 | 1.93 | 5.044 | 6 | unstable |
| 1.346983 d | 2505 | 0.479 | 4.94 | 126 | candidate |
| 17.83427 d | 4726 | 1.46 | 4.822 | 11 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-236 b, Kepler-236 c subtracted; 633,345 points over 1426.42 d, white noise 1592 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.72. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.20639 d | 813.1 | 2.06 | 9.401 | 13 | threshold (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 15.1) |
| 86.65353 d | 903.5 | 1.5 | 8.09 | 11 | candidate (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 11, 8.2σ; another planet's transit or a gap's edge?)) |
| 98.47034 d | 833 | 2.02 | 7.557 | 8 | candidate (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 9, 6.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.6σ (1303 and 512 ppm): an eclipsing binary at 196.9407 d?) |
| 63.90843 d | 936.2 | 0.641 | 6.6 | 7 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 13, 7.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.7σ (1485 and 448 ppm): an eclipsing binary at 127.8169 d?) |
| 88.53992 d | 685.5 | 1.57 | 6.47 | 11 | candidate (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 7.8) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-236 b, Kepler-236 c subtracted; 756,958 points over 5568.62 d, white noise 2719 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.71. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.17341 d | 837.5 | 1.61 | 8.769 | 16 | threshold (inconsistent depths: χ²/dof 9.4) |
| 86.65269 d | 1266 | 0.786 | 8.445 | 7 | alias (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 11, 6.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 3.2σ (1802 and 825 ppm): an eclipsing binary at 173.3054 d?) |
| 98.4842 d | 974.2 | 1.38 | 7.25 | 6 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 9, 7.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.1σ; odd/even depths differ by 4.8σ (1716 and 416 ppm): an eclipsing binary at 196.9684 d?) |
| 67.16824 d | 675.2 | 1.57 | 6.948 | 15 | candidate (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 14, 8.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (328 and 972 ppm): an eclipsing binary at 134.3365 d?) |
| 70.56339 d | 715.2 | 1.34 | 6.676 | 12 | candidate (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 13, 8.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.2σ (1039 and 356 ppm): an eclipsing binary at 141.1268 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

