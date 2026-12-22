# Kepler-1802

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008261920 | 26 | 29 min, 59 s | 678,741 | 2455003 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no light curve. ZTF g: no period in 24 seasons, rms beyond its errors 19.4 mmag (an upper bound). ZTF r: no period in 24 seasons, rms beyond its errors 24.31 mmag (an upper bound).

## Kepler-1802 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 161 | folded (SNR 9.15) | — | 0.01939 +0.00122 −0.00122 | 88.14 +0.22 −0.21 | 0.730 +0.052 −0.062 | 22.44 +1.18 −1.08 | 1.880 +0.113 −0.134 | 376 +49 −46 | ok, 160 windows |

Kepler: too shallow to time transit by transit; all 172 transits folded at one period: T0 2455712.79074 ± 0.00174, P 7.7251073 ± 0.0000327 d, 332 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 3.655 +0.559 −0.529 g/cm³, every a/R★ from it): Rp/R★ 0.01711 +0.00293 −0.00226, i 88.80 +0.80 −0.68°, b 0.475 +0.262 −0.316, a/R★ 22.59 +1.10 −1.15.

**Velocities:** no velocities.

![Kepler-1802 b folded, Kepler](figures/Kepler-1802_b_kepler_fold.svg)

## Kepler-1802 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 35 | folded (SNR 12.4) | — | 0.02504 +0.00110 −0.00123 | 89.56 +0.18 −0.12 | 0.456 +0.098 −0.170 | 59.77 +3.03 −3.08 | 3.884 +0.166 −0.146 | 627 +56 −60 | ok, 35 windows |

Kepler: too shallow to time transit by transit; all 40 transits folded at one period: T0 2455698.37293 ± 0.00338, P 33.1365515 ± 0.000273 d, 586 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 3.655 +0.559 −0.529 g/cm³, every a/R★ from it): Rp/R★ 0.02510 +0.00119 −0.00115, i 89.55 +0.17 −0.12°, b 0.467 +0.100 −0.160, a/R★ 59.64 +2.90 −3.02.

**Velocities:** no velocities.

![Kepler-1802 c folded, Kepler](figures/Kepler-1802_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1802 b, Kepler-1802 c subtracted; 676,989 points over 1421.2 d, white noise 745.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.34. Listed: 6.693342 d (562.6 ppm, SNR 17.91, 179 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.693342 d | 562.6 | 1.83 | 17.91 | 179 | threshold |
| 13.38669 d | 616.6 | 1.73 | 13.39 | 88 | alias (secondary eclipse at phase 0.499, 84% of the transit's depth (SNR 11.5): a companion that bright is a star (eclipsing binary)) |
| 3.346678 d | 282.5 | 1.57 | 11.77 | 352 | alias (inconsistent depths: χ²/dof 1.7; odd/even depths differ by 13.4σ; odd/even depths differ by 12.4σ (9 and 605 ppm): an eclipsing binary at 6.6934 d?) |
| 20.08015 d | 598.7 | 1.82 | 11.18 | 62 | alias (secondary eclipse at phase 0.333, 91% of the transit's depth (SNR 9.9): a companion that bright is a star (eclipsing binary)) |
| 2.231099 d | 203.1 | 1.63 | 10.54 | 531 | alias (inconsistent depths: χ²/dof 1.5) |

![Periodogram, Kepler](figures/residual_kepler.svg)

