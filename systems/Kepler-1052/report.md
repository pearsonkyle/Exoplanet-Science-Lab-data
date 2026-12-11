# Kepler-1052

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271661839 | 5 | 2 min | 89,598 | 2459391 to 2460559 |
| Kepler | kplr009839821 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1052 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.23) | — | — | — | — | — | — | — | not run |
| Kepler | 35 | folded (SNR 27.1) | — | 0.02399 +0.00083 −0.00071 | 89.47 +0.33 −0.35 | 0.436 +0.187 −0.256 | 46.69 +4.45 −6.26 | 5.283 +0.079 −0.073 | 575 +40 −34 | ok, 35 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.23; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 41 transits folded at one period: T0 2455694.12336 ± 0.00476, P 34.8534127 ± 0.000394 d, 508 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1052 b folded, Kepler](figures/Kepler-1052_b_kepler_fold.svg)

## Kepler-1052 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.72) | — | — | — | — | — | — | — | not run |
| Kepler | 8 | 4 | 29 | 0.03034 +0.00158 −0.00126 | 89.90 +0.07 −0.10 | 0.193 +0.182 −0.133 | 107.71 +11.36 −8.00 | 12.793 +1.013 −1.241 | 921 +98 −75 | ok, 4 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.72; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 4 times over 3.5 yr; T0 2455790.893178 ± 0.071400, P 180.91244059 ± 2.4e-2 d; χ²ᵣ 62.53, scatter 157 min (median error 29 min). No flag.

![O − C of Kepler-1052 c](figures/Kepler-1052_c_oc.svg)

![Kepler-1052 c folded, Kepler](figures/Kepler-1052_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1052 b, Kepler-1052 c subtracted; 89,269 points over 1168.55 d, white noise 26350 ppm; periods 0.5 to 87.521 d; the periodogram's noise floor is SNR 5.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.81876 d | 13830 | 1.3 | 6.037 | 4 | candidate |
| 23.27434 d | 11650 | 1.44 | 5.799 | 5 | alias |
| 6.35969 d | 5428 | 1.56 | 5.487 | 20 | candidate |
| 11.63118 d | 7725 | 1.14 | 5.366 | 12 | alias |
| 27.55836 d | 10020 | 1.65 | 5.337 | 5 | candidate (single event: one transit carries 50% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1052 b, Kepler-1052 c subtracted; 64,481 points over 1459.45 d, white noise 294.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.51. Listed: 92.39011 d (330.6 ppm, SNR 14.38, 15 transits); 95.47596 d (357 ppm, SNR 13.86, 15 transits); 86.11749 d (255.1 ppm, SNR 13.27, 17 transits); 72.0858 d (299.4 ppm, SNR 13.13, 18 transits); 75.98617 d (554.2 ppm, SNR 12.98, 16 transits); 50.54792 d (230.4 ppm, SNR 12.67, 27 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.39011 d | 330.6 | 7.72 | 14.38 | 15 | threshold (single event: one transit carries 64% of the SNR²; inconsistent depths: χ²/dof 46.3; odd/even depths differ by 8.5σ; odd/even depths differ by 8.6σ (163 and 563 ppm): an eclipsing binary at 184.7802 d?) |
| 95.47596 d | 357 | 6.45 | 13.86 | 15 | threshold (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 56.9) |
| 86.11749 d | 255.1 | 8.88 | 13.27 | 17 | threshold (single event: one transit carries 56% of the SNR²; inconsistent depths: χ²/dof 60.8) |
| 72.0858 d | 299.4 | 6.59 | 13.13 | 18 | threshold (single event: one transit carries 56% of the SNR²; inconsistent depths: χ²/dof 59.9; odd/even depths differ by 10.7σ; odd/even depths differ by 10.7σ (545 and 56 ppm): an eclipsing binary at 144.1716 d?) |
| 75.98617 d | 554.2 | 2.56 | 12.98 | 16 | threshold (inconsistent depths: χ²/dof 39.7) |

![Periodogram, Kepler](figures/residual_kepler.svg)

