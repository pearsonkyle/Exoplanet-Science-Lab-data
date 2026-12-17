# Kepler-76

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138644215 | 6 | 2 min | 111,261 | 2459391 to 2460559 |
| Kepler | kplr004570949 | 14 | 29 min | 51,813 | 2454965 to 2456424 |

## Kepler-76 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 103 | folded (SNR 26.3) | — | 0.18359 +0.09166 −0.07062 | 75.22 +1.85 −1.65 | 1.077 +0.105 −0.090 | 4.26 +0.20 −0.19 | 1.427 +0.055 −0.049 | 33706 +42058 −20944 | ok, 103 windows |
| Kepler | 691 | 691 | 0.612 | — | — | — | — | — | — | no posterior, 691 windows |

TESS: too shallow to time transit by transit; all 108 transits folded at one period: T0 2459975.20914 ± 0.000892, P 1.5449313 ± 0.00000409 d, 4680 ppm in the fold.

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

Kepler fit: The sampler stopped (time limit reached) with 2.8 effective samples: no uncertainties can be given. Run it for longer.

**All missions on one line:** 691 times over 4.0 yr; T0 2455657.132002 ± 0.000017, P 1.54492890 ± 6.0e-8 d; χ²ᵣ 1.076, scatter 0.8532 min (median error 0.612 min). No flag.

No period stands out in the O − C.

Period change (not significant): 5.161 ± 10.1 ms/yr (ΔBIC 6.256).

![O − C of Kepler-76 b](figures/Kepler-76_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-76 b folded, TESS](figures/Kepler-76_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-76 b subtracted; 110,914 points over 1168.55 d, white noise 8374 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.20523 d | 10030 | 3.95 | 10.51 | 2 | candidate (single event: one transit carries 59% of the SNR²) |
| 65.47015 d | 10030 | 3.95 | 10.51 | 2 | candidate (single event: one transit carries 59% of the SNR²) |
| 93.99279 d | 6933 | 4.3 | 10.42 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 62.66186 d | 6933 | 4.3 | 10.42 | 2 | alias (single event: one transit carries 54% of the SNR²) |
| 75.19423 d | 6934 | 4.3 | 10.41 | 2 | alias (single event: one transit carries 54% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-76 b subtracted; 51,715 points over 1459.45 d, white noise 132.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.54493 d | 61.57 | 1.12 | 15.51 | 183 | residue (one transit deviates (epoch 336, -3.6σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.558, 67% of the transit's depth (SNR 10.3): a companion that bright is a star (eclipsing binary)) |
| 0.5149759 d | 29.42 | 1.11 | 12.78 | 514 | residue |
| 3.08984 d | 68.26 | 1.01 | 11.7 | 19 | residue |
| 0.7724607 d | 31.86 | 0.969 | 10.67 | 0 | residue (0 transits with data) |
| 4.634808 d | 69.53 | 1.02 | 9.747 | 14 | residue |

![Periodogram, Kepler](figures/residual_kepler.svg)

