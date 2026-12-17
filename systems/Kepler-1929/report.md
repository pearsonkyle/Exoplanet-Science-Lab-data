# Kepler-1929

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 269029175 | 11 | 30 min, 2 min, 10 min, 3 min | 141,462 | 2458683 to 2460584 |
| Kepler | kplr010363115 | 15 | 29 min | 52,204 | 2454954 to 2456424 |

## Kepler-1929 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.09) | — | — | — | — | — | — | — | not run |
| Kepler | 20 | 19 | 20.4 | 0.01388 +0.00022 −0.00025 | 89.74 +0.18 −0.25 | 0.151 +0.131 −0.101 | 32.46 +0.56 −0.87 | 13.966 +0.164 −0.169 | 193 +6 −7 | ok, 19 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.09; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 19 times over 3.9 yr; T0 2455610.777993 ± 0.004380, P 59.36245370 ± 5.8e-4 d; χ²ᵣ 1.967, scatter 40.44 min (median error 20.4 min). No flag.

No period stands out in the O − C.

Period change (not significant): 87250 ± 97200 ms/yr (ΔBIC 1.359).

![O − C of Kepler-1929 b](figures/Kepler-1929_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1929 b folded, Kepler](figures/Kepler-1929_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1929 b subtracted; 140,808 points over 1900.95 d, white noise 2512 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.87265 d | 674.2 | 12.4 | 6.346 | 3 | candidate (single event: one transit carries 51% of the SNR²) |
| 50.61807 d | 1202 | 2.32 | 6.182 | 4 | candidate |
| 13.88597 d | 465.9 | 2.52 | 5.977 | 22 | candidate |
| 43.55492 d | 769.3 | 3.23 | 5.927 | 7 | candidate |
| 86.19054 d | 916.5 | 8.12 | 5.855 | 2 | candidate (single event: one transit carries 67% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1929 b subtracted; 52,042 points over 1470.42 d, white noise 89.17 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.764 d | 90.59 | 5.64 | 9.09 | 10 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 11, 15.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.5σ; odd/even depths differ by 7.2σ (172 and 28 ppm): an eclipsing binary at 193.5280 d?) |
| 95.62678 d | 74.46 | 5.62 | 8.3 | 13 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 12, 15.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.8σ; odd/even depths differ by 7.7σ (14 and 155 ppm): an eclipsing binary at 191.2536 d?) |
| 73.98922 d | 56.03 | 6.7 | 8.002 | 17 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 15, 16.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.7σ (91 and 25 ppm): an eclipsing binary at 147.9784 d?) |
| 29.06842 d | 67.73 | 2.06 | 7.691 | 38 | candidate (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 39, 12.4σ; another planet's transit or a gap's edge?)) |
| 53.12737 d | 53.34 | 5.91 | 7.381 | 18 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 21, 16.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 3.7σ (84 and 29 ppm): an eclipsing binary at 106.2547 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

