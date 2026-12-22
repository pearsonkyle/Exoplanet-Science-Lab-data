# TOI-4633

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 307958020 | 39 | 2 min | 620,024 | 2458683 to 2460663 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 39 sectors; 5-95 % range 0.4639 ppt. ZTF: none (south of its sky, or too bright).

## TOI-4633 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | 3 | 7.11 | 0.02219 +0.00048 −0.00052 | 89.64 +0.02 −0.02 | 0.785 +0.018 −0.021 | 121.75 +4.83 −4.02 | 11.568 +0.194 −0.179 | 492 +22 −23 | ok, 3 windows |

**All missions on one line:** 3 times over 4.5 yr; T0 2459680.649911 ± 0.002470, P 271.93754736 ± 1.3e-3 d; χ²ᵣ 0.5035, scatter 3.616 min (median error 7.11 min). No flag.

![O − C of TOI-4633 c](figures/TOI-4633_c_oc.svg)

**Transits and velocities in one fit** (26 velocities: Gaia RVS, 26): the sets are too coarse for this planet: K < 241.9 m/s, mass < 8.211 M Jup (95%), e held. The catalogue: K 11.5 m/s, 0.38700128 M Jup, e 0.117.

![TOI-4633 c folded, TESS](figures/TOI-4633_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-4633 c subtracted; 617,050 points over 1979.43 d, white noise 465.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.45589 d | 187.7 | 1.56 | 6.747 | 9 | candidate (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 1, 7.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.0σ (342 and 108 ppm): an eclipsing binary at 158.9118 d?) |
| 94.70159 d | 148.6 | 2.81 | 6.598 | 7 | candidate (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 13, 4.1σ; another planet's transit or a gap's edge?)) |
| 90.17922 d | 147.7 | 1.94 | 6.332 | 10 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 1, 8.1σ; another planet's transit or a gap's edge?)) |
| 76.01574 d | 137.4 | 1.96 | 6.311 | 12 | candidate (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 2, 8.4σ; another planet's transit or a gap's edge?)) |
| 43.40775 d | 104.2 | 2.76 | 6.256 | 14 | candidate (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 8.7) |

![Periodogram, TESS](figures/residual_tess.svg)

