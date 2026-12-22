# WASP-62

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 149603524 | 38 | 2 min | 629,465 | 2458325 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 6.865 d in 4 of 38 sectors; 5-95 % range 1.927 ppt. ZTF: none (south of its sky, or too bright). Rotation period: **6.865 d** (TESS).

## WASP-62 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 210 | 210 | 0.385 | 0.11082 +0.00021 −0.00023 | 88.65 +0.21 −0.15 | 0.229 +0.023 −0.034 | 9.73 +0.06 −0.05 | 3.772 +0.004 −0.004 | 12280 +47 −51 | ok, 70 windows |

TESS fit: 70 of 210 windows fitted (one in 3), to keep the fit under 60000 points.

**All missions on one line:** 210 times over 7.4 yr; T0 2459552.597473 ± 0.000024, P 4.41193798 ± 1.1e-7 d; χ²ᵣ 1.584, scatter 0.5869 min (median error 0.385 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -15.85 ± 10.5 ms/yr (ΔBIC 1.706).

![O − C of WASP-62 b](figures/WASP-62_b_oc.svg)

**Transits and velocities in one fit** (76 velocities: CORALIE07 CORALIE · DRS 3.3.12, 39; HARPS pre-2015, 10; HARPS post-2015, 5; ESPRESSO19 SINGLEHR21 · DRS 3.3.10, 22; left out as too coarse for this planet: Gaia RVS): K 60.89 +6.38 −6.31 m/s, mass 0.5200 +0.0829 −0.0790 M Jup (165.3 M⊕), e 0.054 +0.051 −0.039 (consistent with zero: under 0.141 at 95%). The catalogue: K 60 m/s, 0.52 M Jup, e 0.

**Long baseline:** 211 times over 8.721 yr (literature 1, TESS 210): dP/dt -9.124 ± 10.1 ms/yr (ΔBIC 4.541). No flag; Q′★ above 2.4e+2 (95%) if the planet raises the tide.

![All published times of WASP-62 b](figures/WASP-62_b_baseline.svg)

![WASP-62 b folded, TESS](figures/WASP-62_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** WASP-62 b subtracted; 626,678 points over 2720.54 d, white noise 881.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.64. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.58155 d | 252.1 | 2.74 | 6.309 | 15 | alias (single event: one transit carries 64% of the SNR²; inconsistent depths: χ²/dof 8.3; odd/even depths differ by 5.0σ; odd/even depths differ by 4.2σ (456 and 120 ppm): an eclipsing binary at 159.1631 d?) |
| 80.46979 d | 226.6 | 4.56 | 6.019 | 12 | alias (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 20, 6.8σ; another planet's transit or a gap's edge?)) |
| 89.9776 d | 270.8 | 3.5 | 5.988 | 10 | alias (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 9, 5.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.3σ (524 and 123 ppm): an eclipsing binary at 179.9552 d?) |
| 72.95325 d | 203.4 | 3.88 | 5.624 | 14 | alias (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 10.2; odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (333 and 79 ppm): an eclipsing binary at 145.9065 d?) |
| 73.69843 d | 211.7 | 5.68 | 5.623 | 11 | alias (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 8.2; odd/even depths differ by 5.5σ; odd/even depths differ by 5.3σ (4 and 404 ppm): an eclipsing binary at 147.3969 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

