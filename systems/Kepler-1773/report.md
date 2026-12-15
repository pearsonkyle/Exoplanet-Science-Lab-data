# Kepler-1773

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120763491 | 7 | 30 min, 10 min, 2 min | 50,330 | 2458683 to 2460533 |
| Kepler | kplr003098810 | 18 | 29 min | 65,263 | 2454954 to 2456424 |

## Kepler-1773 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.21) | — | — | — | — | — | — | — | not run |
| Kepler | 33 | 30 | 7.65 | 0.02389 +0.00100 −0.00097 | 88.65 +0.07 −0.07 | 0.942 +0.007 −0.008 | 40.05 +1.81 −1.69 | 3.132 +0.087 −0.081 | 571 +49 −46 | ok, 30 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.21; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 30 times over 3.9 yr; T0 2455628.644934 ± 0.001170, P 40.80956315 ± 1.2e-4 d; χ²ᵣ 1.373, scatter 9.277 min (median error 7.65 min). No flag.

No period stands out in the O − C.

Period change (not significant): 21490 ± 18900 ms/yr (ΔBIC 1.623).

![O − C of Kepler-1773 b](figures/Kepler-1773_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1773 b folded, Kepler](figures/Kepler-1773_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1773 b subtracted; 50,030 points over 1849.77 d, white noise 3781 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.41. Listed: 0.986275 d (9576 ppm, SNR 24.04, 177 transits); 0.740209 d (6832 ppm, SNR 19.84, 239 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.986275 d | 9576 | 2.3 | 24.04 | 177 | threshold (one transit deviates (epoch 24, 26.9σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.502, 94% of the transit's depth (SNR 22.7): a companion that bright is a star (eclipsing binary)) |
| 0.740209 d | 6832 | 2.3 | 19.84 | 239 | threshold (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 32, 27.4σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.669, 92% of the transit's depth (SNR 18.3): a companion that bright is a star (eclipsing binary)) |
| 1.479416 d | 9520 | 2.32 | 19.57 | 118 | threshold (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 16, 27.0σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.666, 96% of the transit's depth (SNR 18.9): a companion that bright is a star (eclipsing binary)) |
| 97.50591 d | 83040 | 1.81 | 12.34 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 21.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 23.3σ; odd/even depths differ by 23.3σ (23203 and 493453 ppm): an eclipsing binary at 195.0118 d?) |
| 10.84899 d | 12450 | 2.27 | 9.582 | 17 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 2, 26.6σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.955, 78% of the transit's depth (SNR 7.4): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1773 b subtracted; 65,041 points over 1470.42 d, white noise 119.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.688148 d | 24.78 | 0.876 | 6.848 | 0 |  (0 transits with data) |
| 47.20031 d | 89.02 | 1.66 | 6.172 | 25 | candidate |
| 20.01142 d | 53.21 | 1.62 | 5.823 | 66 | candidate |
| 6.617109 d | 41.7 | 0.863 | 5.77 | 0 |  (0 transits with data) |
| 14.29897 d | 30.29 | 3.15 | 5.509 | 96 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

