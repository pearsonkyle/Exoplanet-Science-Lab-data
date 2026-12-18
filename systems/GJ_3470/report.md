# GJ 3470

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 19028197 | 6 | 2 min, 3 min | 77,304 | 2459500 to 2461063 |

## GJ 3470 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 34 | 34 | 0.738 | 0.07614 +0.00053 −0.00047 | 89.37 +0.42 −0.44 | 0.161 +0.107 −0.107 | 14.57 +0.16 −0.33 | 1.863 +0.008 −0.009 | 5797 +81 −71 | ok, 34 windows |

**All missions on one line:** 34 times over 4.3 yr; T0 2459840.874131 ± 0.000097, P 3.33665180 ± 8.1e-7 d; χ²ᵣ 1.219, scatter 0.8419 min (median error 0.738 min). No flag.

No period stands out in the O − C.

Period change (not significant): -63.03 ± 119 ms/yr (ΔBIC 3.187).

![O − C of GJ 3470 b](figures/GJ_3470_b_oc.svg)

**Transits and velocities in one fit** (148 velocities: HARPS pre-2015, 95; HIRES post-2004, 14; HARPS post-2015, 24; HARPS15 · DRS 3.3.6 · DACE, 15; left out as too coarse for this planet: Gaia RVS, ESPRESSO18 SINGLEHR21 · DRS 3.3.10): K 10.02 +1.81 −1.95 m/s, mass 0.0488 +0.0091 −0.0098 M Jup (15.5 M⊕), e 0.071 +0.067 −0.047 (consistent with zero: under 0.181 at 95%). The catalogue: K 13.4 m/s, 0.04373407 M Jup, e 0.017.

![GJ 3470 b folded, TESS](figures/GJ_3470_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** GJ 3470 b subtracted; 76,986 points over 1562.46 d, white noise 1239 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 5.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.56113 d | 902.9 | 0.782 | 7.33 | 6 | candidate (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 45, 5.8σ; another planet's transit or a gap's edge?)) |
| 17.7529 d | 640.8 | 1.88 | 7.237 | 5 | alias (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 42, 5.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.2σ (354 and 1118 ppm): an eclipsing binary at 35.5058 d?) |
| 19.1193 d | 589.9 | 1.66 | 6.904 | 6 | candidate (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 39, 5.4σ; another planet's transit or a gap's edge?)) |
| 20.87861 d | 745.1 | 0.775 | 6.586 | 7 | candidate (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 36, 6.0σ; another planet's transit or a gap's edge?)) |
| 14.42874 d | 643.1 | 1.37 | 6.382 | 5 | candidate (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 52, 5.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

