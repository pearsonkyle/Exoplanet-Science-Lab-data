# TOI-199

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 309792357 | 42 | 2 min | 661,132 | 2458325 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 10.69 d in 16 of 42 sectors; 5-95 % range 1.852 ppt. ZTF: none (south of its sky, or too bright). Rotation period: **10.69 d** (TESS).

## TOI-199 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | 10 | 1.02 | 0.10280 +0.00053 −0.00053 | 89.74 +0.01 −0.01 | 0.551 +0.020 −0.019 | 118.70 +1.58 −1.66 | 6.524 +0.026 −0.023 | 10569 +110 −110 | ok, 10 windows |

**All missions on one line:** 10 times over 7.2 yr; T0 2459829.230496 ± 0.003590, P 104.87228818 ± 4.2e-4 d; χ²ᵣ 258.1, scatter 15 min (median error 1.02 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -3326 ± 38300 ms/yr (ΔBIC 0.3519).

![O − C of TOI-199 b](figures/TOI-199_b_oc.svg)

**Transits and velocities in one fit** (32 velocities: HARPS15 · DRS 3.3.6 · DACE, 32; left out as too coarse for this planet: Gaia RVS): K 9.60 +1.23 −1.22 m/s, mass 0.2105 +0.0274 −0.0266 M Jup (66.9 M⊕), e 0.150 +0.038 −0.037, ω 105.2 +27.0 −32.4°. The catalogue: K 7.7 m/s, 0.17 M Jup, e 0.09. Also fitted as velocity signals: TOI-199 c (K 7.1 m/s).

![TOI-199 b folded, TESS](figures/TOI-199_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-199 b subtracted; 658,136 points over 2720.54 d, white noise 996.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.62. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.76063 d | 429.1 | 3.66 | 10.26 | 8 | alias (single event: one transit carries 82% of the SNR²; inconsistent depths: χ²/dof 30.9; odd/even depths differ by 7.4σ; odd/even depths differ by 7.7σ (127 and 784 ppm): an eclipsing binary at 135.5213 d?) |
| 93.82857 d | 347.8 | 2.96 | 7.975 | 9 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 17, 13.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ (476 and 209 ppm): an eclipsing binary at 187.6571 d?) |
| 46.83382 d | 236.3 | 2.75 | 7.959 | 21 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 36, 14.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.4σ (116 and 379 ppm): an eclipsing binary at 93.6676 d?) |
| 76.97984 d | 312 | 2.77 | 7.565 | 11 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 21, 13.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.4σ; odd/even depths differ by 7.4σ (673 and 51 ppm): an eclipsing binary at 153.9597 d?) |
| 45.17985 d | 238.4 | 2.75 | 7.467 | 18 | alias (single event: one transit carries 77% of the SNR²; inconsistent depths: χ²/dof 16.2) |

![Periodogram, TESS](figures/residual_tess.svg)

