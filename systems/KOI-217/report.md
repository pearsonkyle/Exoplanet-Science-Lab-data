# KOI-217

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271354351 | 7 | 2 min | 127,478 | 2459391 to 2460559 |
| Kepler | kplr009595827 | 24 | 29 min, 59 s | 701,933 | 2454965 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 37.2 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: 7.725 d in 1 of 10 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## KOI-217 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 48 | folded (SNR 27.9) | — | 0.14172 +0.00309 −0.00311 | 89.34 +0.43 −0.70 | 0.134 +0.136 −0.086 | 11.63 +0.29 −0.30 | 2.899 +0.056 −0.056 | 20086 +886 −871 | ok, 48 windows |
| Kepler | 281 | 280 | 0.504 | 0.13333 +0.00041 −0.00040 | 88.80 +0.13 −0.13 | 0.242 +0.024 −0.025 | 11.58 +0.06 −0.06 | 2.857 +0.004 −0.004 | 17777 +110 −107 | ok, 280 windows |

TESS: too shallow to time transit by transit; all 52 transits folded at one period: T0 2459976.63736 ± 0.00218, P 3.9050695 ± 0.0000252 d, 20500 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 117 windows (the model integrates over the longer exposure).

**All missions on one line:** 280 times over 3.9 yr; T0 2455766.956775 ± 0.000026, P 3.90508228 ± 2.3e-7 d; χ²ᵣ 1.622, scatter 0.709 min (median error 0.504 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 1186.4 d, half-amplitude 0.3102 ± 0.044 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 0.0000419 (near the sampling: an alias is possible).

![O − C of KOI-217 b](figures/KOI-217_b_oc.svg)

**Velocities:** no velocities.

![KOI-217 b folded, TESS](figures/KOI-217_b_tess_fold.svg)

![KOI-217 b folded, Kepler](figures/KOI-217_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KOI-217 b subtracted; 126,972 points over 1168.55 d, white noise 35390 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.31806 d | 22550 | 1.99 | 7.221 | 3 | candidate (single event: one transit carries 58% of the SNR²) |
| 95.75479 d | 16850 | 2.16 | 6.728 | 4 | alias (single event: one transit carries 59% of the SNR²) |
| 63.83653 d | 16850 | 2.16 | 6.728 | 4 | alias (single event: one transit carries 59% of the SNR²) |
| 1.720145 d | 6273 | 0.517 | 6.223 | 106 | candidate |
| 8.982578 d | 5752 | 2.6 | 5.426 | 20 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** KOI-217 b subtracted; 700,297 points over 1426.42 d, white noise 409 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.905088 d | 1009 | 0.307 | 28.91 | 116 | residue |
| 7.810166 d | 1042 | 0.302 | 21.43 | 61 | residue (odd/even depths differ by 3.4σ) |
| 1.952538 d | 545 | 0.273 | 20.88 | 233 | residue (odd/even depths differ by 19.5σ (46 and 1068 ppm): an eclipsing binary at 3.9051 d?) |
| 11.71522 d | 1188 | 0.259 | 18.55 | 39 | residue |
| 35.14564 d | 1522 | 0.261 | 17.9 | 13 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** KOI-217 b subtracted; 827,269 points over 5594.69 d, white noise 1631 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.904608 d | 859.7 | 0.681 | 38.48 | 162 | residue (inconsistent depths: χ²/dof 1.6; odd/even transits offset by 2.8 min (5.4σ): an eccentric eclipsing binary at 7.8092 d?) |
| 7.809157 d | 834 | 0.787 | 28.42 | 83 | residue |
| 1.952412 d | 472.2 | 0.612 | 28.4 | 324 | residue (inconsistent depths: χ²/dof 1.3; odd/even depths differ by 24.8σ (68 and 891 ppm): an eclipsing binary at 3.9048 d?) |
| 11.71345 d | 904.9 | 0.902 | 27.08 | 55 | residue (odd/even depths differ by 3.1σ (813 and 1020 ppm): an eclipsing binary at 23.4269 d?) |
| 19.52349 d | 1192 | 0.69 | 24.4 | 33 | threshold (odd/even depths differ by 4.3σ (1048 and 1470 ppm): an eclipsing binary at 39.0470 d?; odd/even transits offset by -10.6 min (7.4σ): an eccentric eclipsing binary at 39.0470 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

