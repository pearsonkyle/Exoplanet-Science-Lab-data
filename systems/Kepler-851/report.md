# Kepler-851

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27235573 | 3 | 2 min | 49,985 | 2460507 to 2460584 |
| Kepler | kplr011356260 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-851 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.74) | — | — | — | — | — | — | — | not run |
| Kepler | 159 | folded (SNR 17.5) | — | 0.01527 +0.00049 −0.00047 | 89.42 +0.39 −0.46 | 0.214 +0.157 −0.141 | 21.10 +0.71 −0.72 | 3.030 +0.092 −0.113 | 233 +15 −14 | ok, 155 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.74; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 171 transits folded at one period: T0 2455690.74151 ± 0.00238, P 8.5069692 ± 0.0000481 d, 238 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-851 b folded, Kepler](figures/Kepler-851_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-851 b subtracted; 49,742 points over 77.7827 d, white noise 22540 ppm; periods 0.5 to 38.891 d; the periodogram's noise floor is SNR 3.15. Listed: 0.5667726 d (4183 ppm, SNR 11.87, 122 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5667726 d | 4183 | 1.8 | 11.87 | 122 | threshold |
| 1.133479 d | 4472 | 1.83 | 9.046 | 61 | alias (secondary eclipse at phase 0.504, 79% of the transit's depth (SNR 7.1): a companion that bright is a star (eclipsing binary)) |
| 1.700226 d | 5797 | 1.23 | 7.917 | 40 | alias |
| 11.90075 d | 18080 | 0.904 | 7.595 | 5 | threshold |
| 0.8500068 d | 3922 | 1.02 | 6.896 | 82 | alias (one transit deviates (epoch 66, 3.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 3.7σ (2022 and 6270 ppm): an eclipsing binary at 1.7000 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-851 b subtracted; 64,568 points over 1459.45 d, white noise 353.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.70699 d | 236.3 | 0.9 | 5.955 | 0 |  (0 transits with data) |
| 5.509122 d | 106.9 | 0.908 | 5.69 | 0 |  (0 transits with data) |
| 1.693886 d | 78.79 | 0.478 | 5.431 | 0 |  (0 transits with data) |
| 5.937984 d | 92.66 | 1.14 | 5.333 | 69 | candidate |
| 1.047764 d | 67.42 | 0.378 | 5.245 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)
