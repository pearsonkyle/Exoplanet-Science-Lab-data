# Kepler-407

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 405688133 | 13 | 30 min, 2 min | 184,544 | 2458683 to 2460559 |
| Kepler | kplr011600889 | 27 | 29 min, 59 s | 823,003 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 13 sectors; 5-95 % range 2.953 ppt. ZTF g: no period in 1 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-407 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 447 | not recovered (fold SNR 6.49) | — | — | — | — | — | — | — | not run |
| Kepler | 1604 | folded (SNR 65.6) | — | 0.01036 +0.00030 −0.00030 | 84.85 +2.95 −2.43 | 0.278 +0.120 −0.156 | 3.09 +0.09 −0.10 | 1.635 +0.038 −0.036 | 107 +6 −6 | ok, 230 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.49; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1697 transits folded at one period: T0 2455688.64802 ± 0.00142, P 0.6693092 ± 0.00000224 d, 114 ppm in the fold.

Kepler fit: 230 of 1604 windows fitted (one in 7), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (35 velocities: Gaia RVS, 35): the sets are too coarse for this planet: K < 888.8 m/s, mass < 3.773 M Jup (95%), e held. The catalogue: K 1.41 m/s, 0.00607246 M Jup, e 0.

![Kepler-407 b folded, Kepler](figures/Kepler-407_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-407 b subtracted; 183,672 points over 1875.82 d, white noise 3022 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.45564 d | 1092 | 6.25 | 5.991 | 2 | candidate (single event: one transit carries 78% of the SNR²) |
| 3.400943 d | 647 | 0.352 | 5.477 | 76 | candidate |
| 85.45787 d | 1156 | 4.5 | 5.427 | 3 | candidate (single event: one transit carries 77% of the SNR²) |
| 77.34806 d | 937.9 | 2.68 | 5.304 | 5 | candidate |
| 6.799315 d | 505.4 | 0.898 | 4.884 | 38 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-407 b subtracted; 820,731 points over 1470.42 d, white noise 104 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.62. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.669313 d | 8.886 | 4.46 | 9.459 | 1612 | residue (inconsistent depths: χ²/dof 2.3) |
| 91.22831 d | 66.64 | 8.53 | 9.315 | 14 | alias (single event: one transit carries 73% of the SNR²; inconsistent depths: χ²/dof 28.1; odd/even depths differ by 4.0σ; odd/even depths differ by 3.9σ (96 and 40 ppm): an eclipsing binary at 182.4566 d?) |
| 63.58124 d | 66.26 | 6.34 | 9.196 | 17 | threshold (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 16, 14.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.7σ; odd/even depths differ by 5.5σ (27 and 106 ppm): an eclipsing binary at 127.1625 d?) |
| 95.68191 d | 82.11 | 5.81 | 8.988 | 12 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 11, 14.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.6σ (128 and 44 ppm): an eclipsing binary at 191.3638 d?) |
| 36.30462 d | 54.55 | 4.89 | 8.283 | 29 | threshold (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 29, 15.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (75 and 35 ppm): an eclipsing binary at 72.6092 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-407 b subtracted; 1,004,737 points over 5605.67 d, white noise 468.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.22728 d | 67.95 | 8.53 | 9.752 | 18 | alias (single event: one transit carries 72% of the SNR²; inconsistent depths: χ²/dof 23.0; odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (96 and 43 ppm): an eclipsing binary at 182.4546 d?) |
| 63.58251 d | 63.36 | 6.98 | 9.698 | 21 | candidate (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 16, 14.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.8σ; odd/even depths differ by 5.7σ (26 and 100 ppm): an eclipsing binary at 127.1650 d?) |
| 95.67843 d | 78.2 | 6.28 | 9.311 | 15 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 11, 15.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.8σ (120 and 40 ppm): an eclipsing binary at 191.3569 d?) |
| 80.29705 d | 81.75 | 4.63 | 8.677 | 17 | alias (single event: one transit carries 84% of the SNR²; inconsistent depths: χ²/dof 17.0; odd/even depths differ by 7.2σ; odd/even depths differ by 6.6σ (148 and 22 ppm): an eclipsing binary at 160.5941 d?) |
| 48.86257 d | 60.27 | 5.02 | 8.65 | 29 | alias (single event: one transit carries 70% of the SNR²; inconsistent depths: χ²/dof 7.7) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

