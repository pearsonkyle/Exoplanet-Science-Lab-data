# Kepler-1271

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120825510 | 7 | 30 min, 10 min, 2 min | 50,186 | 2458683 to 2460533 |
| Kepler | kplr001996180 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1271 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 60 | not recovered (fold SNR 2.65) | — | — | — | — | — | — | — | not run |
| Kepler | 440 | folded (SNR 20.5) | — | 0.01031 +0.00030 −0.00030 | 88.36 +1.05 −1.18 | 0.223 +0.149 −0.142 | 7.73 +0.25 −0.27 | 2.931 +0.079 −0.082 | 106 +6 −6 | ok, 432 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.65; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 475 transits folded at one period: T0 2455693.50742 ± 0.00257, P 3.0255915 ± 0.0000184 d, 99.9 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (5 velocities: Gaia RVS, 5): the sets are too coarse for this planet: K < 35180 m/s, mass < 309.6 M Jup (95%), e held.

![Kepler-1271 b folded, Kepler](figures/Kepler-1271_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1271 b subtracted; 49,901 points over 1849.77 d, white noise 7583 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 20.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.5044 d | 722700 | 0.327 | 82.59 | 0 |  (0 transits with data) |
| 96.0965 d | 722600 | 0.327 | 82.59 | 0 |  (0 transits with data) |
| 65.98758 d | 628800 | 0.327 | 77 | 0 | residue (0 transits with data) |
| 62.91946 d | 534700 | 0.36 | 71.11 | 1 | residue (1 transit with data) |
| 97.18252 d | 391000 | 0.397 | 63.75 | 0 | residue (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1271 b subtracted; 64,590 points over 1459.45 d, white noise 217.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.422015 d | 58.66 | 2.97 | 9 | 242 | threshold |
| 16.26625 d | 73.3 | 2.95 | 6.516 | 82 | alias |
| 10.84424 d | 61.18 | 2.8 | 6.437 | 120 | alias |
| 27.10977 d | 95.2 | 2.34 | 5.804 | 48 | alias |
| 56.19337 d | 140.1 | 2.05 | 5.786 | 25 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

