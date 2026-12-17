# Kepler-819

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 139106013 | 4 | 2 min | 72,976 | 2460313 to 2460559 |
| Kepler | kplr004072526 | 14 | 29 min | 51,817 | 2454965 to 2456424 |

## Kepler-819 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 4.69) | — | — | — | — | — | — | — | not run |
| Kepler | 33 | 28 | 14.7 | 0.03073 +0.00067 −0.00074 | 89.75 +0.17 −0.19 | 0.223 +0.150 −0.149 | 50.38 +1.69 −2.30 | 5.040 +0.112 −0.096 | 944 +42 −45 | ok, 28 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.69; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 28 times over 3.9 yr; T0 2455750.254429 ± 0.002230, P 33.19956387 ± 1.6e-4 d; χ²ᵣ 1.622, scatter 18.04 min (median error 14.7 min). No flag.

No period stands out in the O − C.

Period change (not significant): 9471 ± 28700 ms/yr (ΔBIC 3.156).

![O − C of Kepler-819 b](figures/Kepler-819_b_oc.svg)

**Velocities:** no velocities.

![Kepler-819 b folded, Kepler](figures/Kepler-819_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-819 b subtracted; 72,648 points over 246.343 d, white noise 40790 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.68. Listed: 54.72063 d (63300 ppm, SNR 11.08, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 54.72063 d | 63300 | 1.37 | 11.08 | 2 | candidate (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 0, 6.5σ; another planet's transit or a gap's edge?)) |
| 31.21728 d | 45180 | 0.974 | 9.35 | 3 | unstable (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, 9.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.3σ; odd/even depths differ by 10.2σ (19260 and 139337 ppm): an eclipsing binary at 62.4346 d?) |
| 27.43591 d | 44430 | 1.37 | 9.307 | 3 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, 8.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 5.0σ (8112 and 60244 ppm): an eclipsing binary at 54.8718 d?) |
| 23.17206 d | 37260 | 0.768 | 8.453 | 5 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 0, 9.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (16747 and 49036 ppm): an eclipsing binary at 46.3441 d?) |
| 21.06416 d | 34410 | 1.27 | 8.301 | 4 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, 9.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.7σ (15409 and 54039 ppm): an eclipsing binary at 42.1283 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-819 b subtracted; 51,638 points over 1459.45 d, white noise 434.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.58047 d | 438.1 | 1.72 | 6.454 | 15 | candidate |
| 5.907072 d | 126.7 | 1.4 | 5.832 | 153 | candidate |
| 0.895912 d | 70.07 | 0.693 | 5.767 | 0 |  (0 transits with data) |
| 20.80159 d | 303.6 | 0.777 | 5.696 | 0 |  (0 transits with data) |
| 9.411666 d | 162.8 | 1.28 | 5.669 | 69 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

