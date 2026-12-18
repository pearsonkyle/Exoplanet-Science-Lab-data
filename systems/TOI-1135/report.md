# TOI-1135

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 154872375 | 12 | 2 min, 30 min | 185,677 | 2458683 to 2460663 |

## TOI-1135 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 36 | 36 | 1.1 | 0.07107 +0.00025 −0.00044 | 88.60 +0.32 −0.20 | 0.346 +0.045 −0.074 | 14.10 +0.34 −0.22 | 4.450 +0.016 −0.012 | 5051 +35 −63 | ok, not converged, 36 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 36 times over 5.4 yr; T0 2459535.092057 ± 0.000238, P 8.02773183 ± 3.1e-6 d; χ²ᵣ 3.677, scatter 3.329 min (median error 1.1 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -255.5 ± 342 ms/yr (ΔBIC 1.532).

![O − C of TOI-1135 b](figures/TOI-1135_b_oc.svg)

**Transits and velocities in one fit** (27 velocities: Gaia RVS, 27): the sets are too coarse for this planet: K < 472.4 m/s, mass < 4.995 M Jup (95%), e held. The catalogue: K 8 m/s, 0.185 M Jup, e 0.062.

![TOI-1135 b folded, TESS](figures/TOI-1135_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1135 b subtracted; 184,913 points over 1979.44 d, white noise 660.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.35851 d | 2126 | 4.58 | 9.925 | 2 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 1, -3.1σ; another planet's transit or a gap's edge?)) |
| 93.06906 d | 1986 | 6.38 | 9.796 | 3 | candidate (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 2, -3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.7σ (2745 and 1258 ppm): an eclipsing binary at 186.1381 d?) |
| 80.57981 d | 2521 | 8.23 | 9.358 | 2 | alias (single event: one transit carries 91% of the SNR²) |
| 72.66658 d | 1501 | 4.19 | 9.31 | 4 | candidate (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 27.7) |
| 52.309 d | 1384 | 3.27 | 9.123 | 5 | alias (inconsistent depths: χ²/dof 19.3; odd/even depths differ by 4.7σ; odd/even depths differ by 4.6σ (1998 and 592 ppm): an eclipsing binary at 104.6180 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

