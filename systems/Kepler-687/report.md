# Kepler-687

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121988890 | 2 | 2 min | 34,551 | 2460480 to 2460533 |
| Kepler | kplr004049131 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-687 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.31) | — | — | — | — | — | — | — | not run |
| Kepler | 70 | 67 | 7.58 | 0.04117 +0.00081 −0.00072 | 89.64 +0.23 −0.21 | 0.243 +0.125 −0.157 | 38.28 +0.99 −1.48 | 4.138 +0.057 −0.058 | 1695 +68 −59 | ok, 67 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.31; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 67 times over 3.9 yr; T0 2455670.622374 ± 0.000932, P 20.50583380 ± 4.8e-5 d; χ²ᵣ 2.189, scatter 12.75 min (median error 7.58 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -690.8 ± 7940 ms/yr (ΔBIC 4.188).

![O − C of Kepler-687 b](figures/Kepler-687_b_oc.svg)

**Velocities:** no velocities.

![Kepler-687 b folded, Kepler](figures/Kepler-687_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-687 b subtracted; 34,340 points over 53.249 d, white noise 25070 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.849355 d | 10730 | 0.424 | 5.328 | 17 | candidate |
| 11.40982 d | 16180 | 0.886 | 5.321 | 4 | candidate |
| 1.869599 d | 8678 | 0.412 | 5.286 | 26 | candidate |
| 7.922539 d | 13440 | 0.62 | 5.228 | 7 | alias |
| 13.14137 d | 16430 | 0.927 | 5.217 | 3 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-687 b subtracted; 64,555 points over 1459.45 d, white noise 451.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.61. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.05793 d | 526.6 | 1.73 | 7.957 | 17 | threshold (inconsistent depths: χ²/dof 4.8) |
| 99.98563 d | 338.1 | 3.96 | 6.804 | 14 | candidate (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 13, 10.0σ; another planet's transit or a gap's edge?)) |
| 10.70066 d | 154.9 | 1.73 | 6.325 | 121 | candidate (inconsistent depths: χ²/dof 1.8) |
| 12.66878 d | 170.7 | 1.69 | 6.272 | 102 | alias (one transit deviates (epoch 50, 5.8σ; another planet's transit or a gap's edge?)) |
| 4.753249 d | 156.5 | 0.66 | 5.937 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

