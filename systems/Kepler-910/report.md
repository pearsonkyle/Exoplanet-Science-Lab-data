# Kepler-910

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272178989 | 8 | 30 min, 2 min | 113,831 | 2458683 to 2460559 |
| Kepler | kplr007215603 | 24 | 29 min, 59 s | 588,948 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 6 sectors; 5-95 % range 2.705 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-910 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 88 | not recovered (fold SNR 2.1) | — | — | — | — | — | — | — | not run |
| Kepler | 499 | folded (SNR 19.3) | — | 0.00497 +0.00030 −0.00027 | 86.89 +2.09 −1.85 | 0.296 +0.169 −0.199 | 5.43 +0.19 −0.17 | 3.193 +0.159 −0.225 | 25 +3 −3 | ok, 167 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.1; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 543 transits folded at one period: T0 2455688.74789 ± 0.00285, P 2.3643662 ± 0.0000159 d, 26.2 ppm in the fold.

Kepler fit: 167 of 501 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (37 velocities: Gaia RVS, 37): the sets are too coarse for this planet: K < 1057 m/s, mass < 8.25 M Jup (95%), e held.

![Kepler-910 b folded, Kepler](figures/Kepler-910_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-910 b subtracted; 113,398 points over 1875.84 d, white noise 2611 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.46. Listed: 93.68943 d (8066 ppm, SNR 18.38, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.68943 d | 8066 | 1.76 | 18.38 | 2 | threshold (single event: one transit carries 88% of the SNR²) |
| 83.82316 d | 7497 | 1.61 | 18.17 | 3 | alias (single event: one transit carries 87% of the SNR²) |
| 95.35877 d | 7687 | 1.49 | 17.84 | 2 | alias (single event: one transit carries 90% of the SNR²; odd/even depths differ by 3.2σ) |
| 90.51898 d | 7324 | 1.49 | 16.87 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, -4.6σ; another planet's transit or a gap's edge?)) |
| 88.2284 d | 7197 | 4.77 | 16.14 | 2 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 12, -4.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-910 b subtracted; 586,310 points over 1470.42 d, white noise 57.27 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 59.11852 d | 52.4 | 3.44 | 7.813 | 21 | residue (one transit deviates (epoch 14, 6.1σ; another planet's transit or a gap's edge?)) |
| 70.94068 d | 67.46 | 1.83 | 7.085 | 17 | residue (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 12, 7.6σ; another planet's transit or a gap's edge?)) |
| 35.47001 d | 43.83 | 2.2 | 6.962 | 34 | residue (one transit deviates (epoch 24, 7.7σ; another planet's transit or a gap's edge?)) |
| 60.88029 d | 55.65 | 2.49 | 6.784 | 17 | residue (inconsistent depths: χ²/dof 7.4; odd/even depths differ by 4.1σ; odd/even depths differ by 4.1σ (26 and 95 ppm): an eclipsing binary at 121.7606 d?) |
| 89.2895 d | 54.55 | 3.33 | 6.667 | 15 | candidate (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 12, 5.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-910 b subtracted; 699,892 points over 5605.67 d, white noise 58.94 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 59.11836 d | 51.84 | 3.45 | 7.941 | 25 | candidate (one transit deviates (epoch 14, 6.2σ; another planet's transit or a gap's edge?)) |
| 89.28547 d | 55.1 | 3.06 | 6.687 | 17 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 12, 7.2σ; another planet's transit or a gap's edge?)) |
| 47.26759 d | 35.04 | 4.62 | 6.486 | 30 | alias (inconsistent depths: χ²/dof 3.8) |
| 42.52212 d | 37.95 | 2.62 | 6.086 | 34 | candidate (inconsistent depths: χ²/dof 4.7) |
| 40.70727 d | 43.38 | 1.84 | 5.906 | 35 | alias (single event: one transit carries 56% of the SNR²; inconsistent depths: χ²/dof 6.2; odd/even depths differ by 4.7σ; odd/even depths differ by 4.7σ (14 and 84 ppm): an eclipsing binary at 81.4145 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)
