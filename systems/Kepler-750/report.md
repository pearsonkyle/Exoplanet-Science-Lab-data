# Kepler-750

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158931258 | 4 | 2 min | 64,090 | 2460313 to 2460533 |
| Kepler | kplr008158127 | 9 | 29 min | 33,443 | 2454965 to 2456424 |

## Kepler-750 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.51) | — | — | — | — | — | — | — | not run |
| Kepler | 75 | folded (SNR 43.9) | — | 0.02191 +0.00040 −0.00044 | 88.44 +0.69 −0.47 | 0.415 +0.097 −0.167 | 15.21 +0.91 −0.81 | 4.423 +0.051 −0.042 | 480 +18 −19 | ok, 73 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.51; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 82 transits folded at one period: T0 2455689.70059 ± 0.00393, P 9.4289091 ± 0.0000879 d, 468 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-750 b folded, Kepler](figures/Kepler-750_b_kepler_fold.svg)

## Kepler-750 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 24 | not recovered (fold SNR 2.33) | — | — | — | — | — | — | — | not run |
| Kepler | 169 | folded (SNR 15.5) | — | 0.01122 +0.00036 −0.00036 | 88.69 +0.85 −1.05 | 0.194 +0.143 −0.124 | 8.48 +0.27 −0.33 | 3.644 +0.087 −0.092 | 126 +8 −8 | ok, 168 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.33; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 183 transits folded at one period: T0 2455692.51468 ± 0.00323, P 4.0889776 ± 0.0000313 d, 121 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-750 c folded, Kepler](figures/Kepler-750_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-750 b, Kepler-750 c subtracted; 63,693 points over 220.275 d, white noise 15560 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 4.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.196373 d | 4131 | 1.26 | 5.806 | 16 | candidate |
| 3.177858 d | 3040 | 1.23 | 5.595 | 27 | candidate |
| 26.5256 d | 8172 | 1.46 | 5.553 | 3 | candidate (single event: one transit carries 60% of the SNR²) |
| 9.391964 d | 4034 | 1.77 | 5.454 | 10 | residue |
| 3.015879 d | 4058 | 0.603 | 5.318 | 28 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-750 b, Kepler-750 c subtracted; 33,320 points over 1459.45 d, white noise 244.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.99718 d | 165 | 2.74 | 8.988 | 41 | threshold (one transit deviates (epoch 64, -7.3σ; another planet's transit or a gap's edge?)) |
| 50.99194 d | 241.6 | 2.77 | 8.034 | 15 | alias |
| 33.99445 d | 239.6 | 1.73 | 7.241 | 19 | alias |
| 8.498619 d | 88.14 | 2.76 | 6.72 | 80 | alias (one transit deviates (epoch 129, -6.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.1σ; odd/even depths differ by 5.7σ (166 and 18 ppm): an eclipsing binary at 16.9972 d?) |
| 5.665712 d | 96.2 | 1.34 | 6.374 | 86 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

