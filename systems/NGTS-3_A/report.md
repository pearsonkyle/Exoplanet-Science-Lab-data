# NGTS-3 A

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 124778445 | 5 | 2 min | 92,189 | 2459202 to 2461345 |

## NGTS-3 A b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 80 | 79 | 3.87 | 0.12635 +0.00177 −0.00160 | 88.16 +1.23 −1.37 | 0.209 +0.139 −0.138 | 6.45 +0.14 −0.23 | 2.203 +0.026 −0.022 | 15964 +449 −402 | ok, 79 windows |

**All missions on one line:** 79 times over 5.9 yr; T0 2460682.747158 ± 0.000292, P 1.67537120 ± 6.3e-7 d; χ²ᵣ 0.8565, scatter 3.76 min (median error 3.87 min). No flag.

No period stands out in the O − C.

Period change (not significant): 40.62 ± 86.9 ms/yr (ΔBIC 4.151).

![O − C of NGTS-3 A b](figures/NGTS-3_A_b_oc.svg)

**Transits and velocities in one fit** (7 velocities: HARPS15 · DRS 3.3.6, 7): the amplitude is not measured: K < 3162 m/s, mass < 19.92 M Jup (95%), e held. The catalogue: K -404 m/s, 2.38 M Jup.

![NGTS-3 A b folded, TESS](figures/NGTS-3_A_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** NGTS-3 A b subtracted; 91,481 points over 2143.5 d, white noise 12750 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 6.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.12853 d | 10090 | 1.8 | 9.117 | 3 | candidate |
| 71.9729 d | 8845 | 2.31 | 8.691 | 3 | alias (single event: one transit carries 52% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (11097 and 4454 ppm): an eclipsing binary at 143.9458 d?) |
| 57.58127 d | 9883 | 1.8 | 8.459 | 3 | alias (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 25, -3.2σ; another planet's transit or a gap's edge?)) |
| 50.81998 d | 7193 | 2.33 | 7.964 | 4 | candidate (single event: one transit carries 59% of the SNR²) |
| 82.79527 d | 11270 | 1.8 | 7.924 | 2 | candidate (single event: one transit carries 63% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

