# Kepler-1824

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 360023295 | 2 | 2 min | 36,547 | 2460507 to 2460559 |
| Kepler | kplr005978559 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1824 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 3.15) | — | — | — | — | — | — | — | not run |
| Kepler | 15 | folded (SNR 12.8) | — | 0.01718 +0.00071 −0.00071 | 89.79 +0.11 −0.08 | 0.351 +0.115 −0.177 | 97.76 +4.04 −4.32 | 7.093 +0.251 −0.164 | 295 +25 −24 | ok, 15 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.15; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 16 transits folded at one period: T0 2455736.24844 ± 0.0064, P 95.6110636 ± 0.00145 d, 281 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1824 b folded, Kepler](figures/Kepler-1824_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1824 b subtracted; 36,399 points over 52.6539 d, white noise 21740 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.97874 d | 10440 | 1.32 | 5.966 | 5 | candidate (single event: one transit carries 52% of the SNR²) |
| 11.40841 d | 11330 | 1.02 | 5.84 | 5 | candidate |
| 12.45638 d | 6373 | 4.03 | 5.611 | 4 | candidate (single event: one transit carries 54% of the SNR²) |
| 3.767635 d | 7034 | 0.733 | 5.109 | 14 | candidate |
| 6.234413 d | 8840 | 0.725 | 4.835 | 8 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1824 b subtracted; 64,543 points over 1459.45 d, white noise 286 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.25214 d | 150.3 | 2.26 | 5.983 | 36 | candidate |
| 85.52599 d | 199.7 | 3.01 | 5.841 | 14 | candidate (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 9, 6.2σ; another planet's transit or a gap's edge?)) |
| 72.50284 d | 187.8 | 2.51 | 5.754 | 18 | alias |
| 8.853899 d | 111.1 | 0.814 | 5.456 | 0 |  (0 transits with data) |
| 23.77091 d | 141.3 | 1.35 | 5.438 | 41 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

