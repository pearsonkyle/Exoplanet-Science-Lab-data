# OGLE2-TR-L9

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 466840711 | 7 | 2 min | 120,317 | 2458570 to 2461100 |

## OGLE2-TR-L9 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 69 | folded (SNR 16.2) | — | 0.15653 +0.09516 −0.01111 | 81.00 +1.11 −2.40 | 0.838 +0.175 −0.054 | 5.37 +0.36 −0.28 | 2.837 +0.122 −0.115 | 24502 +38847 −3354 | ok, 69 windows |

TESS: too shallow to time transit by transit; all 80 transits folded at one period: T0 2459834.20914 ± 0.00168, P 2.4855353 ± 0.00000573 d, 20000 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (8 velocities: UVES+FLAMES · Snellen 2009, 8; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 783.2 m/s, mass < 7.073 M Jup (95%), e held. The catalogue: K 510 m/s, 4.5 M Jup.

![OGLE2-TR-L9 b folded, TESS](figures/OGLE2-TR-L9_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** OGLE2-TR-L9 b subtracted; 119,890 points over 2529.54 d, white noise 55860 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 73.25837 d | 35350 | 6.37 | 7.629 | 2 | alias (single event: one transit carries 63% of the SNR²) |
| 62.26961 d | 35350 | 6.37 | 7.629 | 2 | alias (single event: one transit carries 63% of the SNR²) |
| 92.25128 d | 35330 | 6.37 | 7.625 | 2 | untested (single event: one transit carries 63% of the SNR²) |
| 99.63138 d | 35330 | 6.37 | 7.625 | 2 | candidate (single event: one transit carries 63% of the SNR²) |
| 78.17726 d | 37870 | 6.37 | 7.531 | 2 | alias (single event: one transit carries 66% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

