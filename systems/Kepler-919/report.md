# Kepler-919

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 28361491 | 3 | 2 min | 54,493 | 2460368 to 2460584 |
| Kepler | kplr010990917 | 14 | 29 min | 51,733 | 2454965 to 2456424 |

## Kepler-919 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.48) | — | — | — | — | — | — | — | not run |
| Kepler | 97 | folded (SNR 19.4) | — | 0.01561 +0.00044 −0.00044 | 89.50 +0.35 −0.49 | 0.158 +0.147 −0.109 | 17.84 +0.56 −0.66 | 4.704 +0.153 −0.105 | 244 +14 −14 | ok, 96 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.48; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 108 transits folded at one period: T0 2455698.48123 ± 0.00406, P 11.0460436 ± 0.000106 d, 233 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-919 b folded, Kepler](figures/Kepler-919_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-919 b subtracted; 54,266 points over 216.641 d, white noise 21260 ppm; periods 0.5 to 49.67 d; the periodogram's noise floor is SNR 4.39. Listed: 44.00687 d (21010 ppm, SNR 9.77, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 44.00687 d | 21010 | 2.35 | 9.77 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 6.867072 d | 7387 | 1.13 | 5.956 | 11 | candidate (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 25, 5.2σ; another planet's transit or a gap's edge?)) |
| 10.35248 d | 10140 | 0.975 | 5.711 | 6 | unstable (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 7.9) |
| 1.5917 d | 2764 | 1.58 | 5.558 | 49 | candidate |
| 3.852005 d | 3952 | 1.79 | 5.348 | 22 | candidate (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 0, 5.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-919 b subtracted; 51,534 points over 1459.45 d, white noise 316.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.82388 d | 439.3 | 1.13 | 6.132 | 1 |  (1 transit with data) |
| 40.88329 d | 166.6 | 2.85 | 5.178 | 22 | candidate |
| 2.77872 d | 61.08 | 1.16 | 5.078 | 151 | alias |
| 51.49106 d | 238.2 | 1.41 | 4.935 | 17 | alias |
| 2.878829 d | 86.91 | 0.523 | 4.736 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)
