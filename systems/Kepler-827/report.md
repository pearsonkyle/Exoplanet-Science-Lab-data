# Kepler-827

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr007211141 | 17 | 29 min, 59 s | 145,734 | 2454965 to 2456424 |

## Kepler-827 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 23 | 23 | 5.58 | 0.05556 +0.00184 −0.00202 | 89.48 +0.19 −0.16 | 0.590 +0.102 −0.167 | 64.94 +7.60 −6.42 | 5.346 +0.097 −0.080 | 3086 +208 −221 | ok, 23 windows |

**All missions on one line:** 23 times over 3.8 yr; T0 2455711.942338 ± 0.001020, P 51.92917136 ± 1.3e-4 d; χ²ᵣ 1.568, scatter 6.934 min (median error 5.58 min). No flag.

No period stands out in the O − C.

Period change (not significant): -3455 ± 22600 ms/yr (ΔBIC 3.099).

![O − C of Kepler-827 b](figures/Kepler-827_b_oc.svg)

**Velocities:** no velocities.

![Kepler-827 b folded, Kepler](figures/Kepler-827_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-827 b subtracted; 145,316 points over 1459.41 d, white noise 559.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 42.03245 d | 318.4 | 2.24 | 5.793 | 29 | alias (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 22, 7.1σ; another planet's transit or a gap's edge?)) |
| 69.78497 d | 475.4 | 1.57 | 5.237 | 15 | candidate (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 13, 8.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.0σ (883 and 161 ppm): an eclipsing binary at 139.5699 d?) |
| 40.69525 d | 360.9 | 1.34 | 5.15 | 23 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 23, 8.4σ; another planet's transit or a gap's edge?)) |
| 47.67485 d | 338.9 | 1.53 | 5.127 | 28 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 20, 8.2σ; another planet's transit or a gap's edge?)) |
| 37.9517 d | 221.2 | 3.13 | 5.116 | 33 | alias (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 25, 7.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

