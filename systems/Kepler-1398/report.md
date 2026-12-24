# Kepler-1398

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27239111 | 11 | 30 min, 10 min, 3 min, 2 min | 95,161 | 2458683 to 2460559 |
| Kepler | kplr011090556 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1398 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 100 | not recovered (fold SNR 3.79) | — | — | — | — | — | — | — | not run |
| Kepler | 485 | folded (SNR 14.8) | — | 0.00685 +0.00024 −0.00023 | 88.59 +0.96 −1.27 | 0.156 +0.140 −0.105 | 6.39 +0.22 −0.24 | 3.304 +0.115 −0.111 | 47 +3 −3 | ok, 478 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.79; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 517 transits folded at one period: T0 2455695.34537 ± 0.00289, P 2.7881862 ± 0.0000191 d, 45.2 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.670 +0.076 −0.074 g/cm³, every a/R★ from it): Rp/R★ 0.00718 +0.00031 −0.00032, i 88.36 +1.17 −1.34°, b 0.185 +0.150 −0.131, a/R★ 6.51 +0.24 −0.25.

**Transits and velocities in one fit** (24 velocities: Gaia RVS, 24): the sets are too coarse for this planet: K < 5632 m/s, mass < 44.05 M Jup (95%), e held.

![Kepler-1398 b folded, Kepler](figures/Kepler-1398_b_kepler_fold.svg)

## Kepler-1398 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 68 | not recovered (fold SNR 4.36) | — | — | — | — | — | — | — | not run |
| Kepler | 330 | folded (SNR 12.9) | — | 0.00699 +0.00033 −0.00030 | 87.69 +1.32 −1.14 | 0.347 +0.157 −0.197 | 8.65 +0.37 −0.37 | 3.439 +0.155 −0.191 | 49 +5 −4 | ok, 324 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.36; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 350 transits folded at one period: T0 2455694.56298 ± 0.00299, P 4.1382896 ± 0.0000294 d, 47.2 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.670 +0.076 −0.074 g/cm³, every a/R★ from it): Rp/R★ 0.00715 +0.00044 −0.00045, i 87.38 +1.41 −1.26°, b 0.386 +0.182 −0.204, a/R★ 8.47 +0.31 −0.32.

**Transits and velocities in one fit** (27 velocities: Gaia RVS, 27): the sets are too coarse for this planet: K < 4089 m/s, mass < 35.59 M Jup (95%), e held.

![Kepler-1398 c folded, Kepler](figures/Kepler-1398_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1398 b, Kepler-1398 c subtracted; 94,647 points over 1875.84 d, white noise 5994 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.64. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.1013 d | 53110 | 0.358 | 13.57 | 1 |  (1 transit with data) |
| 82.55914 d | 14350 | 1.65 | 10.09 | 2 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 13, 9.8σ; another planet's transit or a gap's edge?)) |
| 70.86157 d | 9008 | 1.4 | 8.587 | 4 | candidate (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 16, 9.8σ; another planet's transit or a gap's edge?)) |
| 47.55166 d | 9279 | 1.48 | 8.557 | 4 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 23, 11.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.6σ; odd/even depths differ by 6.6σ (20205 and 4538 ppm): an eclipsing binary at 95.1033 d?) |
| 61.92282 d | 10820 | 1.15 | 8.545 | 2 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1398 b, Kepler-1398 c subtracted; 64,578 points over 1459.45 d, white noise 154.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.061624 d | 53.23 | 1.12 | 5.991 | 45 | candidate |
| 2.849842 d | 51.29 | 0.401 | 5.71 | 0 |  (0 transits with data) |
| 2.485072 d | 24.28 | 1.52 | 5.707 | 524 | alias |
| 4.734037 d | 28.92 | 1.88 | 5.478 | 282 | alias |
| 1.057455 d | 34.78 | 0.259 | 5.207 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)
