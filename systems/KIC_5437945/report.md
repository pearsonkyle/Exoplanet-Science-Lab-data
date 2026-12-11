# KIC 5437945

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121603086 | 9 | 30 min, 10 min, 2 min | 86,116 | 2458683 to 2460533 |
| Kepler | kplr005437945 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## KIC 5437945 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.51) | — | — | — | — | — | — | — | not run |
| Kepler | 4 | 4 | 3.01 | 0.04811 +0.00040 −0.00053 | 89.80 +0.05 −0.03 | 0.500 +0.057 −0.104 | 143.58 +8.32 −5.92 | 21.616 +0.132 −0.138 | 2315 +39 −51 | ok, 4 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.51; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 4 times over 3.6 yr; T0 2455853.922720 ± 0.003080, P 440.78423693 ± 2.5e-3 d; χ²ᵣ 7.631, scatter 5.898 min (median error 3.01 min). No flag.

![O − C of KIC 5437945 b](figures/KIC_5437945_b_oc.svg)

![KIC 5437945 b folded, Kepler](figures/KIC_5437945_b_kepler_fold.svg)

## Kepler-460 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | 1 | 28.7 | 0.05640 +0.00381 −0.00431 | 89.87 +0.09 −0.14 | 0.193 +0.188 −0.135 | 85.33 +4.76 −4.95 | 20.234 +0.859 −0.872 | 3181 +444 −468 | ok, 1 window |
| Kepler | 6 | 6 | 5.17 | 0.03912 +0.00035 −0.00028 | 89.89 +0.07 −0.11 | 0.157 +0.138 −0.105 | 81.01 +0.97 −2.58 | 21.324 +0.111 −0.096 | 1530 +27 −22 | ok, 6 windows |

**All missions on one line:** 7 times over 14.5 yr; T0 2455959.509623 ± 0.002330, P 220.12931793 ± 9.3e-4 d; χ²ᵣ 2.858, scatter 16.17 min (median error 5.17 min). No flag.

![O − C of Kepler-460 c](figures/Kepler-460_c_oc.svg)

![Kepler-460 c folded, TESS](figures/Kepler-460_c_tess_fold.svg)

![Kepler-460 c folded, Kepler](figures/Kepler-460_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-460 c, KIC 5437945 b subtracted; 85,511 points over 1849.77 d, white noise 5818 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.50411 d | 5364 | 1.94 | 6.873 | 4 | candidate |
| 44.57234 d | 4124 | 2.11 | 6.865 | 7 | candidate |
| 96.2245 d | 3324 | 6.89 | 6.621 | 2 | candidate (single event: one transit carries 71% of the SNR²) |
| 64.14434 d | 2468 | 6.88 | 6.591 | 5 | candidate (single event: one transit carries 53% of the SNR²) |
| 37.41193 d | 5275 | 1.4 | 6.519 | 5 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-460 c, KIC 5437945 b subtracted; 64,530 points over 1459.45 d, white noise 146.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.63. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.88438 d | 369.4 | 2.77 | 18.56 | 13 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 52.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 15.4σ; odd/even depths differ by 15.9σ (680 and 49 ppm): an eclipsing binary at 181.7688 d?) |
| 95.68166 d | 333.7 | 2.93 | 18.31 | 14 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 1, 53.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 17.3σ; odd/even depths differ by 17.1σ (677 and 50 ppm): an eclipsing binary at 191.3633 d?) |
| 80.1639 d | 327.6 | 3.12 | 18.03 | 13 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 53.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 17.7σ; odd/even depths differ by 17.3σ (696 and 62 ppm): an eclipsing binary at 160.3278 d?) |
| 88.58827 d | 312 | 2.97 | 17.98 | 15 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 1, 53.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 17.8σ; odd/even depths differ by 17.8σ (659 and 41 ppm): an eclipsing binary at 177.1765 d?) |
| 94.71984 d | 339 | 2.92 | 17.95 | 13 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 53.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.9σ; odd/even depths differ by 12.5σ (527 and 36 ppm): an eclipsing binary at 189.4397 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

