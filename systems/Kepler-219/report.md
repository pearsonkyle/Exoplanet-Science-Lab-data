# Kepler-219

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158838045 | 12 | 30 min, 10 min, 2 min, 3 min | 95,200 | 2458683 to 2460559 |
| Kepler | kplr009884104 | 22 | 29 min, 59 s | 488,552 | 2454965 to 2456424 |

## Kepler-219 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 69 | not recovered (fold SNR 3.56) | — | — | — | — | — | — | — | not run |
| Kepler | 251 | folded (SNR 68.4) | — | 0.01706 +0.00034 −0.00033 | 88.89 +0.69 −0.80 | 0.200 +0.132 −0.124 | 10.26 +0.28 −0.33 | 3.384 +0.071 −0.058 | 291 +12 −11 | ok, 124 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.56; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 266 transits folded at one period: T0 2455695.26700 ± 0.00291, P 4.5854720 ± 0.0000317 d, 330 ppm in the fold.

Kepler fit: 124 of 247 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-219 b folded, Kepler](figures/Kepler-219_b_kepler_fold.svg)

## Kepler-219 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.54) | — | — | — | — | — | — | — | not run |
| Kepler | 49 | 46 | 9.93 | 0.02169 +0.00028 −0.00028 | 89.61 +0.26 −0.26 | 0.203 +0.126 −0.133 | 30.01 +0.58 −1.00 | 5.781 +0.052 −0.044 | 470 +12 −12 | ok, 46 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.54; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 12 windows (the model integrates over the longer exposure).

**All missions on one line:** 46 times over 3.9 yr; T0 2455707.157475 ± 0.001250, P 22.71448083 ± 6.9e-5 d; χ²ᵣ 1.767, scatter 15.96 min (median error 9.93 min). No flag.

No period stands out in the O − C.

Period change (not significant): -22330 ± 11500 ms/yr (ΔBIC -2.834).

![O − C of Kepler-219 c](figures/Kepler-219_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-219 c folded, Kepler](figures/Kepler-219_c_kepler_fold.svg)

## Kepler-219 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 4.25) | — | — | — | — | — | — | — | not run |
| Kepler | 25 | folded (SNR 26) | — | 0.01837 +0.00037 −0.00039 | 89.19 +0.06 −0.07 | 0.701 +0.029 −0.031 | 49.42 +1.88 −1.86 | 5.464 +0.063 −0.061 | 338 +14 −14 | ok, 25 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.25; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 29 transits folded at one period: T0 2455693.53170 ± 0.00483, P 47.9037152 ± 0.00055 d, 297 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-219 d folded, Kepler](figures/Kepler-219_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-219 b, Kepler-219 c, Kepler-219 d subtracted; 94,523 points over 1875.84 d, white noise 5921 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.68. Listed: 89.35867 d (71420 ppm, SNR 40.96, 2 transits); 99.496 d (19280 ppm, SNR 24.44, 2 transits); 75.75153 d (15500 ppm, SNR 22.2, 3 transits); 56.75072 d (14040 ppm, SNR 20.48, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.35867 d | 71420 | 0.998 | 40.96 | 2 | threshold (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 12, 6.4σ; another planet's transit or a gap's edge?)) |
| 70.97286 d | 68950 | 0.443 | 33.88 | 2 | residue (one transit deviates (epoch 9, -4.7σ; another planet's transit or a gap's edge?)) |
| 59.57241 d | 40150 | 0.906 | 30.53 | 4 | alias (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 215.7; odd/even depths differ by 24.8σ; odd/even depths differ by 28.3σ (76350 and 2785 ppm): an eclipsing binary at 119.1448 d?) |
| 44.67901 d | 31920 | 1.1 | 27.77 | 4 | residue (single event: one transit carries 56% of the SNR²; inconsistent depths: χ²/dof 214.3; odd/even depths differ by 25.0σ; odd/even depths differ by 26.8σ (64032 and 2126 ppm): an eclipsing binary at 89.3580 d?) |
| 54.98999 d | 27870 | 0.998 | 26.06 | 4 | alias (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 292.4; odd/even depths differ by 5.2σ; odd/even depths differ by 7.6σ (41026 and 23814 ppm): an eclipsing binary at 109.9800 d?; odd/even transits offset by 25.9 min (25.1σ): an eccentric eclipsing binary at 109.9800 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-219 b, Kepler-219 c, Kepler-219 d subtracted; 487,062 points over 1459.46 d, white noise 157.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.60087 d | 148 | 4.12 | 7.718 | 13 | alias (inconsistent depths: χ²/dof 9.4) |
| 84.84088 d | 100.4 | 6.95 | 7.487 | 14 | candidate (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 15, 6.0σ; another planet's transit or a gap's edge?)) |
| 63.86881 d | 59 | 14.9 | 6.929 | 16 | residue (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 10.1; odd/even depths differ by 4.5σ; odd/even depths differ by 4.5σ (32 and 111 ppm): an eclipsing binary at 127.7376 d?) |
| 8.572044 d | 23.41 | 9.54 | 6.434 | 135 | alias (one transit deviates (epoch 150, 8.0σ; another planet's transit or a gap's edge?)) |
| 3.191929 d | 14.05 | 9.63 | 6.353 | 363 | alias (inconsistent depths: χ²/dof 1.7) |

![Periodogram, Kepler](figures/residual_kepler.svg)

