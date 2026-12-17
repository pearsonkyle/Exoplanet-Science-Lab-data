# Kepler-434

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270611401 | 4 | 2 min | 74,115 | 2460313 to 2460559 |
| Kepler | kplr007368664 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-434 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 5.43) | — | — | — | — | — | — | — | not run |
| Kepler | 102 | 102 | 2.03 | 0.07951 +0.00701 −0.00463 | 86.59 +0.18 −0.16 | 0.961 +0.013 −0.014 | 18.61 +0.73 −0.60 | 2.280 +0.027 −0.021 | 6322 +1163 −715 | ok, 102 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.43; 7.1 and above the same search at other phases are needed).

Kepler fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**All missions on one line:** 102 times over 3.9 yr; T0 2455685.382359 ± 0.000145, P 12.87471269 ± 4.5e-6 d; χ²ᵣ 1.1, scatter 2.675 min (median error 2.03 min). No flag.

No period stands out in the O − C.

Period change (not significant): 458.1 ± 754 ms/yr (ΔBIC 4.218).

![O − C of Kepler-434 b](figures/Kepler-434_b_oc.svg)

**Velocities:** no velocities.

![Kepler-434 b folded, Kepler](figures/Kepler-434_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-434 b subtracted; 73,781 points over 246.332 d, white noise 19230 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 7.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 56.52925 d | 17430 | 5.64 | 18.87 | 2 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 4, -3.8σ; another planet's transit or a gap's edge?)) |
| 79.78193 d | 18040 | 5.19 | 18.86 | 2 | untested (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 3, -3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.9σ (11274 and 20276 ppm): an eclipsing binary at 159.5639 d?) |
| 75.37233 d | 17310 | 5.64 | 18.85 | 2 | untested (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 3, -3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.3σ (10230 and 19736 ppm): an eclipsing binary at 150.7447 d?) |
| 59.83645 d | 18210 | 5.2 | 18.76 | 2 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 4, -3.5σ; another planet's transit or a gap's edge?)) |
| 72.13632 d | 17020 | 5.29 | 17.99 | 2 | untested (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 3, -4.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.5σ; odd/even depths differ by 5.5σ (7154 and 19830 ppm): an eclipsing binary at 144.2726 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-434 b subtracted; 64,610 points over 1459.45 d, white noise 245.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.84585 d | 106.7 | 2.05 | 6.398 | 65 | candidate |
| 2.629789 d | 52.42 | 0.887 | 5.795 | 0 |  (0 transits with data) |
| 4.654144 d | 64.33 | 0.935 | 5.417 | 0 |  (0 transits with data) |
| 0.5697039 d | 37.32 | 0.305 | 5.183 | 0 |  (0 transits with data) |
| 2.102961 d | 28.8 | 1.8 | 5.051 | 631 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

