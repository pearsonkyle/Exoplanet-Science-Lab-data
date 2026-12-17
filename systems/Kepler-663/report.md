# Kepler-663

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273681023 | 2 | 2 min | 36,354 | 2460368 to 2460584 |
| Kepler | kplr010682541 | 13 | 29 min | 50,109 | 2455003 to 2456424 |

## Kepler-663 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 2.29) | — | — | — | — | — | — | — | not run |
| Kepler | 209 | folded (SNR 26.5) | — | 0.03141 +0.00141 −0.00145 | 86.83 +0.30 −0.29 | 0.775 +0.036 −0.043 | 14.00 +0.75 −0.69 | 1.860 +0.097 −0.089 | 987 +91 −89 | ok, 52 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.29; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 227 transits folded at one period: T0 2455714.28738 ± 0.00167, P 4.9967704 ± 0.0000204 d, 799 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-663 b folded, Kepler](figures/Kepler-663_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-663 b subtracted; 36,191 points over 216.641 d, white noise 65720 ppm; periods 0.5 to 38.047 d; the periodogram's noise floor is SNR 4.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.901823 d | 20910 | 0.688 | 5.327 | 17 | candidate |
| 1.588059 d | 18840 | 0.46 | 5.316 | 31 | candidate |
| 4.417027 d | 18270 | 1.1 | 4.971 | 12 | candidate |
| 1.898466 d | 12880 | 0.983 | 4.954 | 27 | candidate |
| 0.9679917 d | 10380 | 0.763 | 4.938 | 53 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-663 b subtracted; 49,948 points over 1421.2 d, white noise 727.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.72425 d | 608.2 | 2.42 | 5.802 | 13 | candidate |
| 41.61775 d | 312.1 | 3.93 | 5.461 | 26 | alias |
| 40.3371 d | 334.3 | 2.92 | 5.1 | 27 | candidate |
| 12.37916 d | 302.7 | 0.985 | 4.663 | 0 |  (0 transits with data) |
| 14.60214 d | 189.9 | 3.04 | 4.638 | 69 | candidate (inconsistent depths: χ²/dof 1.9) |

![Periodogram, Kepler](figures/residual_kepler.svg)

