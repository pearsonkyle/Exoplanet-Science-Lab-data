# Kepler-1726

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164721250 | 11 | 30 min, 2 min | 169,375 | 2458683 to 2460559 |
| Kepler | kplr009266431 | 17 | 29 min, 59 s | 91,075 | 2454965 to 2456424 |

## Kepler-1726 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 2.64) | — | — | — | — | — | — | — | not run |
| Kepler | 68 | folded (SNR 65.3) | — | 0.02560 +0.00043 −0.00047 | 88.85 +0.08 −0.07 | 0.732 +0.022 −0.027 | 36.37 +1.39 −1.22 | 2.777 +0.039 −0.039 | 656 +22 −24 | ok, 63 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.64; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 77 transits folded at one period: T0 2455698.80212 ± 0.00228, P 18.3962684 ± 0.0000997 d, 581 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1726 b folded, Kepler](figures/Kepler-1726_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1726 b subtracted; 168,680 points over 1875.84 d, white noise 6684 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.57. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.22642 d | 6162 | 1.81 | 9.212 | 3 | candidate (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 16, 3.1σ; another planet's transit or a gap's edge?)) |
| 87.8165 d | 5841 | 1.55 | 8.888 | 3 | candidate (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 8, -4.5σ; another planet's transit or a gap's edge?)) |
| 98.8788 d | 8425 | 1.67 | 8.855 | 2 | alias (single event: one transit carries 86% of the SNR²) |
| 63.86776 d | 3913 | 1.54 | 8.077 | 6 | candidate (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 17, 5.0σ; another planet's transit or a gap's edge?)) |
| 66.82695 d | 6776 | 1.54 | 8.047 | 2 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 24, -2.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1726 b subtracted; 90,770 points over 1459.45 d, white noise 145.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5312736 d | 315.1 | 0.371 | 10.8 | 38 | threshold (inconsistent depths: χ²/dof 13.7; odd/even depths differ by 8.6σ; odd/even depths differ by 13.4σ (577 and 15 ppm): an eclipsing binary at 1.0625 d?) |
| 83.52852 d | 133.1 | 3.93 | 9.446 | 17 | threshold (inconsistent depths: χ²/dof 12.3) |
| 0.8173441 d | 314.3 | 0.359 | 8.551 | 25 | threshold (inconsistent depths: χ²/dof 7.1) |
| 0.6334418 d | 275.9 | 0.359 | 8.524 | 32 | threshold (inconsistent depths: χ²/dof 13.6; odd/even depths differ by 3.3σ; odd/even depths differ by 3.2σ (175 and 382 ppm): an eclipsing binary at 1.2669 d?) |
| 0.5517069 d | 226 | 0.376 | 7.717 | 36 | threshold (inconsistent depths: χ²/dof 18.6) |

![Periodogram, Kepler](figures/residual_kepler.svg)

