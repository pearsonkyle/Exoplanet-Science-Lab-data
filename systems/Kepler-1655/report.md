# Kepler-1655

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120973167 | 8 | 30 min, 2 min, 3 min | 119,835 | 2458683 to 2460533 |
| Kepler | kplr004141376 | 40 | 29 min, 59 s | 1,492,872 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 1.299 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-1655 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | folded (SNR 7.4) | — | 0.02055 +0.00152 −0.00177 | 87.82 +0.17 −0.14 | 0.813 +0.029 −0.049 | 21.23 +0.77 −0.69 | 2.633 +0.253 −0.140 | 422 +65 −70 | ok, 17 windows |
| Kepler | 95 | folded (SNR 112) | — | 0.01942 +0.00020 −0.00019 | 87.64 +0.11 −0.09 | 0.853 +0.009 −0.012 | 20.72 +0.71 −0.56 | 2.441 +0.015 −0.016 | 377 +8 −7 | ok, 100 windows |

TESS: too shallow to time transit by transit; all 22 transits folded at one period: T0 2459608.67412 ± 0.00367, P 11.8728051 ± 0.0000815 d, 348 ppm in the fold.

Kepler: too shallow to time transit by transit; all 113 transits folded at one period: T0 2455690.65125 ± 0.00205, P 11.8729040 ± 0.0000574 d, 311 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (98 velocities: HARPN HARPN · DRS 3.3.12, 98; left out as too coarse for this planet: Gaia RVS): K 1.65 +0.46 −0.48 m/s, mass 0.0186 +0.0054 −0.0057 M Jup (5.9 M⊕), e 0.097 +0.106 −0.066 (consistent with zero: under 0.304 at 95%). The catalogue: K 1.51 m/s, 0.0169903 M Jup, e 0.19.

![Kepler-1655 b folded, TESS](figures/Kepler-1655_b_tess_fold.svg)

![Kepler-1655 b folded, Kepler](figures/Kepler-1655_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1655 b subtracted; 119,340 points over 1849.75 d, white noise 1461 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.67458 d | 1072 | 3.86 | 8.327 | 2 | candidate (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 22, 3.4σ; another planet's transit or a gap's edge?)) |
| 63.74934 d | 1024 | 2.32 | 7.981 | 3 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 25, 4.4σ; another planet's transit or a gap's edge?)) |
| 87.85427 d | 1010 | 3.86 | 7.881 | 2 | candidate (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 18, 3.6σ; another planet's transit or a gap's edge?)) |
| 85.75251 d | 949.7 | 2.75 | 7.697 | 3 | candidate (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 19, 4.6σ; another planet's transit or a gap's edge?)) |
| 80.84124 d | 752.8 | 3.86 | 7.537 | 3 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 20, 5.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.1σ; odd/even depths differ by 6.1σ (474 and 2030 ppm): an eclipsing binary at 161.6825 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1655 b subtracted; 1,486,764 points over 1470.43 d, white noise 214.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.65. Listed: 90.06428 d (57.91 ppm, SNR 11.13, 14 transits); 86.25883 d (32.23 ppm, SNR 11.1, 16 transits); 63.61843 d (35.57 ppm, SNR 10.53, 20 transits); 51.68942 d (34.86 ppm, SNR 10.15, 22 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.06428 d | 57.91 | 4.27 | 11.13 | 14 | threshold (single event: one transit carries 95% of the SNR²; inconsistent depths: χ²/dof 121.9; odd/even depths differ by 9.4σ; odd/even depths differ by 9.3σ (130 and 26 ppm): an eclipsing binary at 180.1286 d?) |
| 86.25883 d | 32.23 | 8.89 | 11.1 | 16 | threshold (single event: one transit carries 95% of the SNR²; inconsistent depths: χ²/dof 152.7; odd/even depths differ by 9.8σ; odd/even depths differ by 9.9σ (65 and 7 ppm): an eclipsing binary at 172.5177 d?) |
| 63.61843 d | 35.57 | 5.82 | 10.53 | 20 | threshold (single event: one transit carries 94% of the SNR²; inconsistent depths: χ²/dof 113.9) |
| 51.68942 d | 34.86 | 5.43 | 10.15 | 22 | threshold (single event: one transit carries 93% of the SNR²; inconsistent depths: χ²/dof 96.2; odd/even depths differ by 6.0σ; odd/even depths differ by 6.0σ (15 and 56 ppm): an eclipsing binary at 103.3788 d?) |
| 31.81274 d | 46.83 | 1.9 | 9.575 | 37 | threshold (inconsistent depths: χ²/dof 28.3; odd/even depths differ by 3.8σ; odd/even depths differ by 3.7σ (30 and 66 ppm): an eclipsing binary at 63.6255 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1655 b subtracted; 1,606,022 points over 5579.6 d, white noise 217.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.06928 d | 54.96 | 4.9 | 11.93 | 14 | threshold (single event: one transit carries 96% of the SNR²; inconsistent depths: χ²/dof 144.1; odd/even depths differ by 9.8σ; odd/even depths differ by 9.9σ (122 and 25 ppm): an eclipsing binary at 180.1386 d?) |
| 86.25791 d | 32.12 | 8.89 | 11.07 | 19 | alias (single event: one transit carries 95% of the SNR²; inconsistent depths: χ²/dof 123.1; odd/even depths differ by 9.5σ; odd/even depths differ by 9.6σ (64 and 8 ppm): an eclipsing binary at 172.5158 d?) |
| 97.69342 d | 44.87 | 6.19 | 10.97 | 14 | alias (single event: one transit carries 92% of the SNR²; inconsistent depths: χ²/dof 165.3; odd/even depths differ by 10.3σ; odd/even depths differ by 10.3σ (8 and 92 ppm): an eclipsing binary at 195.3868 d?) |
| 67.50509 d | 39.05 | 5.94 | 10.76 | 25 | alias (single event: one transit carries 96% of the SNR²; inconsistent depths: χ²/dof 95.7; odd/even depths differ by 5.0σ; odd/even depths differ by 4.9σ (58 and 23 ppm): an eclipsing binary at 135.0102 d?) |
| 63.61734 d | 35.6 | 5.83 | 10.73 | 23 | alias (single event: one transit carries 95% of the SNR²; inconsistent depths: χ²/dof 104.0) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

