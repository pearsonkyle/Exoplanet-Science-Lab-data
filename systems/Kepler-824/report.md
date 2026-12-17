# Kepler-824

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr004650674 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-824 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 296 | folded (SNR 24.9) | — | 0.01415 +0.00072 −0.00051 | 87.47 +1.74 −2.18 | 0.457 +0.238 −0.301 | 10.30 +1.04 −1.84 | 3.039 +0.074 −0.074 | 200 +21 −14 | ok, 290 windows |

Kepler: too shallow to time transit by transit; all 321 transits folded at one period: T0 2455693.84142 ± 0.00263, P 4.5143669 ± 0.0000282 d, 194 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-824 b folded, Kepler](figures/Kepler-824_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-824 b subtracted; 64,567 points over 1459.45 d, white noise 291.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.770321 d | 81.83 | 0.341 | 5.676 | 0 |  (0 transits with data) |
| 1.15791 d | 46.96 | 0.56 | 5.164 | 0 |  (0 transits with data) |
| 3.778279 d | 60.28 | 1.1 | 5.163 | 84 | candidate |
| 2.33111 d | 70.73 | 0.492 | 5.143 | 0 |  (0 transits with data) |
| 4.145954 d | 65.67 | 1 | 5.088 | 13 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

