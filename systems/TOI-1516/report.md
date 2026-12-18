# TOI-1516

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 376637093 | 10 | 30 min, 2 min | 99,419 | 2458765 to 2460636 |

## TOI-1516 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 107 | 107 | 0.452 | 0.12000 +0.00031 −0.00030 | 88.18 +0.49 −0.38 | 0.191 +0.038 −0.050 | 6.00 +0.05 −0.04 | 2.904 +0.005 −0.004 | 14401 +75 −72 | ok, not converged, 107 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 107 times over 5.1 yr; T0 2460070.894005 ± 0.000034, P 2.05601404 ± 1.2e-7 d; χ²ᵣ 0.8756, scatter 0.6714 min (median error 0.452 min). No flag.

No period stands out in the O − C.

Period change (not significant): -20.73 ± 13.8 ms/yr (ΔBIC 2.423).

![O − C of TOI-1516 b](figures/TOI-1516_b_oc.svg)

**Transits and velocities in one fit** (26 velocities: Gaia RVS, 26): the amplitude is not measured: K < 1301 m/s, mass < 8.713 M Jup (95%), e 0.168 +0.292 −0.131 (consistent with zero: under 0.548 at 95%). The catalogue: K 460.7 m/s, 3.16 M Jup.

![TOI-1516 b folded, TESS](figures/TOI-1516_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1516 b subtracted; 98,893 points over 1871.28 d, white noise 1204 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.81. Listed: 74.67308 d (2384 ppm, SNR 19.99, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.67308 d | 2384 | 11.4 | 19.99 | 2 | threshold (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 22, -3.8σ; another planet's transit or a gap's edge?)) |
| 88.31836 d | 2681 | 2.96 | 16.85 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 2, -6.1σ; another planet's transit or a gap's edge?)) |
| 70.55966 d | 2079 | 4.51 | 16.73 | 2 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 3, -6.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.6σ; odd/even depths differ by 8.6σ (648 and 2871 ppm): an eclipsing binary at 141.1193 d?) |
| 97.69998 d | 1928 | 4.51 | 15.69 | 3 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 2, -8.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ (934 and 1994 ppm): an eclipsing binary at 195.4000 d?) |
| 79.99876 d | 2005 | 2.71 | 15.15 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, 8.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.8σ; odd/even depths differ by 10.9σ (705 and 3608 ppm): an eclipsing binary at 159.9975 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

