# Kepler-339

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26817284 | 4 | 2 min | 67,348 | 2460313 to 2460559 |
| Kepler | kplr010978763 | 27 | 29 min, 59 s | 680,367 | 2454965 to 2456424 |

## Kepler-339 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 2.79) | — | — | — | — | — | — | — | not run |
| Kepler | 255 | folded (SNR 28.1) | — | 0.01507 +0.00045 −0.00043 | 89.43 +0.40 −0.60 | 0.145 +0.148 −0.101 | 14.45 +0.47 −0.45 | 2.626 +0.096 −0.113 | 227 +14 −13 | ok, 126 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.79; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 271 transits folded at one period: T0 2455694.40342 ± 0.00222, P 4.9776198 ± 0.0000262 d, 232 ppm in the fold.

Kepler fit: 126 of 251 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-339 b folded, Kepler](figures/Kepler-339_b_kepler_fold.svg)

## Kepler-339 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 3.31) | — | — | — | — | — | — | — | not run |
| Kepler | 177 | folded (SNR 13.8) | — | 0.01151 +0.00057 −0.00061 | 89.41 +0.39 −0.55 | 0.186 +0.179 −0.124 | 18.17 +0.65 −0.58 | 2.896 +0.122 −0.158 | 132 +13 −14 | ok, 87 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.31; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 194 transits folded at one period: T0 2455692.32184 ± 0.00265, P 6.9880462 ± 0.0000439 d, 125 ppm in the fold.

Kepler fit: 87 of 173 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-339 c folded, Kepler](figures/Kepler-339_c_kepler_fold.svg)

## Kepler-339 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.49) | — | — | — | — | — | — | — | not run |
| Kepler | 119 | folded (SNR 13.6) | — | 0.01217 +0.00045 −0.00048 | 89.51 +0.34 −0.33 | 0.208 +0.135 −0.142 | 24.36 +0.64 −0.77 | 3.258 +0.085 −0.083 | 148 +11 −11 | ok, 118 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.49; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 129 transits folded at one period: T0 2455697.87506 ± 0.00296, P 10.5583431 ± 0.0000742 d, 143 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-339 d folded, Kepler](figures/Kepler-339_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-339 b, Kepler-339 c, Kepler-339 d subtracted; 66,959 points over 246.343 d, white noise 14250 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.6207 d | 13110 | 1.01 | 7.644 | 3 | candidate (single event: one transit carries 56% of the SNR²) |
| 15.823 d | 11230 | 0.957 | 6.293 | 3 | residue (single event: one transit carries 70% of the SNR²) |
| 27.29073 d | 8603 | 1.36 | 5.757 | 3 | candidate (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 0, 3.4σ; another planet's transit or a gap's edge?)) |
| 3.716875 d | 3467 | 0.788 | 5.501 | 28 | alias |
| 11.01588 d | 6037 | 0.771 | 5.098 | 8 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-339 b, Kepler-339 c, Kepler-339 d subtracted; 678,138 points over 1459.46 d, white noise 240.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.82566 d | 229.1 | 7.88 | 12.11 | 14 | threshold (inconsistent depths: χ²/dof 9.8) |
| 84.44723 d | 250.5 | 6.61 | 10.91 | 14 | threshold (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 18.2; odd/even depths differ by 4.7σ; odd/even depths differ by 5.2σ (432 and 175 ppm): an eclipsing binary at 168.8945 d?; odd/even transits offset by 62.6 min (3.1σ): an eccentric eclipsing binary at 168.8945 d?; secondary eclipse at phase 0.377, 65% of the transit's depth (SNR 8.1): a companion that bright is a star (eclipsing binary)) |
| 42.23244 d | 122.6 | 9.63 | 10.45 | 30 | residue (inconsistent depths: χ²/dof 9.1; secondary eclipse at phase 0.508, 103% of the transit's depth (SNR 9.7): a companion that bright is a star (eclipsing binary)) |
| 90.80511 d | 239.5 | 5.74 | 10.02 | 14 | threshold (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 14.2) |
| 63.68606 d | 148.2 | 10.2 | 9.699 | 17 | threshold (single event: one transit carries 69% of the SNR²; inconsistent depths: χ²/dof 16.5; odd/even depths differ by 5.2σ; odd/even depths differ by 4.9σ (84 and 233 ppm): an eclipsing binary at 127.3721 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

