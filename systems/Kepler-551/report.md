# Kepler-551

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 350812580 | 10 | 2 min | 166,766 | 2459391 to 2460559 |
| Kepler | kplr010717241 | 15 | 29 min, 59 s | 88,969 | 2454965 to 2456424 |

## Kepler-551 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 3.73) | — | — | — | — | — | — | — | not run |
| Kepler | 83 | 83 | 5.64 | 0.03818 +0.00061 −0.00072 | 89.03 +0.14 −0.13 | 0.528 +0.051 −0.062 | 31.12 +1.13 −1.15 | 2.715 +0.039 −0.035 | 1457 +47 −54 | ok, 83 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.73; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 83 times over 4.0 yr; T0 2455668.358078 ± 0.000485, P 12.37646955 ± 1.4e-5 d; χ²ᵣ 1.352, scatter 6.594 min (median error 5.64 min). No flag.

No period stands out in the O − C.

Period change (not significant): -547.9 ± 2350 ms/yr (ΔBIC 4.346).

![O − C of Kepler-551 b](figures/Kepler-551_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-551 b folded, Kepler](figures/Kepler-551_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-551 b subtracted; 166,017 points over 1168.55 d, white noise 13210 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.7065 d | 11120 | 3.66 | 11.63 | 2 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 11, 3.9σ; another planet's transit or a gap's edge?)) |
| 91.76293 d | 10850 | 4.34 | 11.44 | 2 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 3, -3.9σ; another planet's transit or a gap's edge?)) |
| 99.71619 d | 11630 | 3.66 | 11.32 | 2 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 3, -4.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.4σ; odd/even depths differ by 5.4σ (5202 and 16484 ppm): an eclipsing binary at 199.4324 d?) |
| 78.59434 d | 11350 | 3.66 | 10.82 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 4, -4.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.9σ; odd/even depths differ by 5.9σ (16483 and 3891 ppm): an eclipsing binary at 157.1887 d?) |
| 86.52124 d | 13890 | 2.03 | 9.99 | 2 | candidate (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 4, -2.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-551 b subtracted; 88,600 points over 1459.46 d, white noise 312.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.340205 d | 182.6 | 1.64 | 9.949 | 110 | threshold |
| 71.03474 d | 514.1 | 1 | 8.742 | 1 | threshold (1 transit with data; odd/even depths differ by 3.4σ (301 and 703 ppm): an eclipsing binary at 142.0695 d?) |
| 86.24577 d | 619.4 | 0.868 | 8.222 | 1 | threshold (1 transit with data) |
| 58.01755 d | 411.6 | 1.18 | 7.79 | 11 | threshold (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 25, 12.3σ; another planet's transit or a gap's edge?)) |
| 18.68116 d | 166.6 | 2.34 | 7.658 | 56 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

