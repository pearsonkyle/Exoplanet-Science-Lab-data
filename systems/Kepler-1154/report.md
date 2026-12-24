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

**Kepler:** Kepler-1154 b, Kepler-1154 c subtracted; 64,581 points over 1459.45 d, white noise 358 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Listed: 31.44542 d (486 ppm, SNR 12.01, 13 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.44542 d | 486 | 1.13 | 12.01 | 13 | threshold |
| 62.89065 d | 549.8 | 1.27 | 9.814 | 11 | alias |
| 15.72291 d | 221.8 | 1.39 | 8.747 | 72 | alias (inconsistent depths: χ²/dof 1.9; odd/even depths differ by 6.5σ; odd/even depths differ by 7.6σ (414 and 35 ppm): an eclipsing binary at 31.4458 d?) |
| 10.48192 d | 214.5 | 0.95 | 8.355 | 0 | alias (0 transits with data) |
| 7.861174 d | 148.9 | 1.01 | 6.868 | 14 | alias (odd/even depths differ by 4.3σ (62 and 247 ppm): an eclipsing binary at 15.7223 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)
