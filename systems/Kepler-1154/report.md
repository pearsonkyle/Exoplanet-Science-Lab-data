# Kepler-1154

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 169561256 | 1 | 2 min | 17,974 | 2460340 to 2460367 |
| Kepler | kplr004770617 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1154 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.82) | — | — | — | — | — | — | — | not run |
| Kepler | 260 | folded (SNR 23.1) | — | 0.01474 +0.00064 −0.00061 | 86.90 +2.11 −2.68 | 0.487 +0.234 −0.315 | 8.96 +1.13 −1.78 | 3.921 +0.154 −0.097 | 217 +19 −18 | ok, 259 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.82; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 280 transits folded at one period: T0 2455696.49426 ± 0.00354, P 5.1855914 ± 0.0000435 d, 204 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1154 b folded, Kepler](figures/Kepler-1154_b_kepler_fold.svg)

## Kepler-1154 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.57) | — | — | — | — | — | — | — | not run |
| Kepler | 155 | folded (SNR 16.1) | — | 0.01542 +0.00134 −0.00103 | 87.40 +1.70 −1.84 | 0.716 +0.149 −0.384 | 15.74 +5.23 −4.50 | 2.984 +0.179 −0.119 | 238 +43 −31 | ok, 152 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.57; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 171 transits folded at one period: T0 2455697.45163 ± 0.00259, P 8.4581091 ± 0.000052 d, 216 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1154 c folded, Kepler](figures/Kepler-1154_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1154 b, Kepler-1154 c subtracted; 17,876 points over 27.6585 d, white noise 27750 ppm; periods 0.5 to 13.829 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.058051 d | 5029 | 3.62 | 5.503 | 11 | alias |
| 4.251749 d | 7355 | 3.9 | 5.501 | 6 | alias |
| 1.473903 d | 7114 | 1.08 | 5.367 | 18 | candidate |
| 0.8173544 d | 6235 | 0.761 | 5.202 | 31 | candidate |
| 3.517199 d | 11280 | 0.844 | 4.949 | 8 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1154 b, Kepler-1154 c subtracted; 64,582 points over 1459.45 d, white noise 360.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Listed: 31.44529 d (501.1 ppm, SNR 12.29, 13 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.44529 d | 501.1 | 1.13 | 12.29 | 13 | threshold |
| 15.72291 d | 223.3 | 1.39 | 8.72 | 73 | alias (inconsistent depths: χ²/dof 2.1; odd/even depths differ by 6.8σ; odd/even depths differ by 7.7σ (421 and 35 ppm): an eclipsing binary at 31.4458 d?) |
| 62.89146 d | 450.7 | 1.19 | 8.52 | 16 | alias (one transit deviates (epoch 1, -4.0σ; another planet's transit or a gap's edge?)) |
| 10.48183 d | 192.8 | 1.23 | 8.338 | 59 | alias (inconsistent depths: χ²/dof 2.3) |
| 0.9286305 d | 61.87 | 0.597 | 6.317 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

