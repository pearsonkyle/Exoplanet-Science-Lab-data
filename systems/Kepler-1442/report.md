# Kepler-1442

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 350811132 | 11 | 30 min, 2 min | 153,619 | 2458683 to 2460559 |
| Kepler | kplr011189311 | 18 | 29 min | 65,261 | 2454954 to 2456424 |

## Kepler-1442 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.53) | — | — | — | — | — | — | — | not run |
| Kepler | 17 | 14 | 12.8 | 0.02462 +0.00024 −0.00026 | 89.90 +0.07 −0.11 | 0.086 +0.089 −0.057 | 48.22 +0.62 −0.68 | 13.145 +0.139 −0.157 | 606 +12 −13 | ok, 14 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.53; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 14 times over 3.8 yr; T0 2455808.019077 ± 0.006310, P 81.41534552 ± 1.2e-3 d; χ²ᵣ 8.037, scatter 52.63 min (median error 12.8 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -69630 ± 216000 ms/yr (ΔBIC 1.804).

![O − C of Kepler-1442 b](figures/Kepler-1442_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1442 b folded, Kepler](figures/Kepler-1442_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1442 b subtracted; 152,915 points over 1875.82 d, white noise 2891 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.36. Listed: 58.47632 d (4782 ppm, SNR 12.44, 3 transits); 67.35778 d (5904 ppm, SNR 12.34, 3 transits); 98.68332 d (3963 ppm, SNR 9.802, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.0235 d | 5960 | 0.777 | 13.95 | 3 | alias (single event: one transit carries 78% of the SNR²; inconsistent depths: χ²/dof 43.3) |
| 86.60284 d | 7638 | 0.535 | 13.94 | 2 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 8, -6.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.9σ; odd/even depths differ by 8.5σ (13214 and 3700 ppm): an eclipsing binary at 173.2057 d?) |
| 93.69579 d | 6831 | 0.694 | 12.5 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 11, -6.2σ; another planet's transit or a gap's edge?)) |
| 58.47632 d | 4782 | 0.842 | 12.44 | 3 | candidate (single event: one transit carries 77% of the SNR²; inconsistent depths: χ²/dof 50.3; odd/even depths differ by 8.2σ; odd/even depths differ by 8.8σ (9705 and 2484 ppm): an eclipsing binary at 116.9526 d?) |
| 67.35778 d | 5904 | 0.528 | 12.34 | 3 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 27, 8.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.0σ; odd/even depths differ by 10.4σ (13295 and 2563 ppm): an eclipsing binary at 134.7156 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1442 b subtracted; 65,051 points over 1470.42 d, white noise 69.26 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.75373 d | 89.51 | 11.1 | 6.74 | 18 | residue |
| 81.68341 d | 111.7 | 7.84 | 6.724 | 17 | residue |
| 36.87658 d | 55.73 | 11.5 | 6.093 | 36 | candidate |
| 73.74941 d | 71.32 | 12.8 | 5.838 | 18 | unstable |
| 58.05496 d | 52.72 | 15.7 | 5.682 | 26 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

