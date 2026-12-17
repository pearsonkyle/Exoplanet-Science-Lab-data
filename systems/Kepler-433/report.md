# Kepler-433

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 169556484 | 5 | 2 min | 91,929 | 2459770 to 2460559 |
| Kepler | kplr005728139 | 22 | 29 min, 59 s | 480,735 | 2454965 to 2456424 |

## Kepler-433 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | folded (SNR 9.3) | — | 0.06846 +0.00385 −0.00365 | 87.11 +2.04 −1.84 | 0.319 +0.185 −0.225 | 6.28 +0.36 −0.38 | 6.575 +0.384 −0.375 | 4686 +541 −486 | ok, 26 windows |
| Kepler | 227 | 227 | 1.71 | — | — | — | — | — | — | no posterior, 227 windows |

TESS: too shallow to time transit by transit; all 27 transits folded at one period: T0 2460165.73703 ± 0.00513, P 5.3338388 ± 0.00012 d, 4470 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 57 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped (time limit reached) with 2.7 effective samples: no uncertainties can be given. Run it for longer.

**All missions on one line:** 227 times over 4.0 yr; T0 2455658.412403 ± 0.000079, P 5.33408245 ± 1.0e-6 d; χ²ᵣ 1.068, scatter 1.853 min (median error 1.71 min). No flag.

No period stands out in the O − C.

Period change (not significant): -136.5 ± 177 ms/yr (ΔBIC 4.792).

![O − C of Kepler-433 b](figures/Kepler-433_b_oc.svg)

**Velocities:** no velocities.

**Long baseline:** 228 times over 15.17 yr (Kepler 227, TESS 1): dP/dt 68.16 ± 139 ms/yr (ΔBIC 5.188). No flag.

![All published times of Kepler-433 b](figures/Kepler-433_b_baseline.svg)

![Kepler-433 b folded, TESS](figures/Kepler-433_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-433 b subtracted; 91,589 points over 789.307 d, white noise 19580 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 4.85. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.15911 d | 10880 | 3.81 | 6.653 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 13.94149 d | 6863 | 1.52 | 5.987 | 10 | candidate |
| 11.57499 d | 3636 | 4.1 | 5.057 | 11 | candidate |
| 1.694519 d | 3714 | 0.422 | 4.767 | 74 | candidate |
| 2.513106 d | 1528 | 3.59 | 4.57 | 52 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-433 b subtracted; 479,552 points over 1459.45 d, white noise 267.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.67. Listed: 0.8888087 d (27.78 ppm, SNR 10.97, 1442 transits); 13.11593 d (72.51 ppm, SNR 9.259, 96 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.186779 d | 31.04 | 31.8 | 12.01 | 596 | alias (inconsistent depths: χ²/dof 1.4) |
| 2.622911 d | 31.18 | 32.2 | 11.09 | 499 | alias (inconsistent depths: χ²/dof 1.5) |
| 5.334092 d | 82.63 | 9.17 | 11.03 | 238 | residue (inconsistent depths: χ²/dof 2.9) |
| 2.3877 d | 30.85 | 29.5 | 11.02 | 548 | alias (inconsistent depths: χ²/dof 1.6) |
| 0.8888087 d | 27.78 | 13.5 | 10.97 | 1442 | threshold (inconsistent depths: χ²/dof 1.6) |

![Periodogram, Kepler](figures/residual_kepler.svg)

