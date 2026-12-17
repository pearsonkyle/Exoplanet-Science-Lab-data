# Kepler-261

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137148674 | 7 | 30 min, 10 min, 2 min, 3 min | 44,543 | 2458683 to 2460367 |
| Kepler | kplr002302548 | 30 | 29 min, 59 s | 936,135 | 2454965 to 2456424 |

## Kepler-261 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 3.92) | — | — | — | — | — | — | — | not run |
| Kepler | 125 | 115 | 7.9 | 0.02664 +0.00039 −0.00045 | 88.74 +0.17 −0.15 | 0.550 +0.044 −0.056 | 24.93 +0.89 −0.76 | 2.754 +0.045 −0.034 | 710 +21 −24 | ok, 115 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.92; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 115 times over 4.0 yr; T0 2455827.710050 ± 0.000507, P 10.38121393 ± 1.4e-5 d; χ²ᵣ 1.468, scatter 12.81 min (median error 7.9 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -1558 ± 2430 ms/yr (ΔBIC 4.14).

![O − C of Kepler-261 b](figures/Kepler-261_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-261 b folded, Kepler](figures/Kepler-261_b_kepler_fold.svg)

## Kepler-261 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.6) | — | — | — | — | — | — | — | not run |
| Kepler | 49 | folded (SNR 35.4) | — | 0.02603 +0.00051 −0.00048 | 89.01 +0.06 −0.06 | 0.767 +0.020 −0.023 | 44.54 +1.53 −1.36 | 2.877 +0.048 −0.052 | 678 +27 −25 | ok, 48 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.6; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 58 transits folded at one period: T0 2455706.00095 ± 0.00228, P 24.5708885 ± 0.000133 d, 579 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-261 c folded, Kepler](figures/Kepler-261_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-261 b, Kepler-261 c subtracted; 44,328 points over 1684.07 d, white noise 5233 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 19.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.13475 d | 46130 | 4.09 | 36.37 | 2 | candidate (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 0, 30.1σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.132, 48% of the transit's depth (SNR 19.3): a companion that bright is a star (eclipsing binary)) |
| 79.78602 d | 42060 | 4.12 | 35.01 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, 32.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 38.4σ; odd/even depths differ by 38.5σ (13783 and 117696 ppm): an eclipsing binary at 159.5720 d?; secondary eclipse at phase 0.994, 26% of the transit's depth (SNR 11.8): a companion that bright is a star (eclipsing binary)) |
| 89.69516 d | 46060 | 3.47 | 34.92 | 2 | candidate (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, 30.8σ; another planet's transit or a gap's edge?)) |
| 59.79677 d | 46060 | 3.47 | 34.92 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, 30.8σ; another planet's transit or a gap's edge?)) |
| 97.72121 d | 40400 | 3.47 | 33.97 | 2 | candidate (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, 33.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 37.8σ; odd/even depths differ by 37.8σ (15733 and 122187 ppm): an eclipsing binary at 195.4424 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-261 b, Kepler-261 c subtracted; 933,548 points over 1459.45 d, white noise 527.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.55881 d | 176.7 | 7 | 17.04 | 49 | residue (inconsistent depths: χ²/dof 9.0) |
| 12.27742 d | 82.31 | 9.73 | 13.48 | 106 | residue (inconsistent depths: χ²/dof 6.1; odd/even depths differ by 10.5σ; odd/even depths differ by 9.9σ (29 and 150 ppm): an eclipsing binary at 24.5548 d?) |
| 49.10974 d | 170.7 | 8.13 | 12.89 | 26 | residue (inconsistent depths: χ²/dof 11.0; secondary eclipse at phase 0.500, 88% of the transit's depth (SNR 10.8): a companion that bright is a star (eclipsing binary)) |
| 67.51425 d | 226.5 | 6.24 | 12.15 | 18 | threshold (inconsistent depths: χ²/dof 11.8; odd/even transits offset by -90.5 min (3.5σ): an eccentric eclipsing binary at 135.0285 d?) |
| 99.75872 d | 325.6 | 4.28 | 11.81 | 12 | threshold (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 25.5; odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (405 and 208 ppm): an eclipsing binary at 199.5174 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

