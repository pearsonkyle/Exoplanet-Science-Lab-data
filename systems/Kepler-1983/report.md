# Kepler-1983

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 169078948 | 1 | 2 min | 17,672 | 2460340 to 2460367 |
| Kepler | kplr004857058 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1983 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.55) | — | — | — | — | — | — | — | not run |
| Kepler | 182 | folded (SNR 13.5) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.55; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 199 transits folded at one period: T0 2455690.65505 ± 0.000991, P 7.3285263 ± 0.0000172 d, 198 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1983 b subtracted; 17,574 points over 27.6586 d, white noise 14160 ppm; periods 0.5 to 13.829 d; the periodogram's noise floor is SNR 2.85. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7057352 d | 7194 | 0.133 | 5.251 | 34 | candidate |
| 1.511705 d | 6032 | 0.373 | 5.073 | 16 | candidate |
| 0.6238954 d | 4055 | 0.308 | 4.834 | 39 | candidate |
| 0.5295771 d | 2095 | 0.933 | 4.718 | 46 | candidate |
| 1.215479 d | 3859 | 0.588 | 4.552 | 20 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1983 b subtracted; 64,584 points over 1459.45 d, white noise 259.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.19796 d | 267.3 | 1.84 | 6.962 | 16 | candidate (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 13, 8.6σ; another planet's transit or a gap's edge?)) |
| 77.92292 d | 128.6 | 6.21 | 6.604 | 18 | candidate |
| 47.32333 d | 178 | 1.82 | 6.052 | 29 | candidate (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 22, 8.8σ; another planet's transit or a gap's edge?)) |
| 3.363053 d | 54.39 | 1.09 | 5.417 | 89 | candidate |
| 1.528767 d | 45.15 | 0.713 | 5.344 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

