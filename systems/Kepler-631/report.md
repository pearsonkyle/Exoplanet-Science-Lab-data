# Kepler-631

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 168816237 | 9 | 30 min, 10 min, 2 min | 86,440 | 2458683 to 2460559 |
| Kepler | kplr005120087 | 17 | 29 min, 59 s | 86,931 | 2454954 to 2456424 |

## Kepler-631 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 4.61) | — | — | — | — | — | — | — | not run |
| Kepler | 66 | 64 | 11.5 | 0.02003 +0.00030 −0.00028 | 89.71 +0.20 −0.26 | 0.122 +0.108 −0.087 | 24.40 +0.41 −0.50 | 5.684 +0.082 −0.089 | 401 +12 −11 | ok, 64 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.61; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 64 times over 3.9 yr; T0 2455680.496115 ± 0.001310, P 17.97969748 ± 5.7e-5 d; χ²ᵣ 1.869, scatter 17.65 min (median error 11.5 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -9234 ± 9240 ms/yr (ΔBIC 2.292).

![O − C of Kepler-631 b](figures/Kepler-631_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-631 b folded, Kepler](figures/Kepler-631_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-631 b subtracted; 86,004 points over 1875.84 d, white noise 5988 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 13.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.71488 d | 115300 | 1.16 | 37.39 | 1 | threshold (1 transit with data) |
| 61.80992 d | 115300 | 1.16 | 37.39 | 1 | alias (1 transit with data) |
| 81.66676 d | 70530 | 1.22 | 32.43 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 22.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 29.4σ; odd/even depths differ by 29.8σ (13918 and 142748 ppm): an eclipsing binary at 163.3335 d?) |
| 40.83338 d | 70530 | 1.22 | 32.43 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 22.0σ; another planet's transit or a gap's edge?)) |
| 88.71649 d | 60060 | 1.22 | 29.64 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 25.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-631 b subtracted; 86,637 points over 1470.42 d, white noise 151.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.80983 d | 30.61 | 2.23 | 5.066 | 219 | alias |
| 12.85334 d | 40.78 | 2.86 | 5.041 | 100 | candidate |
| 7.682716 d | 42.71 | 1.31 | 4.897 | 116 | candidate |
| 25.70627 d | 62 | 2.38 | 4.878 | 48 | alias |
| 24.15733 d | 52.29 | 2.92 | 4.844 | 54 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

