# Kepler-978

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158317637 | 11 | 30 min, 10 min, 2 min | 100,965 | 2458683 to 2460559 |
| Kepler | kplr007430034 | 18 | 29 min | 65,261 | 2454954 to 2456424 |

## Kepler-978 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.73) | — | — | — | — | — | — | — | not run |
| Kepler | 29 | 29 | 10.3 | 0.02123 +0.00066 −0.00046 | 89.56 +0.28 −0.30 | 0.430 +0.197 −0.255 | 55.33 +4.74 −7.41 | 6.358 +0.097 −0.085 | 451 +28 −19 | ok, 29 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.73; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 29 times over 3.9 yr; T0 2455664.808794 ± 0.002840, P 49.62214719 ± 3.0e-4 d; χ²ᵣ 5.534, scatter 23.13 min (median error 10.3 min). Flags: excess scatter, period change candidate.

No period stands out in the O − C.

Period change (a candidate, not a detection; a companion's pull along the line of sight gives the same curve): -206700 ± 47300 ms/yr (ΔBIC -102.4).

![O − C of Kepler-978 b](figures/Kepler-978_b_oc.svg)

**Velocities:** no velocities.

![Kepler-978 b folded, Kepler](figures/Kepler-978_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-978 b subtracted; 100,410 points over 1875.84 d, white noise 4120 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 64.3886 d | 4751 | 1.95 | 8.445 | 4 | candidate (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 5, 3.4σ; another planet's transit or a gap's edge?)) |
| 59.23735 d | 4577 | 2.52 | 8.428 | 3 | alias (single event: one transit carries 54% of the SNR²; odd/even depths differ by 3.6σ (8502 and 3735 ppm): an eclipsing binary at 118.4747 d?; odd/even transits offset by -16.7 min (3.6σ): an eccentric eclipsing binary at 118.4747 d?) |
| 90.29139 d | 7536 | 1.8 | 7.952 | 2 | candidate (single event: one transit carries 80% of the SNR²) |
| 73.20124 d | 5810 | 1.95 | 7.713 | 2 | alias (single event: one transit carries 77% of the SNR²) |
| 98.72918 d | 4779 | 1.95 | 7.637 | 3 | alias (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 11, -3.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-978 b subtracted; 65,040 points over 1470.42 d, white noise 126.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.05922 d | 47.35 | 4.68 | 6.553 | 48 | candidate |
| 35.55953 d | 72.09 | 2.6 | 6.315 | 38 | candidate (one transit deviates (epoch 17, 4.4σ; another planet's transit or a gap's edge?)) |
| 10.37175 d | 57.02 | 1.15 | 6.184 | 47 | candidate |
| 19.49151 d | 39.2 | 4.1 | 6.149 | 72 | candidate |
| 11.91607 d | 66.66 | 0.774 | 5.828 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

