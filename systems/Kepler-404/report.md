# Kepler-404

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158268972 | 3 | 2 min | 46,061 | 2460480 to 2460559 |
| Kepler | kplr009008737 | 19 | 29 min, 59 s | 201,195 | 2454965 to 2456424 |

## Kepler-404 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.03) | — | — | — | — | — | — | — | not run |
| Kepler | 105 | folded (SNR 11.7) | — | 0.01229 +0.00055 −0.00064 | 89.73 +0.19 −0.29 | 0.118 +0.125 −0.081 | 24.47 +0.91 −0.81 | 3.686 +0.144 −0.142 | 151 +14 −15 | ok, 105 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.03; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 114 transits folded at one period: T0 2455692.37666 ± 0.00463, P 11.8323413 ± 0.00013 d, 147 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-404 b folded, Kepler](figures/Kepler-404_b_kepler_fold.svg)

## Kepler-404 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.25) | — | — | — | — | — | — | — | not run |
| Kepler | 86 | folded (SNR 8.88) | — | 0.42934 +0.23437 −0.21239 | 84.72 +1.69 −1.71 | 2.710 +0.929 −0.812 | 29.92 +1.43 −1.29 | 0.000 +0.000 −0.000 | 184332 +256175 −137267 | ok, 6 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.25; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 93 transits folded at one period: T0 2455692.97072 ± 0.00148, P 14.7515499 ± 0.0000517 d, 258 ppm in the fold.

Kepler fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-404 c folded, Kepler](figures/Kepler-404_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-404 b, Kepler-404 c subtracted; 45,805 points over 79.3178 d, white noise 20890 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.88931 d | 13360 | 1.6 | 6.801 | 3 | candidate (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 2, -3.2σ; another planet's transit or a gap's edge?)) |
| 29.65669 d | 10930 | 2.43 | 6.641 | 3 | alias (single event: one transit carries 70% of the SNR²) |
| 22.55063 d | 11980 | 1.33 | 6.315 | 4 | alias (single event: one transit carries 59% of the SNR²; odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (5903 and 18053 ppm): an eclipsing binary at 45.1013 d?) |
| 16.35279 d | 11420 | 1.98 | 6.077 | 3 | candidate (single event: one transit carries 78% of the SNR²) |
| 11.27567 d | 7909 | 1.85 | 5.999 | 6 | unstable (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 0, 3.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-404 b, Kepler-404 c subtracted; 200,464 points over 1459.46 d, white noise 370.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.83764 d | 202 | 2.36 | 10.37 | 103 | residue (inconsistent depths: χ²/dof 2.8) |
| 35.51443 d | 230.6 | 3.27 | 7.947 | 33 | residue (inconsistent depths: χ²/dof 3.7) |
| 23.6751 d | 199.9 | 2.63 | 7.729 | 52 | residue (inconsistent depths: χ²/dof 2.8; odd/even depths differ by 3.0σ; odd/even depths differ by 3.0σ (117 and 273 ppm): an eclipsing binary at 47.3502 d?; secondary eclipse at phase 0.500, 93% of the transit's depth (SNR 7.1): a companion that bright is a star (eclipsing binary)) |
| 82.85712 d | 370.8 | 2.66 | 7.691 | 15 | threshold (one transit deviates (epoch 10, 4.5σ; another planet's transit or a gap's edge?)) |
| 47.35053 d | 299.8 | 2.21 | 7.68 | 28 | residue (inconsistent depths: χ²/dof 3.6) |

![Periodogram, Kepler](figures/residual_kepler.svg)

