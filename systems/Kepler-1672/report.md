# Kepler-1672

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 170236331 | 7 | 30 min, 2 min | 111,987 | 2458683 to 2460559 |
| Kepler | kplr005124667 | 28 | 29 min, 59 s | 772,681 | 2454954 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 6 sectors; 5-95 % range 3.431 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-1672 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.05) | — | — | — | — | — | — | — | not run |
| Kepler | 7 | 7 | 4.41 | 0.02450 +0.00038 −0.00039 | 89.75 +0.06 −0.05 | 0.519 +0.075 −0.107 | 117.92 +7.73 −6.86 | 8.632 +0.073 −0.072 | 600 +19 −19 | ok, 7 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.05; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 7 times over 2.9 yr; T0 2455643.204111 ± 0.002180, P 150.87847607 ± 8.6e-4 d; χ²ᵣ 4.232, scatter 7.263 min (median error 4.41 min). Flags: excess scatter.

![O − C of Kepler-1672 b](figures/Kepler-1672_b_oc.svg)

**Transits and velocities in one fit** (28 velocities: Gaia RVS, 28): the sets are too coarse for this planet: K < 3309 m/s, mass < 103 M Jup (95%), e held.

![Kepler-1672 b folded, Kepler](figures/Kepler-1672_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1672 b subtracted; 111,533 points over 1875.84 d, white noise 3786 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 16.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.86891 d | 39730 | 3.03 | 39.78 | 1 | alias (1 transit with data; odd/even depths differ by 23.2σ (4121 and 39699 ppm): an eclipsing binary at 169.7378 d?; odd/even transits offset by -62.2 min (3.5σ): an eccentric eclipsing binary at 169.7378 d?) |
| 88.87927 d | 39590 | 3 | 39.76 | 1 | threshold (1 transit with data) |
| 98.7118 d | 10570 | 2.34 | 21.03 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 29.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 33.4σ; odd/even depths differ by 33.4σ (1665 and 42015 ppm): an eclipsing binary at 197.4236 d?) |
| 81.14956 d | 10190 | 2.34 | 20.69 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 29.8σ; another planet's transit or a gap's edge?)) |
| 49.55057 d | 10180 | 2.34 | 20.66 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 29.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 33.7σ; odd/even depths differ by 33.6σ (1652 and 42015 ppm): an eclipsing binary at 99.1011 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1672 b subtracted; 769,755 points over 1437.39 d, white noise 93.57 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.2037 d | 181.8 | 0.729 | 7.71 | 5 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 11, 7.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 3.4σ (274 and 113 ppm): an eclipsing binary at 176.4074 d?) |
| 85.19516 d | 93.97 | 1.91 | 7.146 | 16 | candidate (one transit deviates (epoch 12, 5.4σ; another planet's transit or a gap's edge?)) |
| 73.80518 d | 111.7 | 1.27 | 7.085 | 15 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 13, 9.3σ; another planet's transit or a gap's edge?)) |
| 82.45133 d | 123.6 | 1.11 | 7.057 | 9 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 12, 9.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ) |
| 43.47388 d | 68.36 | 1.65 | 6.485 | 28 | candidate (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 23, 9.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1672 b subtracted; 881,665 points over 5605.67 d, white noise 443.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 17.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.2085 d | 162.2 | 0.886 | 7.67 | 5 | candidate (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 11, 7.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ) |
| 73.80781 d | 127.7 | 1.05 | 7.375 | 11 | candidate (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 13, 9.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.0σ (199 and 62 ppm): an eclipsing binary at 147.6156 d?) |
| 82.45123 d | 121.5 | 1.12 | 7.039 | 11 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 12, 9.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ) |
| 99.51378 d | 160.7 | 0.747 | 6.779 | 7 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 10, 10.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.5σ (58 and 271 ppm): an eclipsing binary at 199.0276 d?) |
| 64.16468 d | 71.56 | 2.05 | 6.566 | 23 | alias (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 5.4; odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (105 and 34 ppm): an eclipsing binary at 128.3294 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

