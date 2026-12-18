# K2-129

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 2468648 | 1 | 2 min | 15,629 | 2460803 to 2460828 |
| K2 | ktwo214787262 | 1 | 29 min | 3,280 | 2457302 to 2457383 |

## K2-129 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 4.81) | — | — | — | — | — | — | — | not run |
| K2 | 8 | folded (SNR 14.1) | — | 0.02558 +0.00163 −0.00182 | 88.93 +0.31 −0.27 | 0.635 +0.112 −0.155 | 33.84 +2.65 −2.58 | 1.501 +0.137 −0.139 | 655 +86 −90 | ok, 7 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.81; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 10 transits folded at one period: T0 2457343.24849 ± 0.00101, P 8.2402919 ± 0.000354 d, 818 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (89 velocities: ESPRESSO18 SINGLEHR21 · DRS 3.3.10, 10; ESPRESSO19 SINGLEHR21 · DRS 3.3.10, 79; left out as too coarse for this planet: Gaia RVS, HARPS post-2015): the amplitude is not measured: K < 3.025 m/s, mass < 0.006518 M Jup (95%), e 0.487 +0.421 −0.284 (consistent with zero: under 0.951 at 95%).

![K2-129 b folded, K2](figures/K2-129_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-129 b subtracted; 15,558 points over 25.0588 d, white noise 2265 ppm; periods 0.5 to 12.529 d; the periodogram's noise floor is SNR 3.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.32935 d | 1724 | 1.33 | 6.885 | 3 | candidate (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 1, 4.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ; odd/even depths differ by 4.9σ (3577 and 909 ppm): an eclipsing binary at 20.6587 d?) |
| 5.810067 d | 1476 | 1.2 | 6.507 | 4 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 1, 4.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.1σ (2428 and 566 ppm): an eclipsing binary at 11.6201 d?) |
| 6.113575 d | 1916 | 0.588 | 5.883 | 4 | candidate (single event: one transit carries 80% of the SNR²) |
| 7.689231 d | 1470 | 1.26 | 5.846 | 3 | unstable (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 1, 4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.5σ; odd/even depths differ by 5.6σ (3586 and 498 ppm): an eclipsing binary at 15.3785 d?) |
| 7.503022 d | 1586 | 1.06 | 5.753 | 3 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 1, 4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.4σ; odd/even depths differ by 5.6σ (3760 and 514 ppm): an eclipsing binary at 15.0060 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-129 b subtracted; 3,145 points over 81.2163 d, white noise 131.9 ppm; periods 0.5 to 40.608 d; the periodogram's noise floor is SNR 3.9. Listed: 33.36589 d (1110 ppm, SNR 14.11, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.36589 d | 1110 | 2.55 | 14.11 | 2 | threshold (single event: one transit carries 54% of the SNR²) |
| 32.88063 d | 1429 | 0.727 | 12.73 | 0 |  (0 transits with data) |
| 30.04952 d | 771.6 | 3.24 | 11.08 | 2 | alias (single event: one transit carries 83% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.5σ (505 and 997 ppm): an eclipsing binary at 60.0990 d?) |
| 26.02305 d | 661.3 | 2.96 | 10.64 | 3 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 3, -3.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.5σ (438 and 1007 ppm): an eclipsing binary at 52.0461 d?) |
| 16.43399 d | 508.5 | 2.49 | 10.14 | 5 | residue (single event: one transit carries 50% of the SNR²; inconsistent depths: χ²/dof 22.4; odd/even depths differ by 5.8σ; odd/even depths differ by 5.9σ (149 and 752 ppm): an eclipsing binary at 32.8680 d?) |

![Periodogram, K2](figures/residual_k2.svg)

