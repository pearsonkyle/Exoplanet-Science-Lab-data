# TOI-1855

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 81247740 | 2 | 30 min, 2 min | 11,376 | 2458930 to 2459692 |

## TOI-1855 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | 22 | 1.3 | 0.19607 +0.36050 −0.07800 | 77.51 +1.82 −4.28 | 1.068 +0.391 −0.103 | 4.91 +0.19 −0.14 | 1.236 +0.024 −0.023 | 38442 +271320 −24503 | ok, 22 windows |

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**All missions on one line:** 22 times over 2.1 yr; T0 2459400.074045 ± 0.000230, P 1.36414854 ± 8.8e-7 d; χ²ᵣ 1.456, scatter 1.826 min (median error 1.3 min). No flag.

No period stands out in the O − C.

Period change (not significant): -5595 ± 3660 ms/yr (ΔBIC -0.3194).

![O − C of TOI-1855 b](figures/TOI-1855_b_oc.svg)

**Transits and velocities in one fit** (29 velocities: Gaia RVS, 29): the sets are too coarse for this planet: K < 700.4 m/s, mass < 3.862 M Jup (95%), e held. The catalogue: K 204 m/s, 1.133 M Jup, e 0.033.

![TOI-1855 b folded, TESS](figures/TOI-1855_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1855 b subtracted; 11,279 points over 761.311 d, white noise 914.4 ppm; periods 0.5 to 26.371 d; the periodogram's noise floor is SNR 6.63. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.87714 d | 1792 | 4.31 | 15.1 | 2 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 29, 2.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 4.0σ (2378 and 1420 ppm): an eclipsing binary at 51.7543 d?; odd/even transits offset by 38.4 min (5.5σ): an eccentric eclipsing binary at 51.7543 d?) |
| 20.84433 d | 1530 | 5.07 | 13.84 | 2 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 36, 3.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.5σ; odd/even depths differ by 5.4σ (952 and 2151 ppm): an eclipsing binary at 41.6887 d?) |
| 6.817628 d | 1011 | 3.6 | 11.32 | 4 | alias (single event: one transit carries 77% of the SNR²; inconsistent depths: χ²/dof 32.4; odd/even depths differ by 3.2σ; odd/even depths differ by 4.1σ (1452 and 720 ppm): an eclipsing binary at 13.6353 d?) |
| 10.40107 d | 787.4 | 6.01 | 11.24 | 4 | candidate (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 73, 7.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.5σ; odd/even depths differ by 7.5σ (1345 and 296 ppm): an eclipsing binary at 20.8021 d?) |
| 8.62891 d | 744.2 | 3.86 | 10.41 | 6 | alias (single event: one transit carries 70% of the SNR²; inconsistent depths: χ²/dof 31.8) |

![Periodogram, TESS](figures/residual_tess.svg)

