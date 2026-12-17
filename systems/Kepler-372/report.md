# Kepler-372

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 350810559 | 3 | 2 min | 46,629 | 2460480 to 2460559 |
| Kepler | kplr011401767 | 17 | 29 min, 59 s | 162,443 | 2454965 to 2456391 |

## Kepler-372 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 4.05) | — | — | — | — | — | — | — | not run |
| Kepler | 177 | folded (SNR 11.6) | — | 0.01047 +0.00045 −0.00042 | 89.20 +0.54 −0.73 | 0.175 +0.155 −0.118 | 12.27 +0.53 −0.47 | 4.196 +0.203 −0.193 | 110 +10 −9 | ok, 176 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.05; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 192 transits folded at one period: T0 2455680.03640 ± 0.00359, P 6.8497363 ± 0.0000601 d, 101 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-372 b folded, Kepler](figures/Kepler-372_b_kepler_fold.svg)

## Kepler-372 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.94) | — | — | — | — | — | — | — | not run |
| Kepler | 63 | folded (SNR 17.5) | — | 0.01458 +0.00045 −0.00048 | 89.64 +0.24 −0.35 | 0.154 +0.151 −0.105 | 25.06 +0.82 −0.85 | 6.071 +0.215 −0.222 | 213 +13 −14 | ok, 63 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.94; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 67 transits folded at one period: T0 2455671.47566 ± 0.0051, P 20.0543339 ± 0.000249 d, 210 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-372 c folded, Kepler](figures/Kepler-372_c_kepler_fold.svg)

## Kepler-372 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | 1 | 58.5 | — | — | — | — | — | — | not constrained (the likelihood is flat), 1 window |
| Kepler | 40 | folded (SNR 10.3) | — | 0.01298 +0.00058 −0.00069 | 89.22 +0.27 −0.20 | 0.468 +0.096 −0.154 | 34.31 +1.73 −1.74 | 6.007 +0.282 −0.222 | 169 +15 −17 | ok, 40 windows |

Kepler: too shallow to time transit by transit; all 45 transits folded at one period: T0 2455674.13993 ± 0.00621, P 30.0901193 ± 0.000454 d, 151 ppm in the fold.

TESS fit: The sampler stopped before it converged (likelihood is flat over the whole prior): the uncertainties are approximate.

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-372 d folded, TESS](figures/Kepler-372_d_tess_fold.svg)

![Kepler-372 d folded, Kepler](figures/Kepler-372_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-372 b, Kepler-372 c, Kepler-372 d subtracted; 46,320 points over 79.3183 d, white noise 19700 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 28.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.25157 d | 469200 | 1.13 | 97.25 | 1 | threshold (1 transit with data; odd/even depths differ by 22.2σ (13914 and 470635 ppm): an eclipsing binary at 72.5031 d?) |
| 39.20559 d | 464600 | 1.15 | 96.98 | 1 | alias (1 transit with data; odd/even depths differ by 47.0σ (7393 and 464958 ppm): an eclipsing binary at 78.4112 d?) |
| 18.14043 d | 301300 | 1.18 | 78.56 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, -45.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 56.5σ; odd/even depths differ by 56.5σ (460433 and 6468 ppm): an eclipsing binary at 36.2809 d?) |
| 13.06693 d | 297100 | 1.14 | 78.14 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, -45.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.5σ (22092 and 297488 ppm): an eclipsing binary at 26.1339 d?) |
| 26.13654 d | 300100 | 1.11 | 78.14 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, -45.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 57.8σ; odd/even depths differ by 58.0σ (473989 and 13548 ppm): an eclipsing binary at 52.2731 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-372 b, Kepler-372 c, Kepler-372 d subtracted; 161,922 points over 1426.42 d, white noise 297.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.630875 d | 41.4 | 1.24 | 5.508 | 412 | candidate |
| 4.39239 d | 83.26 | 0.718 | 5.104 | 17 | alias |
| 2.005479 d | 46.71 | 0.967 | 4.911 | 37 | alias |
| 2.224339 d | 41.14 | 1.27 | 4.736 | 331 | alias |
| 0.8154438 d | 36.82 | 0.564 | 4.662 | 91 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

