# Kepler-1753

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158664331 | 2 | 2 min | 30,302 | 2460480 to 2460559 |
| Kepler | kplr009823487 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1753 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.68) | — | — | — | — | — | — | — | not run |
| Kepler | 84 | folded (SNR 28.9) | — | 0.02407 +0.00046 −0.00048 | 89.81 +0.14 −0.18 | 0.110 +0.104 −0.077 | 32.84 +0.72 −0.78 | 3.772 +0.079 −0.070 | 579 +22 −23 | ok, 84 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.68; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 91 transits folded at one period: T0 2455693.68680 ± 0.00334, P 16.0046120 ± 0.000127 d, 588 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1753 b folded, Kepler](figures/Kepler-1753_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1753 b subtracted; 30,126 points over 79.318 d, white noise 37440 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.10131 d | 28790 | 0.892 | 5.679 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 2.353318 d | 14490 | 0.371 | 5.437 | 20 | candidate |
| 0.7944886 d | 12490 | 0.173 | 5.253 | 53 | candidate |
| 0.6400168 d | 3665 | 1.51 | 5.195 | 68 | candidate |
| 4.667468 d | 7116 | 2.89 | 5.119 | 9 | candidate (single event: one transit carries 52% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1753 b subtracted; 64,593 points over 1459.45 d, white noise 462.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.29466 d | 141.3 | 4.13 | 6.05 | 61 | candidate (one transit deviates (epoch 45, 6.9σ; another planet's transit or a gap's edge?)) |
| 7.549832 d | 179.4 | 0.85 | 5.937 | 0 |  (0 transits with data) |
| 12.87923 d | 154 | 1.87 | 5.852 | 103 | candidate |
| 8.193267 d | 166.1 | 1.07 | 5.838 | 32 | candidate |
| 3.947319 d | 137.6 | 0.743 | 5.802 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

