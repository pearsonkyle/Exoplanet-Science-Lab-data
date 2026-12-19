# Kepler-98

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120629799 | 8 | 30 min, 10 min, 2 min | 66,193 | 2458683 to 2460533 |
| Kepler | kplr002692377 | 40 | 29 min, 59 s | 1,414,699 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 3 sectors; 5-95 % range 5.417 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 9.506 mmag (an upper bound).

## Kepler-98 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 127 | not recovered (fold SNR 4.01) | — | — | — | — | — | — | — | not run |
| Kepler | 821 | folded (SNR 75.5) | — | 0.01546 +0.00039 −0.00038 | 87.87 +1.41 −1.32 | 0.227 +0.132 −0.148 | 6.12 +0.16 −0.21 | 1.907 +0.035 −0.031 | 239 +12 −11 | ok, 118 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.01; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 889 transits folded at one period: T0 2455688.04838 ± 0.00164, P 1.5416782 ± 0.00000595 d, 270 ppm in the fold.

Kepler fit: 118 of 820 windows fitted (one in 7), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (35 velocities: Gaia RVS, 35): the sets are too coarse for this planet: K < 2285 m/s, mass < 12.87 M Jup (95%), e held. The catalogue: K 1.82 m/s, 0.011 M Jup, e 0.

![Kepler-98 b folded, Kepler](figures/Kepler-98_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-98 b subtracted; 65,790 points over 1849.77 d, white noise 3344 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.35932 d | 18710 | 1.81 | 20.73 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 23.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 27.2σ; odd/even depths differ by 27.5σ (3905 and 60950 ppm): an eclipsing binary at 166.7186 d?) |
| 97.05048 d | 19030 | 1.81 | 20.64 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 23.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 27.1σ; odd/even depths differ by 27.5σ (3441 and 60931 ppm): an eclipsing binary at 194.1010 d?) |
| 99.52166 d | 13790 | 1.81 | 18.12 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 26.1σ; another planet's transit or a gap's edge?)) |
| 85.30428 d | 13790 | 1.81 | 18.12 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 26.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 28.9σ; odd/even depths differ by 29.2σ (3155 and 60931 ppm): an eclipsing binary at 170.6086 d?) |
| 93.84566 d | 13750 | 1.81 | 18.08 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 26.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 29.0σ; odd/even depths differ by 29.2σ (3175 and 60931 ppm): an eclipsing binary at 187.6913 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-98 b subtracted; 1,410,774 points over 1470.43 d, white noise 604.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Listed: 91.01009 d (267.8 ppm, SNR 10.35, 14 transits); 67.87448 d (200.2 ppm, SNR 9.3, 20 transits); 82.42292 d (230.3 ppm, SNR 9.259, 17 transits); 56.45424 d (215 ppm, SNR 9.203, 20 transits); 52.1278 d (161.3 ppm, SNR 8.647, 24 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.01009 d | 267.8 | 2.1 | 10.35 | 14 | threshold (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 11, 25.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.4σ (385 and 159 ppm): an eclipsing binary at 182.0202 d?) |
| 67.87448 d | 200.2 | 2.24 | 9.3 | 20 | threshold (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 15, 25.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.4σ; odd/even depths differ by 7.4σ (378 and 60 ppm): an eclipsing binary at 135.7490 d?) |
| 82.42292 d | 230.3 | 1.84 | 9.259 | 17 | threshold (single event: one transit carries 89% of the SNR²; inconsistent depths: χ²/dof 41.6; odd/even depths differ by 3.6σ; odd/even depths differ by 3.3σ (166 and 329 ppm): an eclipsing binary at 164.8458 d?) |
| 56.45424 d | 215 | 1.79 | 9.203 | 20 | threshold (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 18, 26.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 5.2σ (107 and 351 ppm): an eclipsing binary at 112.9085 d?) |
| 33.93714 d | 141.3 | 2.27 | 8.914 | 36 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 31, 25.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.9σ (197 and 73 ppm): an eclipsing binary at 67.8743 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-98 b subtracted; 1,477,180 points over 5579.6 d, white noise 617.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 12.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.1464 d | 262.2 | 2.09 | 10.37 | 15 | candidate (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 11, 27.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.8σ; odd/even depths differ by 5.8σ (390 and 92 ppm): an eclipsing binary at 190.2928 d?) |
| 96.40731 d | 217.2 | 2.74 | 9.844 | 14 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 10, 24.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.2σ; odd/even depths differ by 6.8σ (77 and 376 ppm): an eclipsing binary at 192.8146 d?) |
| 83.2944 d | 198.3 | 2.61 | 9.43 | 18 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 12, 25.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ; odd/even depths differ by 5.1σ (86 and 300 ppm): an eclipsing binary at 166.5888 d?) |
| 89.071 d | 228.2 | 2.09 | 9.171 | 16 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 11, 28.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.7σ; odd/even depths differ by 6.8σ (412 and 74 ppm): an eclipsing binary at 178.1420 d?) |
| 14.72533 d | 37.34 | 6.09 | 6.368 | 101 | alias (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 68, 18.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

