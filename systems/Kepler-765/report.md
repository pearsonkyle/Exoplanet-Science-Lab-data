# Kepler-765

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164456891 | 4 | 2 min | 66,552 | 2460340 to 2460559 |
| Kepler | kplr010122255 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-765 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.8) | — | — | — | — | — | — | — | not run |
| Kepler | 49 | folded (SNR 25.3) | — | 0.01795 +0.00040 −0.00038 | 89.73 +0.18 −0.23 | 0.154 +0.126 −0.102 | 32.93 +0.63 −0.87 | 6.440 +0.088 −0.109 | 322 +14 −13 | ok, 48 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.8; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 53 transits folded at one period: T0 2455697.17003 ± 0.00565, P 27.6655528 ± 0.000371 d, 313 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-765 b folded, Kepler](figures/Kepler-765_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-765 b subtracted; 66,210 points over 219.425 d, white noise 14480 ppm; periods 0.5 to 62.718 d; the periodogram's noise floor is SNR 4.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.87941 d | 8096 | 1.53 | 7.384 | 5 | candidate (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 7, 3.8σ; another planet's transit or a gap's edge?)) |
| 14.09524 d | 4309 | 3.6 | 7.346 | 8 | candidate (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 10, 6.6σ; another planet's transit or a gap's edge?)) |
| 13.7537 d | 6803 | 2.19 | 7.302 | 5 | alias |
| 33.20098 d | 9592 | 3.04 | 7.194 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, -4.0σ; another planet's transit or a gap's edge?)) |
| 28.20329 d | 6050 | 3.17 | 7.058 | 4 | residue (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 5, 5.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.5σ (9239 and 3279 ppm): an eclipsing binary at 56.4066 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-765 b subtracted; 64,565 points over 1459.45 d, white noise 275.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.599072 d | 85.31 | 0.965 | 5.597 | 0 |  (0 transits with data) |
| 9.986822 d | 105.3 | 0.94 | 5.49 | 0 |  (0 transits with data) |
| 3.235696 d | 96.25 | 0.374 | 5.467 | 0 |  (0 transits with data) |
| 6.783552 d | 80.43 | 1.06 | 5.382 | 25 | alias |
| 14.90922 d | 115.5 | 1.17 | 5.36 | 33 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

