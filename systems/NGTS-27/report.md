# NGTS-27

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 305739565 | 4 | 30 min, 10 min, 2 min | 36,834 | 2458597 to 2461151 |

## NGTS-27 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | 23 | 7.22 | 0.08342 +0.00131 −0.00149 | 84.16 +1.15 −1.00 | 0.505 +0.063 −0.082 | 4.97 +0.22 −0.19 | 5.020 +0.070 −0.074 | 6959 +220 −246 | ok, 23 windows |

**All missions on one line:** 23 times over 7.0 yr; T0 2460138.240788 ± 0.001060, P 3.37043087 ± 4.3e-6 d; χ²ᵣ 1.302, scatter 8.791 min (median error 7.22 min). No flag.

No period stands out in the O − C.

Period change (not significant): -272.1 ± 309 ms/yr (ΔBIC 2.123).

![O − C of NGTS-27 b](figures/NGTS-27_b_oc.svg)

**Transits and velocities in one fit** (4 velocities: HARPS15 EGGS · DRS 3.3.6, 4; left out as too coarse for this planet: Gaia RVS): K 58.04 +9.85 −11.58 m/s, mass 0.4513 +0.0832 −0.0875 M Jup (143.5 M⊕), e held. The catalogue: K 76.5 m/s, 0.593 M Jup, e 0.

![NGTS-27 b folded, TESS](figures/NGTS-27_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** NGTS-27 b subtracted; 36,664 points over 2554.35 d, white noise 5235 ppm; periods 0.5 to 62.718 d; the periodogram's noise floor is SNR 10700. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.5896 d | 1005000 | 7.18 | 869.9 | 1 | threshold (1 transit with data) |
| 33.07714 d | 972700 | 4.37 | 845.9 | 1 | alias (1 transit with data; odd/even depths differ by 579.6σ (9030 and 947468 ppm): an eclipsing binary at 66.1543 d?) |
| 41.65037 d | 456300 | 2.42 | 551.2 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 444.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 596.7σ; odd/even depths differ by 598.5σ (14299 and 1012942 ppm): an eclipsing binary at 83.3007 d?) |
| 54.46586 d | 456200 | 2.42 | 551 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 444.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 597.0σ; odd/even depths differ by 598.7σ (14299 and 1013737 ppm): an eclipsing binary at 108.9317 d?) |
| 47.20398 d | 454600 | 2.42 | 550.9 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 442.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 594.9σ; odd/even depths differ by 598.8σ (14300 and 1014159 ppm): an eclipsing binary at 94.4080 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

