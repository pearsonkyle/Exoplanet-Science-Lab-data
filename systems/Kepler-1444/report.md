# Kepler-1444

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164886812 | 9 | 30 min, 2 min | 125,857 | 2458683 to 2460533 |
| Kepler | kplr006587796 | 14 | 29 min | 50,642 | 2454954 to 2456391 |

## Kepler-1444 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.35) | — | — | — | — | — | — | — | not run |
| Kepler | 29 | 21 | 16 | 0.02556 +0.00045 −0.00041 | 89.92 +0.06 −0.09 | 0.056 +0.060 −0.040 | 38.23 +0.72 −0.64 | 6.827 +0.111 −0.119 | 654 +23 −21 | ok, 21 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.35; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 21 times over 3.8 yr; T0 2455660.545706 ± 0.027400, P 33.42298237 ± 1.8e-3 d; χ²ᵣ 128.1, scatter 172.1 min (median error 16 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 271000 ± 394000 ms/yr (ΔBIC -57.56).

![O − C of Kepler-1444 b](figures/Kepler-1444_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1444 b folded, Kepler](figures/Kepler-1444_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1444 b subtracted; 125,336 points over 1849.75 d, white noise 2853 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.4. Listed: 66.73211 d (11430 ppm, SNR 31.46, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.73211 d | 11430 | 3.32 | 31.46 | 2 | threshold (single event: one transit carries 98% of the SNR²; odd/even depths differ by 13.6σ (3257 and 11532 ppm): an eclipsing binary at 133.4642 d?; odd/even transits offset by -103.4 min (5.7σ): an eccentric eclipsing binary at 133.4642 d?) |
| 65.38126 d | 6396 | 3.57 | 25.87 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 16, 13.3σ; another planet's transit or a gap's edge?)) |
| 80.35342 d | 5261 | 3.05 | 24.58 | 3 | alias (single event: one transit carries 92% of the SNR²; inconsistent depths: χ²/dof 220.3; odd/even depths differ by 20.5σ; odd/even depths differ by 20.8σ (11644 and 2145 ppm): an eclipsing binary at 160.7068 d?) |
| 98.07252 d | 5168 | 3.31 | 23.59 | 3 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 11, 16.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.8σ; odd/even depths differ by 10.6σ (6519 and 1079 ppm): an eclipsing binary at 196.1450 d?) |
| 78.46072 d | 5538 | 3.05 | 23.38 | 3 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 14, 16.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.0σ; odd/even depths differ by 12.6σ (2051 and 8101 ppm): an eclipsing binary at 156.9214 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1444 b subtracted; 50,375 points over 1437.38 d, white noise 76.48 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.41779 d | 209.7 | 6.91 | 12.32 | 28 | residue (inconsistent depths: χ²/dof 28.4) |
| 96.17285 d | 308.9 | 7 | 12.06 | 12 | threshold (inconsistent depths: χ²/dof 42.9; odd/even depths differ by 9.0σ; odd/even depths differ by 9.0σ (83 and 543 ppm): an eclipsing binary at 192.3457 d?) |
| 80.08283 d | 276.3 | 7.82 | 11.78 | 14 | residue (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 40.1; odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (360 and 199 ppm): an eclipsing binary at 160.1657 d?) |
| 71.25496 d | 304.8 | 5.35 | 11.7 | 14 | residue (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 53.1; odd/even depths differ by 11.1σ; odd/even depths differ by 11.1σ (34 and 614 ppm): an eclipsing binary at 142.5099 d?) |
| 66.84415 d | 309.9 | 4.85 | 11.64 | 15 | residue (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 40.2; odd/even depths differ by 8.3σ; odd/even depths differ by 8.2σ (95 and 528 ppm): an eclipsing binary at 133.6883 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)
