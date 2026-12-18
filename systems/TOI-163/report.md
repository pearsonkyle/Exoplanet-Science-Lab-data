# TOI-163

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 179317684 | 41 | 30 min, 2 min | 578,603 | 2458325 to 2461046 |

## TOI-163 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 232 | 229 | 1.38 | 0.08125 +0.00039 −0.00044 | 87.63 +0.57 −0.45 | 0.318 +0.053 −0.072 | 7.70 +0.16 −0.15 | 4.359 +0.014 −0.013 | 6601 +64 −71 | ok, not converged, 77 windows |

TESS fit: 77 of 229 windows fitted (one in 3), to keep the fit under 60000 points.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 229 times over 7.4 yr; T0 2459665.916254 ± 0.000068, P 4.23111617 ± 3.4e-7 d; χ²ᵣ 1.063, scatter 2.041 min (median error 1.38 min). No flag.

No period stands out in the O − C.

Period change (not significant): 25.74 ± 30.6 ms/yr (ΔBIC 4.681).

![O − C of TOI-163 b](figures/TOI-163_b_oc.svg)

**Transits and velocities in one fit** (36 velocities: Gaia RVS, 36): the sets are too coarse for this planet: K < 692.3 m/s, mass < 7.076 M Jup (95%), e held. The catalogue: K 120 m/s, 1.22 M Jup, e 0.

![TOI-163 b folded, TESS](figures/TOI-163_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-163 b subtracted; 576,202 points over 2720.49 d, white noise 1645 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.79. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.231131 d | 78.9 | 7.7 | 7.694 | 234 | residue (inconsistent depths: χ²/dof 4.1) |
| 97.31219 d | 469.3 | 5.21 | 7.223 | 9 | candidate |
| 99.34622 d | 581.9 | 3.03 | 7.067 | 8 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 23, 6.9σ; another planet's transit or a gap's edge?)) |
| 59.40455 d | 296.3 | 5.62 | 7.001 | 18 | candidate (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 39, 6.1σ; another planet's transit or a gap's edge?)) |
| 0.5394096 d | 32.62 | 4.29 | 6.751 | 1795 | alias (inconsistent depths: χ²/dof 1.2) |

![Periodogram, TESS](figures/residual_tess.svg)

