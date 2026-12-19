# TOI-1789

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 172518755 | 7 | 30 min, 2 min, 3 min | 75,375 | 2458870 to 2461063 |

## TOI-1789 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 44 | 44 | 2.18 | 0.07624 +0.01399 −0.00800 | 78.36 +0.50 −0.53 | 0.984 +0.017 −0.013 | 4.87 +0.15 −0.13 | 2.243 +0.039 −0.026 | 5812 +2329 −1155 | ok, 44 windows |

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**All missions on one line:** 44 times over 6.0 yr; T0 2459659.788791 ± 0.000236, P 3.20871017 ± 1.6e-6 d; χ²ᵣ 1.076, scatter 2.287 min (median error 2.18 min). No flag.

No period stands out in the O − C.

Period change (not significant): -270.5 ± 138 ms/yr (ΔBIC -0.3597).

![O − C of TOI-1789 b](figures/TOI-1789_b_oc.svg)

**Transits and velocities in one fit** (22 velocities: Gaia RVS, 22): the sets are too coarse for this planet: K < 429.9 m/s, mass < 4.133 M Jup (95%), e held. The catalogue: K 72 m/s, 0.7 M Jup.

![TOI-1789 b folded, TESS](figures/TOI-1789_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1789 b subtracted; 75,077 points over 2192.32 d, white noise 696.1 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 7.03. Listed: 69.56647 d (1178 ppm, SNR 12.09, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 69.56647 d | 1178 | 6.25 | 12.09 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 84.55077 d | 682.2 | 3.5 | 10.63 | 2 | alias (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 7, 3.1σ; another planet's transit or a gap's edge?)) |
| 85.43003 d | 766.4 | 2.45 | 9.906 | 2 | candidate (single event: one transit carries 66% of the SNR²; odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (585 and 1104 ppm): an eclipsing binary at 170.8601 d?) |
| 71.23174 d | 310.6 | 6.34 | 8.516 | 3 | candidate |
| 25.8988 d | 264.7 | 3.69 | 7.668 | 6 | candidate (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 25, 5.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.4σ (418 and 173 ppm): an eclipsing binary at 51.7976 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

