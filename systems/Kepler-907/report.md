# Kepler-907

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120576846 | 9 | 30 min, 2 min | 126,426 | 2458683 to 2460533 |
| Kepler | kplr006268648 | 23 | 29 min, 59 s | 635,355 | 2454954 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 1.649 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-907 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 1.73) | — | — | — | — | — | — | — | not run |
| Kepler | 64 | folded (SNR 23.4) | — | 0.00867 +0.00022 −0.00020 | 87.93 +0.16 −0.19 | 0.721 +0.031 −0.032 | 19.86 +0.83 −0.85 | 4.309 +0.085 −0.077 | 75 +4 −3 | ok, 64 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.73; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 71 transits folded at one period: T0 2455672.20038 ± 0.00386, P 15.8661567 ± 0.000148 d, 63.5 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (41 velocities: Gaia RVS, 41): the sets are too coarse for this planet: K < 2157 m/s, mass < 28.81 M Jup (95%), e held.

![Kepler-907 b folded, Kepler](figures/Kepler-907_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-907 b subtracted; 125,911 points over 1849.77 d, white noise 1849 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 64.34701 d | 869.4 | 1.83 | 5.996 | 5 | candidate |
| 28.24617 d | 305 | 7.73 | 5.938 | 9 | candidate |
| 91.87903 d | 1063 | 2.82 | 5.678 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 86.47438 d | 1058 | 2.82 | 5.656 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 61.25269 d | 1058 | 2.82 | 5.652 | 2 | candidate (single event: one transit carries 53% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-907 b subtracted; 633,094 points over 1437.39 d, white noise 63.52 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.58. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.67095 d | 33.28 | 11.4 | 9.699 | 13 | alias (single event: one transit carries 74% of the SNR²; inconsistent depths: χ²/dof 23.5; odd/even depths differ by 8.0σ; odd/even depths differ by 7.6σ (11 and 63 ppm): an eclipsing binary at 159.3419 d?) |
| 93.61458 d | 32.2 | 13.1 | 9.175 | 12 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 11, 13.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (42 and 16 ppm): an eclipsing binary at 187.2292 d?) |
| 91.97644 d | 32.2 | 12 | 9.02 | 12 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 11, 14.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ; odd/even depths differ by 4.5σ (45 and 12 ppm): an eclipsing binary at 183.9529 d?) |
| 61.85229 d | 30.9 | 10.6 | 8.62 | 13 | threshold (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 16, 13.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ; odd/even depths differ by 4.7σ (9 and 44 ppm): an eclipsing binary at 123.7046 d?) |
| 30.94516 d | 21.37 | 8.33 | 7.877 | 28 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 33, 13.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-907 b subtracted; 759,230 points over 5579.6 d, white noise 254.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.70472 d | 35.36 | 9.04 | 9.46 | 17 | threshold (single event: one transit carries 72% of the SNR²; inconsistent depths: χ²/dof 20.4; odd/even depths differ by 7.5σ; odd/even depths differ by 7.5σ (9 and 65 ppm): an eclipsing binary at 159.4094 d?) |
| 45.55641 d | 28.07 | 8.04 | 8.977 | 24 | candidate (single event: one transit carries 65% of the SNR²; inconsistent depths: χ²/dof 14.2; odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (18 and 38 ppm): an eclipsing binary at 91.1128 d?) |
| 61.86329 d | 30.29 | 10.5 | 8.824 | 19 | threshold (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 16, 15.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.5σ (10 and 42 ppm): an eclipsing binary at 123.7266 d?) |
| 93.61426 d | 29.22 | 13.1 | 8.569 | 14 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 11, 11.7σ; another planet's transit or a gap's edge?)) |
| 43.74053 d | 21.03 | 11 | 8.142 | 29 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 23, 16.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (32 and 13 ppm): an eclipsing binary at 87.4811 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

