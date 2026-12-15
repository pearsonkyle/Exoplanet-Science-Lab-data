# Kepler-1634

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008891684 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1634 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 3 | 3 | 18.4 | 0.02720 +0.00116 −0.00122 | 89.91 +0.05 −0.03 | 0.425 +0.111 −0.213 | 257.30 +11.24 −10.33 | 10.332 +0.625 −0.440 | 740 +64 −65 | ok, 3 windows |

**All missions on one line:** 3 times over 2.1 yr; T0 2455698.933494 ± 0.007000, P 374.90317370 ± 9.4e-3 d; χ²ᵣ 0.1086, scatter 3.243 min (median error 18.4 min). No flag.

![O − C of Kepler-1634 b](figures/Kepler-1634_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1634 b folded, Kepler](figures/Kepler-1634_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1634 b subtracted; 64,547 points over 1459.45 d, white noise 232.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.70823 d | 228.1 | 2.93 | 7.918 | 14 | threshold (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 14.4; odd/even depths differ by 4.7σ; odd/even depths differ by 4.7σ (350 and 76 ppm): an eclipsing binary at 179.4165 d?) |
| 66.28263 d | 200.6 | 2.87 | 7.754 | 18 | threshold (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 10.2; odd/even depths differ by 4.2σ; odd/even depths differ by 4.2σ (324 and 106 ppm): an eclipsing binary at 132.5653 d?) |
| 90.90289 d | 209.8 | 2.94 | 7.581 | 15 | threshold (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 1, 7.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 4.0σ (316 and 94 ppm): an eclipsing binary at 181.8058 d?) |
| 92.48889 d | 204.4 | 2.91 | 7.129 | 14 | alias (single event: one transit carries 67% of the SNR²; inconsistent depths: χ²/dof 10.0; odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (299 and 90 ppm): an eclipsing binary at 184.9778 d?) |
| 63.44454 d | 161.3 | 3.35 | 6.914 | 19 | candidate (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 2, 8.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

