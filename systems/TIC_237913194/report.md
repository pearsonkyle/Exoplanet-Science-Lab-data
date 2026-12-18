# TIC 237913194

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 237913194 | 9 | 30 min, 2 min | 109,636 | 2458325 to 2461205 |

## TIC 237913194 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | 15 | 1.88 | 0.10323 +0.00728 −0.00397 | 85.81 +0.16 −0.20 | 0.917 +0.017 −0.013 | 23.17 +0.61 −0.68 | 2.039 +0.035 −0.032 | 10656 +1556 −803 | ok, 15 windows |

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**All missions on one line:** 15 times over 7.8 yr; T0 2459896.713505 ± 0.000338, P 15.16888060 ± 5.0e-6 d; χ²ᵣ 0.6805, scatter 1.501 min (median error 1.88 min). No flag.

No period stands out in the O − C.

Period change (not significant): 91.03 ± 435 ms/yr (ΔBIC 2.664).

![O − C of TIC 237913194 b](figures/TIC_237913194_b_oc.svg)

**Transits and velocities in one fit** (51 velocities: Gaia RVS, 51; left out as too coarse for this planet: ESPRESSO19 SINGLEHR11 · DRS 3.3.10): the sets are too coarse for this planet: K < 819.1 m/s, mass < 8.382 M Jup (95%), e held. The catalogue: K 191.3 m/s, 1.942 M Jup, e 0.575.

![TIC 237913194 b folded, TESS](figures/TIC_237913194_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 237913194 b subtracted; 109,069 points over 2879.14 d, white noise 2152 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.2266 d | 2926 | 1.37 | 10.37 | 1 |  (1 transit with data) |
| 85.8516 d | 3424 | 0.886 | 9.786 | 1 |  (1 transit with data) |
| 76.17898 d | 2072 | 1.49 | 9.438 | 3 | alias (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 0, 3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.6σ (1053 and 2763 ppm): an eclipsing binary at 152.3580 d?) |
| 42.51883 d | 2243 | 1.27 | 9.431 | 2 | alias |
| 50.23365 d | 1723 | 1.62 | 9.287 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

