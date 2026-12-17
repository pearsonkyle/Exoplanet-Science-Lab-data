# Kepler-867

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 399915645 | 5 | 2 min | 75,547 | 2460313 to 2460559 |
| Kepler | kplr012400538 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-867 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.3) | — | — | — | — | — | — | — | not run |
| Kepler | 10 | 10 | 6.27 | 0.04420 +0.00050 −0.00048 | 89.95 +0.04 −0.05 | 0.099 +0.096 −0.070 | 110.65 +1.22 −1.73 | 10.762 +0.092 −0.096 | 1954 +44 −43 | ok, 10 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.3; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 10 times over 3.7 yr; T0 2455572.255026 ± 0.002040, P 150.24138155 ± 7.2e-4 d; χ²ᵣ 1.911, scatter 8.942 min (median error 6.27 min). No flag.

No period stands out in the O − C.

Period change (not significant): 210000 ± 124000 ms/yr (ΔBIC -3.164).

![O − C of Kepler-867 b](figures/Kepler-867_b_oc.svg)

**Velocities:** no velocities.

![Kepler-867 b folded, Kepler](figures/Kepler-867_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-867 b subtracted; 75,064 points over 246.343 d, white noise 19340 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 4.75. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 53.71729 d | 14790 | 4.32 | 10.94 | 2 | candidate (single event: one transit carries 82% of the SNR²) |
| 54.86807 d | 16350 | 6.62 | 10.72 | 2 | alias (single event: one transit carries 90% of the SNR²; odd/even depths differ by 3.1σ (17820 and 8762 ppm): an eclipsing binary at 109.7361 d?) |
| 27.44802 d | 15690 | 4.78 | 10.64 | 2 | alias (single event: one transit carries 90% of the SNR²) |
| 62.54896 d | 14060 | 4.32 | 10.48 | 2 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 0, -2.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (17998 and 8643 ppm): an eclipsing binary at 125.0979 d?) |
| 39.8731 d | 21870 | 6.01 | 10.33 | 3 | candidate (single event: one transit carries 71% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-867 b subtracted; 64,592 points over 1459.45 d, white noise 420.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.510395 d | 190.9 | 0.637 | 5.649 | 0 |  (0 transits with data) |
| 14.8307 d | 188.3 | 0.964 | 5.601 | 0 |  (0 transits with data) |
| 32.93574 d | 167.5 | 2.54 | 5.59 | 44 | candidate |
| 6.695459 d | 122.8 | 0.986 | 5.477 | 2 | candidate |
| 3.188206 d | 96.47 | 0.744 | 5.383 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

