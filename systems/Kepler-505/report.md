# Kepler-505

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158631520 | 9 | 10 min, 2 min | 113,184 | 2459391 to 2460559 |
| Kepler | kplr007021681 | 37 | 29 min, 59 s | 1,375,470 | 2454965 to 2456391 |

## Kepler-505 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 4.17) | — | — | — | — | — | — | — | not run |
| Kepler | 45 | 45 | 4.06 | 0.04278 +0.00030 −0.00035 | 89.92 +0.05 −0.08 | 0.072 +0.073 −0.050 | 53.72 +0.40 −0.50 | 4.066 +0.026 −0.026 | 1830 +26 −30 | ok, 45 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.17; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 33 windows (the model integrates over the longer exposure).

**All missions on one line:** 45 times over 3.8 yr; T0 2455710.873035 ± 0.000438, P 27.52196005 ± 3.2e-5 d; χ²ᵣ 1.213, scatter 4.86 min (median error 4.06 min). No flag.

No period stands out in the O − C.

Period change (not significant): 1701 ± 5170 ms/yr (ΔBIC 3.676).

![O − C of Kepler-505 b](figures/Kepler-505_b_oc.svg)

**Velocities:** no velocities.

**Long baseline:** 46 times over 14.77 yr (Kepler 45, TESS 1): dP/dt 1169 ± 2590 ms/yr (ΔBIC 3.624). No flag.

![All published times of Kepler-505 b](figures/Kepler-505_b_baseline.svg)

![Kepler-505 b folded, Kepler](figures/Kepler-505_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-505 b subtracted; 112,636 points over 1168.56 d, white noise 17580 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.74717 d | 520000 | 0.287 | 35.77 | 0 | residue (0 transits with data) |
| 63.24813 d | 517900 | 0.317 | 35.77 | 0 | residue (0 transits with data) |
| 96.34824 d | 273900 | 0.201 | 26.71 | 1 | residue (1 transit with data) |
| 79.95548 d | 231600 | 0.201 | 25.05 | 1 | residue (1 transit with data) |
| 77.16291 d | 238800 | 0.201 | 24.92 | 1 |  (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-505 b subtracted; 1,371,987 points over 1426.42 d, white noise 1699 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.03405 d | 572.5 | 1.76 | 10 | 13 | threshold (single event: one transit carries 68% of the SNR²; inconsistent depths: χ²/dof 19.5; odd/even depths differ by 7.1σ; odd/even depths differ by 7.1σ (1031 and 216 ppm): an eclipsing binary at 182.0681 d?) |
| 0.5489971 d | 20.97 | 6.21 | 9.655 | 2245 | threshold |
| 85.19583 d | 450.4 | 1.87 | 8.758 | 16 | threshold (inconsistent depths: χ²/dof 25.9; odd/even depths differ by 4.6σ; odd/even depths differ by 4.5σ (250 and 719 ppm): an eclipsing binary at 170.3917 d?) |
| 1.097925 d | 25.21 | 5.47 | 7.682 | 1115 | threshold |
| 13.60321 d | 121.6 | 2.8 | 7.299 | 90 | threshold |

![Periodogram, Kepler](figures/residual_kepler.svg)

