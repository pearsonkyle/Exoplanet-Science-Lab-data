# Kepler-1214

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48528473 | 8 | 2 min | 131,103 | 2459391 to 2460559 |
| Kepler | kplr011701407 | 11 | 29 min | 41,675 | 2455185 to 2456424 |

## Kepler-1214 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 2.22) | — | — | — | — | — | — | — | not run |
| Kepler | 44 | folded (SNR 17.7) | — | 0.02713 +0.00114 −0.00105 | 88.77 +0.13 −0.11 | 0.756 +0.036 −0.045 | 35.38 +1.88 −1.76 | 2.846 +0.093 −0.123 | 736 +63 −56 | ok, 28 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.22; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 52 transits folded at one period: T0 2455796.06208 ± 0.00213, P 18.8262086 ± 0.000112 d, 649 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1214 b folded, Kepler](figures/Kepler-1214_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1214 b subtracted; 130,475 points over 1168.55 d, white noise 37240 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.37. Listed: 82.55053 d (131400 ppm, SNR 23.85, 2 transits); 76.01889 d (111600 ppm, SNR 20.18, 3 transits); 54.29921 d (111600 ppm, SNR 20.18, 3 transits); 95.02362 d (111700 ppm, SNR 20.18, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.55053 d | 131400 | 1.21 | 23.85 | 2 | threshold (single event: one transit carries 51% of the SNR²) |
| 76.01889 d | 111600 | 0.759 | 20.18 | 3 | threshold (single event: one transit carries 72% of the SNR²; inconsistent depths: χ²/dof 125.2; odd/even depths differ by 15.0σ; odd/even depths differ by 15.2σ (178773 and 3936 ppm): an eclipsing binary at 152.0378 d?) |
| 54.29921 d | 111600 | 0.759 | 20.18 | 3 | threshold (single event: one transit carries 72% of the SNR²; inconsistent depths: χ²/dof 125.2; odd/even depths differ by 15.0σ; odd/even depths differ by 15.2σ (178775 and 3937 ppm): an eclipsing binary at 108.5984 d?) |
| 95.02362 d | 111700 | 0.759 | 20.18 | 3 | threshold (single event: one transit carries 72% of the SNR²; inconsistent depths: χ²/dof 125.2) |
| 52.53229 d | 82430 | 1.21 | 19.36 | 3 | alias (single event: one transit carries 51% of the SNR²; one transit deviates (epoch 0, -10.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.0σ; odd/even depths differ by 8.0σ (136788 and 61125 ppm): an eclipsing binary at 105.0646 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1214 b subtracted; 41,543 points over 1238.54 d, white noise 459.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.73721 d | 262.7 | 2.8 | 5.758 | 24 | alias |
| 1.748751 d | 170.8 | 0.299 | 5.719 | 0 |  (0 transits with data) |
| 16.74396 d | 268.3 | 1.16 | 5.687 | 19 | candidate |
| 0.6652144 d | 92.09 | 0.366 | 5.53 | 0 |  (0 transits with data) |
| 17.53808 d | 227 | 1.71 | 5.526 | 49 | unstable |

![Periodogram, Kepler](figures/residual_kepler.svg)

