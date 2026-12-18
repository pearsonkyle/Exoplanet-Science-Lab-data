# Kepler-985

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008160953 | 23 | 29 min, 59 s | 453,199 | 2454965 to 2456424 |

## Kepler-985 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 11 | 11 | 10.1 | 0.03795 +0.00090 −0.00083 | 89.85 +0.08 −0.06 | 0.310 +0.112 −0.168 | 121.22 +4.21 −4.81 | 7.256 +0.126 −0.120 | 1440 +69 −62 | ok, 11 windows |

**All missions on one line:** 11 times over 3.8 yr; T0 2455704.675026 ± 0.005520, P 116.33146025 ± 1.4e-3 d; χ²ᵣ 9.576, scatter 31.2 min (median error 10.1 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 142900 ± 249000 ms/yr (ΔBIC -0.7493).

![O − C of Kepler-985 b](figures/Kepler-985_b_oc.svg)

**Velocities:** no velocities.

![Kepler-985 b folded, Kepler](figures/Kepler-985_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-985 b subtracted; 451,828 points over 1459.46 d, white noise 314.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.82. Listed: 80.8443 d (2188 ppm, SNR 19.64, 3 transits); 42.12129 d (1425 ppm, SNR 15.62, 7 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.48295 d | 5067 | 0.363 | 26.89 | 3 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 14, 38.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 47.3σ; odd/even depths differ by 31.0σ (285 and 10415 ppm): an eclipsing binary at 186.9659 d?) |
| 96.2843 d | 4550 | 0.367 | 26.34 | 4 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 13, 43.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 25.8σ; odd/even depths differ by 21.8σ (8486 and 782 ppm): an eclipsing binary at 192.5686 d?) |
| 95.18044 d | 2991 | 0.444 | 22.05 | 4 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 14, 44.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 27.4σ; odd/even depths differ by 24.0σ (302 and 6409 ppm): an eclipsing binary at 190.3609 d?) |
| 74.88716 d | 3083 | 0.409 | 22.03 | 4 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 17, 44.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 26.8σ; odd/even depths differ by 21.0σ (5687 and 417 ppm): an eclipsing binary at 149.7743 d?) |
| 92.39513 d | 3167 | 0.362 | 21.68 | 3 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 14, 37.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 47.4σ; odd/even depths differ by 22.5σ (384 and 7048 ppm): an eclipsing binary at 184.7903 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

