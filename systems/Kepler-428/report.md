# Kepler-428

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122596693 | 7 | 2 min | 128,804 | 2459391 to 2460559 |
| Kepler | kplr005358624 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-428 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 53 | folded (SNR 39.5) | — | 0.14624 +0.00334 −0.00300 | 88.76 +0.81 −0.67 | 0.257 +0.122 −0.166 | 11.72 +0.34 −0.43 | 2.567 +0.042 −0.045 | 21385 +987 −868 | ok, 53 windows |
| Kepler | 382 | 382 | 0.478 | 0.13223 +0.00110 −0.00048 | 89.47 +0.37 −0.49 | 0.107 +0.097 −0.075 | 11.58 +0.06 −0.14 | 2.626 +0.005 −0.005 | 17485 +291 −126 | ok, not converged, 382 windows |

TESS: too shallow to time transit by transit; all 56 transits folded at one period: T0 2459974.19144 ± 0.00195, P 3.5256427 ± 0.0000203 d, 21600 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 382 times over 4.0 yr; T0 2455662.341271 ± 0.000017, P 3.52563259 ± 1.5e-7 d; χ²ᵣ 0.9836, scatter 0.5041 min (median error 0.478 min). No flag.

No period stands out in the O − C.

Period change (not significant): 45.18 ± 24.9 ms/yr (ΔBIC 2.654).

![O − C of Kepler-428 b](figures/Kepler-428_b_oc.svg)

**Velocities:** no velocities.

**Long baseline:** 409 times over 15.28 yr (Kepler 382, TESS 27): dP/dt 18.01 ± 11 ms/yr (ΔBIC 3.333). No flag; Q′★ above 1.0e+5 (95%) if the planet raises the tide.

![All published times of Kepler-428 b](figures/Kepler-428_b_baseline.svg)

![Kepler-428 b folded, TESS](figures/Kepler-428_b_tess_fold.svg)

![Kepler-428 b folded, Kepler](figures/Kepler-428_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-428 b subtracted; 128,329 points over 1168.55 d, white noise 27070 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 53.97145 d | 13120 | 2.26 | 6.887 | 4 | candidate |
| 12.92901 d | 6693 | 2.38 | 6.671 | 14 | candidate |
| 4.595981 d | 4957 | 0.998 | 5.204 | 37 | unstable |
| 27.94623 d | 6987 | 2.92 | 5.203 | 8 | candidate |
| 7.1382 d | 5616 | 0.964 | 5.018 | 28 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-428 b subtracted; 64,675 points over 1459.45 d, white noise 360.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 56.41074 d | 1334 | 0.293 | 11.52 | 0 | threshold (0 transits with data) |
| 74.04909 d | 637.7 | 0.956 | 9.609 | 0 | residue (0 transits with data) |
| 91.71458 d | 785 | 0.785 | 8.147 | 0 | threshold (0 transits with data) |
| 77.57105 d | 310.2 | 3.25 | 8.013 | 17 | residue (one transit deviates (epoch 12, 4.8σ; another planet's transit or a gap's edge?)) |
| 89.9711 d | 462.7 | 1.45 | 7.616 | 15 | residue (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 11, 11.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.8σ (744 and 163 ppm): an eclipsing binary at 179.9422 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

