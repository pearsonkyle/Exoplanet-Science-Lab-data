# Kepler-525

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272279290 | 9 | 30 min, 2 min | 126,167 | 2458683 to 2460559 |
| Kepler | kplr010285631 | 16 | 29 min, 59 s | 172,324 | 2454954 to 2456424 |

## Kepler-525 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 2.15) | — | — | — | — | — | — | — | not run |
| Kepler | 54 | 47 | 15 | 0.02020 +0.00033 −0.00032 | 86.82 +0.21 −0.22 | 0.774 +0.021 −0.023 | 13.96 +0.55 −0.55 | 6.799 +0.085 −0.086 | 408 +13 −13 | ok, 47 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.15; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 47 times over 3.9 yr; T0 2455601.723373 ± 0.001370, P 18.68404880 ± 6.2e-5 d; χ²ᵣ 0.9003, scatter 15.82 min (median error 15 min). No flag.

No period stands out in the O − C.

Period change (not significant): 875.9 ± 10100 ms/yr (ΔBIC 3.843).

![O − C of Kepler-525 b](figures/Kepler-525_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-525 b folded, Kepler](figures/Kepler-525_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-525 b subtracted; 125,643 points over 1875.84 d, white noise 6850 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.63. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.63327 d | 4123 | 8.6 | 10.26 | 2 | candidate (single event: one transit carries 78% of the SNR²) |
| 76.67911 d | 4123 | 8.6 | 10.26 | 2 | candidate (single event: one transit carries 78% of the SNR²) |
| 80.19248 d | 3530 | 11.1 | 9.219 | 2 | candidate (single event: one transit carries 94% of the SNR²) |
| 96.1854 d | 3565 | 7.25 | 8.741 | 3 | alias (single event: one transit carries 89% of the SNR²) |
| 63.70494 d | 3152 | 6.14 | 8.714 | 3 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 26, -3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (4432 and 1972 ppm): an eclipsing binary at 127.4099 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-525 b subtracted; 171,921 points over 1470.42 d, white noise 148.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.52302 d | 111.5 | 1.09 | 8.97 | 29 | alias |
| 5.261459 d | 65.03 | 1.18 | 7.625 | 76 | alias (odd/even depths differ by 3.8σ; odd/even depths differ by 4.6σ (107 and 27 ppm): an eclipsing binary at 10.5229 d?) |
| 79.42433 d | 121.4 | 3.2 | 6.076 | 12 | candidate |
| 30.56314 d | 83.68 | 2.04 | 5.342 | 33 | alias |
| 18.13008 d | 72.47 | 1.46 | 4.999 | 50 | residue |

![Periodogram, Kepler](figures/residual_kepler.svg)
