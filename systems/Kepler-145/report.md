# Kepler-145

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159721091 | 8 | 30 min, 2 min | 128,699 | 2458711 to 2460559 |
| Kepler | kplr008494142 | 38 | 29 min, 59 s | 1,290,282 | 2454954 to 2456424 |

## Kepler-145 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 1.34) | — | — | — | — | — | — | — | not run |
| Kepler | 55 | folded (SNR 24.4) | — | 0.01210 +0.00036 −0.00038 | 87.58 +0.15 −0.13 | 0.865 +0.013 −0.016 | 20.49 +0.92 −0.77 | 4.498 +0.112 −0.101 | 146 +9 −9 | ok, 55 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.34; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 61 transits folded at one period: T0 2455695.99939 ± 0.00389, P 22.9507776 ± 0.00021 d, 110 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-145 b folded, Kepler](figures/Kepler-145_b_kepler_fold.svg)

## Kepler-145 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 6.28) | — | — | — | — | — | — | — | not run |
| Kepler | 31 | 30 | 6.01 | 0.01868 +0.00023 −0.00021 | 89.32 +0.28 −0.18 | 0.379 +0.078 −0.145 | 31.93 +1.56 −1.25 | 9.701 +0.042 −0.035 | 349 +9 −8 | ok, 30 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.28; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 21 windows (the model integrates over the longer exposure).

**All missions on one line:** 30 times over 3.8 yr; T0 2455765.650419 ± 0.000848, P 42.88249634 ± 1.1e-4 d; χ²ᵣ 1.452, scatter 9.308 min (median error 6.01 min). No flag.

No period stands out in the O − C.

Period change (not significant): 2941 ± 18700 ms/yr (ΔBIC 3.365).

![O − C of Kepler-145 c](figures/Kepler-145_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-145 c folded, Kepler](figures/Kepler-145_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-145 b, Kepler-145 c subtracted; 128,193 points over 1847.8 d, white noise 2532 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.95. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.27459 d | 900.5 | 11.5 | 8.084 | 2 | candidate (single event: one transit carries 83% of the SNR²) |
| 81.51259 d | 1762 | 2.32 | 8.066 | 2 | candidate (single event: one transit carries 57% of the SNR²) |
| 74.71939 d | 1407 | 2.52 | 7.776 | 3 | candidate (single event: one transit carries 52% of the SNR²) |
| 70.28925 d | 641.9 | 11.5 | 7.727 | 4 | candidate (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 23, 3.7σ; another planet's transit or a gap's edge?)) |
| 44.12763 d | 717 | 6.96 | 7.6 | 5 | residue (single event: one transit carries 53% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-145 b, Kepler-145 c subtracted; 1,285,821 points over 1470.43 d, white noise 312 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.80096 d | 180.3 | 0.9 | 9.688 | 10 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 16, 27.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.2σ; odd/even depths differ by 6.2σ (65 and 295 ppm): an eclipsing binary at 175.6019 d?) |
| 71.74277 d | 138.9 | 1.01 | 8.809 | 14 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 20, 27.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.1σ; odd/even depths differ by 6.8σ (50 and 267 ppm): an eclipsing binary at 143.4855 d?) |
| 93.26622 d | 119 | 1.93 | 8.795 | 14 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 15, 22.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ; odd/even depths differ by 5.3σ (195 and 52 ppm): an eclipsing binary at 186.5324 d?) |
| 63.87076 d | 66.86 | 2.4 | 7.155 | 23 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 23, 23.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.5σ (105 and 39 ppm): an eclipsing binary at 127.7415 d?) |
| 35.37587 d | 52.86 | 2.14 | 6.913 | 38 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 41, 26.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

