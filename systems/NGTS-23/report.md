# NGTS-23

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 77287067 | 2 | 2 min | 43,215 | 2460989 to 2461291 |

## NGTS-23 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | 13 | 4.91 | 0.11179 +0.00212 −0.00201 | 88.31 +1.08 −1.00 | 0.249 +0.131 −0.156 | 8.44 +0.24 −0.33 | 4.006 +0.061 −0.062 | 12497 +479 −446 | ok, 13 windows |

**All missions on one line:** 13 times over 0.8 yr; T0 2461085.529950 ± 0.000911, P 4.07639645 ± 3.2e-5 d; χ²ᵣ 0.7929, scatter 4.088 min (median error 4.91 min). No flag.

No period stands out in the O − C.

Period change (not significant): -6374 ± 65500 ms/yr (ΔBIC 2.555).

![O − C of NGTS-23 b](figures/NGTS-23_b_oc.svg)

**Transits and velocities in one fit** (13 velocities: Gaia RVS, 13; left out as too coarse for this planet: HARPS15 · DRS 3.3.6): the sets are too coarse for this planet: K < 7863 m/s, mass < 62.33 M Jup (95%), e held. The catalogue: K 78 m/s, 0.613 M Jup, e 0.

![NGTS-23 b folded, TESS](figures/NGTS-23_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** NGTS-23 b subtracted; 42,736 points over 302.227 d, white noise 9346 ppm; periods 0.5 to 43.471 d; the periodogram's noise floor is SNR 4.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.41645 d | 4028 | 5.88 | 8.144 | 4 | candidate (one transit deviates (epoch 1, -3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ) |
| 9.62249 d | 2869 | 3.76 | 7.25 | 8 | candidate (one transit deviates (epoch 0, 3.6σ; another planet's transit or a gap's edge?)) |
| 21.65065 d | 3381 | 4.38 | 7.071 | 4 | alias (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 0, 3.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.8σ (1530 and 5183 ppm): an eclipsing binary at 43.3013 d?) |
| 4.8049 d | 1517 | 5.22 | 6.709 | 16 | unstable (inconsistent depths: χ²/dof 4.6) |
| 20.80945 d | 4024 | 3.44 | 6.387 | 3 | candidate (single event: one transit carries 79% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

