# Kepler-365

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27530849 | 4 | 2 min | 67,149 | 2460368 to 2460584 |
| Kepler | kplr011358389 | 17 | 29 min, 59 s | 162,443 | 2454965 to 2456391 |

## Kepler-365 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.3) | — | — | — | — | — | — | — | not run |
| Kepler | 114 | folded (SNR 20.4) | — | 0.01633 +0.00176 −0.00113 | 88.06 +1.34 −1.79 | 0.665 +0.199 −0.408 | 19.35 +5.47 −6.17 | 3.233 +0.185 −0.120 | 267 +61 −36 | ok, 112 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.3; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 124 transits folded at one period: T0 2455679.55904 ± 0.00269, P 10.6649217 ± 0.0000696 d, 235 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-365 b folded, Kepler](figures/Kepler-365_b_kepler_fold.svg)

## Kepler-365 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.11) | — | — | — | — | — | — | — | not run |
| Kepler | 68 | folded (SNR 14.3) | — | 0.01466 +0.00110 −0.00087 | 88.73 +0.83 −1.09 | 0.602 +0.213 −0.351 | 27.00 +5.52 −7.16 | 4.119 +0.146 −0.198 | 215 +34 −25 | ok, 66 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.11; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 75 transits folded at one period: T0 2455673.48304 ± 0.00361, P 17.7836573 ± 0.000156 d, 186 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-365 c folded, Kepler](figures/Kepler-365_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-365 b, Kepler-365 c subtracted; 66,808 points over 216.64 d, white noise 19280 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 4.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.46372 d | 4580 | 1.03 | 5.517 | 24 | candidate |
| 18.55027 d | 9957 | 1.36 | 5.423 | 4 | unstable |
| 5.345641 d | 5218 | 0.899 | 5.147 | 19 | alias |
| 12.853 d | 6130 | 1.36 | 4.815 | 8 | alias |
| 4.292225 d | 3283 | 1.67 | 4.776 | 23 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-365 b, Kepler-365 c subtracted; 161,905 points over 1426.42 d, white noise 273.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.22508 d | 164.3 | 2.46 | 7.666 | 41 | threshold |
| 14.11303 d | 178 | 0.802 | 6.617 | 5 | alias |
| 59.37483 d | 213.7 | 2.07 | 6.195 | 19 | alias (one transit deviates (epoch 1, 5.1σ; another planet's transit or a gap's edge?)) |
| 2.667784 d | 78.22 | 0.557 | 5.816 | 27 | residue |
| 7.658577 d | 101.4 | 0.86 | 5.609 | 10 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

