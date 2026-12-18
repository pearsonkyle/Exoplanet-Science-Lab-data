# LP 714-47

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 70899085 | 3 | 2 min | 48,477 | 2458438 to 2461345 |

## LP 714-47 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | 18 | 1.35 | 0.07490 +0.00087 −0.00086 | 86.90 +0.16 −0.15 | 0.797 +0.016 −0.018 | 14.45 +0.45 −0.42 | 1.579 +0.022 −0.021 | 5610 +132 −129 | ok, 18 windows |

**All missions on one line:** 18 times over 8.0 yr; T0 2459520.277735 ± 0.000260, P 4.05203397 ± 8.8e-7 d; χ²ᵣ 1.388, scatter 1.659 min (median error 1.35 min). No flag.

No period stands out in the O − C.

Period change (not significant): 38.76 ± 91.1 ms/yr (ΔBIC 2.639).

![O − C of LP 714-47 b](figures/LP_714-47_b_oc.svg)

**Transits and velocities in one fit** (52 velocities: CARMENES VIS, 32; ESPRESSO19 SINGLEHR21 · DRS 3.3.10, 20; left out as too coarse for this planet: Gaia RVS): K 18.20 +1.09 −1.27 m/s, mass 0.0950 +0.0057 −0.0065 M Jup (30.2 M⊕), e 0.032 +0.030 −0.022 (consistent with zero: under 0.0879 at 95%). The catalogue: K 17.13 m/s, 0.08929347 M Jup, e 0.022.

![LP 714-47 b folded, TESS](figures/LP_714-47_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** LP 714-47 b subtracted; 48,279 points over 2906.99 d, white noise 1497 ppm; periods 0.5 to 49.67 d; the periodogram's noise floor is SNR 8.63. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 44.47453 d | 7103 | 1.08 | 26.15 | 2 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, -11.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.5σ; odd/even depths differ by 13.7σ (9591 and 1417 ppm): an eclipsing binary at 88.9491 d?) |
| 27.00239 d | 7099 | 1.08 | 26.15 | 2 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, -11.3σ; another planet's transit or a gap's edge?)) |
| 30.24268 d | 7096 | 1.08 | 26.14 | 2 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, -11.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.4σ; odd/even depths differ by 13.7σ (9597 and 1417 ppm): an eclipsing binary at 60.4854 d?) |
| 37.80335 d | 7086 | 1.08 | 26.13 | 2 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, -11.3σ; another planet's transit or a gap's edge?)) |
| 39.793 d | 7084 | 1.08 | 26.13 | 2 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, -11.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.4σ; odd/even depths differ by 14.6σ (9594 and 1318 ppm): an eclipsing binary at 79.5860 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

