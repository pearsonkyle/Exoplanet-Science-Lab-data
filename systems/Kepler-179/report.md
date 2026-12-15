# Kepler-179

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 268057162 | 6 | 2 min | 103,645 | 2460313 to 2460584 |
| Kepler | kplr010554999 | 16 | 29 min, 59 s | 142,552 | 2454965 to 2456424 |

## Kepler-179 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 54 | not recovered (fold SNR 4.16) | — | — | — | — | — | — | — | not run |
| Kepler | 390 | folded (SNR 40) | — | 0.01765 +0.00073 −0.00069 | 88.36 +1.03 −0.79 | 0.280 +0.122 −0.174 | 9.78 +0.32 −0.33 | 2.088 +0.059 −0.063 | 312 +26 −24 | ok, 42 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.16; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 422 transits folded at one period: T0 2455693.54259 ± 0.00168, P 2.7359021 ± 0.0000109 d, 353 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-179 b folded, Kepler](figures/Kepler-179_b_kepler_fold.svg)

## Kepler-179 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 3.29) | — | — | — | — | — | — | — | not run |
| Kepler | 172 | folded (SNR 46.6) | — | 0.02668 +0.00157 −0.00157 | 87.43 +0.21 −0.21 | 0.771 +0.045 −0.047 | 17.14 +0.69 −0.56 | 1.937 +0.110 −0.136 | 712 +86 −81 | ok, 10 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.29; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 182 transits folded at one period: T0 2455691.83929 ± 0.0016, P 6.4001471 ± 0.0000243 d, 639 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-179 c folded, Kepler](figures/Kepler-179_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-179 b, Kepler-179 c subtracted; 103,076 points over 271.472 d, white noise 17420 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.6485 d | 4338 | 2.48 | 6.12 | 9 | candidate |
| 6.899696 d | 4435 | 0.897 | 5.398 | 20 | unstable |
| 13.90797 d | 5004 | 1.25 | 5.364 | 11 | candidate |
| 31.85451 d | 6101 | 2.1 | 5.31 | 4 | candidate (single event: one transit carries 50% of the SNR²) |
| 0.8533723 d | 1947 | 0.52 | 5.29 | 173 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-179 b, Kepler-179 c subtracted; 142,133 points over 1459.45 d, white noise 302.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.99912 d | 256.9 | 2.1 | 6.009 | 15 | alias (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 9, 7.1σ; another planet's transit or a gap's edge?)) |
| 83.74224 d | 199.3 | 3.69 | 5.48 | 12 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 7, 9.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.7σ (338 and 72 ppm): an eclipsing binary at 167.4845 d?) |
| 69.91152 d | 181.8 | 2.95 | 5.307 | 17 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 9, 8.0σ; another planet's transit or a gap's edge?)) |
| 62.37428 d | 133.8 | 4.69 | 5.115 | 18 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 10, 9.5σ; another planet's transit or a gap's edge?)) |
| 50.68568 d | 205.8 | 1.44 | 4.871 | 22 | candidate (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 12, 6.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

