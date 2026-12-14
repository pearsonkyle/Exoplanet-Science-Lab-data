# Kepler-1360

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 239287622 | 9 | 30 min, 10 min, 2 min | 85,002 | 2458683 to 2460559 |
| Kepler | kplr009244508 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1360 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.68) | — | — | — | — | — | — | — | not run |
| Kepler | 34 | 22 | 35.6 | 0.01863 +0.00051 −0.00043 | 89.52 +0.31 −0.42 | 0.230 +0.177 −0.149 | 27.67 +0.92 −1.46 | 11.033 +0.267 −0.290 | 347 +19 −16 | ok, 22 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.68; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 22 times over 3.6 yr; T0 2455649.467437 ± 0.007610, P 40.53012925 ± 7.2e-4 d; χ²ᵣ 3.132, scatter 67.05 min (median error 35.6 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -379600 ± 166000 ms/yr (ΔBIC -13.2).

![O − C of Kepler-1360 b](figures/Kepler-1360_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1360 b folded, Kepler](figures/Kepler-1360_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1360 b subtracted; 84,595 points over 1875.84 d, white noise 8086 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 69.09504 d | 6786 | 5.98 | 8.095 | 2 | alias (single event: one transit carries 67% of the SNR²) |
| 74.26955 d | 5899 | 6.5 | 7.841 | 3 | candidate (single event: one transit carries 59% of the SNR²) |
| 75.48852 d | 7404 | 5.45 | 7.588 | 2 | alias (single event: one transit carries 76% of the SNR²) |
| 86.27225 d | 7262 | 5.09 | 7.251 | 3 | alias (single event: one transit carries 76% of the SNR²) |
| 30.2276 d | 3587 | 3.91 | 6.879 | 8 | alias (single event: one transit carries 50% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1360 b subtracted; 64,604 points over 1459.45 d, white noise 221.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.84. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.947698 d | 40.95 | 8.89 | 11.52 | 461 | threshold |
| 0.9826952 d | 19.96 | 7.48 | 8.962 | 1369 | alias |
| 1.473795 d | 25.22 | 6.06 | 8.423 | 914 | alias (odd/even depths differ by 5.6σ; odd/even depths differ by 5.6σ (12 and 46 ppm): an eclipsing binary at 2.9476 d?) |
| 5.895357 d | 40.41 | 9.49 | 8.31 | 230 | alias (secondary eclipse at phase 0.503, 96% of the transit's depth (SNR 7.9): a companion that bright is a star (eclipsing binary)) |
| 8.8431 d | 45.3 | 9.21 | 7.476 | 154 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

