# Kepler-222

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158625100 | 5 | 2 min | 78,854 | 2460313 to 2460559 |
| Kepler | kplr010002866 | 23 | 29 min, 59 s | 509,555 | 2454965 to 2456424 |

## Kepler-222 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 3.08) | — | — | — | — | — | — | — | not run |
| Kepler | 295 | folded (SNR 77.5) | — | 0.03489 +0.00059 −0.00055 | 86.82 +0.28 −0.25 | 0.697 +0.029 −0.035 | 12.57 +0.54 −0.44 | 1.831 +0.024 −0.022 | 1217 +41 −38 | ok, 82 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.08; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 322 transits folded at one period: T0 2455695.56146 ± 0.00146, P 3.9369980 ± 0.0000137 d, 1100 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-222 b folded, Kepler](figures/Kepler-222_b_kepler_fold.svg)

## Kepler-222 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 4.94) | — | — | — | — | — | — | — | not run |
| Kepler | 116 | 110 | 4.41 | 0.05339 +0.00132 −0.00148 | 87.73 +0.11 −0.10 | 0.909 +0.010 −0.012 | 22.92 +0.88 −0.79 | 1.791 +0.039 −0.042 | 2850 +143 −156 | ok, 110 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.94; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 33 windows (the model integrates over the longer exposure).

**All missions on one line:** 110 times over 3.9 yr; T0 2455692.122606 ± 0.000325, P 10.08880288 ± 8.0e-6 d; χ²ᵣ 1.325, scatter 5.257 min (median error 4.41 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1548 ± 1330 ms/yr (ΔBIC 2.914).

![O − C of Kepler-222 c](figures/Kepler-222_c_oc.svg)

**Velocities:** no velocities.

![Kepler-222 c folded, Kepler](figures/Kepler-222_c_kepler_fold.svg)

## Kepler-222 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 1.86) | — | — | — | — | — | — | — | not run |
| Kepler | 39 | 37 | 6.38 | 0.03924 +0.00076 −0.00075 | 89.63 +0.22 −0.16 | 0.300 +0.114 −0.176 | 46.80 +1.68 −1.99 | 4.556 +0.068 −0.061 | 1540 +60 −59 | ok, 37 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.86; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 37 times over 3.9 yr; T0 2455758.044608 ± 0.001470, P 28.08198644 ± 1.1e-4 d; χ²ᵣ 4.473, scatter 22.08 min (median error 6.38 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -9415 ± 18800 ms/yr (ΔBIC 2.494).

![O − C of Kepler-222 d](figures/Kepler-222_d_oc.svg)

**Velocities:** no velocities.

![Kepler-222 d folded, Kepler](figures/Kepler-222_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-222 b, Kepler-222 c, Kepler-222 d subtracted; 78,392 points over 246.343 d, white noise 24680 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 4.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.05369 d | 15720 | 0.953 | 6.464 | 4 | residue (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 8, 3.1σ; another planet's transit or a gap's edge?)) |
| 37.44793 d | 15130 | 1.03 | 6.399 | 4 | residue (single event: one transit carries 77% of the SNR²) |
| 56.60004 d | 17540 | 1.78 | 6.236 | 2 | alias (single event: one transit carries 59% of the SNR²) |
| 18.72648 d | 10810 | 1.27 | 6.137 | 6 | residue (single event: one transit carries 73% of the SNR²) |
| 20.96026 d | 14620 | 1.03 | 6.051 | 4 | alias (single event: one transit carries 81% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-222 b, Kepler-222 c, Kepler-222 d subtracted; 508,152 points over 1459.45 d, white noise 349.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.7285 d | 360.8 | 5.86 | 10.37 | 14 | threshold (inconsistent depths: χ²/dof 13.8) |
| 98.39647 d | 429.9 | 6.34 | 10.3 | 9 | alias (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 28.0; odd/even depths differ by 3.6σ; odd/even depths differ by 4.1σ (678 and 320 ppm): an eclipsing binary at 196.7929 d?; odd/even transits offset by -84.0 min (3.4σ): an eccentric eclipsing binary at 196.7929 d?) |
| 56.78376 d | 240.4 | 7.96 | 10.14 | 23 | threshold (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 17.3) |
| 77.61382 d | 393.1 | 5 | 9.623 | 13 | residue (single event: one transit carries 76% of the SNR²; inconsistent depths: χ²/dof 23.2; odd/even depths differ by 3.0σ; odd/even depths differ by 3.1σ (246 and 500 ppm): an eclipsing binary at 155.2276 d?) |
| 79.50158 d | 322.8 | 5.9 | 9.609 | 16 | residue (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 19.8; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (204 and 417 ppm): an eclipsing binary at 159.0032 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

