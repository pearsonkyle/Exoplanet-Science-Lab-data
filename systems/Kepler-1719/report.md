# Kepler-1719

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120314731 | 9 | 30 min, 10 min, 2 min | 67,763 | 2458683 to 2460533 |
| Kepler | kplr003831053 | 16 | 29 min, 59 s | 86,458 | 2454965 to 2456424 |

## Kepler-1719 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 35 | not recovered (fold SNR 4.34) | — | — | — | — | — | — | — | not run |
| Kepler | 199 | folded (SNR 70.6) | — | 0.01600 +0.00031 −0.00025 | 88.20 +1.14 −1.07 | 0.252 +0.132 −0.158 | 8.04 +0.22 −0.36 | 5.769 +0.055 −0.049 | 256 +10 −8 | ok, 207 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.34; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 222 transits folded at one period: T0 2455691.30231 ± 0.00483, P 6.1495505 ± 0.0000706 d, 280 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1719 b folded, Kepler](figures/Kepler-1719_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1719 b subtracted; 67,368 points over 1849.77 d, white noise 3618 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.87285 d | 245400 | 0.479 | 83.68 | 1 | residue (1 transit with data) |
| 60.45181 d | 233300 | 0.479 | 82.7 | 1 | residue (1 transit with data) |
| 91.05462 d | 238800 | 0.479 | 82.62 | 1 | residue (1 transit with data) |
| 66.22174 d | 167800 | 0.479 | 71.35 | 1 | residue (1 transit with data) |
| 85.3766 d | 119400 | 0.479 | 59.78 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 12, 43.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1719 b subtracted; 86,166 points over 1459.45 d, white noise 157.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.7829 d | 89.57 | 3.73 | 5.287 | 15 | candidate |
| 23.92722 d | 59.13 | 2.46 | 5.201 | 51 | candidate |
| 42.2494 d | 52.78 | 4.3 | 4.739 | 30 | alias |
| 0.8555669 d | 15.93 | 0.85 | 4.443 | 21 | alias |
| 4.088353 d | 23.32 | 1.82 | 4.268 | 297 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

