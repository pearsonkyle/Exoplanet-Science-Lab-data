# Kepler-375

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 299032517 | 3 | 2 min | 45,963 | 2460480 to 2460559 |
| Kepler | kplr010723367 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-375 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.16) | — | — | — | — | — | — | — | not run |
| Kepler | 109 | folded (SNR 10.5) | — | 0.01609 +0.00086 −0.00085 | 88.65 +0.34 −0.26 | 0.559 +0.083 −0.123 | 23.90 +1.34 −1.23 | 3.299 +0.170 −0.189 | 259 +28 −27 | ok, 105 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.16; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 120 transits folded at one period: T0 2455690.53348 ± 0.00309, P 12.1257806 ± 0.000089 d, 234 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-375 b folded, Kepler](figures/Kepler-375_b_kepler_fold.svg)

## Kepler-375 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.6) | — | — | — | — | — | — | — | not run |
| Kepler | 68 | folded (SNR 17.9) | — | 0.02394 +0.00126 −0.00141 | 88.74 +0.20 −0.16 | 0.735 +0.061 −0.104 | 33.11 +1.74 −1.62 | 3.227 +0.457 −0.222 | 573 +62 −65 | ok, 67 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.6; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 73 transits folded at one period: T0 2455688.03811 ± 0.00239, P 19.9866626 ± 0.000113 d, 545 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-375 c folded, Kepler](figures/Kepler-375_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-375 b, Kepler-375 c subtracted; 45,684 points over 79.3181 d, white noise 36140 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.77. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.31419 d | 41520 | 4.76 | 12.46 | 2 | alias (single event: one transit carries 98% of the SNR²) |
| 33.33568 d | 41930 | 4.74 | 12.41 | 1 |  (1 transit with data) |
| 39.61577 d | 47320 | 3.46 | 11.96 | 1 |  (1 transit with data; odd/even depths differ by 6.5σ (456 and 47629 ppm): an eclipsing binary at 79.2315 d?) |
| 20.33487 d | 29070 | 2.54 | 10.35 | 4 | residue (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 1, 5.4σ; another planet's transit or a gap's edge?)) |
| 13.64473 d | 23180 | 4.45 | 10.31 | 3 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 4, -5.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.1σ; odd/even depths differ by 7.1σ (42099 and 9917 ppm): an eclipsing binary at 27.2895 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-375 b, Kepler-375 c subtracted; 64,587 points over 1459.45 d, white noise 530.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.28257 d | 227.1 | 0.375 | 6.024 | 0 |  (0 transits with data) |
| 9.337484 d | 275.3 | 0.545 | 5.869 | 0 |  (0 transits with data) |
| 92.47183 d | 354.5 | 2.81 | 5.626 | 15 | candidate |
| 7.357393 d | 161.9 | 1.11 | 5.59 | 44 | candidate |
| 1.869177 d | 109.8 | 0.599 | 5.509 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

