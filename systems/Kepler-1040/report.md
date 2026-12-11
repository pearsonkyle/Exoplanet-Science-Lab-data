# Kepler-1040

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48217265 | 12 | 30 min, 10 min, 2 min | 86,657 | 2458683 to 2460559 |
| Kepler | kplr010779233 | 18 | 29 min | 65,261 | 2454954 to 2456424 |

## Kepler-1040 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.85) | — | — | — | — | — | — | — | not run |
| Kepler | 7 | 7 | 15.2 | 0.02219 +0.00054 −0.00055 | 89.90 +0.06 −0.07 | 0.253 +0.161 −0.164 | 149.60 +5.56 −7.94 | 10.095 +0.244 −0.192 | 492 +24 −24 | ok, 7 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.85; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 7 times over 3.3 yr; T0 2455422.811984 ± 0.010000, P 201.10680948 ± 4.8e-3 d; χ²ᵣ 5.067, scatter 47.21 min (median error 15.2 min). Flags: excess scatter.

![O − C of Kepler-1040 b](figures/Kepler-1040_b_oc.svg)

![Kepler-1040 b folded, Kepler](figures/Kepler-1040_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1040 b subtracted; 86,158 points over 1875.84 d, white noise 3732 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.84. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.21058 d | 23330 | 0.431 | 13.45 | 0 |  (0 transits with data) |
| 58.39422 d | 19130 | 0.445 | 13.34 | 1 |  (1 transit with data) |
| 92.37053 d | 21260 | 0.302 | 13.16 | 1 |  (1 transit with data) |
| 93.50778 d | 22410 | 0.404 | 13.05 | 0 |  (0 transits with data) |
| 62.34137 d | 20250 | 0.302 | 12.84 | 0 |  (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1040 b subtracted; 65,007 points over 1470.42 d, white noise 138.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.79. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 58.79515 d | 119.2 | 3.15 | 9.023 | 23 | threshold (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 11.9) |
| 88.19873 d | 133.9 | 3.65 | 8.754 | 15 | alias (single event: one transit carries 73% of the SNR²; inconsistent depths: χ²/dof 14.2; odd/even depths differ by 6.1σ; odd/even depths differ by 6.1σ (241 and 52 ppm): an eclipsing binary at 176.3975 d?) |
| 79.83558 d | 120.5 | 3.78 | 8.363 | 16 | alias (single event: one transit carries 67% of the SNR²; inconsistent depths: χ²/dof 11.6; odd/even depths differ by 3.7σ; odd/even depths differ by 3.6σ (70 and 174 ppm): an eclipsing binary at 159.6712 d?) |
| 81.52617 d | 153.5 | 2.22 | 8.302 | 17 | alias (single event: one transit carries 73% of the SNR²; inconsistent depths: χ²/dof 18.1; odd/even depths differ by 6.2σ; odd/even depths differ by 6.1σ (48 and 276 ppm): an eclipsing binary at 163.0523 d?) |
| 90.45643 d | 117.1 | 4.29 | 8.183 | 15 | alias (inconsistent depths: χ²/dof 9.5) |

![Periodogram, Kepler](figures/residual_kepler.svg)

