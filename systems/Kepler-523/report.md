# Kepler-523

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164654277 | 11 | 30 min, 2 min | 156,232 | 2458683 to 2460559 |
| Kepler | kplr009139084 | 33 | 29 min, 59 s | 1,022,041 | 2454954 to 2456424 |

## Kepler-523 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 46 | not recovered (fold SNR 7.07) | — | — | — | — | — | — | — | not run |
| Kepler | 216 | 195 | 4.98 | 0.02305 +0.00025 −0.00027 | 87.54 +0.18 −0.17 | 0.695 +0.024 −0.029 | 16.18 +0.60 −0.50 | 2.070 +0.021 −0.018 | 531 +12 −12 | ok, 98 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 7.07; 7.1 and above the same search at other phases are needed).

Kepler fit: 98 of 195 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 195 times over 4.0 yr; T0 2455749.881382 ± 0.000202, P 5.83598494 ± 3.7e-6 d; χ²ᵣ 1.034, scatter 7.008 min (median error 4.98 min). No flag.

No period stands out in the O − C.

Period change (not significant): 863.9 ± 552 ms/yr (ΔBIC 2.744).

![O − C of Kepler-523 b](figures/Kepler-523_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-523 b folded, Kepler](figures/Kepler-523_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-523 b subtracted; 155,603 points over 1875.84 d, white noise 3952 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.08. Listed: 83.7237 d (5839 ppm, SNR 17.4, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.7237 d | 5839 | 2.68 | 17.4 | 3 | threshold (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 21, 6.1σ; another planet's transit or a gap's edge?)) |
| 92.66507 d | 7682 | 2.92 | 15.39 | 2 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 11, -3.5σ; another planet's transit or a gap's edge?)) |
| 77.74369 d | 4884 | 2.92 | 14.79 | 4 | alias (single event: one transit carries 70% of the SNR²; inconsistent depths: χ²/dof 34.6; odd/even depths differ by 8.9σ; odd/even depths differ by 8.8σ (6992 and 811 ppm): an eclipsing binary at 155.4874 d?) |
| 95.68246 d | 6167 | 2.68 | 14.71 | 2 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 18, 5.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.3σ; odd/even depths differ by 7.3σ (3558 and 9787 ppm): an eclipsing binary at 191.3649 d?) |
| 98.94509 d | 4515 | 3.17 | 14.23 | 4 | alias (single event: one transit carries 69% of the SNR²; inconsistent depths: χ²/dof 37.7; odd/even depths differ by 8.4σ; odd/even depths differ by 8.3σ (2858 and 8681 ppm): an eclipsing binary at 197.8902 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-523 b subtracted; 1,018,821 points over 1470.42 d, white noise 396.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.33014 d | 200.2 | 8.96 | 14.58 | 55 | residue (inconsistent depths: χ²/dof 10.5) |
| 3.75986 d | 50.15 | 18.9 | 13.11 | 346 | threshold (inconsistent depths: χ²/dof 3.6; odd/even depths differ by 3.4σ; odd/even depths differ by 3.3σ (38 and 64 ppm): an eclipsing binary at 7.5197 d?) |
| 7.51393 d | 69.01 | 19 | 12.84 | 173 | threshold (inconsistent depths: χ²/dof 3.2; odd/even transits offset by 205.8 min (3.1σ): an eccentric eclipsing binary at 15.0279 d?) |
| 99.21069 d | 385 | 7.88 | 12.69 | 13 | residue (inconsistent depths: χ²/dof 24.3; secondary eclipse at phase 0.471, 65% of the transit's depth (SNR 8.2): a companion that bright is a star (eclipsing binary)) |
| 47.29521 d | 264.4 | 6.17 | 12.07 | 26 | residue (inconsistent depths: χ²/dof 24.7) |

![Periodogram, Kepler](figures/residual_kepler.svg)

