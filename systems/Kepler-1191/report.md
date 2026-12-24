# Kepler-1191

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26538999 | 2 | 2 min | 33,670 | 2460507 to 2460559 |
| Kepler | kplr010730703 | 17 | 29 min | 64,814 | 2454965 to 2456424 |

## Kepler-1191 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 1.61) | — | — | — | — | — | — | — | not run |
| Kepler | 237 | folded (SNR 21.3) | — | 0.01626 +0.00050 −0.00047 | 89.02 +0.67 −0.63 | 0.262 +0.154 −0.175 | 15.33 +0.70 −0.78 | 2.717 +0.081 −0.072 | 264 +17 −15 | ok, 226 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.61; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 258 transits folded at one period: T0 2455696.98094 ± 0.00237, P 5.6001415 ± 0.0000315 d, 260 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1191 b folded, Kepler](figures/Kepler-1191_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1191 b subtracted; 33,511 points over 52.6539 d, white noise 30310 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.17344 d | 52420 | 1.22 | 9.259 | 1 |  (1 transit with data) |
| 20.58526 d | 25690 | 1.21 | 8.194 | 3 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 0, 4.7σ; another planet's transit or a gap's edge?)) |
| 22.50212 d | 25480 | 1.11 | 8.191 | 3 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 0, 4.7σ; another planet's transit or a gap's edge?)) |
| 17.3449 d | 30710 | 0.788 | 7.919 | 3 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 0, 3.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (11616 and 39254 ppm): an eclipsing binary at 34.6898 d?) |
| 11.25162 d | 16910 | 1.37 | 7.699 | 5 | threshold (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 0, 5.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1191 b subtracted; 64,616 points over 1459.45 d, white noise 393 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.44986 d | 593.5 | 1.37 | 7.119 | 7 | threshold (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 8, 6.7σ; another planet's transit or a gap's edge?)) |
| 96.11035 d | 419.6 | 1.93 | 6.855 | 14 | candidate (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 9, 8.1σ; another planet's transit or a gap's edge?)) |
| 46.33366 d | 184.8 | 4.39 | 6.815 | 30 | candidate |
| 30.54619 d | 223.9 | 1.91 | 6.609 | 43 | candidate (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 28, 8.5σ; another planet's transit or a gap's edge?)) |
| 2.303438 d | 72.96 | 0.884 | 5.269 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)
