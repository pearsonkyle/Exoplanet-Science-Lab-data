# NGTS-9

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 176685457 | 4 | 30 min, 2 min | 50,613 | 2458518 to 2460747 |

## NGTS-9 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | 20 | 3.75 | 0.08642 +0.00221 −0.00202 | 84.61 +0.22 −0.23 | 0.886 +0.011 −0.011 | 9.44 +0.30 −0.29 | 2.269 +0.047 −0.047 | 7469 +387 −346 | ok, 20 windows |

**All missions on one line:** 20 times over 6.1 yr; T0 2459964.851645 ± 0.000751, P 4.43528464 ± 4.7e-6 d; χ²ᵣ 1.796, scatter 4.865 min (median error 3.75 min). No flag.

No period stands out in the O − C.

Period change (not significant): 316.9 ± 423 ms/yr (ΔBIC 1.988).

![O − C of NGTS-9 b](figures/NGTS-9_b_oc.svg)

**Transits and velocities in one fit** (49 velocities: Gaia RVS, 49): the sets are too coarse for this planet: K < 2920 m/s, mass < 29.44 M Jup (95%), e held. The catalogue: K 293.44 m/s, 2.9 M Jup, e 0.06.

![NGTS-9 b folded, TESS](figures/NGTS-9_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** NGTS-9 b subtracted; 50,388 points over 2228.69 d, white noise 3384 ppm; periods 0.5 to 54.892 d; the periodogram's noise floor is SNR 6.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 50.08494 d | 2583 | 4.89 | 11.04 | 2 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 14, 4.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.0σ; odd/even depths differ by 6.1σ (1295 and 4144 ppm): an eclipsing binary at 100.1699 d?) |
| 46.85366 d | 2582 | 4.89 | 11.04 | 2 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 15, 4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.0σ; odd/even depths differ by 6.1σ (4144 and 1295 ppm): an eclipsing binary at 93.7073 d?) |
| 53.79494 d | 2582 | 4.89 | 11.04 | 2 | untested (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 13, 4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.0σ; odd/even depths differ by 6.1σ (4144 and 1295 ppm): an eclipsing binary at 107.5899 d?) |
| 52.61966 d | 2466 | 4.9 | 10.35 | 3 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 14, 4.8σ; another planet's transit or a gap's edge?)) |
| 46.0422 d | 2466 | 4.9 | 10.35 | 3 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 16, 4.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

