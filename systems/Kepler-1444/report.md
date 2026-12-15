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

**TESS:** Kepler-1444 b subtracted; 125,332 points over 1849.75 d, white noise 2854 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.17. Listed: 66.73384 d (11230 ppm, SNR 29.68, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.73384 d | 11230 | 3.91 | 29.68 | 2 | threshold (single event: one transit carries 98% of the SNR²; odd/even depths differ by 12.5σ (3310 and 11416 ppm): an eclipsing binary at 133.4677 d?; odd/even transits offset by -91.7 min (5.4σ): an eccentric eclipsing binary at 133.4677 d?) |
| 65.38126 d | 6371 | 3.61 | 24.61 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 16, 12.5σ; another planet's transit or a gap's edge?)) |
| 80.3538 d | 5277 | 3.05 | 23.76 | 3 | alias (single event: one transit carries 92% of the SNR²; inconsistent depths: χ²/dof 207.7; odd/even depths differ by 19.9σ; odd/even depths differ by 20.1σ (11646 and 2148 ppm): an eclipsing binary at 160.7076 d?) |
| 81.75918 d | 6669 | 2.59 | 23.39 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 13, 13.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 19.4σ; odd/even depths differ by 19.4σ (12368 and 1304 ppm): an eclipsing binary at 163.5184 d?) |
| 78.44918 d | 5983 | 2.57 | 22.71 | 3 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 14, 15.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.0σ; odd/even depths differ by 12.5σ (2163 and 8843 ppm): an eclipsing binary at 156.8984 d?) |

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

