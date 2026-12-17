# Kepler-25

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120960812 | 8 | 2 min | 142,527 | 2458683 to 2460533 |
| Kepler | kplr004349452 | 41 | 29 min, 59 s | 1,588,057 | 2454954 to 2456424 |

## Kepler-25 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 33 | folded (SNR 12.1) | — | 0.01810 +0.00074 −0.00081 | 87.55 +0.68 −0.43 | 0.488 +0.069 −0.127 | 11.38 +0.38 −0.36 | 3.737 +0.170 −0.114 | 328 +27 −29 | ok, 33 windows |
| Kepler | 190 | 189 | 1.8 | 0.01920 +0.00012 −0.00013 | 87.08 +0.26 −0.25 | 0.577 +0.033 −0.036 | 11.33 +0.33 −0.33 | 3.543 +0.008 −0.009 | 369 +5 −5 | ok, not converged, 95 windows |

TESS: too shallow to time transit by transit; all 38 transits folded at one period: T0 2459608.74474 ± 0.00323, P 6.2385737 ± 0.0000377 d, 299 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 173 windows (the model integrates over the longer exposure).

Kepler fit: 95 of 189 windows fitted (one in 2), to keep the fit under 60000 points.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 189 times over 4.0 yr; T0 2455772.046135 ± 0.000175, P 6.23853924 ± 3.0e-6 d; χ²ᵣ 3.629, scatter 3.899 min (median error 1.8 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 326.41 d, half-amplitude 4.051 ± 0.192 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.01e-37.

![O − C of Kepler-25 b](figures/Kepler-25_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-25 b folded, TESS](figures/Kepler-25_b_tess_fold.svg)

![Kepler-25 b folded, Kepler](figures/Kepler-25_b_kepler_fold.svg)

## Kepler-25 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | 11 | 7.06 | 0.03773 +0.00134 −0.00132 | 87.21 +0.12 −0.13 | 0.888 +0.010 −0.013 | 18.20 +0.60 −0.61 | 2.878 +0.082 −0.078 | 1423 +103 −98 | ok, 11 windows |
| Kepler | 100 | 100 | 0.817 | 0.03657 +0.00019 −0.00018 | 87.26 +0.03 −0.04 | 0.883 +0.003 −0.003 | 18.49 +0.17 −0.20 | 2.862 +0.007 −0.007 | 1337 +14 −13 | ok, 100 windows |

Kepler fit: Short cadence binned to 300 s in 92 windows (the model integrates over the longer exposure).

**All missions on one line:** 111 times over 15.1 yr; T0 2455774.750379 ± 0.000088, P 12.72036831 ± 2.7e-6 d; χ²ᵣ 2.483, scatter 3.301 min (median error 0.831 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 337.89 d, half-amplitude 1.132 ± 0.114 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.01e-8 (near the sampling: an alias is possible).

![O − C of Kepler-25 c](figures/Kepler-25_c_oc.svg)

**Kepler and TESS in one fit** (Kepler 50 transits, TESS 11 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.03669 +0.00022 −0.00020, i 87.24 +0.05 −0.05°, P 12.720370477 d (+2.2e-6 −2.3e-6), converged. Each mission alone: Kepler 0.0365708 ± 0.000183, TESS 0.0377261 ± 0.00133 (0.86σ apart).

**Velocities:** no useful velocities.

**Long baseline:** 111 times over 15.15 yr (Kepler 100, TESS 11): dP/dt 211.1 ± 119 ms/yr (ΔBIC 1.563). No flag.

![All published times of Kepler-25 c](figures/Kepler-25_c_baseline.svg)

![Kepler-25 c folded, TESS](figures/Kepler-25_c_tess_fold.svg)

![Kepler-25 c folded, Kepler](figures/Kepler-25_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-25 b, Kepler-25 c subtracted; 141,938 points over 1849.78 d, white noise 1263 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.67. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.83416 d | 477.1 | 3.67 | 5.925 | 3 | candidate |
| 1.074504 d | 96.61 | 1.38 | 5.771 | 187 | candidate |
| 94.59777 d | 356.1 | 8.55 | 5.708 | 2 | candidate (single event: one transit carries 59% of the SNR²) |
| 69.12914 d | 355.8 | 8.55 | 5.704 | 2 | candidate (single event: one transit carries 59% of the SNR²) |
| 52.9546 d | 588.6 | 2.38 | 5.675 | 3 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-25 b, Kepler-25 c subtracted; 1,582,409 points over 1470.43 d, white noise 185.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.87. Listed: 29.14787 d (74.91 ppm, SNR 16.12, 41 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.89389 d | 127.5 | 3.96 | 20.51 | 12 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 5, 49.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.9σ; odd/even depths differ by 13.9σ (205 and 31 ppm): an eclipsing binary at 169.7878 d?) |
| 99.25435 d | 90.9 | 7.01 | 19.76 | 11 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 4, 47.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 16.7σ; odd/even depths differ by 16.6σ (21 and 174 ppm): an eclipsing binary at 198.5087 d?) |
| 54.59805 d | 102 | 2.34 | 18.05 | 22 | alias (single event: one transit carries 83% of the SNR²; inconsistent depths: χ²/dof 182.2; odd/even depths differ by 20.7σ; odd/even depths differ by 20.7σ (11 and 251 ppm): an eclipsing binary at 109.1961 d?) |
| 51.55519 d | 59.31 | 6.65 | 17.61 | 24 | alias (single event: one transit carries 96% of the SNR²; inconsistent depths: χ²/dof 141.2; odd/even depths differ by 7.2σ; odd/even depths differ by 7.3σ (82 and 33 ppm): an eclipsing binary at 103.1104 d?) |
| 41.89799 d | 86.52 | 2.23 | 16.92 | 28 | alias (single event: one transit carries 95% of the SNR²; inconsistent depths: χ²/dof 130.6; odd/even depths differ by 12.1σ; odd/even depths differ by 12.2σ (146 and 21 ppm): an eclipsing binary at 83.7960 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

