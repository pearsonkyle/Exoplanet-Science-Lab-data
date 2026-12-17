# Kepler-547

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158171456 | 8 | 2 min | 141,968 | 2459391 to 2460559 |
| Kepler | kplr008352537 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-547 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 34 | not recovered (fold SNR 6.18) | — | — | — | — | — | — | — | not run |
| Kepler | 226 | 225 | 2.24 | 0.04878 +0.00063 −0.00079 | 88.00 +0.25 −0.21 | 0.610 +0.038 −0.053 | 17.53 +0.81 −0.65 | 2.236 +0.020 −0.018 | 2379 +61 −77 | ok, 225 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.18; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 225 times over 4.0 yr; T0 2455674.237395 ± 0.000110, P 6.01038382 ± 1.6e-6 d; χ²ᵣ 1.154, scatter 2.522 min (median error 2.24 min). No flag.

No period stands out in the O − C.

Period change (not significant): -80.37 ± 271 ms/yr (ΔBIC 5.314).

![O − C of Kepler-547 b](figures/Kepler-547_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-547 b folded, Kepler](figures/Kepler-547_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-547 b subtracted; 141,412 points over 1168.55 d, white noise 15590 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 57.69213 d | 42130 | 1.14 | 14.37 | 2 | alias (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 15, 5.8σ; another planet's transit or a gap's edge?)) |
| 76.92323 d | 42040 | 1.14 | 14.35 | 2 | threshold (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 11, 5.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.1σ; odd/even depths differ by 6.0σ (115212 and 37903 ppm): an eclipsing binary at 153.8465 d?) |
| 68.23541 d | 27600 | 1.23 | 12.11 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 13, -3.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ; odd/even depths differ by 4.4σ (15132 and 35914 ppm): an eclipsing binary at 136.4708 d?) |
| 95.03 d | 24200 | 1.14 | 11.29 | 2 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 0, -4.6σ; another planet's transit or a gap's edge?)) |
| 81.45429 d | 24200 | 1.14 | 11.29 | 2 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 0, -4.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-547 b subtracted; 64,609 points over 1459.45 d, white noise 202.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 69.67402 d | 124.6 | 4.3 | 6.845 | 18 | candidate (one transit deviates (epoch 13, 4.2σ; another planet's transit or a gap's edge?)) |
| 75.54056 d | 111.4 | 4.76 | 6.295 | 18 | candidate (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 12, 9.4σ; another planet's transit or a gap's edge?)) |
| 0.9300207 d | 38.29 | 0.455 | 5.641 | 0 |  (0 transits with data) |
| 4.613489 d | 64.74 | 0.774 | 5.611 | 0 |  (0 transits with data) |
| 4.854004 d | 51.33 | 1.22 | 5.418 | 126 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

