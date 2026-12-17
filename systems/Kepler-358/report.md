# Kepler-358

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26815908 | 4 | 2 min | 67,559 | 2460313 to 2460559 |
| Kepler | kplr010864531 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-358 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.92) | — | — | — | — | — | — | — | not run |
| Kepler | 40 | folded (SNR 19.9) | — | 0.03156 +0.00151 −0.00145 | 88.83 +0.07 −0.07 | 0.921 +0.011 −0.012 | 45.00 +2.53 −2.17 | 2.684 +0.118 −0.115 | 996 +98 −89 | ok, 35 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.92; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 43 transits folded at one period: T0 2455689.63962 ± 0.00214, P 34.0608065 ± 0.000173 d, 685 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-358 b folded, Kepler](figures/Kepler-358_b_kepler_fold.svg)

## Kepler-358 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 3.89) | — | — | — | — | — | — | — | not run |
| Kepler | 16 | folded (SNR 18.4) | — | 0.02595 +0.00085 −0.00083 | 89.57 +0.06 −0.07 | 0.636 +0.058 −0.066 | 83.69 +4.87 −4.57 | 6.133 +0.150 −0.154 | 673 +45 −43 | ok, 16 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.89; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 17 transits folded at one period: T0 2455689.44587 ± 0.00515, P 83.4883265 ± 0.00102 d, 592 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-358 c folded, Kepler](figures/Kepler-358_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-358 b, Kepler-358 c subtracted; 67,171 points over 246.343 d, white noise 31870 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6621928 d | 4707 | 1.93 | 10.47 | 143 | threshold (secondary eclipse at phase 0.506, 79% of the transit's depth (SNR 8.5): a companion that bright is a star (eclipsing binary)) |
| 1.159837 d | 6241 | 1.36 | 8.378 | 79 | threshold |
| 1.324397 d | 5555 | 1.65 | 8.216 | 74 | alias (secondary eclipse at phase 0.251, 94% of the transit's depth (SNR 7.3): a companion that bright is a star (eclipsing binary)) |
| 0.9932751 d | 4402 | 1.93 | 8.185 | 97 | threshold (secondary eclipse at phase 0.662, 89% of the transit's depth (SNR 7.3): a companion that bright is a star (eclipsing binary)) |
| 0.8277979 d | 4174 | 1.68 | 7.568 | 110 | threshold (secondary eclipse at phase 0.803, 95% of the transit's depth (SNR 7.4): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-358 b, Kepler-358 c subtracted; 64,577 points over 1459.45 d, white noise 391.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.28196 d | 297.6 | 4.08 | 7.316 | 16 | candidate (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 10, 9.8σ; another planet's transit or a gap's edge?); odd/even transits offset by 84.4 min (3.2σ): an eccentric eclipsing binary at 188.5639 d?) |
| 77.90036 d | 232.5 | 5.04 | 6.879 | 18 | unstable (single event: one transit carries 68% of the SNR²; inconsistent depths: χ²/dof 10.5) |
| 25.8541 d | 147.9 | 3.35 | 6.075 | 52 | candidate (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 37, 10.1σ; another planet's transit or a gap's edge?)) |
| 23.4706 d | 160.3 | 2.75 | 5.998 | 55 | candidate (one transit deviates (epoch 34, 5.4σ; another planet's transit or a gap's edge?)) |
| 6.475472 d | 72.53 | 3.29 | 5.857 | 209 | candidate (one transit deviates (epoch 17, 3.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

