# Kepler-36

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 350810590 | 11 | 2 min | 183,923 | 2458683 to 2460559 |
| Kepler | kplr011401755 | 40 | 29 min, 59 s | 1,414,678 | 2454954 to 2456424 |

## Kepler-36 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 2.31) | — | — | — | — | — | — | — | not run |
| Kepler | 89 | folded (SNR 16.1) | — | 0.00657 +0.00029 −0.00031 | 89.43 +0.40 −0.59 | 0.143 +0.152 −0.100 | 14.56 +0.48 −0.53 | 7.189 +0.297 −0.315 | 43 +4 −4 | ok, 30 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.31; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 100 transits folded at one period: T0 2455694.84585 ± 0.00615, P 13.8495333 ± 0.000201 d, 42.5 ppm in the fold.

Kepler fit: 30 of 89 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-36 b folded, Kepler](figures/Kepler-36_b_kepler_fold.svg)

## Kepler-36 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 4.08) | — | — | — | — | — | — | — | not run |
| Kepler | 76 | 70 | 4.28 | 0.02074 +0.00015 −0.00013 | 89.20 +0.53 −0.42 | 0.230 +0.110 −0.151 | 16.52 +0.38 −0.55 | 7.472 +0.021 −0.020 | 430 +6 −5 | ok, 70 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.08; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 53 windows (the model integrates over the longer exposure).

**All missions on one line:** 70 times over 3.9 yr; T0 2455718.869235 ± 0.007220, P 16.23181864 ± 3.0e-4 d; χ²ᵣ 434.3, scatter 86.22 min (median error 4.28 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 446.87 d, half-amplitude 121.6 ± 0.731 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 6.4e-39.

![O − C of Kepler-36 c](figures/Kepler-36_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-36 c folded, Kepler](figures/Kepler-36_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-36 b, Kepler-36 c subtracted; 183,072 points over 1875.85 d, white noise 3181 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.39358 d | 13050 | 1.33 | 23.48 | 2 | threshold (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 26, 14.2σ; another planet's transit or a gap's edge?)) |
| 93.52807 d | 13680 | 1.23 | 22.61 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 19, 14.5σ; another planet's transit or a gap's edge?)) |
| 85.2908 d | 12230 | 1.23 | 21.32 | 2 | candidate (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 21, 16.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.6σ; odd/even depths differ by 20.5σ (27007 and 2849 ppm): an eclipsing binary at 170.5816 d?) |
| 52.11064 d | 8201 | 1.37 | 18.81 | 3 | alias (single event: one transit carries 95% of the SNR²; inconsistent depths: χ²/dof 250.4; odd/even depths differ by 22.1σ; odd/even depths differ by 21.7σ (24984 and 3079 ppm): an eclipsing binary at 104.2213 d?; odd/even transits offset by -39.8 min (7.7σ): an eccentric eclipsing binary at 104.2213 d?) |
| 99.48195 d | 8037 | 1.27 | 18.38 | 3 | alias (single event: one transit carries 95% of the SNR²; inconsistent depths: χ²/dof 276.4; odd/even depths differ by 23.1σ; odd/even depths differ by 23.2σ (2478 and 26533 ppm): an eclipsing binary at 198.9639 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-36 b, Kepler-36 c subtracted; 1,409,450 points over 1470.43 d, white noise 334.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.95922 d | 80.75 | 3.2 | 8.434 | 15 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 12, 16.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ; odd/even depths differ by 3.0σ (55 and 113 ppm): an eclipsing binary at 165.9184 d?) |
| 95.08135 d | 60.74 | 6.25 | 8.058 | 13 | alias (single event: one transit carries 78% of the SNR²; inconsistent depths: χ²/dof 21.9; odd/even depths differ by 5.2σ; odd/even depths differ by 5.2σ (101 and 24 ppm): an eclipsing binary at 190.1627 d?) |
| 58.88631 d | 87.36 | 1.85 | 7.984 | 21 | alias (single event: one transit carries 83% of the SNR²; inconsistent depths: χ²/dof 51.7) |
| 41.47958 d | 53.91 | 3 | 7.667 | 30 | threshold (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 25, 17.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.1σ (83 and 25 ppm): an eclipsing binary at 82.9592 d?) |
| 29.44422 d | 37.28 | 3.85 | 7.284 | 44 | alias (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 15.4) |

![Periodogram, Kepler](figures/residual_kepler.svg)

