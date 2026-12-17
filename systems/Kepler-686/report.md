# Kepler-686

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 399794420 | 7 | 2 min | 123,720 | 2459391 to 2460533 |
| Kepler | kplr003935914 | 15 | 29 min | 59,061 | 2455003 to 2456424 |

## Kepler-686 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 110 | folded (SNR 21.9) | — | 0.13271 +0.00492 −0.00477 | 81.18 +1.10 −1.02 | 0.733 +0.043 −0.055 | 4.79 +0.27 −0.26 | 2.241 +0.069 −0.075 | 17612 +1329 −1244 | ok, 110 windows |
| Kepler | 765 | 764 | 1.11 | 0.12070 +0.00056 −0.00096 | 82.65 +0.20 −0.32 | 0.682 +0.019 −0.010 | 5.33 +0.07 −0.08 | 2.054 +0.007 −0.008 | 14569 +135 −232 | ok, not converged, 764 windows |

TESS: too shallow to time transit by transit; all 122 transits folded at one period: T0 2459961.71222 ± 0.00147, P 1.5947348 ± 0.00000709 d, 15900 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 764 times over 3.9 yr; T0 2455722.878506 ± 0.000029, P 1.59474540 ± 1.1e-7 d; χ²ᵣ 1.112, scatter 1.334 min (median error 1.11 min). No flag.

No period stands out in the O − C.

Period change (not significant): -2.004 ± 19.2 ms/yr (ΔBIC 6.626).

![O − C of Kepler-686 b](figures/Kepler-686_b_oc.svg)

**Velocities:** no velocities.

![Kepler-686 b folded, TESS](figures/Kepler-686_b_tess_fold.svg)

![Kepler-686 b folded, Kepler](figures/Kepler-686_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-686 b subtracted; 123,199 points over 1142.48 d, white noise 44890 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 69.68487 d | 27010 | 5.37 | 9.04 | 2 | candidate (single event: one transit carries 58% of the SNR²) |
| 68.81278 d | 26110 | 5.41 | 8.78 | 2 | candidate (single event: one transit carries 62% of the SNR²) |
| 65.34121 d | 23900 | 5.87 | 8.392 | 2 | candidate (single event: one transit carries 65% of the SNR²) |
| 73.15461 d | 24410 | 5.87 | 8.053 | 2 | candidate (single event: one transit carries 72% of the SNR²) |
| 91.44327 d | 24330 | 5.87 | 8.027 | 2 | candidate (single event: one transit carries 71% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-686 b subtracted; 58,949 points over 1421.2 d, white noise 585.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.310897 d | 194.4 | 0.54 | 5.824 | 0 |  (0 transits with data) |
| 0.5213176 d | 87.22 | 0.295 | 4.864 | 0 |  (0 transits with data) |
| 1.399386 d | 97.56 | 0.579 | 4.65 | 0 |  (0 transits with data) |
| 0.9767118 d | 92.85 | 0.422 | 4.549 | 0 |  (0 transits with data) |
| 7.974076 d | 56.25 | 7.93 | 4.286 | 156 | residue (inconsistent depths: χ²/dof 1.6) |

![Periodogram, Kepler](figures/residual_kepler.svg)

