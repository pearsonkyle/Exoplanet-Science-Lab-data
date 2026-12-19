# TOI-1898

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 91987762 | 6 | 2 min, 3 min | 82,622 | 2458870 to 2461063 |

## TOI-1898 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | 3 | 0.715 | 0.05478 +0.00033 −0.00034 | 87.64 +0.11 −0.10 | 0.761 +0.014 −0.015 | 35.32 +0.93 −0.86 | 4.315 +0.029 −0.028 | 3001 +37 −37 | ok, 3 windows |

**All missions on one line:** 3 times over 1.9 yr; T0 2459303.953768 ± 0.000293, P 45.52216518 ± 4.2e-5 d; χ²ᵣ 0.3528, scatter 0.2545 min (median error 0.715 min). No flag.

![O − C of TOI-1898 b](figures/TOI-1898_b_oc.svg)

**Transits and velocities in one fit** (42 velocities: Gaia RVS, 42): the sets are too coarse for this planet: K < 151.9 m/s, mass < 2.706 M Jup (95%), e held. The catalogue: K 22.9 m/s, 0.40587939 M Jup, e 0.485.

![TOI-1898 b folded, TESS](figures/TOI-1898_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1898 b subtracted; 82,252 points over 2192.51 d, white noise 312.3 ppm; periods 0.5 to 76.599 d; the periodogram's noise floor is SNR 5.82. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.2326 d | 208.4 | 1.6 | 6.76 | 4 | alias (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 19, 4.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.7σ (466 and 128 ppm): an eclipsing binary at 68.4652 d?) |
| 18.97914 d | 154.8 | 1.81 | 6.76 | 7 | candidate (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 34, 4.5σ; another planet's transit or a gap's edge?)) |
| 40.26385 d | 181.3 | 2.64 | 6.612 | 4 | unstable (single event: one transit carries 78% of the SNR²) |
| 32.01557 d | 231.4 | 1.53 | 6.456 | 3 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 20, 3.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.5σ (126 and 471 ppm): an eclipsing binary at 64.0311 d?) |
| 66.88516 d | 145.8 | 4.27 | 6.436 | 3 | candidate (single event: one transit carries 53% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

