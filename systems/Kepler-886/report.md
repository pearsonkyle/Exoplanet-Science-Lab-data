# Kepler-886

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158215023 | 10 | 30 min, 10 min, 2 min | 99,349 | 2458683 to 2460559 |
| Kepler | kplr007808587 | 16 | 29 min, 59 s | 103,396 | 2454965 to 2456424 |

## Kepler-886 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 42 | not recovered (fold SNR 2.2) | — | — | — | — | — | — | — | not run |
| Kepler | 196 | folded (SNR 25.5) | — | 0.01158 +0.00030 −0.00029 | 89.23 +0.52 −0.56 | 0.204 +0.137 −0.135 | 15.04 +0.44 −0.55 | 3.122 +0.074 −0.074 | 134 +7 −7 | ok, 200 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.2; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 216 transits folded at one period: T0 2455691.89784 ± 0.00274, P 6.2414110 ± 0.0000406 d, 133 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (14 velocities: Gaia RVS, 14): the amplitude is not measured: K < 8587 m/s, mass < 87.9 M Jup (95%), e held.

![Kepler-886 b folded, Kepler](figures/Kepler-886_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-886 b subtracted; 98,848 points over 1875.84 d, white noise 6724 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.20191 d | 14460 | 1.9 | 10.42 | 2 | candidate (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 0, 3.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.8σ (12277 and 27173 ppm): an eclipsing binary at 190.4038 d?) |
| 82.56609 d | 12450 | 1.71 | 9.723 | 2 | alias (single event: one transit carries 72% of the SNR²) |
| 96.21583 d | 8353 | 2.64 | 9.351 | 2 | alias (single event: one transit carries 74% of the SNR²) |
| 93.6859 d | 9251 | 2.02 | 9.324 | 3 | alias (single event: one transit carries 68% of the SNR²) |
| 64.70128 d | 5894 | 5.67 | 9.118 | 3 | alias (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 0, 4.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-886 b subtracted; 103,105 points over 1459.45 d, white noise 170.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.51924 d | 93.27 | 2.67 | 6.598 | 34 | candidate |
| 1.841581 d | 30.59 | 0.805 | 5.41 | 16 | alias |
| 2.416522 d | 31.17 | 0.992 | 5.353 | 24 | candidate |
| 5.264508 d | 52.62 | 0.733 | 5.244 | 6 | alias |
| 2.896154 d | 39.32 | 0.672 | 5.05 | 10 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

