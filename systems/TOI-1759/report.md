# TOI-1759

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 408636441 | 10 | 2 min | 160,532 | 2458739 to 2460636 |

## TOI-1759 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | 12 | 1.94 | 0.04963 +0.00064 −0.00066 | 89.40 +0.20 −0.15 | 0.410 +0.079 −0.122 | 39.06 +1.90 −1.72 | 3.565 +0.027 −0.028 | 2463 +63 −65 | ok, 12 windows |

**All missions on one line:** 12 times over 5.2 yr; T0 2459876.468265 ± 0.000773, P 18.85005024 ± 2.2e-5 d; χ²ᵣ 3.767, scatter 3.941 min (median error 1.94 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 4666 ± 3120 ms/yr (ΔBIC -5.955).

![O − C of TOI-1759 b](figures/TOI-1759_b_oc.svg)

**Transits and velocities in one fit** (53 velocities: CARMENES VIS, 53; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 3.564 m/s, mass < 0.03361 M Jup (95%), e 0.061 +0.074 −0.044 (consistent with zero: under 0.19 at 95%). The catalogue: K 3.64 m/s, 0.0339806 M Jup, e 0.

![TOI-1759 b folded, TESS](figures/TOI-1759_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1759 b subtracted; 159,833 points over 1897.35 d, white noise 1054 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.94. Listed: 73.73004 d (748.9 ppm, SNR 10.71, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 73.73004 d | 748.9 | 4.67 | 10.71 | 2 | candidate (single event: one transit carries 67% of the SNR²) |
| 67.68355 d | 720.1 | 3.62 | 8.963 | 2 | alias (single event: one transit carries 80% of the SNR²) |
| 95.89189 d | 659 | 3.96 | 8.642 | 2 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 17, -2.7σ; another planet's transit or a gap's edge?)) |
| 54.24133 d | 628.1 | 3.96 | 8.256 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 20, -3.0σ; another planet's transit or a gap's edge?)) |
| 92.16566 d | 421.2 | 4.29 | 8.175 | 4 | alias (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 20, 4.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

