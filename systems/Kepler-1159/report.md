# Kepler-1159

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270955277 | 4 | 2 min | 73,265 | 2460313 to 2460559 |
| Kepler | kplr008959839 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1159 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.11) | — | — | — | — | — | — | — | not run |
| Kepler | 61 | folded (SNR 18.8) | — | 0.01750 +0.00139 −0.00123 | 88.42 +0.83 −0.86 | 0.814 +0.094 −0.267 | 29.52 +12.69 −8.14 | 3.597 +0.187 −0.102 | 306 +50 −41 | ok, 61 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.11; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 65 transits folded at one period: T0 2455693.38525 ± 0.00307, P 22.7081735 ± 0.000166 d, 247 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1159 b folded, Kepler](figures/Kepler-1159_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1159 b subtracted; 72,872 points over 246.344 d, white noise 22950 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 4.54. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.21905 d | 20000 | 2.73 | 10.63 | 2 | untested (single event: one transit carries 56% of the SNR²) |
| 52.81113 d | 20790 | 2.52 | 10.57 | 2 | alias (single event: one transit carries 56% of the SNR²) |
| 39.61305 d | 15310 | 2.74 | 9.104 | 3 | alias (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 0, -4.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 3.7σ (19300 and 4059 ppm): an eclipsing binary at 79.2261 d?) |
| 54.3949 d | 17110 | 2.73 | 8.852 | 2 | alias (single event: one transit carries 78% of the SNR²) |
| 81.59236 d | 17120 | 2.73 | 8.827 | 2 | untested (single event: one transit carries 78% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1159 b subtracted; 64,545 points over 1459.45 d, white noise 241.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.84721 d | 181.9 | 2.35 | 5.99 | 17 | candidate |
| 4.534552 d | 64.02 | 0.987 | 5.762 | 3 | alias |
| 9.974809 d | 57.85 | 2.37 | 5.36 | 132 | candidate |
| 13.52596 d | 66.47 | 2.25 | 5.209 | 99 | candidate |
| 14.55803 d | 95.1 | 1.14 | 5.093 | 28 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

