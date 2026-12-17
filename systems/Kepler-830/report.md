# Kepler-830

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271433874 | 2 | 2 min | 36,547 | 2460507 to 2460559 |
| Kepler | kplr007211469 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-830 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.11) | — | — | — | — | — | — | — | not run |
| Kepler | 121 | folded (SNR 15.2) | — | 0.01236 +0.00053 −0.00046 | 88.95 +0.76 −0.90 | 0.332 +0.222 −0.233 | 18.09 +1.19 −1.96 | 4.530 +0.164 −0.157 | 153 +13 −11 | ok, 119 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.11; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 129 transits folded at one period: T0 2455690.57365 ± 0.00398, P 11.2969514 ± 0.000107 d, 139 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-830 b folded, Kepler](figures/Kepler-830_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-830 b subtracted; 36,397 points over 52.6539 d, white noise 20470 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.00875 d | 11510 | 1.4 | 5.491 | 3 | candidate |
| 15.15281 d | 10180 | 1.63 | 5.192 | 3 | candidate |
| 1.892363 d | 4231 | 0.961 | 5.002 | 26 | candidate |
| 2.52159 d | 4860 | 0.897 | 4.866 | 20 | candidate |
| 2.199776 d | 4327 | 1.01 | 4.704 | 21 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-830 b subtracted; 64,558 points over 1459.43 d, white noise 268.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.67073 d | 249.1 | 2.42 | 6.783 | 15 | candidate (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 2, 8.4σ; another planet's transit or a gap's edge?)) |
| 87.23502 d | 177.1 | 4.03 | 6.632 | 16 | candidate (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 2, 8.8σ; another planet's transit or a gap's edge?)) |
| 67.64452 d | 181.9 | 2.37 | 6.169 | 22 | candidate (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 3, 6.9σ; another planet's transit or a gap's edge?)) |
| 58.77527 d | 129 | 4.17 | 5.994 | 23 | candidate (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 3, 9.1σ; another planet's transit or a gap's edge?)) |
| 10.53069 d | 111.4 | 0.996 | 5.788 | 3 | unstable |

![Periodogram, Kepler](figures/residual_kepler.svg)

