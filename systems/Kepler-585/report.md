# Kepler-585

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158276273 | 5 | 2 min | 83,047 | 2460313 to 2460559 |
| Kepler | kplr008015907 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-585 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 46 | not recovered (fold SNR 3.19) | — | — | — | — | — | — | — | not run |
| Kepler | 488 | 441 | 6.61 | 0.02649 +0.00034 −0.00042 | 86.99 +0.58 −0.49 | 0.480 +0.059 −0.076 | 9.18 +0.36 −0.34 | 2.082 +0.031 −0.025 | 702 +18 −22 | ok, not converged, 441 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.19; 7.1 and above the same search at other phases are needed).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 441 times over 4.0 yr; T0 2455678.587914 ± 0.000224, P 2.75235882 ± 1.5e-6 d; χ²ᵣ 1.125, scatter 8.039 min (median error 6.61 min). No flag.

No period stands out in the O − C.

Period change (not significant): -64.84 ± 254 ms/yr (ΔBIC 6.016).

![O − C of Kepler-585 b](figures/Kepler-585_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-585 b folded, Kepler](figures/Kepler-585_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-585 b subtracted; 82,612 points over 246.344 d, white noise 9417 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 4.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.853499 d | 2031 | 1.06 | 6.059 | 31 | candidate |
| 10.15346 d | 3374 | 0.845 | 5.61 | 12 | candidate |
| 25.30206 d | 2334 | 2.73 | 5.15 | 6 | candidate (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 0, 3.3σ; another planet's transit or a gap's edge?)) |
| 22.21426 d | 2320 | 3.21 | 5.055 | 6 | candidate (single event: one transit carries 61% of the SNR²) |
| 6.470243 d | 1587 | 1.49 | 4.277 | 18 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-585 b subtracted; 64,558 points over 1459.45 d, white noise 177.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.59. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.5403 d | 106 | 8.39 | 11.92 | 34 | threshold (inconsistent depths: χ²/dof 6.2) |
| 19.26959 d | 72.17 | 8.31 | 11.67 | 72 | alias (inconsistent depths: χ²/dof 5.3; odd/even depths differ by 4.8σ; odd/even depths differ by 4.4σ (52 and 106 ppm): an eclipsing binary at 38.5392 d?; odd/even transits offset by 118.4 min (4.1σ): an eccentric eclipsing binary at 38.5392 d?) |
| 77.07871 d | 121.7 | 10.6 | 10.18 | 15 | alias (inconsistent depths: χ²/dof 12.0) |
| 97.71137 d | 134.7 | 8.57 | 9.493 | 13 | threshold (inconsistent depths: χ²/dof 9.1; odd/even depths differ by 7.0σ; odd/even depths differ by 7.0σ (32 and 231 ppm): an eclipsing binary at 195.4227 d?) |
| 9.631765 d | 43.78 | 7.16 | 9.062 | 140 | alias (inconsistent depths: χ²/dof 3.8; odd/even depths differ by 6.3σ; odd/even depths differ by 6.3σ (74 and 13 ppm): an eclipsing binary at 19.2635 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

