# Kepler-28

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63122956 | 4 | 2 min | 72,694 | 2460313 to 2460559 |
| Kepler | kplr006949607 | 31 | 29 min, 59 s | 1,042,242 | 2454965 to 2456424 |

## Kepler-28 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 2.75) | — | — | — | — | — | — | — | not run |
| Kepler | 181 | folded (SNR 52.5) | — | 0.02619 +0.00055 −0.00048 | 89.50 +0.33 −0.42 | 0.157 +0.125 −0.104 | 17.97 +0.38 −0.46 | 2.538 +0.047 −0.049 | 686 +29 −25 | ok, 79 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.75; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 201 transits folded at one period: T0 2455696.92119 ± 0.00207, P 5.9122722 ± 0.000029 d, 749 ppm in the fold.

Kepler fit: 79 of 158 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-28 b folded, Kepler](figures/Kepler-28_b_kepler_fold.svg)

## Kepler-28 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 2.84) | — | — | — | — | — | — | — | not run |
| Kepler | 119 | folded (SNR 40.5) | — | 0.02491 +0.00071 −0.00057 | 89.57 +0.27 −0.37 | 0.181 +0.146 −0.113 | 23.72 +0.55 −0.63 | 2.907 +0.058 −0.075 | 620 +36 −28 | ok, 59 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.84; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 134 transits folded at one period: T0 2455691.60686 ± 0.00242, P 8.9858470 ± 0.0000516 d, 640 ppm in the fold.

Kepler fit: 59 of 118 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-28 c folded, Kepler](figures/Kepler-28_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-28 b, Kepler-28 c subtracted; 72,337 points over 246.344 d, white noise 21520 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.133706 d | 6527 | 0.643 | 5.606 | 21 | candidate |
| 3.367506 d | 4529 | 0.957 | 5.485 | 28 | candidate |
| 2.176429 d | 5952 | 0.311 | 5.37 | 48 | candidate |
| 5.22496 d | 6591 | 0.582 | 5.341 | 21 | candidate |
| 13.35974 d | 4903 | 2.77 | 5.319 | 8 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-28 b, Kepler-28 c subtracted; 1,039,390 points over 1459.46 d, white noise 1590 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.58. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.61768 d | 814.2 | 1.24 | 10.32 | 10 | candidate (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 0, 16.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.2σ (444 and 1129 ppm): an eclipsing binary at 197.2354 d?) |
| 17.97132 d | 135.8 | 6.5 | 10.25 | 59 | residue (inconsistent depths: χ²/dof 2.5) |
| 51.22778 d | 515 | 1.27 | 8.687 | 16 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 1, 18.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ; odd/even depths differ by 4.2σ (759 and 264 ppm): an eclipsing binary at 102.4556 d?) |
| 76.0187 d | 638.3 | 1.34 | 8.397 | 10 | candidate (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 17.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.2σ; odd/even depths differ by 6.5σ (156 and 1149 ppm): an eclipsing binary at 152.0374 d?) |
| 35.94376 d | 138.2 | 7.53 | 8.109 | 29 | residue (inconsistent depths: χ²/dof 2.4) |

![Periodogram, Kepler](figures/residual_kepler.svg)

