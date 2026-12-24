# Kepler-1723

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271040560 | 3 | 2 min | 51,628 | 2460313 to 2460533 |
| Kepler | kplr009957627 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1723 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.71) | — | — | — | — | — | — | — | not run |
| Kepler | 35 | 31 | 14.6 | 0.02317 +0.00047 −0.00052 | 89.24 +0.11 −0.12 | 0.640 +0.056 −0.066 | 48.23 +2.81 −2.86 | 5.025 +0.105 −0.093 | 537 +22 −24 | ok, 31 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.71; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 31 times over 3.9 yr; T0 2455644.515233 ± 0.003490, P 39.75247269 ± 3.2e-4 d; χ²ᵣ 3.509, scatter 28.14 min (median error 14.6 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 505.79 d, half-amplitude 31.1 ± 3.9 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 0.000557.

![O − C of Kepler-1723 b](figures/Kepler-1723_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1723 b folded, Kepler](figures/Kepler-1723_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1723 b subtracted; 51,325 points over 220.277 d, white noise 12490 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 4.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.37198 d | 11050 | 1.19 | 6.773 | 2 | candidate (single event: one transit carries 74% of the SNR²) |
| 37.64638 d | 11040 | 1.19 | 6.764 | 2 | unstable (single event: one transit carries 73% of the SNR²) |
| 40.36441 d | 10080 | 1.52 | 6.732 | 2 | residue (single event: one transit carries 75% of the SNR²) |
| 30.95881 d | 4274 | 5.36 | 6.465 | 3 | alias (single event: one transit carries 51% of the SNR²) |
| 36.09569 d | 8205 | 1.52 | 6.458 | 3 | alias (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 1, -3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.4σ (2054 and 11386 ppm): an eclipsing binary at 72.1914 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1723 b subtracted; 64,553 points over 1459.45 d, white noise 205.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.83753 d | 91.7 | 1.64 | 5.889 | 65 | candidate |
| 29.06193 d | 112.5 | 1.33 | 5.365 | 30 | candidate |
| 8.311943 d | 48.64 | 2.04 | 5.331 | 157 | candidate |
| 10.14296 d | 55.3 | 1.85 | 5.231 | 127 | candidate |
| 0.6536609 d | 37.69 | 0.264 | 5.181 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)
