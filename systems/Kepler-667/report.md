# Kepler-667

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27530621 | 4 | 2 min | 67,666 | 2460368 to 2460584 |
| Kepler | kplr011304958 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-667 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.43) | — | — | — | — | — | — | — | not run |
| Kepler | 33 | 33 | 6.29 | 0.04999 +0.00096 −0.00091 | 88.76 +0.28 −0.24 | 0.564 +0.069 −0.097 | 26.06 +1.91 −1.62 | 10.758 +0.116 −0.112 | 2499 +97 −90 | ok, 33 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.43; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 33 times over 3.7 yr; T0 2455704.965329 ± 0.000869, P 41.43960862 ± 8.8e-5 d; χ²ᵣ 1.274, scatter 7.265 min (median error 6.29 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1489 ± 15100 ms/yr (ΔBIC 3.484).

![O − C of Kepler-667 b](figures/Kepler-667_b_oc.svg)

**Velocities:** velocity search incomplete.

![Kepler-667 b folded, Kepler](figures/Kepler-667_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-667 b subtracted; 67,329 points over 216.64 d, white noise 30460 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 4.62. Listed: 28.11304 d (71160 ppm, SNR 11.88, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.11304 d | 71160 | 0.661 | 11.88 | 2 | candidate (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 0, -3.8σ; another planet's transit or a gap's edge?)) |
| 24.75224 d | 58370 | 0.653 | 10.85 | 2 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 7, 4.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.7σ; odd/even depths differ by 6.6σ (94530 and 23344 ppm): an eclipsing binary at 49.5045 d?) |
| 27.55233 d | 48290 | 0.675 | 10.38 | 3 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 6, 5.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ; odd/even depths differ by 4.9σ (20155 and 66425 ppm): an eclipsing binary at 55.1047 d?) |
| 26.45292 d | 44330 | 0.715 | 9.817 | 3 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 6, 6.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.4σ; odd/even depths differ by 4.9σ (17968 and 63759 ppm): an eclipsing binary at 52.9058 d?) |
| 36.67014 d | 41660 | 0.685 | 9.634 | 3 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 4, 6.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.2σ; odd/even depths differ by 8.2σ (16868 and 91838 ppm): an eclipsing binary at 73.3403 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-667 b subtracted; 64,559 points over 1459.45 d, white noise 430.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.26387 d | 313.3 | 0.772 | 5.863 | 0 |  (0 transits with data) |
| 9.175294 d | 214.7 | 0.538 | 5.611 | 0 |  (0 transits with data) |
| 15.11533 d | 197.8 | 1.01 | 5.461 | 2 | alias |
| 8.045594 d | 144.3 | 0.964 | 5.316 | 0 |  (0 transits with data) |
| 17.21089 d | 200.8 | 1.05 | 5.312 | 13 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

