# Kepler-719

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271767300 | 3 | 2 min | 56,389 | 2459391 to 2459824 |
| Kepler | kplr008039892 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-719 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 4.57) | — | — | — | — | — | — | — | not run |
| Kepler | 269 | 268 | 2.47 | 0.07802 +0.00081 −0.00097 | 86.91 +0.70 −0.49 | 0.468 +0.056 −0.090 | 8.70 +0.38 −0.28 | 4.282 +0.025 −0.026 | 6087 +127 −150 | ok, not converged, 268 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.57; 7.1 and above the same search at other phases are needed).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 268 times over 4.0 yr; T0 2455692.436358 ± 0.000118, P 5.00731610 ± 1.5e-6 d; χ²ᵣ 1.279, scatter 3.014 min (median error 2.47 min). No flag.

No period stands out in the O − C.

Period change (not significant): 216.5 ± 247 ms/yr (ΔBIC 4.608).

![O − C of Kepler-719 b](figures/Kepler-719_b_oc.svg)

**Velocities:** no velocities.

![Kepler-719 b folded, Kepler](figures/Kepler-719_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-719 b subtracted; 56,239 points over 433.571 d, white noise 63190 ppm; periods 0.5 to 51.353 d; the periodogram's noise floor is SNR 4.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.611179 d | 28890 | 0.395 | 5.829 | 18 | unstable |
| 6.651617 d | 22160 | 0.905 | 5.613 | 12 | candidate |
| 0.9550545 d | 9670 | 0.698 | 5.538 | 82 | candidate |
| 1.0346 d | 15590 | 0.27 | 5.447 | 78 | candidate |
| 3.385928 d | 21390 | 0.526 | 5.417 | 21 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-719 b subtracted; 64,609 points over 1459.45 d, white noise 559.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.39. Listed: 91.83954 d (626.3 ppm, SNR 11.41, 14 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.46384 d | 2439 | 0.556 | 14.48 | 0 | threshold (0 transits with data) |
| 91.83954 d | 626.3 | 4.75 | 11.41 | 14 | threshold (inconsistent depths: χ²/dof 53.1; odd/even depths differ by 10.8σ; odd/even depths differ by 10.8σ (34 and 1214 ppm): an eclipsing binary at 183.6791 d?) |
| 52.47927 d | 478.9 | 2.84 | 9.58 | 26 | threshold (inconsistent depths: χ²/dof 26.2) |
| 73.46967 d | 448.4 | 4.41 | 9.525 | 20 | threshold (inconsistent depths: χ²/dof 39.6) |
| 40.81931 d | 356.5 | 3.6 | 8.977 | 34 | threshold (inconsistent depths: χ²/dof 19.2) |

![Periodogram, Kepler](figures/residual_kepler.svg)
