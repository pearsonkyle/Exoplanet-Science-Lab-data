# Kepler-313

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 28448998 | 4 | 2 min | 66,978 | 2460313 to 2460584 |
| Kepler | kplr011153121 | 14 | 29 min | 51,733 | 2454965 to 2456424 |

## Kepler-313 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 4.85) | — | — | — | — | — | — | — | not run |
| Kepler | 70 | folded (SNR 23.7) | — | 0.01541 +0.00050 −0.00048 | 88.59 +0.77 −0.70 | 0.439 +0.154 −0.222 | 17.95 +1.52 −1.84 | 5.827 +0.106 −0.084 | 238 +16 −15 | ok, 70 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.85; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 82 transits folded at one period: T0 2455701.04760 ± 0.00521, P 14.9702454 ± 0.000185 d, 216 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-313 b folded, Kepler](figures/Kepler-313_b_kepler_fold.svg)

## Kepler-313 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.36) | — | — | — | — | — | — | — | not run |
| Kepler | 32 | folded (SNR 13) | — | 0.01366 +0.00083 −0.00068 | 88.90 +0.48 −0.39 | 0.571 +0.129 −0.214 | 29.93 +3.53 −3.09 | 6.936 +0.318 −0.484 | 187 +23 −18 | ok, 32 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.36; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 39 transits folded at one period: T0 2455692.12379 ± 0.00551, P 32.2758071 ± 0.000422 d, 172 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-313 c folded, Kepler](figures/Kepler-313_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-313 b, Kepler-313 c subtracted; 66,604 points over 271.471 d, white noise 18870 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 4.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 48.3139 d | 11050 | 7.45 | 9.183 | 2 | alias (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 4, 2.8σ; another planet's transit or a gap's edge?)) |
| 35.59269 d | 17810 | 5.22 | 8.685 | 3 | alias (single event: one transit carries 88% of the SNR²) |
| 34.04732 d | 7931 | 5.14 | 6.949 | 3 | unstable (single event: one transit carries 52% of the SNR²) |
| 32.56176 d | 9987 | 5.07 | 6.632 | 3 | residue (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 5, 4.1σ; another planet's transit or a gap's edge?)) |
| 5.437312 d | 4230 | 2.68 | 6.534 | 19 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-313 b, Kepler-313 c subtracted; 51,548 points over 1459.45 d, white noise 225 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.330228 d | 58.18 | 3.61 | 7.296 | 165 | threshold |
| 12.66087 d | 67.45 | 4.54 | 6.791 | 83 | alias |
| 74.43427 d | 101.5 | 8.92 | 5.681 | 12 | candidate |
| 31.25049 d | 111.5 | 2.5 | 5.44 | 35 | unstable |
| 10.27862 d | 41.12 | 4.85 | 4.886 | 105 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

