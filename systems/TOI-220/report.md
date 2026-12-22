# TOI-220

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 150098860 | 39 | 2 min, 10 min | 625,424 | 2458325 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 38 sectors; 5-95 % range 0.8051 ppt. ZTF: none (south of its sky, or too bright).

## TOI-220 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 80 | 65 | 5.31 | 0.03197 +0.00054 −0.00055 | 87.93 +0.11 −0.11 | 0.838 +0.014 −0.016 | 22.54 +0.79 −0.80 | 2.253 +0.030 −0.027 | 1022 +35 −35 | ok, 65 windows |

**All missions on one line:** 65 times over 7.4 yr; T0 2459747.681579 ± 0.000454, P 10.69530149 ± 5.2e-6 d; χ²ᵣ 1.034, scatter 6.252 min (median error 5.31 min). No flag.

No period stands out in the O − C.

Period change (not significant): 354.6 ± 504 ms/yr (ΔBIC 3.662).

![O − C of TOI-220 b](figures/TOI-220_b_oc.svg)

**Transits and velocities in one fit** (90 velocities: HARPS15 · DRS 3.3.6 · DACE, 90; left out as too coarse for this planet: Gaia RVS, HARPS post-2015): K 4.52 +0.42 −0.41 m/s, mass 0.0427 +0.0044 −0.0041 M Jup (13.6 M⊕), e 0.079 +0.099 −0.058 (consistent with zero: under 0.255 at 95%). The catalogue: K 4.56 m/s, 0.04341966 M Jup, e 0.032.

![TOI-220 b folded, TESS](figures/TOI-220_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-220 b subtracted; 622,631 points over 2720.54 d, white noise 869 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 12.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.24513 d | 1760 | 4.16 | 46.58 | 6 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 8, 137.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 47.6σ; odd/even depths differ by 47.6σ (103 and 3693 ppm): an eclipsing binary at 194.4903 d?) |
| 83.59382 d | 1478 | 4.29 | 43.49 | 7 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 9, 140.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 53.1σ; odd/even depths differ by 52.8σ (3792 and 93 ppm): an eclipsing binary at 167.1876 d?) |
| 92.22039 d | 1564 | 4.34 | 42.9 | 6 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 8, 123.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 31.6σ; odd/even depths differ by 31.5σ (122 and 2482 ppm): an eclipsing binary at 184.4408 d?) |
| 89.36665 d | 1368 | 3.71 | 40.29 | 9 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 8, 140.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 23.5σ; odd/even depths differ by 23.1σ (61 and 1845 ppm): an eclipsing binary at 178.7333 d?) |
| 72.95022 d | 1331 | 3.78 | 39.41 | 8 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 10, 140.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 39.5σ; odd/even depths differ by 40.4σ (59 and 2719 ppm): an eclipsing binary at 145.9004 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

