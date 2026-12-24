# Kepler-1051

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138968338 | 10 | 30 min, 10 min, 2 min | 90,299 | 2458683 to 2460559 |
| Kepler | kplr005631630 | 14 | 29 min | 51,814 | 2454965 to 2456424 |

## Kepler-1051 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 4) | — | — | — | — | — | — | — | not run |
| Kepler | 43 | 34 | 12.6 | 0.01918 +0.00079 −0.00063 | 88.64 +0.92 −0.84 | 0.605 +0.172 −0.364 | 25.47 +5.51 −5.19 | 6.400 +0.124 −0.101 | 368 +31 −24 | ok, 34 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 34 times over 3.9 yr; T0 2455698.901998 ± 0.001510, P 25.96193504 ± 8.8e-5 d; χ²ᵣ 1.374, scatter 23.72 min (median error 12.6 min). No flag.

No period stands out in the O − C.

Period change (not significant): 12470 ± 14300 ms/yr (ΔBIC 2.484).

![O − C of Kepler-1051 b](figures/Kepler-1051_b_oc.svg)

![Kepler-1051 b folded, Kepler](figures/Kepler-1051_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1051 b subtracted; 89,894 points over 1875.84 d, white noise 7286 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.1. Listed: 74.9122 d (89860 ppm, SNR 28.41, 2 transits); 93.63987 d (92190 ppm, SNR 28.39, 2 transits); 81.65405 d (59490 ppm, SNR 26.83, 2 transits); 66.71156 d (77890 ppm, SNR 24.15, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.9122 d | 89860 | 1.61 | 28.41 | 2 | threshold (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 0, 16.5σ; another planet's transit or a gap's edge?)) |
| 93.63987 d | 92190 | 1.48 | 28.39 | 2 | threshold (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 0, 15.9σ; another planet's transit or a gap's edge?)) |
| 81.65405 d | 59490 | 4.15 | 26.83 | 2 | threshold (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 0, 11.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 14.6σ; odd/even depths differ by 14.9σ (35501 and 104719 ppm): an eclipsing binary at 163.3081 d?; odd/even transits offset by 39.4 min (11.0σ): an eccentric eclipsing binary at 163.3081 d?; secondary eclipse at phase 0.011, 8368 ppm (SNR 8.2): the planet's dayside, or an eclipsing binary) |
| 79.95462 d | 69260 | 4.42 | 25 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 9, -10.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.5σ; odd/even depths differ by 14.2σ (21078 and 100285 ppm): an eclipsing binary at 159.9092 d?) |
| 66.71156 d | 77890 | 3.22 | 24.15 | 2 | threshold (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 11, -8.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.0σ; odd/even depths differ by 11.7σ (31139 and 108623 ppm): an eclipsing binary at 133.4231 d?; odd/even transits offset by 16.5 min (3.4σ): an eccentric eclipsing binary at 133.4231 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1051 b subtracted; 51,649 points over 1459.45 d, white noise 122.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.82. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.31401 d | 150 | 5.44 | 7.535 | 15 | threshold (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 11, 11.7σ; another planet's transit or a gap's edge?)) |
| 91.04208 d | 179 | 5.63 | 7.004 | 10 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 10, 11.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.4σ; odd/even depths differ by 7.6σ (60 and 492 ppm): an eclipsing binary at 182.0842 d?) |
| 8.590966 d | 39.16 | 8 | 6.349 | 126 | alias (inconsistent depths: χ²/dof 2.4) |
| 1.25758 d | 11.35 | 13.4 | 6.198 | 867 | alias (inconsistent depths: χ²/dof 1.7) |
| 19.34968 d | 54.31 | 8.83 | 6.065 | 54 | alias (inconsistent depths: χ²/dof 2.3) |

![Periodogram, Kepler](figures/residual_kepler.svg)
