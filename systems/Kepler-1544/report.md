# Kepler-1544

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 28090925 | 12 | 30 min, 10 min, 3 min, 2 min | 126,137 | 2458683 to 2460584 |
| Kepler | kplr011415243 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1544 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.91) | — | — | — | — | — | — | — | not run |
| Kepler | 9 | 8 | 24.6 | 0.02288 +0.00079 −0.00062 | 89.94 +0.04 −0.06 | 0.158 +0.156 −0.109 | 163.90 +5.11 −4.62 | 7.906 +0.254 −0.390 | 523 +37 −28 | ok, 8 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.91; 7.1 and above the same search at other phases are needed).

Kepler fit: rprs sits at the edge of its prior.

**All missions on one line:** 8 times over 3.7 yr; T0 2455550.833103 ± 0.020700, P 168.80243297 ± 8.2e-3 d; χ²ᵣ 13.12, scatter 80.62 min (median error 24.6 min). Flags: excess scatter.

Period change (not significant): 547300 ± 1500000 ms/yr (ΔBIC 0.3257).

![O − C of Kepler-1544 b](figures/Kepler-1544_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1544 b folded, Kepler](figures/Kepler-1544_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1544 b subtracted; 125,461 points over 1900.97 d, white noise 7670 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.03065 d | 14360 | 1.25 | 6.639 | 1 |  (1 transit with data) |
| 86.14289 d | 5879 | 2.66 | 6.537 | 3 | candidate (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 0, 5.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.9σ; odd/even depths differ by 6.0σ (4522 and 27186 ppm): an eclipsing binary at 172.2858 d?) |
| 95.30056 d | 12920 | 1.23 | 6.351 | 2 | alias (single event: one transit carries 59% of the SNR²) |
| 84.75321 d | 14510 | 0.665 | 6.297 | 1 |  (1 transit with data) |
| 68.56905 d | 13660 | 0.979 | 6.217 | 2 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1544 b subtracted; 64,544 points over 1459.45 d, white noise 207.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.91188 d | 205.9 | 2.26 | 8.226 | 20 | threshold (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 19, 16.6σ; another planet's transit or a gap's edge?)) |
| 95.63369 d | 231.7 | 2.29 | 8.217 | 15 | threshold (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 13, 16.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.8σ (352 and 137 ppm): an eclipsing binary at 191.2674 d?) |
| 76.31635 d | 293.5 | 1.3 | 8.081 | 11 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 16, 14.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.6σ; odd/even depths differ by 4.2σ (138 and 443 ppm): an eclipsing binary at 152.6327 d?) |
| 92.43779 d | 223.6 | 2.28 | 7.951 | 15 | threshold (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 13, 16.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.5σ (333 and 136 ppm): an eclipsing binary at 184.8756 d?) |
| 99.62354 d | 207.8 | 3.09 | 7.611 | 12 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 12, 15.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.6σ (58 and 315 ppm): an eclipsing binary at 199.2471 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

