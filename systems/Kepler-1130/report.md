# Kepler-1130

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164882482 | 11 | 30 min, 2 min, 10 min | 140,450 | 2458683 to 2460559 |
| Kepler | kplr009006186 | 28 | 29 min, 59 s | 680,827 | 2454954 to 2456424 |

## Kepler-1130 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 48 | not recovered (fold SNR 2.96) | — | — | — | — | — | — | — | not run |
| Kepler | 230 | folded (SNR 21.1) | — | 0.00856 +0.00034 −0.00035 | 87.79 +0.23 −0.17 | 0.601 +0.038 −0.056 | 15.56 +0.32 −0.32 | 2.168 +0.098 −0.062 | 73 +6 −6 | ok, 119 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.96; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 250 transits folded at one period: T0 2455686.94750 ± 0.00181, P 5.4529758 ± 0.0000233 d, 78 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1130 b folded, Kepler](figures/Kepler-1130_b_kepler_fold.svg)

## Kepler-1130 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 82 | not recovered (fold SNR 3.73) | — | — | — | — | — | — | — | not run |
| Kepler | 383 | folded (SNR 19.2) | — | 0.00638 +0.00049 −0.00047 | 88.42 +1.10 −1.10 | 0.302 +0.214 −0.209 | 11.04 +0.23 −0.20 | 2.173 +0.094 −0.213 | 41 +6 −6 | ok, 89 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.73; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 415 transits folded at one period: T0 2455687.74306 ± 0.00174, P 3.2666210 ± 0.0000134 d, 52.7 ppm in the fold.

Kepler fit: 89 of 178 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

![Kepler-1130 c folded, Kepler](figures/Kepler-1130_c_kepler_fold.svg)

## Kepler-1130 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 61 | not recovered (fold SNR 3.13) | — | — | — | — | — | — | — | not run |
| Kepler | 295 | folded (SNR 11.5) | — | 0.00684 +0.00046 −0.00052 | 88.35 +0.98 −0.65 | 0.379 +0.151 −0.224 | 13.22 +0.27 −0.25 | 2.296 +0.154 −0.183 | 47 +6 −7 | ok, 85 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.13; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 317 transits folded at one period: T0 2455688.22755 ± 0.00199, P 4.2722572 ± 0.00002 d, 36.6 ppm in the fold.

Kepler fit: 85 of 169 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

![Kepler-1130 d folded, Kepler](figures/Kepler-1130_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1130 b, Kepler-1130 c, Kepler-1130 d subtracted; 139,872 points over 1875.84 d, white noise 3019 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 78.77601 d | 4803 | 2.56 | 10.23 | 2 | alias (single event: one transit carries 51% of the SNR²; odd/even depths differ by 6.7σ (4322 and 16958 ppm): an eclipsing binary at 157.5520 d?; odd/even transits offset by -54.4 min (12.6σ): an eccentric eclipsing binary at 157.5520 d?) |
| 66.43358 d | 6571 | 1.98 | 10.05 | 2 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 24, 9.6σ; another planet's transit or a gap's edge?)) |
| 95.53389 d | 4288 | 1.2 | 7.908 | 2 | candidate (single event: one transit carries 78% of the SNR²; odd/even depths differ by 3.5σ (7018 and 2907 ppm): an eclipsing binary at 191.0678 d?) |
| 89.93101 d | 4217 | 1.42 | 7.647 | 2 | alias (single event: one transit carries 82% of the SNR²) |
| 98.05173 d | 3259 | 1.29 | 7.251 | 2 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 16, 3.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1130 b, Kepler-1130 c, Kepler-1130 d subtracted; 677,880 points over 1470.43 d, white noise 79.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.14513 d | 78.55 | 6.99 | 11.1 | 17 | threshold (inconsistent depths: χ²/dof 18.4) |
| 30.11863 d | 45.72 | 7.19 | 10.48 | 44 | threshold (inconsistent depths: χ²/dof 8.7; odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (62 and 32 ppm): an eclipsing binary at 60.2373 d?) |
| 17.80307 d | 30.37 | 9.28 | 10.47 | 73 | threshold (inconsistent depths: χ²/dof 6.2) |
| 42.45268 d | 49.43 | 8.86 | 10.43 | 29 | threshold (inconsistent depths: χ²/dof 15.9; secondary eclipse at phase 0.225, 69% of the transit's depth (SNR 7.3): a companion that bright is a star (eclipsing binary)) |
| 65.31377 d | 84.64 | 5.03 | 10.37 | 21 | threshold (inconsistent depths: χ²/dof 11.4; odd/even depths differ by 3.3σ) |

![Periodogram, Kepler](figures/residual_kepler.svg)

