# Kepler-75

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122785299 | 6 | 2 min | 108,432 | 2459391 to 2460533 |
| Kepler | kplr000757450 | 28 | 29 min, 59 s | 798,632 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 6 sectors; 5-95 % range 29.97 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 4.28 mmag (an upper bound).

## Kepler-75 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | folded (SNR 15.2) | — | 0.14297 +0.01155 −0.00803 | 87.64 +0.17 −0.25 | 0.804 +0.050 −0.038 | 19.41 +0.90 −0.88 | 2.831 +0.114 −0.115 | 20440 +3436 −2232 | ok, 18 windows |
| Kepler | 144 | 144 | 0.893 | 0.11448 +0.00082 −0.00076 | 88.77 +0.83 −0.55 | 0.187 +0.079 −0.126 | 19.56 +0.26 −0.33 | 2.080 +0.007 −0.008 | 13105 +189 −173 | ok, 144 windows |

TESS: too shallow to time transit by transit; all 21 transits folded at one period: T0 2459960.77788 ± 0.0017, P 8.8849342 ± 0.0000459 d, 17200 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 60 windows (the model integrates over the longer exposure).

**All missions on one line:** 144 times over 3.9 yr; T0 2455784.864899 ± 0.000055, P 8.88492185 ± 1.3e-6 d; χ²ᵣ 1.307, scatter 1.06 min (median error 0.893 min). No flag.

No period stands out in the O − C.

Period change (not significant): -111.8 ± 227 ms/yr (ΔBIC 4.652).

![O − C of Kepler-75 b](figures/Kepler-75_b_oc.svg)

**Transits and velocities in one fit** (9 velocities: SOPHIE · Hebrard 2013, 9; left out as too coarse for this planet: HARPS-N · Hebrard 2013): K 1288.00 +20.00 −23.00 m/s, mass 10.2200 +0.3300 −0.3300 M Jup (3249.0 M⊕), e held. The catalogue: K 1287 m/s, 10.1 M Jup, e 0.57.

**Long baseline:** 145 times over 12.24 yr (Kepler 144, TESS 1): dP/dt -104.5 ± 198 ms/yr (ΔBIC 4.698). No flag.

![All published times of Kepler-75 b](figures/Kepler-75_b_baseline.svg)

![Kepler-75 b folded, TESS](figures/Kepler-75_b_tess_fold.svg)

![Kepler-75 b folded, Kepler](figures/Kepler-75_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-75 b subtracted; 107,983 points over 1142.48 d, white noise 30630 ppm; periods 0.5 to 87.521 d; the periodogram's noise floor is SNR 5.98. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.72281 d | 16900 | 1.06 | 6.712 | 6 | candidate |
| 64.15345 d | 20660 | 1.08 | 6.117 | 3 | candidate (single event: one transit carries 51% of the SNR²) |
| 69.56062 d | 9873 | 4.86 | 5.764 | 3 | candidate (single event: one transit carries 62% of the SNR²) |
| 19.30972 d | 11070 | 1.55 | 5.39 | 7 | candidate |
| 1.401698 d | 3815 | 0.714 | 5.146 | 105 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-75 b subtracted; 796,734 points over 1459.45 d, white noise 690.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.5906 d | 853.3 | 2.46 | 8.131 | 11 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 10, 11.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ) |
| 76.98521 d | 530.4 | 2.79 | 7.138 | 17 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 13, 14.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.4σ; odd/even depths differ by 6.2σ (1134 and 188 ppm): an eclipsing binary at 153.9704 d?) |
| 55.80522 d | 563.5 | 2.13 | 7.109 | 21 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 18, 15.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.5σ (267 and 982 ppm): an eclipsing binary at 111.6104 d?) |
| 44.69953 d | 445.1 | 2.15 | 6.831 | 30 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 23, 15.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.2σ (757 and 209 ppm): an eclipsing binary at 89.3991 d?) |
| 53.55293 d | 467.4 | 2.2 | 6.317 | 23 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 19, 15.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.6σ (785 and 249 ppm): an eclipsing binary at 107.1059 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-75 b subtracted; 904,978 points over 5568.63 d, white noise 2576 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.41145 d | 873.5 | 2.2 | 9.416 | 15 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 11, 14.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (1249 and 555 ppm): an eclipsing binary at 178.8229 d?) |
| 97.59047 d | 879.9 | 2.27 | 8.375 | 12 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 10, 12.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ) |
| 49.31654 d | 511.2 | 2.14 | 7.603 | 28 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 21, 16.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (781 and 270 ppm): an eclipsing binary at 98.6331 d?) |
| 81.59416 d | 626.3 | 2.13 | 7.141 | 17 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 12, 15.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.9σ (293 and 980 ppm): an eclipsing binary at 163.1883 d?) |
| 65.08988 d | 526.2 | 2.35 | 7.091 | 22 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 16, 14.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

