# Kepler-1919

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164459883 | 3 | 2 min | 46,675 | 2460313 to 2460533 |
| Kepler | kplr008078502 | 16 | 29 min | 63,168 | 2455003 to 2456424 |

## Kepler-1919 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.11) | — | — | — | — | — | — | — | not run |
| Kepler | 35 | folded (SNR 9.47) | — | 0.02057 +0.00118 −0.00111 | 89.58 +0.27 −0.28 | 0.404 +0.196 −0.257 | 54.99 +4.63 −6.34 | 4.931 +0.237 −0.321 | 423 +50 −44 | ok, 35 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.11; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 38 transits folded at one period: T0 2455723.74802 ± 0.00511, P 37.8865142 ± 0.000472 d, 419 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1919 b folded, Kepler](figures/Kepler-1919_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1919 b subtracted; 46,387 points over 220.277 d, white noise 46320 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 4.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 30.31032 d | 29530 | 3.19 | 6.955 | 2 | candidate (single event: one transit carries 63% of the SNR²) |
| 30.9822 d | 23430 | 4.44 | 6.793 | 3 | candidate (single event: one transit carries 62% of the SNR²) |
| 14.39804 d | 25970 | 1.17 | 6.04 | 4 | candidate (single event: one transit carries 58% of the SNR²) |
| 15.17474 d | 16420 | 2.1 | 6.01 | 6 | alias |
| 26.91003 d | 33910 | 1.37 | 5.984 | 2 | candidate (single event: one transit carries 73% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1919 b subtracted; 62,992 points over 1421.2 d, white noise 667.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 32.4828 d | 526.5 | 0.946 | 5.862 | 0 |  (0 transits with data) |
| 2.365132 d | 189 | 0.522 | 5.769 | 0 |  (0 transits with data) |
| 0.8098876 d | 184.6 | 0.181 | 5.679 | 0 |  (0 transits with data) |
| 15.00874 d | 344.4 | 0.961 | 5.619 | 0 |  (0 transits with data) |
| 3.166883 d | 206.5 | 0.527 | 5.518 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

