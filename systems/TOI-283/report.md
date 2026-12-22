# TOI-283

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 382626661 | 41 | 2 min, 3 min | 677,919 | 2458325 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 11.61 d in 1 of 41 sectors (not reliable); 5-95 % range 0.878 ppt. ZTF: none (south of its sky, or too bright).

## TOI-283 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 54 | 51 | 7.18 | 0.02511 +0.00036 −0.00038 | 89.40 +0.23 −0.17 | 0.348 +0.086 −0.124 | 33.24 +1.21 −1.12 | 3.905 +0.035 −0.040 | 631 +18 −19 | ok, 51 windows |

**All missions on one line:** 51 times over 7.4 yr; T0 2459478.612191 ± 0.000836, P 17.61743694 ± 1.7e-5 d; χ²ᵣ 1.511, scatter 11.03 min (median error 7.18 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1714 ± 1500 ms/yr (ΔBIC 1.969).

![O − C of TOI-283 b](figures/TOI-283_b_oc.svg)

**Transits and velocities in one fit** (96 velocities: ESPRESSO18 SINGLEHR11 · DRS 3.3.10, 21; ESPRESSO19 SINGLEHR11 · DRS 3.3.10, 75; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 3.85 m/s, mass < 0.0378 M Jup (95%), e 0.138 +0.232 −0.100 (consistent with zero: under 0.656 at 95%). The catalogue: K 1.86 m/s, 0.02057714 M Jup, e 0.

![TOI-283 b folded, TESS](figures/TOI-283_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-283 b subtracted; 675,116 points over 2720.54 d, white noise 840.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.76. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 53.89361 d | 168.8 | 2.39 | 6.494 | 19 | candidate (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 48, 7.7σ; another planet's transit or a gap's edge?)) |
| 64.21397 d | 240.7 | 1.18 | 5.783 | 15 | candidate |
| 67.82765 d | 175.4 | 2.08 | 5.073 | 12 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 38, 7.5σ; another planet's transit or a gap's edge?)) |
| 96.26995 d | 169.5 | 2.9 | 5.023 | 9 | candidate (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 0, 4.9σ; another planet's transit or a gap's edge?)) |
| 62.43647 d | 142.6 | 2.2 | 5.016 | 18 | alias (single event: one transit carries 54% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

