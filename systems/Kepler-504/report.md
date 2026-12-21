# Kepler-504

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164832454 | 11 | 30 min, 2 min, 10 min | 154,920 | 2458683 to 2460559 |
| Kepler | kplr009390653 | 30 | 29 min, 59 s | 897,592 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 12.25 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 17.83 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 5.112 mmag (an upper bound).

## Kepler-504 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 28 | not recovered (fold SNR 5.18) | — | — | — | — | — | — | — | not run |
| Kepler | 129 | 128 | 3.06 | 0.04035 +0.00050 −0.00054 | 89.22 +0.16 −0.14 | 0.548 +0.064 −0.087 | 40.40 +2.35 −2.14 | 1.598 +0.014 −0.011 | 1628 +41 −43 | ok, 128 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.18; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 128 times over 4.0 yr; T0 2455724.952659 ± 0.000159, P 9.54927433 ± 4.5e-6 d; χ²ᵣ 0.9552, scatter 3.223 min (median error 3.06 min). No flag.

No period stands out in the O − C.

Period change (not significant): 443.7 ± 673 ms/yr (ΔBIC 4.417).

![O − C of Kepler-504 b](figures/Kepler-504_b_oc.svg)

**Transits and velocities in one fit** (23 velocities: Gaia RVS, 23): the sets are too coarse for this planet: K < 10390 m/s, mass < 58.1 M Jup (95%), e held.

![Kepler-504 b folded, Kepler](figures/Kepler-504_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-504 b subtracted; 154,263 points over 1875.84 d, white noise 12120 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.57. Listed: 86.49547 d (25590 ppm, SNR 20.84, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.49547 d | 25590 | 2.63 | 20.84 | 3 | threshold (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 12, -4.1σ; another planet's transit or a gap's edge?)) |
| 95.83824 d | 29100 | 5.13 | 17.18 | 2 | alias (single event: one transit carries 85% of the SNR²; odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (28296 and 55480 ppm): an eclipsing binary at 191.6765 d?) |
| 57.65815 d | 14260 | 2.61 | 15.75 | 5 | alias (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 32, -9.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.1σ; odd/even depths differ by 6.4σ (25766 and 11876 ppm): an eclipsing binary at 115.3163 d?; odd/even transits offset by 27.1 min (5.0σ): an eccentric eclipsing binary at 115.3163 d?) |
| 77.58004 d | 32910 | 5.59 | 14.81 | 3 | alias (single event: one transit carries 88% of the SNR²; odd/even transits offset by 69.0 min (10.3σ): an eccentric eclipsing binary at 155.1601 d?) |
| 94.12862 d | 27390 | 2.85 | 14.71 | 2 | alias (single event: one transit carries 86% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (26456 and 59482 ppm): an eclipsing binary at 188.2572 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-504 b subtracted; 894,901 points over 1459.45 d, white noise 274.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.56. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.07079 d | 370.4 | 0.953 | 7.414 | 8 | candidate |
| 87.33134 d | 220.1 | 3.05 | 7.316 | 15 | threshold (inconsistent depths: χ²/dof 7.0) |
| 43.66583 d | 159.8 | 2.61 | 7.083 | 30 | alias (inconsistent depths: χ²/dof 5.1; odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (236 and 90 ppm): an eclipsing binary at 87.3317 d?) |
| 56.78206 d | 229.8 | 1.84 | 7.029 | 21 | alias (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 6.9) |
| 88.70234 d | 249.7 | 2.1 | 6.975 | 15 | alias (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 9, 7.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-504 b subtracted; 1,049,605 points over 5594.69 d, white noise 1321 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.33237 d | 252 | 2.36 | 7.347 | 18 | candidate (single event: one transit carries 50% of the SNR²; inconsistent depths: χ²/dof 7.2; odd/even depths differ by 3.1σ; odd/even depths differ by 3.0σ (365 and 155 ppm): an eclipsing binary at 174.6647 d?) |
| 59.69905 d | 173.7 | 2.67 | 5.973 | 24 | alias (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 18.1) |
| 53.40006 d | 119.8 | 3.05 | 5.338 | 31 | alias (one transit deviates (epoch 15, 4.9σ; another planet's transit or a gap's edge?)) |
| 40.74872 d | 147.7 | 1.76 | 5.306 | 34 | candidate (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 12, 11.4σ; another planet's transit or a gap's edge?)) |
| 47.36071 d | 157.3 | 1.57 | 5.299 | 33 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

