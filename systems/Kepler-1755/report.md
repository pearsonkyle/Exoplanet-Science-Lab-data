# Kepler-1755

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 239225129 | 4 | 2 min | 73,187 | 2460313 to 2460559 |
| Kepler | kplr005031857 | 31 | 29 min, 59 s | 939,413 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 56.47 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 4.643 mmag (an upper bound).

## Kepler-1755 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 1.95) | — | — | — | — | — | — | — | not run |
| Kepler | 49 | 46 | 3.82 | 0.04822 +0.00067 −0.00064 | 88.39 +0.08 −0.09 | 0.869 +0.012 −0.012 | 30.99 +1.18 −1.22 | 3.580 +0.045 −0.038 | 2325 +65 −62 | ok, 46 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.95; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 21 windows (the model integrates over the longer exposure).

**All missions on one line:** 46 times over 3.9 yr; T0 2455709.017745 ± 0.004320, P 24.81057718 ± 2.4e-4 d; χ²ᵣ 120.4, scatter 39.3 min (median error 3.82 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 1670.5 d, half-amplitude 103.9 ± 8.19 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 8.86e-20 (near the sampling: an alias is possible).

![O − C of Kepler-1755 b](figures/Kepler-1755_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1755 b folded, Kepler](figures/Kepler-1755_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1755 b subtracted; 72,839 points over 246.345 d, white noise 31100 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.8. Listed: 60.77017 d (68860 ppm, SNR 12.62, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.86224 d | 100100 | 0.887 | 13.17 | 1 |  (1 transit with data; odd/even depths differ by 5.8σ (100273 and 22038 ppm): an eclipsing binary at 131.7245 d?) |
| 60.77017 d | 68860 | 0.88 | 12.62 | 2 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 0, -4.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.9σ; odd/even depths differ by 5.9σ (100335 and 36170 ppm): an eclipsing binary at 121.5403 d?) |
| 56.78579 d | 64710 | 0.987 | 12.31 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 0, -4.2σ; another planet's transit or a gap's edge?)) |
| 42.91622 d | 68760 | 0.838 | 12.04 | 2 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 0, -4.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.4σ; odd/even depths differ by 6.3σ (102806 and 31046 ppm): an eclipsing binary at 85.8324 d?) |
| 53.64461 d | 63290 | 0.987 | 12.03 | 2 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 0, -4.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1755 b subtracted; 936,635 points over 1459.46 d, white noise 1337 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.37. Listed: 7.136903 d (121.1 ppm, SNR 13.41, 176 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.136903 d | 121.1 | 3 | 13.41 | 176 | threshold |
| 14.27365 d | 150.5 | 2.39 | 10.52 | 88 | alias (odd/even transits offset by -25.0 min (3.2σ): an eccentric eclipsing binary at 28.5473 d?; secondary eclipse at phase 0.499, 73% of the transit's depth (SNR 7.7): a companion that bright is a star (eclipsing binary)) |
| 3.56844 d | 63.36 | 2.78 | 9.546 | 353 | alias (odd/even depths differ by 9.2σ; odd/even depths differ by 9.0σ (5 and 125 ppm): an eclipsing binary at 7.1369 d?) |
| 21.41074 d | 158.5 | 2.14 | 8.697 | 60 | alias |
| 28.54792 d | 195.1 | 1.84 | 8.528 | 45 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1755 b subtracted; 1,009,915 points over 5594.7 d, white noise 1340 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 57.09475 d | 253.2 | 1.61 | 7.179 | 24 | alias |
| 62.33373 d | 253.2 | 1.41 | 6.549 | 20 | candidate (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 16, 10.9σ; another planet's transit or a gap's edge?)) |
| 78.51767 d | 212 | 1.95 | 5.864 | 18 | candidate (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 13, 11.5σ; another planet's transit or a gap's edge?)) |
| 98.64321 d | 222.9 | 2.28 | 5.82 | 15 | candidate (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 10, 11.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ) |
| 74.7736 d | 206.9 | 2.08 | 5.73 | 17 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 14, 11.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (109 and 349 ppm): an eclipsing binary at 149.5472 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

