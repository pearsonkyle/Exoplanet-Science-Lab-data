# Kepler-223

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273876171 | 4 | 2 min | 68,237 | 2460313 to 2460559 |
| Kepler | kplr010227020 | 25 | 29 min, 59 s | 801,937 | 2454965 to 2456424 |

## Kepler-223 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 2.36) | — | — | — | — | — | — | — | not run |
| Kepler | 123 | folded (SNR 14.1) | — | 0.01425 +0.00142 −0.00113 | 86.99 +1.59 −1.14 | 0.519 +0.170 −0.273 | 9.72 +0.67 −0.54 | 5.028 +0.624 −0.686 | 203 +43 −31 | ok, 41 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.36; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 137 transits folded at one period: T0 2455694.14852 ± 0.0043, P 7.3844516 ± 0.0000754 d, 221 ppm in the fold.

Kepler fit: 41 of 123 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-223 b folded, Kepler](figures/Kepler-223_b_kepler_fold.svg)

## Kepler-223 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.95) | — | — | — | — | — | — | — | not run |
| Kepler | 92 | folded (SNR 14.5) | — | 0.01739 +0.00109 −0.00111 | 86.98 +0.82 −0.61 | 0.626 +0.088 −0.149 | 11.79 +0.82 −0.75 | 5.081 +0.552 −0.299 | 302 +39 −38 | ok, 46 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.95; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 104 transits folded at one period: T0 2455690.29185 ± 0.00424, P 9.8481052 ± 0.0000992 d, 262 ppm in the fold.

Kepler fit: 46 of 92 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-223 c folded, Kepler](figures/Kepler-223_c_kepler_fold.svg)

## Kepler-223 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.4) | — | — | — | — | — | — | — | not run |
| Kepler | 64 | folded (SNR 27) | — | 0.02305 +0.00083 −0.00079 | 88.84 +0.77 −0.70 | 0.313 +0.168 −0.203 | 15.44 +0.75 −0.85 | 7.109 +0.233 −0.318 | 531 +39 −36 | ok, 32 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.4; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 72 transits folded at one period: T0 2455690.01647 ± 0.00569, P 14.7872378 ± 0.0002 d, 507 ppm in the fold.

Kepler fit: 32 of 64 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-223 d folded, Kepler](figures/Kepler-223_d_kepler_fold.svg)

## Kepler-223 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.89) | — | — | — | — | — | — | — | not run |
| Kepler | 48 | folded (SNR 17.4) | — | 0.02009 +0.00078 −0.00078 | 88.23 +0.45 −0.37 | 0.581 +0.077 −0.117 | 18.83 +1.33 −1.22 | 6.722 +0.268 −0.217 | 404 +32 −31 | ok, 48 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.89; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 54 transits folded at one period: T0 2455697.85618 ± 0.00577, P 19.7237878 ± 0.00027 d, 373 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-223 e folded, Kepler](figures/Kepler-223_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-223 b, Kepler-223 c, Kepler-223 d, Kepler-223 e subtracted; 67,871 points over 246.344 d, white noise 39410 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.78329 d | 19450 | 1.86 | 5.706 | 3 | candidate (single event: one transit carries 53% of the SNR²) |
| 7.849352 d | 11160 | 1.36 | 5.657 | 13 | alias |
| 2.968263 d | 6133 | 1.71 | 5.466 | 32 | alias |
| 2.392756 d | 3051 | 5.38 | 5.446 | 42 | candidate |
| 1.545837 d | 4030 | 2.09 | 5.351 | 58 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-223 b, Kepler-223 c, Kepler-223 d, Kepler-223 e subtracted; 799,936 points over 1459.46 d, white noise 2389 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.16431 d | 537.2 | 2.85 | 7.319 | 10 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 11, 13.3σ; another planet's transit or a gap's edge?)) |
| 58.1278 d | 417.9 | 2.87 | 6.837 | 14 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 18, 13.4σ; another planet's transit or a gap's edge?)) |
| 57.14449 d | 433.7 | 2.27 | 6.358 | 14 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 18, 13.9σ; another planet's transit or a gap's edge?)) |
| 91.95237 d | 565.7 | 2.02 | 6.252 | 9 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 11, 12.9σ; another planet's transit or a gap's edge?)) |
| 78.09109 d | 405.7 | 2.96 | 6.159 | 12 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 13, 13.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

