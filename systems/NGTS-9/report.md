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

**TESS:** NGTS-9 b subtracted; 50,402 points over 2228.69 d, white noise 3385 ppm; periods 0.5 to 54.892 d; the periodogram's noise floor is SNR 6.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 53.79507 d | 2493 | 5.3 | 10.68 | 2 | untested (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 13, 4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.9σ; odd/even depths differ by 6.0σ (4096 and 1268 ppm): an eclipsing binary at 107.5901 d?) |
| 50.08506 d | 2493 | 5.3 | 10.68 | 2 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 14, 4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.9σ; odd/even depths differ by 6.0σ (1268 and 4096 ppm): an eclipsing binary at 100.1701 d?) |
| 46.85377 d | 2493 | 5.3 | 10.68 | 2 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 15, 4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.9σ; odd/even depths differ by 6.0σ (4096 and 1268 ppm): an eclipsing binary at 93.7075 d?) |
| 43.33388 d | 2464 | 4.9 | 9.942 | 3 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 17, 4.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.3σ; odd/even depths differ by 6.4σ (4165 and 1002 ppm): an eclipsing binary at 86.6678 d?) |
| 49.11173 d | 2464 | 4.9 | 9.941 | 3 | candidate (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 15, 4.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.3σ; odd/even depths differ by 6.4σ (4165 and 1002 ppm): an eclipsing binary at 98.2235 d?) |

![Periodogram, TESS](figures/residual_tess.svg)
